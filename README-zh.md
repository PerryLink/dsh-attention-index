<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-hero-zh-dark.webp">
  <img src="docs/assets/dsh-attention-index-hero-zh-light.webp" width="100%" alt="dsh-attention-index 配图：公共证据 registry —— 42 行插件，41 行 E0 未评级，1 行 E2 暂定，0 行 positive measured；每个等级都标出判据，没有任何行占据质量槽位">
</picture>

# 🏆 dsh-score

**DeepSeek Harness 插件的公共证据层 —— 以及一条明确的社区注意力分配规则。**

*先验只是发现信号。质量声明需要成对结果、证据等级和独立路径。*

[English](README.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![CI](https://img.shields.io/github/actions/workflow/status/PerryLink/dsh-attention-index/ci.yml?branch=main&label=CI)](https://github.com/PerryLink/dsh-attention-index/actions)
[![Pages](https://img.shields.io/badge/evidence-live-2f855a)](https://perrylink.github.io/dsh-attention-index/)
[![API](https://img.shields.io/badge/API-v1-2f6feb)](https://perrylink.github.io/dsh-attention-index/api/v1/index.json)
[![GitCode](https://img.shields.io/badge/GitCode-mirror-2f6feb)](https://gitcode.com/PerryLink/dsh-attention-index)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

```sh
# 公共证据（本仓库）
open https://perrylink.github.io/dsh-attention-index/

# 应用内消费端
dsh plugin --profile web add dsh-community-bench
```

</div>

---

## 为什么做这个

插件发现不该是热度比赛，下载量也不是任务效果。`dsh-score` 把四件事拆开：

1. **发现** —— 插件是否维护、是否可见？
2. **证据** —— 是否在同一任务上做过 with/without 成对运行？
3. **等级** —— 证据强度是 E0–E5 的哪一级？
4. **注意力** —— 只有 positive、样本足够的实测结果才进质量槽位。

v0.1 的答案很直接：**没有质量 #1**。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-flow-v5-dark.svg">
  <img src="docs/assets/dsh-attention-index-flow-v5-light.svg" width="100%" alt="dsh-attention-index 结构图：pilot 任务包与 with/without 成对运行生成签名 arm 结果；严格 ingest 复核签名、fixture hash 与重复项；Newcombe 区间与 SOE/GOE 门槛给出 E0/E1 无排名、E2 暂定、E3+ positive；公共产物是 registry、带签名的 api/v1 快照与逐插件徽章，prior-only 行永远不能占质量槽位">
</picture>

*结构：接入 → 评级 → 发布；`evidenceGrade` 与 `qualitySlot` 是两条输出，只有 positive 且经过 review 的 E3+ 结果才占槽位。图内只有真实的文件与字段名，五语共用同一张结构图。*

## 当前状态

| 指标 | 数值 |
|---|---:|
| 插件 | **42** |
| 能力面 | **15** |
| 任务 | **39**（24 个可执行 pilot + 15 个 draft） |
| 签名结果 | **30** |
| E0 / 未评级 | **41** |
| E2 / 暂定 | **1**（零效应 pilot） |
| E3+ / positive | **0** |
| 质量 #1 | **无** |
| 公开贡献 | **0** |

首轮 pilot 是 `dsh-memento@0.5.27`，5 个 memory 任务 × 3 runs/arm。两组都通过全部任务，因此是 **null result**；由于任务包未 review、runner 是 operator-owned、sandbox 只做了网络隔离而没做 seccomp 加固，结果被压在 **E2**。`rank` 为 `null`，`top3` 为空。

## 等级含义

<img src="docs/assets/dsh-score-grades.png" width="100%" alt="dsh-score 等级阶梯：E0 未评级、E1 已筛选、E2 暂定、E3 实测、E4 复现、E5 审计" />

| 等级 | 含义 | 质量槽位？ |
|---|---|---|
| **E0** | 未评级 —— 只有 metadata，没有 outcome evidence | 否 |
| **E1** | 已筛选 —— 可执行任务 + fixture hash | 否 |
| **E2** | 暂定 —— 成对 pilot；review/sandbox/独立性不完整 | 否 |
| **E3** | 实测 —— ≥5 个已 review 任务、≥5 runs/arm、positive LCB | 是 |
| **E4** | 复现 —— ≥2 个独立 runner，方向一致 | 是 |
| **E5** | 审计 —— 独立审计 + 预注册 | 是 |

**硬闸门：** 任务包未 review，或 sandbox 只是部分隔离，最高 E2；E5 必须在 [`data/audits/index.json`](data/audits/index.json) 有独立审计。prior-only 行永远不能获得质量排名，也不能购买槽位。

完整模型：[docs/SOE-GOE.md](docs/SOE-GOE.md) · [SCORING.md](SCORING.md)。

## 公共产物

| 产物 | 用途 |
|---|---|
| [证据站](https://perrylink.github.io/dsh-attention-index/) | 人类可读视图；E0/未评级是显式状态，不隐藏 |
| [`data/registry.json`](data/registry.json) | 唯一机器可读 registry |
| [`api/v1/registry.json`](api/v1/registry.json) | 版本化快照 + `etag` |
| [`integrations/market/signals.json`](integrations/market/signals.json) | 市场装饰 sidecar；不是排序输入 |
| [`badges/index.json`](badges/index.json) | 每个插件的徽章；未评级显式标注 |
| [`integrations/dsh-recommend/bench-feed.json`](integrations/dsh-recommend/bench-feed.json) | `dsh-recommend` 的 sidecar |
| [`data/results/`](data/results) | 30 条签名 arm 结果（15 对；只有哈希，没有会话原文） |

```sh
curl https://perrylink.github.io/dsh-attention-index/api/v1/registry.json
```

## 快速开始

```sh
# 1. 确定性重算 registry
node scripts/aggregate.mjs --today 2026-10-18

# 2. 契约检查
node scripts/check-invariants.mjs
node scripts/conformance.mjs
node --test test/*.test.mjs

# 3. 预览站点
python3 -m http.server 8765 --directory site
```

## 评测

![dsh-attention-index 评测：本仓库自有检查的真实运行 —— invariants ok（42 行、41 行未评级）、conformance ok（api sha256）、38 个测试全部通过](docs/assets/dsh-attention-index-demo.gif)

*动图是本 checkout 里三条真实命令的 2026-11-21 回放 —— `check-invariants`、conformance 与 `node --test`。不联网、不截 UI：检查的是产物本身，不是断言。*

**11 个文件、38 个测试**全部通过：GOE/E2 门槛、签名结果校验、Newcombe 区间、FDR 与成对 bootstrap、贡献回执与 conformance。`node scripts/check-invariants.mjs` 每次都重读已发布产物；`node scripts/conformance.mjs` 重新核对 api 哈希、预注册与已部署副本。两条命令都不修改仓库。

## 管线

```
pilot 任务包（未 review）
  → with/without 成对运行
  → 签名结果 + 环境 manifest + fixture hash
  → 严格 ingest（签名、fixture、重复）
  → Newcombe 区间 + SOE/GOE 等级
  → E0/E1 无 rank · E2 暂定 · E3+ positive 质量槽位
```

- [P1 实测 runbook](docs/P1-RUNBOOK.md)
- [Sandbox 要求](docs/SANDBOX.md)
- [P2 集成契约](docs/P2-INTEGRATION.md)
- [P3 审计清单](docs/AUDIT-CHECKLIST.md)
- [P0–P3 状态](docs/P0-P3-PLAN.md)

## 还没做

- **seccomp/cgroup 加固**的 sandbox；当前 `bwrap-net` 有 FS/PID/网络隔离和 DeepSeek-only egress 代理，但没有 seccomp。
- E3+ 需要的任务 review 与**独立 runner**。
- FDR/bootstrap 已实现但未接线；holdout、版本绑定与 token 计量仍待做。
- 签名快照历史与第三方市场 pilot。
- E5（独立审计）—— 已发布的是自审，自审不算 E5。
- 仓库改名为 `dsh-score-index`；URL 有意保持稳定。

不伪造结果。不给 prior-only #1。不卖排名。

## DSH 插件家族

| 项目 | 角色 |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 已退役 — 见仓库 README |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** |  |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 已冻结 — 见仓库 README |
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
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 已冻结 — 见仓库 README |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 本地按需求先验检查器（五维） |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 已退役 — 见仓库 README |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 已退役 — 见仓库 README |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

## ⭐ 如果它帮到了你

这个项目是 [DSH 插件家族](https://github.com/PerryLink)的一员（40+ 个，全部 Apache-2.0）。如果你在用，**给个 star** —— 它不会解锁任何功能，但会让下一个人在搜索里更容易找到它。

## License

Apache-2.0. 见 [LICENSE](LICENSE)。
