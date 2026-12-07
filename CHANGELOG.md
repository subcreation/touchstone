# Changelog

All notable changes to Touchstone are documented in this file.

## [0.2.0] - 2026-12-07

**BREAKING**

### Changed

- Rewrote `SKILL.md` around working from reality: use direct observation to
  guide the work, prove what it does, and decide which checks are worth
  repeating. The skill now covers reports as well as software.
- Reuse of proof: workers keep a high standard of proof for what they
  themselves do, and use reliable observations already made by a teammate or an
  outside source when they cover the same claim under conditions that still
  hold, instead of re-proving what is already proven.
- **Who makes a behavior's first run:** the team owns the first run of behavior
  a worker could test. The worker makes that run or gets it assigned, keeps
  working, and never stops just to wait. It never asks whoever assigned the
  work, or anyone outside the team, to make that run. It tells the recipient
  what remains untested and when the team's run is expected.
- Wording is neutral throughout, and the authorization line now reads "before
  changing or disrupting live production services".

### Logged for later (not fixed in 0.2.0)

- A promised later run needs something to wake the worker.
- The team keeps ownership of the run when the assigned worker is called away.
- A lone agent that must deliver before it can run the behavior still tends to
  hand the run to whoever assigned the work.

[0.2.0]: https://github.com/subcreation/touchstone/compare/v0.1.0...release/v0.2.0
