# Registry runbooks

The procedures for the registry's routine operations. Each runbook is
self-contained: what qualifies, how to verify before acting, the exact
commands, and an explicit list of what escalates to the registry lead
instead of being decided in the runbook.

If you are new to registry operations, read a runbook fully before
working an item of its kind, and treat the escalation lists as hard
boundaries: they mark the judgments this project has decided belong to
the lead, usually because a precedent was expensive to establish.

- **removals.md** — listings removed at their maintainer's request:
  qualification shapes, ownership verification, the opt-out sweep, and
  reversal.
- **seeding.md** — adding listings for plugins discovery has not
  admitted: the scanner is the gate, never hand-write entries past a
  refusal.
- **repoints.md** — changing the repository a listing points at: the
  most judgment-heavy act, since a source URL is a listing's identity
  claim and its publishing credential.
- **release-train.md** — how a camp-tools change reaches production:
  tags, pins, packaging checks, publish, release notes.
- **advisories.md**: publishing a security advisory or the withdrawal of
  a release, for a plugin the registry lists or one it does not: what
  must be verified first, the commands, and what to check once it is
  live.
- **checks-store.md** — where the per-release code-check summaries live,
  the scheduled refresh that keeps them current, and how a checker bump
  drains without recomputing the archive inside a publish.
- **succession.md** — root key custody: who holds what, the annual
  re-sign, steward rotation, online-key compromise, and re-bootstrap
  when the threshold cannot be met.
- **root-steward-handbook.md** — the instructions sent to root
  stewards: preparing a hardware key, generating, hashing, signing.

The tooling is built so that policy lives in commands, not in operator
memory: when a runbook and the CLI disagree, that is a bug in one of
them; file it.
