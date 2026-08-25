Updated: 2026-08-25

Outcome: 9.12.3 server on 2018 gruppi; freeze of 2018 binary + pre-v1 gruppi remains bootable until live publish proof.

Legend: ✅ done · 🟡 active/next · ⏳ queued · ⛔ blocked · ❓ unknown

```mermaid
flowchart LR
  F["#37 freeze"] --> C["#39 copy probe"]
  B["#38 9.12.3 binary"] --> C
  C --> X["#40 live cut-over"]
  X --> T["live URL + responsabile publish"]
```

- 🟡 #37 Freeze 2018 — next: #26
- 🟡 #38 9.12.3 binary — local branch has the code; next: land #28–#30
- ⏳ #39 copy probe — blocked by #37 and #38
- ⏳ #40 cut-over — blocked by #39

Milestone: https://github.com/paolino/reactivegas/milestone/1
