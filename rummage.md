# Rummage Branch — Process Incoming Reviewer Feedback

The rummage branch runs when `--rummage` is set. It's a fundamentally
different pipeline from peer/self review: instead of dispatching the review
squad, it fetches incoming reviewer comments, dispatches Boss to channel
the appropriate raccoon perspectives per comment, and walks the engineer
through each one (fix / respond / explain / skip).

Reviewer comments include **GitHub Copilot**'s automated review. Copilot is
treated as a (lower-trust) reviewer, not filtered out as a bot — its comments
ride the same walkthrough as human feedback, tagged so the engineer knows the
source. Other bots (CI, linters, automated checks) are still excluded.

Engine.md's Branches table points here. When `--rummage` is detected, read
this file instead of running engine.md Steps 1-6.

Print: *"🦝 Rummage mode — Boss is reading through the feedback."*

## Step 1: Gather

Run these operations in parallel:

**1. PR metadata** — same as peer/self engine.md Batch A item 1.

**2. Diff fetch** — same as peer/self Batch A item 2. Boss needs the full diff to evaluate whether reviewer comments are valid.

**3. Full comment fetch** — fetch all three comment types with full bodies (not truncated):

Inline review comments:

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/comments --paginate
```

Review-level comments (reviews with bodies):

```bash
gh api repos/{owner}/{repo}/pulls/$ARGUMENTS/reviews --paginate
```

Discussion comments (issue-level):

```bash
gh api repos/{owner}/{repo}/issues/$ARGUMENTS/comments --paginate
```

**3b. Review threads — node ids for resolving (GraphQL).** The REST fetch above
gives each inline comment's `databaseId`, but resolving a thread needs the
thread's GraphQL **node id**, which REST never returns. One GraphQL call yields
the thread node id, its `isResolved` state, and every comment's `databaseId` —
enough to map each REST inline comment to its thread:

```bash
gh api graphql -f owner={owner} -f repo={repo} -F pr=$ARGUMENTS -f query='
  query($owner:String!,$repo:String!,$pr:Int!,$cursor:String){
    repository(owner:$owner,name:$repo){
      pullRequest(number:$pr){
        reviewThreads(first:100, after:$cursor){
          pageInfo{ hasNextPage endCursor }
          nodes{
            id
            isResolved
            comments(first:50){ nodes{ databaseId } }
          }
        }
      }
    }
  }'
```

**Paginate** — `reviewThreads` caps at 100 per page; omit `cursor` on the first
call, then repeat with `-F cursor=<endCursor>` while `hasNextPage` is true and
merge the nodes. Build a `databaseId → {thread_id, is_resolved}` map: a thread's
node `id` keys off any comment `databaseId` it contains. Only **inline review
comments** live in threads — review-body and issue-level (discussion) comments
have no thread node and are **not resolvable** (reply-only; see §Thread
resolution mechanic).

**4. Local branch pre-flight** — verify the PR's branch is checked out locally (same check engine.md describes for the self branch).

**5. Repo conventions + custom context** — same as peer/self Batch A items 5-6.

After Batch A completes:

**6. Noise reduction + language detection** — same as engine.md Batch B items 7 and 10. Boss needs clean diff and language hints for context. Skip the diff line map (item 8) and size check (item 9) — rummage doesn't post inline review comments. Skip Batch C (blast-radius) — not relevant for feedback processing.

## Step 2: Build comment inventory

Parse the fetched comments into a structured inventory. For each comment, extract:

- `id` — GitHub comment ID
- `type` — `inline_review`, `review_body`, or `discussion`
- `source` — `human` or `copilot` (set `copilot` when the author login contains `copilot`, e.g. `copilot-pull-request-reviewer[bot]`)
- `author` — who left it
- `body` — full comment text
- `path` — file path (inline only, null for others)
- `line` — line number (inline only, null for others)
- `state` — resolved/unresolved (where available)
- `thread_id` — GraphQL thread node id from the 3b map (inline only; null for review-body/discussion, which have no thread)
- `is_resolved` — from the 3b map (inline only)
- `created_at` — timestamp
- `in_reply_to` — parent comment ID if this is a thread reply

**Filter to actionable comments:**

- Exclude comments authored by the PR author (you don't need to respond to your own comments)
- Exclude bot comments (CI bots, linters, automated checks) — **but keep Copilot** (`source: copilot`); it's a reviewer, not noise
- Exclude comments whose thread is already resolved (`is_resolved: true`)
- Group thread replies with their parent — present the full thread as one unit

**Idempotency — the marker means "don't repost," not "skip."** A prior rummage
run may have posted a reply carrying the `<!-- raccoons-rummage-reply -->` marker
(see §Thread resolution mechanic) and then crashed before resolving the thread.
Do **not** filter that thread out — it's unresolved, so it still needs closing.
Keep it in the working set and walk it, but treat the marker as a signal to
**skip reposting the reply and go straight to resolve** on any disposition that
resolves (see §Thread resolution mechanic), so the run doesn't stack a duplicate
reply. `resolveReviewThread` is idempotent, so re-attempting
the resolve on an already-resolved thread is harmless.

Separately, exclude comments where the PR author has already replied
**substantively in their own words** (not a marker-stamped raccoons reply, and
not a bare "done"/"fixed") — those are genuinely handled by a human.

**Categorize remaining comments:**

- **Blocking** — `CHANGES_REQUESTED` reviews, comments containing "must", "required", "blocking", or "needs to". **Copilot is never blocking** — a bot doesn't gate the PR; cap Copilot comments at `actionable` regardless of keywords.
- **Actionable** — suggestions, questions, code review comments with substance
- **Informational** — approvals, FYI comments, positive feedback

**Sort order:** Blocking first, then actionable, then informational. Within each category, human comments before Copilot, and inline before review-level before discussion.

Print the inventory summary:

```
🦝 Found <N> comments to rummage through.
   Blocking: <count>
   Actionable: <count>
   Informational: <count>
   From Copilot: <count>
   (Skipped: <count> already addressed)
```

If zero actionable comments remain after filtering, print: *"🦝 Nothing to rummage through — all feedback is addressed or informational."* and exit.

## Step 3: Interactive walkthrough

**Escape hatch.** Tell the engineer up front they can say **"stop"** or **"post
what we have"** at any point — mid-comment, mid-draft, whenever. It ends the walk
immediately: every comment not yet acted on becomes `skipped`, and the run jumps
straight to Step 4 wrap-up, which still posts any saved replies and offers the
commit prompt for edits already made. Nothing queued is lost; nothing pending is
forced.

For each comment in the sorted inventory, run this loop:

### Present the comment and Boss's take

**First, output the comment and Boss's perspective as text** — the engineer must be able to read everything before being asked to act. Do not call AskUserQuestion until all of the following is fully displayed.

**Step A: Show the comment:**

```
─── Comment <i> of <N> (<category>) ──────────────────
💬 <author> on <path>:<line> (or "PR-level"):

<full comment body>

<thread context if replies exist>
```

Use `🤖 Copilot` instead of `💬 <author>` for `source: copilot` comments so the
engineer reads the trust level at a glance.

**Step B: Dispatch Boss** — launch one Agent with `model: "opus"` using the Boss Prompt Template from `persona.md`. Pass it:

- The reviewer's comment (full body + thread)
- Code context (read the file at the commented line, 10 lines above and below)
- The cleaned diff
- Language hints
- Repo CLAUDE.md
- Custom context (my-context.md)

**Step C: Show Boss's take** — parse Boss's `PERSPECTIVE:` block and print it.
**Always emit a recommendation line, every comment, before the prompt** — never
jump to AskUserQuestion without one. Boss's take is grounded in a fresh read of
the code on disk (Step B), so the recommendation reflects what the code actually
shows now, not just the reviewer's assertion:

```
🦝 Boss (channeling <channeled tags>):
<take>

→ Recommendation: Fix | Discuss | Acknowledge | Decline — <reason>
```

**Then, after both the comment and Boss's take are visible**, use AskUserQuestion with these options:

- **Fix** — open the file at the cited line, walk through the change conversationally (same as mirror-check's fix flow: show context, propose edit, confirm, apply Edit tool). After fixing, draft a reply comment acknowledging the fix.
- **Respond** — choose a response type, then draft the reply:
  - **Discuss** — draft a clarifying question or discussion response. Optionally pull in a specific raccoon for a deeper take: show the channeled tags from Boss's response and ask which raccoon to consult. If the engineer picks one, dispatch that raccoon as a single Agent with the comment + code context, present the deeper take, then redraft the reply.
  - **Acknowledge** — the reviewer has a point but it's out of scope or a known tradeoff. Draft a response that agrees and explains.
  - **Decline** — push back respectfully. Boss's take informs the pushback. Draft a response explaining why the current approach is preferred.
- **Explain** — dig into the comment and Boss's take before deciding. Read the file at the commented line with 15-20 lines above and below, explain what the reviewer is asking and why Boss channeled the perspectives it did, surface any additional context from the diff or repo. After explaining, re-present the same options so the engineer can decide with full understanding. The engineer may also type freeform questions via "Other" to continue the conversation.
- **Skip** — move on, handle later.

The engineer can also use **Other** to type freeform questions or comments — respond conversationally, then re-present the options.

For Fix and all Respond sub-types: show the draft reply and use AskUserQuestion:

- **Post** — post the reply to GitHub immediately (with marker), then resolve the thread if the disposition calls for it — see §Thread resolution mechanic
- **Edit** — engineer provides changes, re-present, ask again
- **Save for later** — save the reply, post all at the end (the end-of-run post pass resolves each thread the same way)

### Track progress

For each comment, record:

- `disposition` — `fixed`, `discussed`, `acknowledged`, `declined`, `skipped`
- `reply_draft` — the composed reply text (null if skipped)
- `reply_posted` — whether the reply was posted immediately
- `file_edited` — whether a file was changed (fix only)
- `thread_resolved` — whether the thread was resolved (inline threads only; see §Thread resolution mechanic)

## Step 4: Wrap up

After all comments are walked, print the summary:

```
🦝 Rummage complete.

  Fixed: <count>
  Discussed: <count>
  Acknowledged: <count>
  Declined: <count>
  Skipped: <count>
```

**Prompt 1: Unposted replies** (only if any replies were saved for later)

> Post <N> saved replies now?

Use AskUserQuestion:

- **Post all** — post each saved reply to the appropriate GitHub comment thread
- **Review first** — show each saved reply, let the engineer edit/post/discard one at a time
- **Discard** — don't post any

**Prompt 2: Commit disposition** (only if any files were edited)

Same as mirror-check's Prompt 2:

> You fixed <N> comments. What about the changes?

- **Leave as-is** — don't touch git
- **Stage only** — `git add` the changed files
- **Commit** — stage and commit with message: `Address reviewer feedback (N fixes)`

## Reply formatting

Replies posted by rummage mode should sound like the engineer, not like a raccoon. No emoji tags, no raccoon personality in the posted reply. The raccoons advise privately — the public response is professional.

**Replying to Copilot:** keep it terse — a bot doesn't need a conversational reply. `"Fixed."` is enough; resolve the thread. Skip discussion-style replies (Discuss doesn't make sense against Copilot — pick Decline or Fix).

Keep replies concise:

- **Fix:** "Good catch — fixed in <sha or 'latest push'>." or "Fixed, thanks." If the fix was non-obvious, briefly explain what changed.
- **Discuss:** The clarifying question, written directly.
- **Acknowledge:** "Agreed — tracking this separately in <ticket/issue>." or "Good point, though I think it's out of scope for this PR because <reason>."
- **Decline:** "I considered this, but <reason the current approach is preferred>. Happy to discuss further."

## Thread resolution mechanic

The canonical reply-and-resolve mechanic for both rummage and mirror-check's
Copilot-backed findings (engine.md points here). Two moving parts: a marker that
makes replies idempotent, and the GraphQL resolve.

**Marker.** Every reply this skill posts ends with the marker on its own line:

```
<!-- raccoons-rummage-reply -->
```

Post the reply `in_reply_to` the finding comment:

```bash
gh api --method POST repos/{owner}/{repo}/pulls/$ARGUMENTS/comments \
  -F in_reply_to=<comment_id> -f body="<reply>

<!-- raccoons-rummage-reply -->"
```

The marker is what Step 2's idempotency filter keys off: a re-run sees it and
skips reposting, going straight to resolve. Without it, a crash between posting
and resolving would double-post the reply on the next run.

**Resolve.** Only inline review threads carry a `thread_id` (from the 3b map) and
can be resolved; review-body and issue-level comments have no thread — reply
only, never attempt a resolve. When the disposition closes the concern, resolve:

```bash
gh api graphql -f threadId=<thread_id> -f query='
  mutation($threadId:ID!){ resolveReviewThread(input:{threadId:$threadId}){ thread{ id } } }'
```

`resolveReviewThread` is idempotent — retrying it on an already-resolved thread
is a safe no-op, which is what makes the crash-recovery path (marker present,
thread still unresolved) clean.

**When to resolve, by disposition:**

- **Fix** — resolve. The concern is addressed in the code.
- **Decline / Acknowledge** — resolve **only for Copilot** threads (a bot's
  thread doesn't stay open once you've answered it). On a **human** thread, leave
  it open — the reviewer closes their own thread once satisfied.
- **Discuss** — never resolve; you're awaiting the reviewer's reply.
- **Skip** — never resolve; nothing was done.

## Findings emission

After the walkthrough, write a rummage-specific JSON to `/tmp/raccoons-rummage-<repo>-<pr>.json`:

```json
{
  "repo": "mikasa",
  "number": 12345,
  "head_sha": "abc123",
  "branch": "rummage",
  "rummaged_at": "2026-04-17T14:30:00Z",
  "comments_total": 12,
  "comments_filtered": 8,
  "comments": [
    {
      "github_comment_id": 123456,
      "thread_id": "PRRT_kwDO...",
      "type": "inline_review",
      "source": "human",
      "author": "reviewer-name",
      "path": "app/services/foo.rb",
      "line": 42,
      "body": "...",
      "category": "blocking",
      "disposition": "fixed",
      "channeled": ["🌪️ Chaos Carol", "🥃 Cranky Hank"],
      "recommendation": "fix",
      "reply_posted": true,
      "file_edited": true,
      "thread_resolved": true
    }
  ]
}
```
