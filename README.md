<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-hero-en-dark.webp">
  <img src="docs/assets/dsh-attention-index-hero-en-light.webp" width="100%" alt="dsh-attention-index: the public evidence registry — 42 plugin rows, 41 E0 unrated, 1 E2 provisional, 0 positive measured — every grade is shown with its rule and no row holds a quality slot">
</picture>

# 🏆 dsh-score

**Public evidence for DeepSeek Harness plugins — and an explicit rule for who gets community attention.**

*Prior is discovery. A quality claim needs a paired result, a grade, and an independent path.*

[简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![CI](https://img.shields.io/github/actions/workflow/status/PerryLink/dsh-attention-index/ci.yml?branch=main&label=CI)](https://github.com/PerryLink/dsh-attention-index/actions)
[![Pages](https://img.shields.io/badge/evidence-live-2f855a)](https://perrylink.github.io/dsh-attention-index/)
[![API](https://img.shields.io/badge/API-v1-2f6feb)](https://perrylink.github.io/dsh-attention-index/api/v1/index.json)
[![GitCode](https://img.shields.io/badge/GitCode-mirror-2f6feb)](https://gitcode.com/PerryLink/dsh-attention-index)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

```sh
# public evidence (this repo)
open https://perrylink.github.io/dsh-attention-index/

# in-app consumer
dsh plugin --profile web add dsh-community-bench
```

</div>

---

## Why this exists

Plugin discovery is not a popularity contest, and a download count is not a
task-outcome claim. `dsh-score` separates four things that used to be mixed:

1. **Discovery** — is this plugin maintained and visible?
2. **Evidence** — was it run with and without on the same task?
3. **Grade** — how strong is that evidence (E0–E5)?
4. **Attention** — only a positive, adequately powered result gets a quality slot.

At v0.1 the answer is deliberately uncomfortable: **there is no quality #1**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-flow-v5-dark.svg">
  <img src="docs/assets/dsh-attention-index-flow-v5-light.svg" width="100%" alt="dsh-attention-index structure: a task pack and paired with/without runs become signed arm results; ingest re-checks the signature, the fixture hash and duplicates; the Newcombe interval and the SOE/GOE gates yield E0/E1 unranked, E2 provisional and E3+ positive; the public artifacts are the registry, the signed api/v1 snapshot and the per-plugin badges, and no prior-only row can hold a quality slot">
</picture>

*Structure: ingest → grade → publish; `evidenceGrade` and `qualitySlot` are the two outputs, and only a positive, reviewed E3+ result can hold a slot. The token labels inside the diagram are the real file and field names, so the same picture serves all five languages.*

## Current state

| Metric | Value |
|---|---:|
| Plugins | **42** |
| Capability surfaces | **15** |
| Tasks | **39** (24 executable pilot + 15 draft) |
| Signed results | **30** |
| E0 / unrated | **41** |
| E2 / provisional | **1** (a null pilot) |
| E3+ / positive | **0** |
| Quality #1 | **none** |
| Public contributions | **0** |

The first pilot is `dsh-memento@0.5.27` on five memory tasks × three runs/arm.
Both arms passed every task: it is a **null result**, capped at **E2** because
the task pack is unreviewed, the runner is operator-owned, and the sandbox is
network-isolated but not seccomp-hardened. `rank` is `null`; `top3` is empty.

## What a grade means

<img src="docs/assets/dsh-score-grades.png" width="100%" alt="dsh-score grade ladder: E0 unrated, E1 screened, E2 provisional, E3 measured, E4 replicated, E5 audited" />

| Grade | Meaning | Quality slot? |
|---|---|---|
| **E0** | unrated — metadata only, no outcome evidence | No |
| **E1** | screened — executable task + fixture hash | No |
| **E2** | provisional — paired pilot; review/sandbox/independence incomplete | No |
| **E3** | measured — ≥5 reviewed tasks, ≥5 runs/arm, positive LCB | Yes |
| **E4** | replicated — ≥2 independent runners, consistent direction | Yes |
| **E5** | audited — independent audit + pre-registration | Yes |

**Hard gates:** an unreviewed pack or a partial sandbox caps at **E2**; E5
requires an independent audit in [`data/audits/index.json`](data/audits/index.json).
No prior-only row can receive a quality rank. No one can buy a slot.

Full model: [docs/SOE-GOE.md](docs/SOE-GOE.md) · [SCORING.md](SCORING.md).

## What is public

| Artifact | What it is |
|---|---|
| [Evidence site](https://perrylink.github.io/dsh-attention-index/) | Human view; E0/unrated is visible, not hidden |
| [`data/registry.json`](data/registry.json) | Single machine-readable registry |
| [`api/v1/registry.json`](api/v1/registry.json) | Versioned snapshot + `etag` |
| [`integrations/market/signals.json`](integrations/market/signals.json) | Decoration sidecar for markets; not a ranking input |
| [`badges/index.json`](badges/index.json) | Per-plugin badge; unrated is explicit |
| [`integrations/dsh-recommend/bench-feed.json`](integrations/dsh-recommend/bench-feed.json) | Sidecar for `dsh-recommend` |
| [`data/results/`](data/results) | 30 signed arm results (15 pairs; hashes, no session text) |

```sh
curl https://perrylink.github.io/dsh-attention-index/api/v1/registry.json
```

## Quick start

```sh
# 1. Recompute the registry deterministically
node scripts/aggregate.mjs --today 2026-10-18

# 2. Contract checks
node scripts/check-invariants.mjs
node scripts/conformance.mjs
node --test test/*.test.mjs

# 3. Preview the site
python3 -m http.server 8765 --directory site
```

## Evaluation

![dsh-attention-index evaluation: a real run of the repository's own checks — invariants ok with 42 rows and 41 unrated, conformance ok with the api sha256, and the 38-test suite passing](docs/assets/dsh-attention-index-demo.gif)

*Animated: three real commands in this checkout on 2026-11-21 — `check-invariants`, the conformance suite and `node --test`. No network and no UI capture: the artifacts are checked, not asserted.*

**38 tests across 11 files**, all passing: the GOE/E2 gates, signed-result verification, the Newcombe interval, FDR and the paired bootstrap, contribution receipts and the conformance suite. `node scripts/check-invariants.mjs` re-reads the published artifacts on every run; `node scripts/conformance.mjs` re-checks the api hash, the pre-registration and the deployed copies. Neither command mutates the repository.

## The pipeline

```
task pack (pilot, unreviewed)
  → paired with/without runs
  → signed result + environment manifest + fixture hash
  → strict ingest (signature, fixture, duplicate)
  → Newcombe interval + SOE/GOE grade
  → E0/E1 no rank · E2 provisional · E3+ positive quality slot
```

- [P1 measured-evidence runbook](docs/P1-RUNBOOK.md)
- [Sandbox requirements](docs/SANDBOX.md)
- [P2 integration contract](docs/P2-INTEGRATION.md)
- [P3 audit checklist](docs/AUDIT-CHECKLIST.md)
- [P0–P3 status](docs/P0-P3-PLAN.md)

## Not done yet

- A **seccomp/cgroup-hardened** sandbox; current `bwrap-net` has FS/PID/network isolation and a DeepSeek-only egress proxy, but no seccomp.
- Task review and an **independent runner** for E3+.
- FDR/bootstrap are implemented but not wired; holdouts, version binding and token accounting remain.
- Signed snapshot history and a third-party market pilot.
- E5 (independent audit) — a self-review is published, but it is not E5.
- Repository rename to `dsh-score-index`; URLs are intentionally stable.

No fabricated results. No prior-only #1. No paid rank.

## DSH plugin family

| Project | Role |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 FROZEN — see the repo README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 RETIRED — see the repo README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 FROZEN — see the repo README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 FROZEN — see the repo README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 FROZEN — see the repo README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 FROZEN — see the repo README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** |  |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 FROZEN — see the repo README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 FROZEN — see the repo README |
| **[dsh-drill-script-check](https://github.com/PerryLink/dsh-drill-script-check)** |  |
| **[dsh-eia-guide-check](https://github.com/PerryLink/dsh-eia-guide-check)** |  |
| **[dsh-emergency-plan](https://github.com/PerryLink/dsh-emergency-plan)** |  |
| **[dsh-essay-rubric-check](https://github.com/PerryLink/dsh-essay-rubric-check)** |  |
| **[dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check)** |  |
| **[dsh-export-ctl-check](https://github.com/PerryLink/dsh-export-ctl-check)** |  |
| **[dsh-fast](https://github.com/PerryLink/dsh-fast)** |  |
| **[dsh-fmea-table-check](https://github.com/PerryLink/dsh-fmea-table-check)** |  |
| **[dsh-forecast-penalty](https://github.com/PerryLink/dsh-forecast-penalty)** |  |
| **[dsh-fund-research](https://github.com/PerryLink/dsh-fund-research)** |  |
| **[dsh-github-bot](https://github.com/PerryLink/dsh-github-bot)** |  |
| **[dsh-gongwen-flow-check](https://github.com/PerryLink/dsh-gongwen-flow-check)** |  |
| **[dsh-gongwen-word-check](https://github.com/PerryLink/dsh-gongwen-word-check)** |  |
| **[dsh-guard-plan-qc](https://github.com/PerryLink/dsh-guard-plan-qc)** |  |
| **[dsh-hazchem-check](https://github.com/PerryLink/dsh-hazchem-check)** |  |
| **[dsh-hazplan-check](https://github.com/PerryLink/dsh-hazplan-check)** |  |
| **[dsh-hidden-risk-map](https://github.com/PerryLink/dsh-hidden-risk-map)** |  |
| **[dsh-hs-classify](https://github.com/PerryLink/dsh-hs-classify)** |  |
| **[dsh-icd-rule-check](https://github.com/PerryLink/dsh-icd-rule-check)** |  |
| **[dsh-industry-research](https://github.com/PerryLink/dsh-industry-research)** |  |
| **[dsh-lawcite-adapter](https://github.com/PerryLink/dsh-lawcite-adapter)** |  |
| **[dsh-laya](https://github.com/PerryLink/dsh-laya)** |  |
| **[dsh-lc-doc-check](https://github.com/PerryLink/dsh-lc-doc-check)** |  |
| **[dsh-learning-gap-check](https://github.com/PerryLink/dsh-learning-gap-check)** |  |
| **[dsh-library](https://github.com/PerryLink/dsh-library)** |  |
| **[dsh-local-ai](https://github.com/PerryLink/dsh-local-ai)** |  |
| **[dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions)** |  |
| **[dsh-mask](https://github.com/PerryLink/dsh-mask)** |  |
| **[dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel)** |  |
| **[dsh-medrec-qc](https://github.com/PerryLink/dsh-medrec-qc)** |  |
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** |  |
| **[dsh-nsfc-form-check](https://github.com/PerryLink/dsh-nsfc-form-check)** |  |
| **[dsh-nurse-record-check](https://github.com/PerryLink/dsh-nurse-record-check)** |  |
| **[dsh-observe](https://github.com/PerryLink/dsh-observe)** |  |
| **[dsh-origin-rvc-check](https://github.com/PerryLink/dsh-origin-rvc-check)** |  |
| **[dsh-ota-review-check](https://github.com/PerryLink/dsh-ota-review-check)** |  |
| **[dsh-output-styles](https://github.com/PerryLink/dsh-output-styles)** |  |
| **[dsh-paper-doc-adapter](https://github.com/PerryLink/dsh-paper-doc-adapter)** |  |
| **[dsh-param-repair](https://github.com/PerryLink/dsh-param-repair)** |  |
| **[dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules)** |  |
| **[dsh-permit-report-check](https://github.com/PerryLink/dsh-permit-report-check)** |  |
| **[dsh-phocinae](https://github.com/PerryLink/dsh-phocinae)** |  |
| **[dsh-phone-inbox](https://github.com/PerryLink/dsh-phone-inbox)** |  |
| **[dsh-pipeline-check](https://github.com/PerryLink/dsh-pipeline-check)** |  |
| **[dsh-pleading-draft](https://github.com/PerryLink/dsh-pleading-draft)** |  |
| **[dsh-policy-brief-draft](https://github.com/PerryLink/dsh-policy-brief-draft)** |  |
| **[dsh-power-loss-split](https://github.com/PerryLink/dsh-power-loss-split)** |  |
| **[dsh-power-ticket-check](https://github.com/PerryLink/dsh-power-ticket-check)** |  |
| **[dsh-ppap-check](https://github.com/PerryLink/dsh-ppap-check)** |  |
| **[dsh-primer](https://github.com/PerryLink/dsh-primer)** |  |
| **[dsh-protest-deadline](https://github.com/PerryLink/dsh-protest-deadline)** |  |
| **[dsh-railway-window](https://github.com/PerryLink/dsh-railway-window)** |  |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 FROZEN — see the repo README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | Local, on-demand prior inspector (five dimensions) |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 RETIRED — see the repo README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 RETIRED — see the repo README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

## ⭐ 如果它帮到了你

这个项目是 [DSH 插件家族](https://github.com/PerryLink)的一员（40+ 个，全部 Apache-2.0）。如果你在用，**给个 star** —— 它不会解锁任何功能，但会让下一个人在搜索里更容易找到它。

*English:* part of a 40+ plugin family for DeepSeek Harness. If it is useful, **a star helps the next person find it** — nothing is gated behind it.

## License

Apache-2.0. See [LICENSE](LICENSE).
