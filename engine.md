# Engine — Multi-Agent Review Orchestration Pipeline

Generic orchestration pipeline for dispatching parallel review agents, merging findings, and posting a single GitHub review. Persona-agnostic — all personality, agent rosters, and dispatch tables live in `persona.md`.

## Branches

The engine supports three branches. The branch is determined by the rampage type flag (or lack thereof). All three share the same 6-step skeleton but diverge at well-defined points.

| Branch | Flag | Input | Steps used | Output |
|--------|------|-------|------------|--------|
| **peer** | *(none)* or `--casing-the-joint` | PR diff | All 6 | GitHub review |
| **self** | `--mirror-check` | PR diff (local branch) | All 6 (Step 5 = walkthrough) | Local edits + optional commit |
| **rummage** | `--rummage` | PR reviewer comments | 1, 3, 5, 6 (skips 2 + 4) | GitHub replies + local edits |

**Peer** and **self** share the same pipeline through Step 4 — they differ only in how findings are presented (Step 5) and posted (Step 6). **Rummage** is a fundamentally different pipeline: it fetches reviewer comments instead of dispatching the review squad, uses Boss to channel perspectives per comment, and skips triage and merge entirely.

When `--rummage` is detected in the invocation context, **read `rummage.md` instead of running the peer/self pipeline.** The Rummage Branch pointer near the bottom of this file confirms that handoff.

## Step 1: Gather

Run gather operations in **three batches**. Batch A operations are all
independent — run them in parallel. Batch B depends on Batch A results. Batch C
depends on Batch B.

### Batch A — run these in parallel

**1. PR metadata**

Always fetch fresh — never reuse metadata from a prior gather or session
start. The PR body may have been updated between reviews.

```bash
gh pr view $ARGUMENTS --json title,body,author,headRefName,headRefOid,baseRefName,additions,deletions,changedFiles,number --jq '.'
```

**2. Diff fetch**

```bash
gh pr diff $ARGUMENTS > /tmp/raccoons-diff-$ARGUMENTS.patch
```

**Verify the patch is a real unified diff** — output-filtering proxies (e.g. an
rtk PreToolUse hook that rewrites `gh` → `rtk gh`) can silently condense the
diff, stripping `diff --git` headers and context lines. That breaks the diff
line map (item 8), big-diff splitting, and the size check, and starves the
reviewers of context. Check the saved patch:

```bash
grep -c "^diff --git" /tmp/raccoons-diff-$ARGUMENTS.patch
```

If the count is `0` (and the diff is non-empty), the fetch was filtered.
Refetch bypassing the filter and re-verify:

```bash
rtk proxy gh pr diff $ARGUMENTS > /tmp/raccoons-diff-$ARGUMENTS.patch
```

If `rtk` isn't installed, this refetch isn't needed — the first fetch was
already raw. Every downstream step (noise reduction, line map, splitting,
size check) assumes unified diff format; do not proceed with a condensed
patch.

**3. Existing inline comments**

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/comments --jq '.[] | "\(.path):\(.line // .original_line) — \(.body[0:120])"'
```

**4. Existing review-level comments**

```bash
gh pr view $ARGUMENTS --json reviews --jq '.reviews[] | "\(.author.login) (\(.state)): \(.body[0:200])"'
```

**4b. Copilot comments — full bodies (mirror-check only)**

When `--mirror-check` is set, fetch Copilot's inline review comments in full
(the truncated item-3 fetch can't drive a fix walkthrough):

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/comments --paginate
```

Keep only comments whose author login contains `copilot` (e.g.
`copilot-pull-request-reviewer[bot]`). For each, capture `id`, `path`,
`line` (fall back to `original_line`), `body`, and any ` ```suggestion ` block.
Drop ones already resolved. Route these to the merge agent's **input 5** (Step
4) — and **exclude them from input 3** (existing review comments). If left in
input 3 they'd strip the overlapping raccoon finding instead of merging with
it, which is the opposite of the fold-in.

**Also capture each comment's thread node id** — a Fix in the walkthrough resolves
the thread, and `resolveReviewThread` needs the GraphQL node id, which the REST
fetch above does not return. Run the `reviewThreads` GraphQL query from
`rummage.md` §Step 1 item 3b and build the same `databaseId → thread_id` map;
attach the `thread_id` to each Copilot comment. Threads already resolved are
dropped here just as above.

In peer/default and `--casing-the-joint` modes, skip this fetch — Copilot stays
in the existing-comments strip path, unchanged.

**4c. Timeline (issue-level) comments — bot reviews (mirror-check only)**

The item-3 inline fetch and item-4 review-object fetch both miss comments posted
to the PR *conversation timeline* (issue comments) — which is where CI bots like
`claude[bot]` post automated security reviews. Fetch those too:

```bash
gh api repos/{owner}/{repo}/issues/$ARGUMENTS/comments --paginate
```

Keep comments whose author login contains `copilot` or `claude` (or is otherwise
a review bot). Route them to the merge agent's **input 5** alongside the 4b
Copilot comments. Human timeline chatter that isn't a review can be dropped.

**Verify "addressed" claims:** Don't trust reply comments that say "Addressed
in \<sha\>" — the fix may be incomplete or reverted. For any comment marked as
addressed, fetch the actual file from the PR branch to confirm:

```bash
gh api "repos/{owner}/{repo}/contents/<path>?ref=<branch>" --jq '.content' | base64 -d
```

Only skip a comment if the fix is verified in the current code. A missing reply
does NOT mean the comment is unaddressed — the author may have pushed a fix
without commenting.

**5. Repo conventions** — read the repo's `CLAUDE.md` if it exists at the repo
root.

**6. Custom engineer context** — check if the skill's `my-context.md` has
non-comment content. If so, read and include it.

### Local branch pre-flight (self and rummage branches)

When `--mirror-check` or `--rummage` is set, verify the PR's branch is currently checked out locally. Both modes make edits to the working tree, so they only work on your own PR's branch.

```bash
git branch --show-current
```

Compare the output against `headRefName` from the PR metadata fetched in Batch A.

- **If they match:** continue to the SHA guard below.
- **If they don't match:** the branch may still be checked out in a linked
  worktree. Git refuses to check out one branch in two places, so a branch you
  are actively working in a worktree is *never* what the main checkout reports —
  look before you abort:

  ```bash
  git worktree list --porcelain
  ```

  Find the worktree whose `branch` line reads `refs/heads/<headRefName>`.

  - **Found:** that worktree's path is the **working root** for this run. Every
    downstream git command, `Read`, and `Edit` targets it — including the SHA
    guard below, which becomes `git -C <worktree_path> rev-parse HEAD`. Say
    which root you picked, then continue:

    > 📁 PR #<number>'s branch (`<headRefName>`) is checked out in a worktree at `<worktree_path>`. Using that as the working root.

  - **Not found:** error and exit:

    > ❌ This mode needs PR #<number>'s branch (`<headRefName>`) checked out locally — not in this checkout, and not in any worktree. You're on `<current_branch>`. Check out the PR's branch first, or use `--casing-the-joint` for read-only scouting.

    Do not proceed. Return immediately.

**SHA guard — the branch name matching is not enough.** Run these against the
working root resolved above (the main checkout, or the worktree path). A local
branch with the right name can still sit behind the PR's head (someone pushed a commit you
haven't pulled). Every downstream `Read`/`Edit`/reply then runs against a tree
that isn't what the PR shows, so a fix lands on stale code and a resolve closes
a thread the reviewer is still looking at. Compare the PR head SHA to local
`HEAD`:

```bash
git rev-parse HEAD
```

Compare that `<local_sha>` against `headRefOid` from the Batch A metadata. If
they are equal, continue normally. If they differ, find out **which way** before
deciding anything — sitting behind the PR and sitting ahead of it are not the
same problem. Ask whether the PR head is a descendant of local `HEAD`:

```bash
git merge-base --is-ancestor <local_sha> <pr_head_sha>
```

Then ask the other direction — whether local `HEAD` is a descendant of the PR
head:

```bash
git merge-base --is-ancestor <pr_head_sha> <local_sha>
```

Each exits `0` when the first SHA is an ancestor of the second. Three outcomes:

- **Behind** (first command exits `0`, second doesn't): someone pushed a commit
  you don't have. Error and exit:

  > ❌ Your local `<headRefName>` is at `<local_sha>`, but PR #<number>'s head is `<pr_head_sha>`. Pull the PR branch (`git pull`) so your working tree matches what's under review, then re-run.

  Do not proceed. Return immediately.

- **Ahead** (second command exits `0`, first doesn't): you have commits that
  aren't pushed yet, so the working tree is a superset of what the PR shows —
  nothing downstream is reading stale code. Warn and continue:

  > ⚠️ Your local `<headRefName>` (`<local_sha>`) is ahead of PR #<number>'s head (`<pr_head_sha>`) — you have commits that aren't pushed yet. Findings may reference code the PR doesn't show. Push before posting anything.

- **Diverged** (neither command exits `0`): the local branch and the PR head sit
  on different histories, so neither one contains the other and nothing
  downstream can be trusted. Error and exit:

  > ❌ Your local `<headRefName>` (`<local_sha>`) and PR #<number>'s head (`<pr_head_sha>`) have diverged — neither branch contains the other. Reconcile them (rebase or reset onto `<pr_head_sha>`) so your working tree matches what's under review, then re-run.

  Do not proceed. Return immediately.

If neither `--mirror-check` nor `--rummage` is set, skip this check entirely.

### Batch B — after Batch A completes

These depend on the diff fetched in Batch A.

**7. Noise reduction** — strip these patterns from the saved diff before passing
to agents:
- Lockfiles: `Gemfile.lock`, `go.sum`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`
- Schema dumps: `db/structure.sql`
- Vendor directories: `vendor/`
- Generated files: `.min.js`, `.min.css`, compiled assets

Read the cleaned diff from the temp file. For diffs over ~8000 lines, split by
file boundary (`diff --git` markers) and distribute relevant sections to each
agent based on their focus area rather than sending the entire diff to all.

**8. Diff line map** — build a **line map** from the cleaned diff: a lookup of
which line numbers in each file are actually present in the diff. This is used
in Step 6 to validate findings before posting.

The map is derived from the `@@` hunk headers. For each `+` line in the diff,
record the file path and line number. Only lines that appear in this map are
valid targets for inline review comments.

**9. Diff size check** — count lines of the cleaned diff. If over **1500
lines**, print a warning that this is a big diff and findings may be noisier
than usual. Then proceed normally.

**10. Language detection** — examine file extensions in the diff and detect
languages:

| Extensions | Language file |
|---|---|
| `.rb`, `.rake`, `Gemfile` | `languages/ruby.md` |
| `.go`, `go.mod`, `go.sum` | `languages/go.md` |
| `.tf`, `.tfvars`, `*.hcl` | `languages/terraform.md` |
| `.py`, `pyproject.toml`, `requirements*.txt` | `languages/python.md` |
| `.yml`/`.yaml` in `.circleci/` or `.github/workflows/`, `Dockerfile`, `docker-compose*`, `*.k8s.yml`, files in `k8s/` | `languages/cicd.md` |

Read all matching language hint files from the skill's `languages/` directory.

Multiple languages per PR are expected — read all that match.

### Batch C — blast-radius scan

Depends on the cleaned diff from Batch B. Scan the diff for modified
method/function signatures: lines starting with `-` that contain definition
patterns (`def `, `func `, `fn `, or indented `def ` in Python/Ruby). If any
are found, extract the identifier names (class + method where inferable).

For each modified identifier:

1. Grep the repo for callers/includers (exclude the changed files themselves,
   exclude `vendor/`, `node_modules/`, generated files)
2. Collect file paths + line numbers + the calling line as context
3. Cap at **5 callers per identifier**. If more exist, add:
   `... and N more callers`
4. Format as a "Downstream Dependencies" section to inject into agent prompts:

```
## Downstream Dependencies

### `User#eligible_for_billing?` (modified)
- app/services/billing_service.rb:88 — BillingService#process
- app/services/sponsorship_manager.rb:23 — SponsorshipManager#discard
- app/jobs/rea_downgrade_job.rb:15 — ReaDowngradeJob#perform
... and 4 more callers
```

If no modified signatures are detected, skip the blast-radius scan — no
Downstream Dependencies section is injected.

This scan runs unconditionally whenever signatures change, regardless of
triage classification or rampage level overrides.

Store the extracted identifiers as `modified_identifiers` for the findings
JSON emission in Step 6.

## Step 2: Triage

### Infra-dominant pre-check

Before running triage classification, check whether the diff is infra-dominant:
count the changed lines (`+` and `-`) in `.tf`, `.tfvars`, and `.hcl` files vs.
total changed lines. If infra files represent **≥80% of changed lines**:

- **Skip triage classification entirely**
- Set squad to: **The Oracle, Chaos Carol, Inspector Bandit**
- Print:
  > 🏗️ Infra-dominant diff — deploying The Oracle, Chaos Carol, and Inspector
  > Bandit. Triage skipped.
- Proceed directly to Step 3 Dispatch with this squad

This squad is picked because: The Oracle catches destructive/blast-radius
issues (its entire "catastrophic blast radius" section applies directly to
Terraform), Chaos Carol hunts for failure modes and invalid assumptions, and
Inspector Bandit checks that the change matches the description. The Rails-
focused raccoons (Nit Pickles, Cranky Hank, Squinty, Gumshoe)
add noise without signal on infra PRs, and Squeaky's comment trims aren't what
a destructive-change review needs surfaced first.

If infra files represent <80% of changed lines (mixed PR), run triage normally.

### Classify

Launch an Agent with `model: "haiku"` using the prompt from the skill's
`triage-prompt.md`, passing in the PR title, description, and cleaned diff. The
triage prompt contains the roster + each raccoon's focus, so the Haiku agent
picks the squad directly. The agent returns a JSON object:

```json
{
  "squad": ["chaos-carol", "the-oracle", "inspector-bandit"],
  "change_type": "mutative",
  "modified_identifiers": ["ClassName#method_name"],
  "reasoning": "one sentence"
}
```

Validate the returned slugs against the roster in `persona.md`. If any slug is
unknown, drop it and continue with the rest. If `squad` is empty after
validation, fall back to dispatching all 8 reviewers (better noisy than blind).

Print the result:

> 🦝 Deploying **N raccoons** (<names>). <reasoning>

### Coverage check

Everything after this point is subtractive — Step 3.5 drops findings and the
merge agent is forbidden from adding any. Triage is the last place a gap in
*coverage* can be caught, so name it here instead of discovering it in the
review.

Build two sets:

- **Kinds present in the diff:** classify each changed path — production code,
  tests (`*_spec.rb`, `*_test.go`, `spec/`, `test/`, `__tests__/`), infra
  (`.tf`/`.tfvars`/`.hcl`), config, docs, CI (`.circleci/`, `.github/`).
- **Beats covered:** the focus areas of the raccoons actually dispatched.

Print one line for any kind present in the diff that no dispatched raccoon
covers, with the size so the gap can be weighed:

> 👁️ Not covered: tests (8 files, 504 lines) — no `squinty` on the squad.

If every kind present is covered, print nothing.

This is a report, not a gate. It never blocks and never auto-adds a raccoon —
it makes the blind spot visible while the squad can still be changed by hand.

## Step 3: Dispatch

Dispatch agents based on the triage result from Step 2 — unless `--full-rampage`
is set. Each agent runs as a background Agent call with `run_in_background: true`.

Read the Agent Roster and Dispatch Strategy from `persona.md`.

### Dispatch logic

1. **Read the persona's roster and dispatch strategy** from `persona.md`.
2. **If `--full-rampage` is in the invocation context**, **skip Step 2
   (Triage)** entirely and dispatch all 8 reviewers. Print:
   > 🦝 **Full rampage** — deploying all 8 raccoons.
3. **Otherwise, use the `squad` list from triage** to select which agents to
   dispatch.
4. **Construct each agent's prompt** using the persona's Agent Prompt Template
   from `persona.md`. Read each dispatched agent's file from the skill's
   `agents/` directory.
5. **Launch all selected agents** as background Agent calls with the model
   specified by the persona (default `model: "sonnet"`, overridable to
   `opus` via `agent-model: opus` in `my-context.md`). Wait for all to
   complete.

### Diff content rules

**Always pass the actual cleaned diff content to agents, not a summary.** Agents
reviewing summaries hallucinate details — they fill in code they haven't seen
and generate false findings. The actual diff is the source of truth.

For diffs under ~4000 lines, pass the full cleaned diff to every agent. For
larger diffs, split by file boundary and give each agent the sections relevant
to their focus area. Only summarize as a last resort for truly massive diffs
(8000+ lines), and when you do, flag in the prompt that the agent is working
from a summary and should not assume details not explicitly stated.

## Step 3.5: Confidence Filter

Run a lightweight Haiku confidence check on **all findings** before merge. This
catches hallucinations and false positives across all languages — agents
occasionally describe code that isn't there, cite the wrong line, or flag
patterns that are valid in context. The filter is cheap (one batched Haiku call)
and runs every time, not just on infra PRs.

Collect all raw `FINDING:` blocks from every agent output. For each finding,
extract: `tag`, `file`, `line`, `body`.

Launch one Agent with `model: "haiku"`. Pass it:

- All findings (as a numbered list: `1. [tag] file:line — body`)
- The relevant diff hunks for each finding's cited file (not the full diff —
  just the `@@` hunk(s) that include the cited line, ±10 lines)
- The language hints loaded in Step 1 (including false-positive patterns)

Prompt the Haiku agent:

> For each finding, check whether the claim accurately describes what is in
> the diff hunk. Apply the false-positive patterns from the language hints.
> Score each finding on a 0-100 confidence scale and return a JSON array — one
> entry per finding, in the same order:
>
> ```json
> [{ "n": 1, "confidence": 75, "reason": "one short phrase" }]
> ```
>
> Scoring rubric (use this verbatim):
>
> - **0** — Not confident at all. This is a false positive that doesn't stand
>   up to light scrutiny, or it describes a pre-existing issue not in the diff.
> - **25** — Somewhat confident. This might be a real issue, but might also be
>   a false positive. You couldn't verify it's real. If stylistic, not called
>   out in language hints or repo conventions.
> - **50** — Moderately confident. You verified this is a real issue, but it
>   might be a nitpick or rare in practice. Relative to the rest of the PR,
>   not very important.
> - **75** — Highly confident. You double-checked the issue and verified it
>   will likely be hit in practice. The current approach is insufficient. The
>   issue is important and will directly impact functionality, or it matches a
>   language-hint or CLAUDE.md rule directly.
> - **100** — Absolutely certain. Double-checked, confirmed real, will happen
>   frequently. Evidence directly confirms.
>
> Pick the integer (0/25/50/75/100) closest to your honest assessment.
>
> Return only the JSON array. No preamble.

After the Haiku agent returns:

- **Drop findings scored `<75` entirely.** Below 75 means the model itself
  wasn't highly confident this is real. False positives add noise without
  signal. Remove these before Step 4 — do not pass them to the merge agent.

  **The cutoff must be a value the rubric can actually emit.** The anchors are
  0/25/50/75/100 and nothing in between, so a threshold anywhere in 76–100
  silently collapses to "only a perfect 100 survives" — and 75 is defined as
  verified, important, and likely to be hit in practice, which is exactly what
  should reach the merge agent. If you change either the anchors or the cutoff,
  change both together.
- Attach `confidence: <score>` to each surviving finding's raw block.
- Print a one-line summary:
  > 🔍 Confidence filter: N kept (≥75), N dropped (<75)

If the Haiku call fails or returns malformed JSON, skip silently and proceed
to Step 4 with no confidence annotations — the merge agent's own verify step
still runs.

## Step 4: Merge

After all agents return:

1. **Collect raw outputs** — gather the full text output from every returned
   agent. Prefix each with a header identifying the agent name and tag
   (e.g., `=== Agent Name (tag) ===`). Include any confidence annotations
   attached in Step 3.5.

2. **Dispatch merge agent** — read the prompt from the skill's
   `merge-prompt.md`. Launch a single Agent with `model: "opus"` using that
   prompt. Pass it these inputs:

   - All agent outputs (concatenated, with agent name headers from item 1,
     including confidence annotations from Step 3.5 where present)
   - The cleaned diff (from Step 1)
   - Existing review comments (from Step 1) — **in `--mirror-check`, with
     Copilot comments removed** (they go to input 5 instead, per Batch A 4b)
   - Language hints (all language hint files loaded in Step 1, concatenated)
   - **(mirror-check only) Copilot comments to fold in** (input 5) — the full
     Copilot comments from Batch A 4b **and the bot review comments from Batch A
     4c**. Omit this input in all other modes.

   If `--lgtm` is in the invocation context, state in the merge prompt that
   **LGTM mode is active** so the merge applies its severity floor
   (merge-prompt.md Step 6.5) — keep only genuine production risks, drop and
   count the rest.

   The merge agent returns a JSON object with `findings`, `positives`,
   `verdict`, `blocking_summary`, and `suppressed_count` (non-zero only under
   `--lgtm`). Findings folded from or matched to a Copilot comment carry a
   `🤖 Copilot` tag and a non-empty `source_comment_ids`.

3. **Parse the returned JSON** — if the merge agent returns malformed JSON
   (fails `JSON.parse` or equivalent), retry the merge agent once with the same
   inputs. If the second attempt also fails, fall back to presenting raw agent
   outputs to the user in Step 5 (skip fingerprinting).

4. **Fingerprint** — for each finding in the merge agent's JSON, generate a
   normalized issue token set used for correlating findings across re-reviews.
   This step stays in the orchestrator, not in the merge agent.

   Launch one Agent with `model: "haiku"` and pass it all finding bodies in a
   single batched prompt. Ask it to return a JSON array, one entry per finding,
   each with 4-8 kebab-case tokens describing the *kind* of issue (not the
   specific identifier names). Examples:
   - `["nil-template-identifier", "no-validation", "silent-passthrough"]`
   - `["compact-vs-compact-blank", "behavior-change", "filter-semantics"]`
   - `["test-passes-for-wrong-reason", "hardcoded-default-value"]`

   Tokens should be stable across phrasings of the same concern. Do NOT include
   agent names, file paths, or line numbers in the tokens.

   Attach the token list to each finding as `fingerprint_tokens`. Also derive
   and attach `file_basename` (just the filename, no path). Assign each finding
   a stable `id` of the form `f_001`, `f_002`, ... in sort order.

   If the Haiku call fails or returns malformed JSON, fall back to an empty
   token list — findings still post normally; only re-review correlation is
   degraded.

Two separate mechanisms handle re-reviews, and both run: **dedup** (don't
re-post an issue already on the PR) happens via the existing-comment fetch in
Step 1 Batch A, injected into each agent's prompt as "Do NOT duplicate any of
these" — agents see prior comments by body and skip them. **Correlation**
(recognizing that a finding is the *same issue* seen on a prior review, even if
reworded) is what the fingerprint tokens above enable for watcher/re-review
callers. Dedup keeps the PR clean; fingerprints let callers track an issue
across reviews.

## Step 5: Confirm

Step 5 branches based on the rampage type set in the invocation context.

**REQUIRED first action for every mode: Read `confirm-step.md` (same
directory as this file) NOW, before presenting anything or calling
AskUserQuestion.** It holds the presentation contract. Reading it at this
point — not remembering it from earlier — is the mechanism: by the time you
reach Step 5, this file was read many tool calls ago and compression
directives have been injected since. The fresh read puts the contract at the
front of your context. Do not skip it because you "already know" the rule.

**Print-before-ask rule (all modes):** every finding must be fully visible
as terminal text before any AskUserQuestion call. The question and its
options carry action choices only — never the finding content. This rule is
not subject to brevity/compression modes (caveman, token-saving, etc.): the
findings printout is the review deliverable, not fluff. A one-finding review
still gets the full printout.

### Default mode (no type flag, or `--casing-the-joint`)

**First, print the merged findings in the terminal, numbered** — full body
per finding, not one-line summaries (template in `confirm-step.md`). Do not
call AskUserQuestion until the list is fully displayed. Use the persona's
Review Summary Voice from `persona.md` for formatting.

Low-confidence findings have already been dropped by the Step 3.5 filter
(scored `<75`). The findings you see survived both the confidence filter
and the merge agent's verify pass.

If `--lgtm` is active, print a banner above the findings so the raised bar is
visible, and add the suppression line only when `suppressed_count > 0`:

```
🦝 LGTM — principal-engineer bar. Only real production risks below.
   Suppressed <suppressed_count> lower-severity findings (style, clarity, nits).
```

Use AskUserQuestion with these options:

- **Post all** — post all findings to GitHub (skip if `--casing-the-joint`)
- **Remove some** — user provides numbers to remove (e.g., "1,3,5"),
  re-present remaining findings, then ask again
- **Bail** — nothing posted, done

If `--casing-the-joint` is set, omit the "Post all" option (replace with
"Done" — show findings, exit). Print:

> 🔍 Casing the joint — findings above, nothing posted.

Then emit findings JSON to `/tmp/raccoons-findings-<repo>-<pr>.json` per
the Auto Mode Findings emission schema, with `review_id: null`,
`review_url: null`, and `posted_inline: false` for all findings.

### Mirror check mode (`--mirror-check`)

Replace the standard preview with the self-review walkthrough.

**Read `confirm-step.md` now if you haven't in the last few tool calls** —
the presentation contract applies to Phase 1's list and every Phase 3
finding block.

#### Phase 0: Cook (only when `--let-em-cook` is set)

Skip this phase entirely if `--let-em-cook` is not in the invocation context —
mirror-check proceeds to Phase 1 unchanged, exactly as today.

**Eligibility.** A finding is eligible to be cooked only if all hold:
- it survived Step 3.5 (every finding reaching here did — the confidence filter
  is a pre-condition, not a separate numeric cutoff), AND
- its `suggestion` is non-empty (no fix code = nothing to apply), AND
- its `suggestion` is not the literal `cut entirely` — that sentinel means
  delete the anchored lines, and deleting code unattended is a different risk
  class from replacing it. `verify-prompt.md` asks the verifier whether the
  suggestion is a drop-in replacement for the cited code, which says nothing
  about whether the code should exist at all, so a deletion can never earn a
  `cook` verdict honestly. Route these to the walkthrough, AND
- its `file:line` is present in the diff line map built in Step 1 Batch B, AND
- if it carries `end_line`, that endpoint is in the line map too, in the same
  hunk as `line`. Step 6 can afford a softer rule here — an unvalidated range
  there just relocates the finding to the review body, and nothing is written.
  Cook edits the working tree and commits, so a range whose end escapes the diff
  would rewrite and commit lines the PR never touched.

Partition the merged findings into `candidates` (all five hold) and `walk_only`
(everything else). If `candidates` is empty, print:

> 🍳 Nothing hot enough to cook — all N going to the walkthrough.

and go straight to Phase 1 with the full findings list.

**Verify gate.** For each candidate, dispatch one Agent with `model: "opus"`
using the prompt in `verify-prompt.md`. Pass it: the finding (`file`, `line`,
`body`, `suggestion`), the diff hunk around the cited line (±10 lines), the
language hints loaded in Step 1, and the repo CLAUDE.md if present. Run
candidates as concurrent background agents, then collect verdicts.

- `verdict: "cook"` → confirmed; keep the finding in `to_apply`.
- `verdict: "demote"`, or the agent errors, times out, or returns malformed
  JSON → move the finding to `walk_only`. Uncertainty never auto-applies.

**Apply.** For each finding in `to_apply`, open its file and apply the
`suggestion` with the Edit tool. A finding carrying `end_line` replaces the
whole `line`..`end_line` span — the suggestion was written for the entire block,
so applying it to the first line alone leaves the rest of the block behind and
corrupts the file. A finding without `end_line` replaces the cited line only. If
the Edit fails (the lines drifted and no longer match), move that finding to
`walk_only` and continue — never force it.

**Commit.** If at least one finding was applied, write the commit message to a
temp file first (avoids nested-heredoc issues), then commit with `-F`:

```bash
# Write the message body to /tmp/raccoons-autofix-msg-<pr>.txt with the Write
# tool — one "- file:line — <short body>" line per applied finding, then a
# blank line, then the trailer (a blank line is required for git to parse it):
#   Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
git add <each changed file>
git commit -F /tmp/raccoons-autofix-msg-<pr>.txt
```

The message subject is: `🦝 auto-fixes: N high-confidence findings`.

Capture the SHA with `git rev-parse HEAD` and store it as `auto_fix_commit_sha`.
Record `mirror_disposition: "auto_fixed"` for each applied finding. Cooked
findings do NOT enter the Phase 3 walkthrough. They are still emitted in the Phase 5 `findings` array with their `auto_fixed` disposition — recorded for downstream callers, just not walked.

The `walk_only` findings carry on to Phase 1 and the normal walkthrough below.

#### Phase 1: Show everything

Print the full findings list — all findings visible at once, in importance
order. Use the same format as default mode peer review:

```
🍳 Auto-cooked (<count>) — committed as <auto_fix_commit_sha>
   revert with: git reset --soft HEAD~1  (the auto-fix commit is HEAD here)

  <n>. <file>:<line> — <body>   ✓ verified
  … one line per cooked finding

🪞 Mirror check — PR #<number> (<headRefName>)

The raccoons found N things. By tier:
- Correctness: <count>
- Design: <count>
- Clarity: <count>
- Nits: <count>
(<count> folded in from Copilot)   ← omit this line if no Copilot comments
(<count> suppressed by --lgtm)   ← omit unless --lgtm active and suppressed_count > 0

The good stuff 🗑️✨
- <2-3 positives>

<verdict line>

─── 1 ──────────────────────────────────────────────────
📍 <file>:<line>  <tags joined with " · ">

<finding body>

Suggested fix:
<suggestion code, indented two spaces; omit if no suggestion>

─── 2 ──────────────────────────────────────────────────
📍 <file>:<line>  <tags joined with " · ">

<finding body>
...
```

Omit the "🍳 Auto-cooked" block entirely when `--let-em-cook` is unset or when
zero findings were cooked. When present, it lists only the cooked findings; the
tier counts and numbered list below cover the `walk_only` findings only.

Print ALL findings before asking anything. The engineer reads the full list
first. **Do not call AskUserQuestion until the full findings list is visible
as text in the terminal.** The question and its options are for choosing an
action only — they must never be the first place a finding appears.

#### Phase 2: Pick what to act on

After printing all findings, use AskUserQuestion:

> Want to act on any of these?

- **All** — walk through every finding
- **Pick individually** — quick triage pass: show each finding as a one-liner
  (`N. file:line — <body truncated to 10 words>`) and ask `Include / Skip`
  for each. After the pass, confirm which are selected, then start the
  walkthrough.
- **None** — skip walkthrough, jump straight to Phase 4 end prompts

#### Phase 3: Walk through selected findings

For each selected finding:

**First, output the full finding as text** — the engineer must be able to
read the finding before being asked to act on it. **Do not call
AskUserQuestion until the finding is fully displayed:**

```
─── Finding <i> of <N> ─────────────────────────────────
📍 <file>:<line>  <tags joined with " · ">

<finding body>

Suggested fix:
<suggestion code, indented two spaces; omit if no suggestion>
```

**Then, after the finding text is visible**, use AskUserQuestion with these
options. The question header and option descriptions carry the action choices
only — never the finding content itself:

- **Fix** — open the file at the cited line, present the relevant code in the
  terminal, and walk through the change conversationally:
  - Show the cited code with 5 lines of context above and below
  - Restate the suggestion (or describe the change if no suggestion)
  - Ask the engineer to confirm, propose an alternative, or skip
  - Apply the agreed-upon edit using the Edit tool
  - Confirm the edit and move to the next finding
- **Explain** — read the file at the cited line with 15-20 lines above and
  below, explain what the raccoon(s) flagged and why it matters, surface any
  additional context from the diff or repo. After explaining, re-present the
  same options so the engineer can decide. The engineer may also type freeform
  questions via "Other" — keep discussing until they pick an action.
- **Skip** — record `mirror_disposition: "skipped"` for this finding, move on
- **Defer** — record `mirror_disposition: "deferred"` for this finding, move on

The engineer can also use **Other** to type freeform questions — respond
conversationally, then re-present the options.

**Escape hatch.** Tell the engineer at the start of the walkthrough they can say
**"stop"** or **"apply what we have"** at any point. It ends the walk
immediately: every finding not yet acted on becomes `skipped`, and the run jumps
to Phase 4 — which still runs the defer and commit prompts for whatever was
already fixed or deferred. Nothing done so far is lost; nothing pending is forced.

**Copilot-backed findings** (`source_comment_ids` non-empty) are backed by a
real comment thread on the PR, so the actions behave a little differently:

- **Fix** — after applying the edit, offer to reply `"Fixed."` and resolve each
  thread in `source_comment_ids` using the canonical **§Thread resolution
  mechanic** in `rummage.md` (marker `<!-- raccoons-rummage-reply -->` on the
  reply, then `resolveReviewThread` on the thread node id). Resolving needs the
  thread's GraphQL node id — capture it in step 4b, since the REST comment fetch
  only returns the comment `databaseId`, not the thread id. The marker keeps a
  re-run from stacking a duplicate `"Fixed."` reply. For a merged finding
  (raccoon + Copilot), the raccoon's fix resolves the Copilot thread too.
- **Defer** — do **not** post a new inline comment in Phase 4; the comment
  already lives on the PR. Leave the thread as-is.
- **Skip** — leave the thread untouched.

Track session state (fixed, skipped, deferred counts and which findings are in
each bucket).

#### Phase 4: End-of-walkthrough prompts

After walking all findings, print the summary:

```
🪞 Mirror check complete.

  Fixed: <count>
  Skipped: <count>
  Deferred: <count>

Deferred findings:
  <i>. <file>:<line> — <body>
     — <tags>
  <i>. <file>:<line> — <body>
     — <tags>
```

Omit the "Deferred findings:" list if deferred count is 0.

**Prompt 1: Defer disposition** (only if deferred > 0)

Use AskUserQuestion:

> Post deferred findings to PR as inline comments?

- **Skip** — keep them session-only (default — listed first)
- **Post** — all deferred findings get posted (so they live with the PR for later)

If "Post": run Step 6's posting logic on the deferred findings only, with the
review body summarizing only the deferred items (e.g., "🪞 Mirror check found
N things worth deferring."). Other findings (fixed, skipped) are not posted.
**Exclude Copilot-backed deferred findings** (`source_comment_ids` non-empty)
from the post set — their comment already exists on the PR; re-posting would
duplicate it. Leave those threads as-is.

If "Skip": don't post anything. Continue to Prompt 2.

**Prompt 2: Commit disposition** (only if fixed > 0)

Use AskUserQuestion:

> You fixed N findings. What about the changes?

- **Leave as-is** — don't touch git (default — listed first)
- **Stage only** — `git add` the changed files, don't commit
- **Commit** — stage and commit with message: `Address mirror-check findings (N fixes)`

If "Stage only" or "Commit", run the corresponding git commands. Print
confirmation.

If fixed = 0, skip Prompt 2 entirely.

#### Phase 5: Emit findings JSON

Always emit the findings JSON (per the existing Auto Mode emission rules)
with the mirror-check fields populated. See Auto Mode section for schema
additions.

## Step 6: Post

### Validate line numbers

Before posting, check every finding's `file:line` against the diff line map
built in Step 1. A comment targeting a line not in the diff will cause the
GitHub API to 422 and reject the **entire** review.

For each finding:
- If the `file` + `line` exists in the diff line map -> keep it as an inline
  comment
- If the `file` exists in the diff but the `line` does not -> for a single-line
  finding, try to snap to the nearest valid line in that file (within +/-5
  lines). Never snap a ranged finding (one carrying `end_line`) — snapping moves
  only `line`, which shifts the replacement span out from under the
  `suggestion`; see **Multi-line suggestions** below. If no nearby line exists,
  move the finding to the review body text instead of posting inline.
- If the `file` is not in the diff at all -> move to review body text

Never drop a finding — just relocate it from inline to body if the line is
invalid.

### Multi-line suggestions

Most of Squeaky's comment trims replace a contiguous multi-line block. GitHub
only enables the **Apply** button on a `suggestion` when the comment anchors to
the entire range it replaces — a single-line anchor greys Apply out. Such
findings carry `line` (the first line the suggestion replaces) and `end_line`
(the last line it replaces); a finding with only `line`, or with
`end_line == line`, is single-line.

`end_line` must survive the merge agent to reach this step — see
`merge-prompt.md`. If it is dropped there, every ranged finding silently
collapses to single-line and Apply never lights up.

Validate a ranged finding before posting:

- Both endpoints must be in the diff line map, in the **same hunk** (no non-diff
  gap between them), with `line < end_line`. GitHub 422s — and rejects the
  **entire** review — if the range crosses a hunk boundary or `start == end`.
- If any of that fails, **relocate the whole finding to the review body**. Do
  **not** shrink the range: the `suggestion` was written to replace the full
  block, so applying it to a smaller span would corrupt the file.

Map a valid range to the payload as `start_line` = finding `line`, `line` =
finding `end_line`, plus `start_side` / `side` = `"RIGHT"`. Single-line findings
post with `line` alone — `side` defaults to `RIGHT`, so it is not required and
must not be paired with a `start_line`.

### Suggestion fences, deletions, and no-fix findings

The `suggestion` field is wrapped in a ` ```suggestion ` fence **only when it
holds real replacement text** — an empty fence is a one-click deletion of the
anchored range, so a stray one corrupts code:

- Non-empty replacement text → ` ```suggestion\n<text>\n``` ` fence.
- The literal sentinel `cut entirely` (Squeaky's deletion marker) → an **empty**
  `suggestion` fence, which Apply removes the anchored lines with. The finding's
  `line` / `end_line` must span exactly the comment being deleted. Never emit
  the words "cut entirely" into the posted body.
- Empty / absent `suggestion` → post the body with **no** fence at all.

### Get the HEAD SHA

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS --jq '.head.sha'
```

Post a single GitHub review. Capture the full response (not just the URL) so
the per-comment IDs are available for the auto-mode emission step:

```bash
cat <<'PAYLOAD' | gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/reviews -X POST --input - > /tmp/raccoons-review-response-$ARGUMENTS.json
{
  "commit_id": "<HEAD_SHA>",
  "event": "COMMENT",
  "body": "<review summary — formatted using persona's Review Summary Voice>",
  "comments": [
    {
      "path": "<file>",
      "line": <line>,
      "body": "<body>\n— <tag>\n\n```suggestion\n<suggestion>\n```"
    },
    {
      "path": "<file>",
      "start_line": <finding line>,
      "line": <finding end_line>,
      "start_side": "RIGHT",
      "side": "RIGHT",
      "body": "<body>\n— <tag>\n\n```suggestion\n<multi-line replacement>\n```"
    }
  ]
}
PAYLOAD
```

Both example bodies show the non-empty-suggestion case. The ` ```suggestion `
fence is included per **Suggestion fences, deletions, and no-fix findings**
above — omit it entirely for a no-fix finding, and make it empty for a `cut
entirely` deletion. The second object shows the ranged form — the API's
`start_line`/`line` are the finding's `line`/`end_line`, per **Multi-line
suggestions** above. A single-line finding uses the first object (`line` only,
no `start_line`/`side`).

The response includes the review `id` and `html_url`. To get per-comment IDs
for the inline comments just posted, fetch them by review id:

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/reviews/<review_id>/comments
```

**Match by body prefix, not by line.** The `/reviews/<id>/comments` endpoint
returns `path`, `position`, and `original_position` — but **no `line` field**.
Don't rely on `(path, line)` matching: it will silently fail to match and you'll
lose every `comment_id` to null.

Match each returned comment back to its source finding by:
1. `c["path"] == finding["file"]`, AND
2. `c["body"].startswith(finding["body"][:80])` (the body verbatim is the most
   reliable signal — you posted these comments yourself a moment ago).

If multiple findings collide on the same path with the same body prefix
(shouldn't happen — dedup merges them — but defensively), track which IDs have
already been claimed and skip them on subsequent matches.

Attach the captured `comment_id` to each finding for use by auto-mode
emission. Findings that were relocated to the review body (not posted inline)
get `comment_id: null`.

### Comment formatting

Format inline comments using the persona's **Comment Formatting** rules from
`persona.md`. This includes byline format, suggestion block format, and tag
style.

### Review summary formatting

Format the review body using the persona's **Review Summary Voice** from
`persona.md`. This includes the opener, positives style, cross-reactions, zero
findings behavior, closer, tone rules, and verdict lines.

### Posting rules

- **One review, one API call.** All comments in a single review.
- **COMMENT event only.** Never APPROVE or REQUEST_CHANGES.
- **Use quoted heredoc** (`'PAYLOAD'`) to prevent shell interpolation.
- **Escape JSON properly** — newlines as `\n`, double-quotes as `\"`.
- If the review API returns 422, identify the invalid comment(s), remove them,
  and retry with the remaining valid ones. If posting fails entirely, print
  findings to the terminal so the work is not lost.

## Rummage Branch

When `--rummage` is detected, **do not run Steps 1-6 above.** Read `rummage.md` instead — it has the full rummage pipeline (gather, comment inventory, interactive walkthrough, wrap-up, reply formatting, findings emission).

Rummage is fundamentally different from peer/self: it fetches reviewer comments instead of dispatching the squad, uses Boss to channel perspectives per comment, and skips triage, the confidence filter, and merge entirely.

## Auto Mode

When auto mode is requested, run the review without human confirmation:

- Execute Steps 1-4 normally
- **Skip Step 5 entirely** — no terminal preview, no AskUserQuestion
- Execute Step 6 — post all merged findings directly to GitHub
- Emit findings JSON for the caller (see below)
- Return the review URL to the caller

Auto mode uses smart dispatch (same as interactive). Every finding gets posted.

### How auto mode is signaled

`$ARGUMENTS` is a single opaque string — passing flags like `--auto` inside it
will pollute the `gh` commands in Step 1 (literal substitution), so it cannot
carry mode flags. Auto mode is signaled by **the invoking context only**:

- **Caller is a watcher skill.** The watcher invokes this skill with
  `args: "<pr-number>"` and includes "run in auto mode" (and optionally a
  pinned squad) in the invocation message it sends after the Skill call. If
  you see "auto mode" in the invocation context, run auto mode regardless of
  `$ARGUMENTS`.
- **User passes `--auto` themselves on the command line.** Claude Code may
  surface this as a separate hint in the invocation context (not inside
  `$ARGUMENTS`). Treat it the same way.

If `$ARGUMENTS` looks like it contains anything beyond a bare PR number
(e.g., `"6928 --auto"`), trim it to the leading integer and warn the user
that flags-in-args don't work — then proceed.

### Pinned squad

When a watcher skill invokes this skill for a re-review, it pins the squad
to whatever ran on the original review (so the same agents run both times —
otherwise correlation fights agent diversity). The pin is a list of raccoon
slugs communicated as part of the invocation context.

When you see a pinned squad in your invocation context:

- **Skip Step 2 (Triage classification)** — do not call the triage agent
- Use the pinned squad list directly in Step 3
- Blast-radius runs in Step 1 Batch C as usual (based on signature detection
  in the diff) — no special handling needed
- Still emit `modified_identifiers` in the findings JSON so the cache stays
  warm for next time
- Print that triage was skipped due to a pinned re-review squad

### Findings emission

After the review posts, write the parsed structured findings to
`/tmp/raccoons-findings-<repo>-<pr>.json` (overwrite if present). Shape:

```json
{
  "repo": "mikasa",
  "number": 12345,
  "head_sha": "abc123",
  "squad": ["chaos-carol", "the-oracle", "inspector-bandit"],
  "rampage_level": "<flag from persona's rampage levels, or null>",
  "mirror_check": {
    "fixed_count": 3,
    "skipped_count": 2,
    "deferred_count": 2,
    "auto_fixed_count": 4,
    "auto_fix_commit_sha": "abc123",
    "deferred_posted": true,
    "fixes_committed": "committed | staged | none"
  },
  "change_type": "mutative",
  "modified_identifiers": ["User#eligible_for_billing?", "BillingService#process"],
  "verdict": "clean",
  "blocking_summary": null,
  "lgtm": false,
  "suppressed_count": 0,
  "review_id": 1234567890,
  "review_url": "https://github.com/...",
  "posted_at": "2026-04-15T18:39:21Z",
  "findings": [
    {
      "id": "f_001",
      "file": "app/services/foo.rb",
      "file_basename": "foo.rb",
      "line": 42,
      "end_line": 46,
      "tags": ["tag1", "tag2"],
      "body": "...",
      "suggestion": "next unless client",
      "fingerprint_tokens": ["nil-template-identifier", "no-validation"],
      "mirror_disposition": "fixed",
      "posted_inline": false,
      "comment_id": null,
      "source_comment_ids": []
    }
  ]
}
```

- `end_line` is the last line a multi-line `suggestion` replaces, carried
  through from the merge output unchanged. Omit the key for a single-line
  finding. Callers that re-post or re-apply a finding need it to anchor the same
  range — emit it whenever the merge supplied one.
- `posted_inline` is `true` for findings posted as inline comments, `false`
  for findings relocated to the review body.
- `comment_id` is the GitHub inline-comment ID for `posted_inline: true`
  findings (captured via the review-comments fetch in Step 6), or `null` for
  findings in the review body. Watcher skills use this to delete duplicate
  inline comments on re-review.
- `review_id` is the GitHub review object ID (numeric), used by callers that
  want to fetch the review's comments later.
- `squad` is the list of raccoon slugs that actually ran for this review
  (from triage's output, from `--full-rampage`, or from a pinned squad on
  re-review). Callers cache this to pin the same squad on subsequent
  re-reviews.
- `modified_identifiers` is populated from the Step 1 Batch C signature scan
  when blast-radius ran, from triage when it didn't skip, or `[]` when neither
  applied. Callers may cache this for use in subsequent re-reviews.
- `change_type` is the coarse diff classification from triage (`mechanical`,
  `additive`, `mutative`), or `null` when triage was skipped (pinned squad,
  `--full-rampage`, or infra-dominant bypass).
- `id`, `file_basename`, and `fingerprint_tokens` come from the Step 4
  fingerprint pass. `id` is stable within a review (`f_001`…); watcher/re-review
  callers match `fingerprint_tokens` (plus `file_basename`) to correlate a
  finding with the same issue on a prior review. `fingerprint_tokens` is `[]`
  when the fingerprint pass failed — findings still post, correlation degrades.
- `mirror_check` is `null` for non-mirror-check sessions. When present, it
  summarizes the walkthrough outcomes. `deferred_posted` is true if Prompt 1
  was answered "Post". `fixes_committed` reflects Prompt 2's answer
  (`"committed"`, `"staged"`, or `"none"`); `"none"` if fixed_count was 0.
  `auto_fixed_count` is the number of findings cooked by `--let-em-cook` (0 when
  the flag is unset). `auto_fix_commit_sha` is the SHA of the `🦝 auto-fixes`
  commit, or `null` when nothing was cooked.
- `source_comment_ids` is the list of GitHub Copilot comment IDs folded into a
  finding (mirror-check only), or `[]` for pure raccoon findings. On a fixed
  Copilot-backed finding, the thread reply/resolve happened in Phase 3.
- `mirror_disposition` is `null` for non-mirror-check sessions or for
  findings not yet processed. In a mirror-check session, every finding gets
  exactly one of `"fixed"`, `"skipped"`, `"deferred"`, or `"auto_fixed"`. An
  `"auto_fixed"` finding was applied and committed in Phase 0 (`--let-em-cook`);
  it has `posted_inline: false, comment_id: null` and never enters the
  walkthrough. For deferred findings that were posted (Prompt 1 = "Post"),
  `posted_inline` and `comment_id` are populated normally. For fixed and
  skipped findings, `posted_inline: false, comment_id: null`.

Always emit the file even if `findings` is empty (so the caller can
distinguish "no findings" from "review failed").

The caller is responsible for reading and deleting this file. If the file
already exists from a prior run, overwrite it.
