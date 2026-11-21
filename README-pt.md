<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-hero-en-dark.webp">
  <img src="docs/assets/dsh-attention-index-hero-en-light.webp" width="100%" alt="dsh-attention-index: o registro público de evidências — 42 linhas de plugins, 41 E0 sem classificação, 1 E2 provisório, 0 positive measured — cada grau é mostrado com sua regra e nenhuma linha ocupa uma vaga de qualidade">
</picture>

# 🏆 dsh-score

**Evidência pública para plugins do DeepSeek Harness — e uma regra explícita sobre quem recebe atenção da comunidade.**

*Prior é descoberta. Uma afirmação de qualidade precisa de um resultado pareado, de um grau e de um caminho independente.*

[English](README.md) · [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![CI](https://img.shields.io/github/actions/workflow/status/PerryLink/dsh-attention-index/ci.yml?branch=main&label=CI)](https://github.com/PerryLink/dsh-attention-index/actions)
[![Pages](https://img.shields.io/badge/evidence-live-2f855a)](https://perrylink.github.io/dsh-attention-index/)
[![API](https://img.shields.io/badge/API-v1-2f6feb)](https://perrylink.github.io/dsh-attention-index/api/v1/index.json)
[![GitCode](https://img.shields.io/badge/GitCode-mirror-2f6feb)](https://gitcode.com/PerryLink/dsh-attention-index)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

```sh
# evidência pública (este repositório)
open https://perrylink.github.io/dsh-attention-index/

# consumidor dentro do app
dsh plugin --profile web add dsh-community-bench
```

</div>

---

## Por que isto existe

Descoberta de plugins não é um concurso de popularidade, e um número de downloads não é uma afirmação sobre o resultado de uma tarefa. O `dsh-score` separa quatro coisas que costumavam estar misturadas:

1. **Descoberta** — este plugin é mantido e visível?
2. **Evidência** — ele foi executado com e sem na mesma tarefa?
3. **Grau** — quão forte é essa evidência (E0–E5)?
4. **Atenção** — só um resultado positive e com potência suficiente ganha uma vaga de qualidade.

Na v0.1 a resposta é deliberadamente incômoda: **não há nenhum #1 de qualidade**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-flow-v5-dark.svg">
  <img src="docs/assets/dsh-attention-index-flow-v5-light.svg" width="100%" alt="dsh-attention-index estrutura: um pacote de tarefas e execuções pareadas com/sem viram resultados de braço assinados; a ingestão reconfere a assinatura, o hash do fixture e as duplicatas; o intervalo de Newcombe e os portões SOE/GOE produzem E0/E1 sem ranking, E2 provisório e E3+ positive; os artefatos públicos são o registro, o snapshot api/v1 assinado e os badges por plugin, e nenhuma linha prior-only pode ocupar uma vaga de qualidade">
</picture>

*Estrutura: ingestão → grau → publicação; `evidenceGrade` e `qualitySlot` são as duas saídas, e só um resultado E3+ positive e revisado pode ocupar uma vaga. Os rótulos de token dentro do diagrama são os nomes reais de arquivos e campos, então a mesma imagem serve aos cinco idiomas.*

## Estado atual

| Métrica | Valor |
|---|---:|
| Plugins | **42** |
| Superfícies de capacidade | **15** |
| Tarefas | **39** (24 pilot executáveis + 15 draft) |
| Resultados assinados | **30** |
| E0 / sem classificação | **41** |
| E2 / provisório | **1** (um pilot nulo) |
| E3+ / positive | **0** |
| #1 de qualidade | **nenhum** |
| Contribuições públicas | **0** |

O primeiro pilot é `dsh-memento@0.5.27` em cinco tarefas de memória × três execuções por braço. Os dois braços passaram todas as tarefas: é um **resultado nulo**, limitado a **E2** porque o pacote de tarefas não foi revisado, o runner é do operador e o sandbox é isolado da rede mas não endurecido com seccomp. `rank` é `null`; `top3` está vazio.

## O que um grau significa

<img src="docs/assets/dsh-score-grades.png" width="100%" alt="dsh-score escala de graus: E0 sem classificação, E1 triado, E2 provisório, E3 medido, E4 replicado, E5 auditado" />

| Grau | Significado | Vaga de qualidade? |
|---|---|---|
| **E0** | sem classificação — só metadata, sem evidência de resultado | Não |
| **E1** | triado — tarefa executável + hash do fixture | Não |
| **E2** | provisório — pilot pareado; revisão/sandbox/independência incompletos | Não |
| **E3** | medido — ≥5 tarefas revisadas, ≥5 execuções por braço, LCB positive | Sim |
| **E4** | replicado — ≥2 runners independentes, direção consistente | Sim |
| **E5** | auditado — auditoria independente + pré-registro | Sim |

**Portões rígidos:** um pacote não revisado ou um sandbox parcial limitam a **E2**; E5 exige uma auditoria independente em [`data/audits/index.json`](data/audits/index.json). Nenhuma linha prior-only pode receber um ranking de qualidade. Ninguém pode comprar uma vaga.

Modelo completo: [docs/SOE-GOE.md](docs/SOE-GOE.md) · [SCORING.md](SCORING.md).

## O que é público

| Artefato | O que é |
|---|---|
| [Site de evidência](https://perrylink.github.io/dsh-attention-index/) | Visão humana; E0/sem classificação é visível, não escondido |
| [`data/registry.json`](data/registry.json) | Registro único legível por máquina |
| [`api/v1/registry.json`](api/v1/registry.json) | Snapshot versionado + `etag` |
| [`integrations/market/signals.json`](integrations/market/signals.json) | Sidecar de decoração para mercados; não é entrada do ranking |
| [`badges/index.json`](badges/index.json) | Badge por plugin; sem classificação é explícito |
| [`integrations/dsh-recommend/bench-feed.json`](integrations/dsh-recommend/bench-feed.json) | Sidecar para o `dsh-recommend` |
| [`data/results/`](data/results) | 30 resultados de braço assinados (15 pares; hashes, sem texto de sessão) |

```sh
curl https://perrylink.github.io/dsh-attention-index/api/v1/registry.json
```

## Início rápido

```sh
# 1. Recalcular o registro de forma determinística
node scripts/aggregate.mjs --today 2026-10-18

# 2. Verificações de contrato
node scripts/check-invariants.mjs
node scripts/conformance.mjs
node --test test/*.test.mjs

# 3. Pré-visualizar o site
python3 -m http.server 8765 --directory site
```

## Avaliação

![dsh-attention-index avaliação: uma execução real das verificações do próprio repositório — invariants ok com 42 linhas e 41 sem classificação, conformance ok com o sha256 da api, e a suíte de 38 testes passando](docs/assets/dsh-attention-index-demo.gif)

*Animado: três comandos reais neste checkout em 2026-11-21 — `check-invariants`, a suíte de conformidade e `node --test`. Sem rede e sem captura de UI: os artefatos são verificados, não afirmados.*

**38 testes em 11 arquivos**, todos passando: os portões GOE/E2, a verificação de resultados assinados, o intervalo de Newcombe, FDR e o bootstrap pareado, os recibos de contribuição e a suíte de conformidade. `node scripts/check-invariants.mjs` relê os artefatos publicados a cada execução; `node scripts/conformance.mjs` reconfere o hash da api, o pré-registro e as cópias publicadas. Nenhum dos dois comandos altera o repositório.

## O pipeline

```
pacote de tarefas (pilot, não revisado)
  → execuções pareadas com/sem
  → resultado assinado + manifesto de ambiente + hash do fixture
  → ingestão estrita (assinatura, fixture, duplicata)
  → intervalo de Newcombe + grau SOE/GOE
  → E0/E1 sem ranking · E2 provisório · E3+ vaga de qualidade positive
```

- [Runbook de evidência medida P1](docs/P1-RUNBOOK.md)
- [Requisitos de sandbox](docs/SANDBOX.md)
- [Contrato de integração P2](docs/P2-INTEGRATION.md)
- [Lista de auditoria P3](docs/AUDIT-CHECKLIST.md)
- [Estado P0–P3](docs/P0-P3-PLAN.md)

## Ainda não feito

- Um sandbox **endurecido com seccomp/cgroup**; o `bwrap-net` atual tem isolamento de FS/PID/rede e um proxy de saída apenas para DeepSeek, mas não seccomp.
- Revisão de tarefas e um **runner independente** para E3+.
- FDR/bootstrap estão implementados mas não conectados; ainda faltam holdouts, vinculação de versões e contabilidade de tokens.
- Histórico de snapshots assinados e um pilot de mercado de terceiros.
- E5 (auditoria independente) — uma autoavaliação é publicada, mas não é E5.
- Renomear o repositório para `dsh-score-index`; as URLs ficam estáveis de propósito.

Sem resultados fabricados. Sem #1 prior-only. Sem ranking pago.

## A família de plugins DSH

| Projeto | Papel |
|---|---|
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | Inspetor local de priors sob demanda (cinco dimensões) |
| **dsh-score index** (este repositório) | Camada de evidência pública e ligada a versões |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | Consumidor dentro do app: lê o registro público; sem pontuação local |
| **[dsh-kit](https://github.com/PerryLink/dsh-kit)** | Pacote inicial de um comando para a família |
| **[PerryLink](https://github.com/PerryLink)** | 40+ plugins DSH Apache-2.0 |

## ⭐ Se foi útil para você

Este projeto faz parte de uma [família de plugins DSH](https://github.com/PerryLink) (40+, todos Apache-2.0). Se for útil, **uma estrela ajuda a próxima pessoa a encontrá-lo** — nada fica bloqueado atrás dela.

## Licença

Apache-2.0. Ver [LICENSE](LICENSE).
