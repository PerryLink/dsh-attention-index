<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-hero-en-dark.webp">
  <img src="docs/assets/dsh-attention-index-hero-en-light.webp" width="100%" alt="dsh-attention-index: सार्वजनिक एविडेंस रजिस्ट्री — 42 प्लगइन पंक्तियाँ, 41 E0 अपरिभाषित, 1 E2 प्रोविज़नल, 0 positive measured — हर ग्रेड अपने नियम के साथ दिखता है और कोई पंक्ति क्वालिटी स्लॉट नहीं रखती">
</picture>

# 🏆 dsh-score

**DeepSeek Harness प्लगइन्स के लिए सार्वजनिक एविडेंस — और एक स्पष्ट नियम कि समुदाय का ध्यान किसे मिलता है।**

*प्रायर केवल खोज है। क्वालिटी का दावा एक पेयर्ड नतीजा, एक ग्रेड और एक स्वतंत्र रास्ता माँगता है।*

[English](README.md) · [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![CI](https://img.shields.io/github/actions/workflow/status/PerryLink/dsh-attention-index/ci.yml?branch=main&label=CI)](https://github.com/PerryLink/dsh-attention-index/actions)
[![Pages](https://img.shields.io/badge/evidence-live-2f855a)](https://perrylink.github.io/dsh-attention-index/)
[![API](https://img.shields.io/badge/API-v1-2f6feb)](https://perrylink.github.io/dsh-attention-index/api/v1/index.json)
[![GitCode](https://img.shields.io/badge/GitCode-mirror-2f6feb)](https://gitcode.com/PerryLink/dsh-attention-index)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![DSH plugin](https://img.shields.io/badge/dsh--plugin-✅-green)](https://github.com/topics/dsh-plugin)

```sh
# सार्वजनिक एविडेंस (यह रिपॉज़िटरी)
open https://perrylink.github.io/dsh-attention-index/

# ऐप के अंदर का कंज़्यूमर
dsh plugin --profile web add dsh-community-bench
```

</div>

---

## यह क्यों मौजूद है

प्लगइन की खोज लोकप्रियता की प्रतियोगिता नहीं है, और डाउनलोड की संख्या किसी काम के नतीजे का दावा नहीं है। `dsh-score` उन चार चीज़ों को अलग करता है जो पहले मिली हुई थीं:

1. **खोज** — क्या यह प्लगइन मेंटेन होता है और दिखता है?
2. **एविडेंस** — क्या इसे उसी काम पर with/without चलाया गया?
3. **ग्रेड** — वह एविडेंस कितना मज़बूत है (E0–E5)?
4. **ध्यान** — केवल positive और पर्याप्त नमूने वाला नतीजा क्वालिटी स्लॉट पाता है।

v0.1 में जवाब जानबूझकर असहज है: **कोई क्वालिटी #1 नहीं है**।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-attention-index-flow-v5-dark.svg">
  <img src="docs/assets/dsh-attention-index-flow-v5-light.svg" width="100%" alt="dsh-attention-index संरचना: एक टास्क पैक और with/without पेयर्ड रन साइन किए गए आर्म रिज़ल्ट बनते हैं; इनजेस्ट सिग्नेचर, fixture hash और डुप्लिकेट फिर से जाँचता है; Newcombe इंटरवल और SOE/GOE गेट E0/E1 बिना रैंक, E2 प्रोविज़नल और E3+ positive देते हैं; सार्वजनिक आर्टिफ़ैक्ट रजिस्ट्री, साइन किया गया api/v1 स्नैपशॉट और प्रति-प्लगइन बैज हैं, और कोई prior-only पंक्ति क्वालिटी स्लॉट नहीं ले सकती">
</picture>

*संरचना: इनजेस्ट → ग्रेड → प्रकाशन; `evidenceGrade` और `qualitySlot` दो आउटपुट हैं, और केवल positive, समीक्षित E3+ नतीजा ही स्लॉट ले सकता है। डायग्राम के अंदर टोकन लेबल असली फ़ाइल और फ़ील्ड नाम हैं, इसलिए एक ही चित्र पाँचों भाषाओं के लिए काम आता है।*

## वर्तमान स्थिति

| मीट्रिक | मान |
|---|---:|
| प्लगइन | **42** |
| क्षमता क्षेत्र | **15** |
| टास्क | **39** (24 चलाने योग्य pilot + 15 draft) |
| साइन किए गए नतीजे | **30** |
| E0 / अपरिभाषित | **41** |
| E2 / प्रोविज़नल | **1** (एक null pilot) |
| E3+ / positive | **0** |
| क्वालिटी #1 | **कोई नहीं** |
| सार्वजनिक योगदान | **0** |

पहला pilot `dsh-memento@0.5.27` है, पाँच मेमोरी टास्क × तीन रन/आर्म पर। दोनों आर्म ने हर टास्क पास किया: यह एक **null result** है, जो **E2** पर सीमित है क्योंकि टास्क पैक की समीक्षा नहीं हुई, runner ऑपरेटर का है, और sandbox नेटवर्क से अलग है पर seccomp से कठोर नहीं। `rank` `null` है; `top3` खाली है।

## ग्रेड का अर्थ

<img src="docs/assets/dsh-score-grades.png" width="100%" alt="dsh-score ग्रेड सीढ़ी: E0 अपरिभाषित, E1 स्क्रीन किया गया, E2 प्रोविज़नल, E3 मापा गया, E4 दोहराया गया, E5 ऑडिट किया गया" />

| ग्रेड | अर्थ | क्वालिटी स्लॉट? |
|---|---|---|
| **E0** | अपरिभाषित — केवल metadata, कोई outcome एविडेंस नहीं | नहीं |
| **E1** | स्क्रीन किया गया — चलाने योग्य टास्क + fixture hash | नहीं |
| **E2** | प्रोविज़नल — पेयर्ड pilot; समीक्षा/sandbox/स्वतंत्रता अधूरी | नहीं |
| **E3** | मापा गया — ≥5 समीक्षित टास्क, ≥5 रन/आर्म, positive LCB | हाँ |
| **E4** | दोहराया गया — ≥2 स्वतंत्र runner, एक ही दिशा | हाँ |
| **E5** | ऑडिट किया गया — स्वतंत्र ऑडिट + प्री-रजिस्ट्रेशन | हाँ |

**कठोर गेट:** बिना समीक्षा वाला पैक या आधा sandbox **E2** पर सीमित करता है; E5 के लिए [`data/audits/index.json`](data/audits/index.json) में स्वतंत्र ऑडिट ज़रूरी है। कोई prior-only पंक्ति क्वालिटी रैंक नहीं पा सकती। कोई स्लॉट खरीद नहीं सकता।

पूरा मॉडल: [docs/SOE-GOE.md](docs/SOE-GOE.md) · [SCORING.md](SCORING.md)।

## क्या सार्वजनिक है

| आर्टिफ़ैक्ट | क्या है |
|---|---|
| [एविडेंस साइट](https://perrylink.github.io/dsh-attention-index/) | मानव दृश्य; E0/अपरिभाषित दिखता है, छिपाया नहीं जाता |
| [`data/registry.json`](data/registry.json) | एकमात्र मशीन-पठनीय रजिस्ट्री |
| [`api/v1/registry.json`](api/v1/registry.json) | वर्ज़न-बाउंड स्नैपशॉट + `etag` |
| [`integrations/market/signals.json`](integrations/market/signals.json) | मार्केट के लिए डेकोरेशन साइडकार; रैंकिंग इनपुट नहीं |
| [`badges/index.json`](badges/index.json) | प्रति-प्लगइन बैज; अपरिभाषित स्पष्ट रूप से |
| [`integrations/dsh-recommend/bench-feed.json`](integrations/dsh-recommend/bench-feed.json) | `dsh-recommend` के लिए साइडकार |
| [`data/results/`](data/results) | 30 साइन किए गए आर्म नतीजे (15 जोड़े; केवल हैश, सेशन टेक्स्ट नहीं) |

```sh
curl https://perrylink.github.io/dsh-attention-index/api/v1/registry.json
```

## त्वरित शुरुआत

```sh
# 1. रजिस्ट्री को नियतात्मक रूप से फिर से बनाएँ
node scripts/aggregate.mjs --today 2026-10-18

# 2. कॉन्ट्रैक्ट जाँच
node scripts/check-invariants.mjs
node scripts/conformance.mjs
node --test test/*.test.mjs

# 3. साइट का पूर्वावलोकन
python3 -m http.server 8765 --directory site
```

## मूल्यांकन

![dsh-attention-index मूल्यांकन: रिपॉज़िटरी की अपनी जाँचों का असली रन — invariants ok 42 पंक्तियों और 41 अपरिभाषित के साथ, conformance ok api sha256 के साथ, और 38 टेस्ट की सूट पास](docs/assets/dsh-attention-index-demo.gif)

*एनिमेटेड: इस checkout में 2026-11-21 को तीन असली कमांड — `check-invariants`, conformance सूट और `node --test`। कोई नेटवर्क नहीं और कोई UI कैप्चर नहीं: आर्टिफ़ैक्ट जाँचे जाते हैं, दावे नहीं किए जाते।*

**11 फ़ाइलों में 38 टेस्ट**, सभी पास: GOE/E2 गेट, साइन किए गए नतीजों की पुष्टि, Newcombe इंटरवल, FDR और paired bootstrap, योगदान रसीदें और conformance सूट। `node scripts/check-invariants.mjs` हर रन पर प्रकाशित आर्टिफ़ैक्ट फिर से पढ़ता है; `node scripts/conformance.mjs` api हैश, प्री-रजिस्ट्रेशन और तैनात प्रतियों को फिर जाँचता है। दोनों में से कोई कमांड रिपॉज़िटरी नहीं बदलता।

## पाइपलाइन

```
टास्क पैक (pilot, बिना समीक्षा)
  → with/without पेयर्ड रन
  → साइन किया गया नतीजा + एनवायरनमेंट मैनिफ़ेस्ट + fixture hash
  → सख्त इनजेस्ट (सिग्नेचर, fixture, डुप्लिकेट)
  → Newcombe इंटरवल + SOE/GOE ग्रेड
  → E0/E1 बिना रैंक · E2 प्रोविज़नल · E3+ positive क्वालिटी स्लॉट
```

- [P1 मापे गए एविडेंस का रनबुक](docs/P1-RUNBOOK.md)
- [Sandbox आवश्यकताएँ](docs/SANDBOX.md)
- [P2 इंटीग्रेशन कॉन्ट्रैक्ट](docs/P2-INTEGRATION.md)
- [P3 ऑडिट चेकलिस्ट](docs/AUDIT-CHECKLIST.md)
- [P0–P3 स्थिति](docs/P0-P3-PLAN.md)

## अभी बाकी है

- **seccomp/cgroup से कठोर** sandbox; मौजूदा `bwrap-net` में FS/PID/नेटवर्क अलगाव और केवल-DeepSeek egress प्रॉक्सी है, पर seccomp नहीं।
- E3+ के लिए टास्क समीक्षा और **स्वतंत्र runner**।
- FDR/bootstrap लागू हैं पर जोड़े नहीं गए; holdout, वर्ज़न बाइंडिंग और token हिसाब बाकी है।
- साइन किए गए स्नैपशॉट का इतिहास और तीसरे पक्ष का मार्केट pilot।
- E5 (स्वतंत्र ऑडिट) — एक स्व-समीक्षा प्रकाशित है, पर वह E5 नहीं है।
- रिपॉज़िटरी का नाम `dsh-score-index` करना; URLs जानबूझकर स्थिर हैं।

कोई बनावटी नतीजा नहीं। कोई prior-only #1 नहीं। कोई पेड रैंक नहीं।

## DSH प्लगइन परिवार

| प्रोजेक्ट | भूमिका |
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
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | माँग पर चलने वाला स्थानीय प्रायर इंस्पेक्टर (पाँच आयाम) |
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
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |

## ⭐ अगर इससे मदद मिली

यह प्रोजेक्ट [DSH प्लगइन परिवार](https://github.com/PerryLink) का हिस्सा है (40+ प्लगइन, सभी Apache-2.0)। अगर यह उपयोगी लगे, तो **एक स्टार अगले व्यक्ति को इसे खोजने में मदद करता है** — इसके पीछे कुछ भी बंद नहीं है।

## लाइसेंस

Apache-2.0. [LICENSE](LICENSE) देखें।
