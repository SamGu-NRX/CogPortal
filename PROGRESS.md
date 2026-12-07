# Progress snapshot: CogPortal (20261207)

The local checkout `~/.codex/worktrees/b054/CogPortal` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

CogWorks benchmark platform: This repository is the control plane and developer tooling for CogPortal,
CogBench, CogBot, and the trusted benchmark runner. The design puts student
accessibility first: local practice works offline after installation, hosted
practice gives reproducible diagnostics, and official evaluation remains a
separate, attempt-limited trust tier.



## State

- Checkout branch: `fix/runner-attribution-release` at `645b9e8eae`
- Snapshot branch: `archive/progress-20261207-.codex-worktrees-b054-CogPortal` (HEAD plus the uncommitted work listed below)
- Last commits:
- 645b9e8 2026-09-29 fix(runner): keep undecodable evaluation stderr the submission's failure
- 7203f19 2026-09-29 fix(runner): read install errors as bytes so invalid UTF-8 stays the team's
- b18d14d 2026-09-29 docs: describe incomplete searches without assigning fault
- ec8a1c6 2026-09-22 fix(runner): avoid repeating incomplete search headlines
- 5dbfbe8 2026-09-22 fix(runner): check benchmark loading before student installation
- 73d935a 2026-09-22 fix(contracts): describe incomplete adapter searches without blaming code
- 848ca65 2026-09-22 test(runner): compare CLI probes in fresh interpreters
- 3bde024 2026-09-22 test(runner): supply signing fixture for Recognition restore checks

The working tree was clean; nothing uncommitted was captured.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone https://github.com/SamGu-NRX/CogPortal.git "$HOME/.codex/worktrees/b054/CogPortal"
git -C "$HOME/.codex/worktrees/b054/CogPortal" checkout archive/progress-20261207-.codex-worktrees-b054-CogPortal
```

## Thread

No T3 thread was found for this checkout.
