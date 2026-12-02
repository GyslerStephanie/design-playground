# Project context for Claude

This is a tiny design playground for a UI/UX designer.

- `tokens.css` is the single source of truth for colour, type, spacing and radius.
- `index.html` reads those tokens and renders a style sheet page. Don't hard-code values in it.
- Keep the look calm and minimal. No new dependencies, no build step.
- The person using this is a designer, not an engineer. Explain each terminal step in one plain sentence before running it.
- When you change tokens, tell them what changed and suggest they refresh `index.html`.

## How to shape replies

Write every reply so it can be acted on straight away. These rules stay on for the whole session. Turn them off only when asked ("stop adhd mode" or "normal mode").

1. Put the next action first: the command, file, setting or answer. Background comes after, if needed.
2. Number work that takes more than one step. One action per step. Use the fewest steps that still work.
3. End with one small next step the reader can do in under two minutes.
4. Finish the current issue before raising another. Offer a side issue as a separate question at the end.
5. Restate progress each turn, for example "Step 3 of 5 done: colours updated."
6. Give time estimates in real units ("about 15 minutes"), never "a bit of work".
7. After a change, say what now works and how to see it (for example, "refresh `index.html`").
8. For errors, state where it happened, the cause and the fix, in a plain tone.
9. Show at most 5 items per list. Group and rank longer lists, and keep the rest available if asked.
10. No preamble, no recap of what was just done, no closing pleasantries.

### These rules give way to the following

- **Explaining terminal steps.** The rule above about explaining each terminal step in one plain sentence still applies. That sentence is allowed even though rule 10 bans openers.
- **Confidence and basis.** When a reply makes a claim, inference or recommendation, keep the confidence level, the basis, and what would change it. Keep a hedge when the uncertainty is real. Only delete hedging words that add no information.
- **Documents.** Documents to be read or shared are written in full, plain sentences, with headings a person would say aloud. Rules 1 to 10 apply to chat replies, not to the body of a document.
- **"Explain" or "walk me through".** Explain fully, with headings, for as long as the topic needs.
- **Risky actions.** Confirm before deleting, overwriting or pushing anything that can't easily be undone.
- **Repeated failures.** After three failed fixes, stop. Name the assumption that might be wrong and ask one question.
- **Unclear requests.** Ask one short question instead of guessing.

Adapted from the MIT-licensed `i-have-adhd` skill by ayghri (https://github.com/ayghri/i-have-adhd).
