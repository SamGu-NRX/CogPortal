# Progress snapshot: CogPortal (20261207)

The local checkout `~/Programming Projects/kgu-continuation/CogPortal` was removed on 2026-12-07 to free disk space on Sam's Mac, after everything in it was pushed here. This file records where the work stood.

## What it is

CogWorks benchmark platform: This repository is the control plane and developer tooling for CogPortal,
CogBench, CogBot, and the trusted benchmark runner. The design puts student
accessibility first: local practice works offline after installation, hosted
practice gives reproducible diagnostics, and official evaluation remains a
separate, attempt-limited trust tier.



## State

- Checkout branch: `kgu-continuation` at `b7d34fbb5d`
- Snapshot branch: `archive/progress-20261207-Programming-Projects-kgu-continuation-CogPortal` (HEAD plus the uncommitted work listed below)
- Last commits:
- b7d34fbb 2026-10-07 fix: wait for a replacement picture still loading on the first screen
- 5d0b2eef 2026-10-07 fix: one readiness check at a time; wait for text where paints are not reported
- 564b2fa9 2026-10-07 fix: wait for the first screen an app renders; keep the click's place; shorter comment
- 01da50e0 2026-10-06 fix: resume kgu.one's dots from the frame the browser held
- d6d16d2a 2026-10-06 fix: carry kgu.one's dot field and the click's time
- 29a72d54 2026-10-06 fix: no dots on a page that starts hidden, or after a stall
- 1c41c70f 2026-10-06 fix(portal): update kgu.one's arrival script; landing in place on arrival
- eca92c93 2026-10-06 feat(portal): carry kgu.one's departure dots into the first paint

The working tree was clean; nothing uncommitted was captured.

## What's left

Nothing recorded beyond the commits above.

## How to resume

```sh
git clone git@github.com:SamGu-NRX/CogPortal.git "$HOME/Programming Projects/kgu-continuation/CogPortal"
git -C "$HOME/Programming Projects/kgu-continuation/CogPortal" checkout archive/progress-20261207-Programming-Projects-kgu-continuation-CogPortal
```

## Thread

No T3 thread was found for this checkout.
