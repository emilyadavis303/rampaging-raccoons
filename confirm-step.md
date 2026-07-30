# Step 5 Presentation Contract

You are reading this file because you are about to present findings and ask
the engineer what to do with them. This contract governs that moment.

## The contract

**Your very next assistant message MUST be the findings printout as plain
text, with no tool calls in it.** Only after that message is sent may you
call AskUserQuestion.

- Every finding appears in full — file:line, tags, complete body, suggested
  fix. Not one-line teasers, not counts, not "1 finding" in an option
  description.
- The AskUserQuestion call carries action choices only. If the engineer
  could not quote the finding back from what's on screen before the question
  renders, you have violated this contract.
- This is not subject to caveman mode, token-saving, or any brevity
  directive. The printout IS the review deliverable — the engineer decides
  whether to post to GitHub based on it. Skipping it means asking them to
  approve something they never saw ("flying blind"). A one-finding review
  still gets the full printout.

## Default / casing-the-joint printout

```
🦝 Rampaging Raccoons rummaged through PR #<number> and found N things
worth chattering about.

1. `path/to/file.rb:42` — 🥒 Nit Pickles
   <finding body — the full text that would be posted, not a teaser>

   Suggested fix:
   <suggestion code, indented two spaces; omit if no suggestion>

2. `path/to/handler.go:88` — 🌪️ Chaos Carol
   <finding body>

The good stuff 🗑️✨
- <positive 1>
- <positive 2>
```

Persona voice from `persona.md` applies to the opener and positives, never
at the cost of finding completeness.

## Mirror-check

Same contract. Phase 1 prints the full findings list (template in
`engine.md` Mirror check mode) before the "Want to act on any of these?"
question. Phase 3 prints each finding's full block again before its
Fix/Explain/Skip/Defer question.

After printing, return to `engine.md` for the AskUserQuestion options and
the rest of the flow.
