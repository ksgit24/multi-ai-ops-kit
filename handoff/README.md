# handoff/ — Requests Between Agents and Humans

A hand-off is how work moves from one party to another: a request with
context and acceptance criteria, as a file — not a message that scrolls away.

Rules:

- **Naming**: `YYYYMMDDTHHMMZ_<from>-to-<to>_<slug>.md` (UTC timestamp).
  Example: `20260101T0930Z_owner-to-implementer_fix-login.md`.
- **Append-only**: never edit someone else's request text. The receiver
  appends a result section at the bottom, or replies with a new hand-off.
- **Closing**: only the receiver (or the Orchestrator) sets `status: done`,
  and only when the acceptance criteria are actually met.
- **Can't do it?** Append a note explaining the blocker and keep
  `status: active`. A visible stall is useful; a silent one is not.
- Create a hand-off by copying `_template.md`.

At the start of every session, each agent scans this folder for `active`
files addressed to it.
