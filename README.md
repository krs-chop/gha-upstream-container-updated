

## Architecture

```text
┌──────────────────────────────┐
│ GitHub Actions Trigger       │
│ - Weekdays at 13:00 UTC      │
│ - Manual workflow dispatch   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Ubuntu GitHub Runner         │
│ 1. Checkout repository       │
│ 2. Install skopeo and jq     │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Microsoft Container Registry │
│ devcontainers/base           │
│ dev-bookworm                 │
└──────────────┬───────────────┘
               │ Inspect current digest
               ▼
┌──────────────────────────────┐
│ Digest Comparison            │
│ compare.txt digest vs        │
│ registry digest              │
│                              │
│ Force update?                │
│ Digest changed?              │
└───────────┬──────────────────┘
            │
     ┌──────┴──────┐
     │ No change   │ Changed or forced
     ▼             ▼
┌─────────┐   ┌──────────────────────┐
│   End   │   │ Update digest.txt    │
└─────────┘   │ Commit and push      │
              └──────────┬───────────┘
                         │
                         ▼
              ┌───────────────────────┐
              │ GitHub Issues REST API│
              │ Create notification   │
              │ with old/new digests  │
              └───────────────────────┘
```