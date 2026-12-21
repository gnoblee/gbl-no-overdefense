# gbl-no-overdefense

An agent skill that stops defensive code which passes tests while hiding
bugs: silent error swallowing, default-value masking, redundant null
checks repeated at every layer, compatibility shims for formats that
never shipped, mirrored state, and just-in-case branches with no
reachable trigger.

The rule of thumb: put defense at the boundary where data enters, and
let internal code trust the contract.

## What it covers

- **Failures surface.** No empty `catch {}`, no broad `except Exception`
  that quietly moves on. Catch to handle, to clean up, or to rethrow
  with context.
- **Defaults don't mask errors.** A missing or malformed required value
  fails at that spot instead of being replaced and carried forward.
- **Validate once, at the boundary.** External input (network, files,
  user input, model output) is checked where it enters; verified
  invariants are not re-checked in every inner layer.
- **Trust follows provenance.** External data is untrusted; local files
  and the user's own repository are not treated as adversarial, so no
  tamper checks or arbitrary caps pile up on local paths.
- **Security checks stay.** Parameterized queries, argument-array exec,
  output encoding, and permission/tenant scoping are never traded away
  in the name of less defense.
- **Scope of failure and change.** A request fails alone, a CLI fails
  fast, destructive actions confirm ownership and replace files
  atomically; changes stay as small as the impact allows.
- **Tests and review.** Test real behavior through public interfaces;
  in review, reachable bugs and harmful overdefense are findings,
  unproven hypotheses are not.

## Install

Copy this directory into your agent's skills folder, for example:

```bash
git clone https://github.com/gnoblee/gbl-no-overdefense.git ~/.agents/skills/gbl-no-overdefense
# or: ~/.claude/skills/gbl-no-overdefense
```

The agent picks it up from `SKILL.md` and applies it to coding tasks:
writing, editing, refactoring, bug fixes, and reviews.

## Origin

Written for the omp coding agent, inspired by the concept of
[codex-please-stop-overdefending](https://github.com/kiteretsu903/codex-please-stop-overdefending).
The text here is an original rewrite, not a copy.

## License

MIT
