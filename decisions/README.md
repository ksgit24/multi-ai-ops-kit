# decisions/ — Decision Log

A numbered, permanent record of decisions and the reasoning behind them.

- **Numbering**: `0001-<slug>.md`, `0002-<slug>.md`, … in the order the
  decisions were approved. Never reuse a number.
- **Never rewrite history.** If a decision is reversed, write a new decision
  that references the old one in `supersedes:`, and set the old file's
  `status: superseded`. The old reasoning stays readable — it explains what
  the project used to believe and why.
- **What belongs here**: choices that would be expensive to re-argue —
  scope, tools, vendors, pricing, policies, architecture. Not routine task
  choices (those live in `work/`).
- Create a record by copying `_template.md`.
