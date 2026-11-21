<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-hero-en-dark.webp">
  <img src="docs/assets/dsh-attention-index-hero-en-light.webp" width="100%" alt="dsh-attention-index: el registro público de evidencia — 42 filas de plugins, 41 E0 sin calificar, 1 E2 provisional, 0 positive measured — cada grado se muestra con su regla y ninguna fila ocupa una ranura de calidad">
</picture>

# 🏆 dsh-score

**Evidencia pública para plugins de DeepSeek Harness — y una regla explícita sobre quién recibe atención de la comunidad.**

*El prior es descubrimiento. Una afirmación de calidad necesita un resultado pareado, un grado y un camino independiente.*

[English](README.md) · [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![CI](https://img.shields.io/github/actions/workflow/status/PerryLink/dsh-attention-index/ci.yml?branch=main&label=CI)](https://github.com/PerryLink/dsh-attention-index/actions)
[![Pages](https://img.shields.io/badge/evidence-live-2f855a)](https://perrylink.github.io/dsh-attention-index/)
[![API](https://img.shields.io/badge/API-v1-2f6feb)](https://perrylink.github.io/dsh-attention-index/api/v1/index.json)
[![GitCode](https://img.shields.io/badge/GitCode-mirror-2f6feb)](https://gitcode.com/PerryLink/dsh-attention-index)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

```sh
# evidencia pública (este repositorio)
open https://perrylink.github.io/dsh-attention-index/

# consumidor dentro de la app
dsh plugin --profile web add dsh-community-bench
```

</div>

---

## Por qué existe esto

El descubrimiento de plugins no es un concurso de popularidad, y un número de descargas no es una afirmación sobre el resultado de una tarea. `dsh-score` separa cuatro cosas que antes estaban mezcladas:

1. **Descubrimiento** — ¿este plugin se mantiene y es visible?
2. **Evidencia** — ¿se ejecutó con y sin él en la misma tarea?
3. **Grado** — ¿qué tan fuerte es esa evidencia (E0–E5)?
4. **Atención** — solo un resultado positive y con potencia suficiente obtiene una ranura de calidad.

En v0.1 la respuesta es deliberadamente incómoda: **no hay ningún #1 de calidad**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-flow-v5-dark.svg">
  <img src="docs/assets/dsh-attention-index-flow-v5-light.svg" width="100%" alt="dsh-attention-index estructura: un paquete de tareas y ejecuciones pareadas con/sin se convierten en resultados de brazo firmados; la ingesta vuelve a comprobar la firma, el hash del fixture y los duplicados; el intervalo de Newcombe y las puertas SOE/GOE producen E0/E1 sin rango, E2 provisional y E3+ positive; los artefactos públicos son el registro, la instantánea api/v1 firmada y las insignias por plugin, y ninguna fila prior-only puede ocupar una ranura de calidad">
</picture>

*Estructura: ingesta → grado → publicación; `evidenceGrade` y `qualitySlot` son las dos salidas, y solo un resultado E3+ positive y revisado puede ocupar una ranura. Las etiquetas de token dentro del diagrama son los nombres reales de archivos y campos, así que la misma imagen sirve para los cinco idiomas.*

## Estado actual

| Métrica | Valor |
|---|---:|
| Plugins | **42** |
| Superficies de capacidad | **15** |
| Tareas | **39** (24 pilot ejecutables + 15 draft) |
| Resultados firmados | **30** |
| E0 / sin calificar | **41** |
| E2 / provisional | **1** (un pilot nulo) |
| E3+ / positive | **0** |
| #1 de calidad | **ninguno** |
| Contribuciones públicas | **0** |

El primer pilot es `dsh-memento@0.5.27` en cinco tareas de memoria × tres ejecuciones por brazo. Ambos brazos pasaron todas las tareas: es un **resultado nulo**, limitado a **E2** porque el paquete de tareas no está revisado, el runner es propiedad del operador y el sandbox está aislado de la red pero no endurecido con seccomp. `rank` es `null`; `top3` está vacío.

## Qué significa un grado

<img src="docs/assets/dsh-score-grades.png" width="100%" alt="dsh-score escala de grados: E0 sin calificar, E1 filtrado, E2 provisional, E3 medido, E4 replicado, E5 auditado" />

| Grado | Significado | ¿Ranura de calidad? |
|---|---|---|
| **E0** | sin calificar — solo metadata, sin evidencia de resultado | No |
| **E1** | filtrado — tarea ejecutable + hash del fixture | No |
| **E2** | provisional — pilot pareado; revisión/sandbox/independencia incompletos | No |
| **E3** | medido — ≥5 tareas revisadas, ≥5 ejecuciones por brazo, LCB positive | Sí |
| **E4** | replicado — ≥2 runners independientes, dirección consistente | Sí |
| **E5** | auditado — auditoría independiente + pre-registro | Sí |

**Puertas duras:** un paquete sin revisar o un sandbox parcial limitan a **E2**; E5 exige una auditoría independiente en [`data/audits/index.json`](data/audits/index.json). Ninguna fila prior-only puede recibir un rango de calidad. Nadie puede comprar una ranura.

Modelo completo: [docs/SOE-GOE.md](docs/SOE-GOE.md) · [SCORING.md](SCORING.md).

## Qué es público

| Artefacto | Qué es |
|---|---|
| [Sitio de evidencia](https://perrylink.github.io/dsh-attention-index/) | Vista humana; E0/sin calificar es visible, no se oculta |
| [`data/registry.json`](data/registry.json) | Registro único legible por máquina |
| [`api/v1/registry.json`](api/v1/registry.json) | Instantánea versionada + `etag` |
| [`integrations/market/signals.json`](integrations/market/signals.json) | Sidecar de decoración para mercados; no es una entrada del ranking |
| [`badges/index.json`](badges/index.json) | Insignia por plugin; lo no calificado es explícito |
| [`integrations/dsh-recommend/bench-feed.json`](integrations/dsh-recommend/bench-feed.json) | Sidecar para `dsh-recommend` |
| [`data/results/`](data/results) | 30 resultados de brazo firmados (15 pares; hashes, sin texto de sesión) |

```sh
curl https://perrylink.github.io/dsh-attention-index/api/v1/registry.json
```

## Inicio rápido

```sh
# 1. Recalcular el registro de forma determinista
node scripts/aggregate.mjs --today 2026-10-18

# 2. Comprobaciones de contrato
node scripts/check-invariants.mjs
node scripts/conformance.mjs
node --test test/*.test.mjs

# 3. Previsualizar el sitio
python3 -m http.server 8765 --directory site
```

## Evaluación

![dsh-attention-index evaluación: una ejecución real de las comprobaciones propias del repositorio — invariants ok con 42 filas y 41 sin calificar, conformance ok con el sha256 de la api, y la suite de 38 tests pasando](docs/assets/dsh-attention-index-demo.gif)

*Animado: tres comandos reales en este checkout el 2026-11-21 — `check-invariants`, la suite de conformidad y `node --test`. Sin red y sin captura de UI: se comprueban los artefactos, no se afirman.*

**38 tests en 11 archivos**, todos pasando: las puertas GOE/E2, la verificación de resultados firmados, el intervalo de Newcombe, FDR y el bootstrap pareado, los recibos de contribución y la suite de conformidad. `node scripts/check-invariants.mjs` relee los artefactos publicados en cada ejecución; `node scripts/conformance.mjs` vuelve a comprobar el hash de la api, el pre-registro y las copias desplegadas. Ninguno de los dos comandos modifica el repositorio.

## El pipeline

```
paquete de tareas (pilot, sin revisar)
  → ejecuciones pareadas con/sin
  → resultado firmado + manifiesto de entorno + hash del fixture
  → ingesta estricta (firma, fixture, duplicado)
  → intervalo de Newcombe + grado SOE/GOE
  → E0/E1 sin rango · E2 provisional · E3+ ranura de calidad positive
```

- [Runbook de evidencia medida P1](docs/P1-RUNBOOK.md)
- [Requisitos de sandbox](docs/SANDBOX.md)
- [Contrato de integración P2](docs/P2-INTEGRATION.md)
- [Lista de auditoría P3](docs/AUDIT-CHECKLIST.md)
- [Estado P0–P3](docs/P0-P3-PLAN.md)

## Aún no hecho

- Un sandbox **endurecido con seccomp/cgroup**; el `bwrap-net` actual tiene aislamiento de FS/PID/red y un proxy de salida solo para DeepSeek, pero no seccomp.
- Revisión de tareas y un **runner independiente** para E3+.
- FDR/bootstrap están implementados pero no conectados; quedan holdouts, vinculación de versiones y contabilidad de tokens.
- Historial de instantáneas firmadas y un pilot de mercado de terceros.
- E5 (auditoría independiente) — se publica una autoevaluación, pero no es E5.
- Renombrar el repositorio a `dsh-score-index`; las URLs se mantienen estables a propósito.

Sin resultados fabricados. Sin #1 prior-only. Sin rangos pagados.

## La familia de plugins DSH

| Proyecto | Rol |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** |  |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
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
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | Inspector local de priors bajo demanda (cinco dimensiones) |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 CONGELADO — ver el README del repositorio |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 RETIRADO — ver el README del repositorio |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 RETIRADO — ver el README del repositorio |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 RETIRADO — ver el README del repositorio |

## ⭐ Si te ha resultado útil

Este proyecto forma parte de una [familia de plugins DSH](https://github.com/PerryLink) (40+, todos Apache-2.0). Si te resulta útil, **una estrella ayuda a que la siguiente persona lo encuentre** — nada está bloqueado detrás de ella.

## Licencia

Apache-2.0. Ver [LICENSE](LICENSE).
