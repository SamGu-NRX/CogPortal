# Progress snapshot: CogPortal (20261207)

The local checkout `~/.codex/worktrees/bb7c/CogPortal` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

CogWorks benchmark platform: This repository is the control plane and developer tooling for CogPortal,
CogBench, CogBot, and the trusted benchmark runner. The design puts student
accessibility first: local practice works offline after installation, hosted
practice gives reproducible diagnostics, and official evaluation remains a
separate, attempt-limited trust tier.



## State

- Checkout branch: `codex/release-candidate-20260922` at `9524d0f5ef`
- Snapshot branch: `archive/progress-20261207-.codex-worktrees-bb7c-CogPortal` (HEAD plus the uncommitted work listed below)
- Last commits:
- 9524d0f 2026-09-29 chore(setup): install the release candidate's own SDK
- 40d31a2 2026-09-29 fix(cogbench): let the wall clock decide when a check runs threads
- a13c667 2026-09-29 chore(release): pin Language #5's head
- d14a51e 2026-09-29 docs: add the environments, security and deploy guides for this config
- b24b33c 2026-09-29 chore(setup): install the reviewed head of the SDK PR
- 70513b1 2026-09-29 fix(cogbench): check retained weights before sync posts the report
- 074b459 2026-09-29 fix(portal): keep stored history invisible to a rolled-back route
- de73812 2026-09-29 chore(setup): install the published reconciled SDK

The working tree was clean; nothing uncommitted was captured.

Git-ignored files that can't be rebuilt (.env files, local data) were copied to `~/MacSetup/worktree-leftovers-20261207/.codex-worktrees-bb7c-CogPortal` on the Mac. They are not on GitHub or Drive.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone https://github.com/SamGu-NRX/CogPortal.git "$HOME/.codex/worktrees/bb7c/CogPortal"
git -C "$HOME/.codex/worktrees/bb7c/CogPortal" checkout archive/progress-20261207-.codex-worktrees-bb7c-CogPortal
```

Then copy the kept ignored files back: `cp -R "$HOME/MacSetup/worktree-leftovers-20261207/.codex-worktrees-bb7c-CogPortal/." "$HOME/.codex/worktrees/bb7c/CogPortal/"`, and reinstall dependencies.

## Thread

No T3 thread was found for this checkout.
