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
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | माँग पर चलने वाला स्थानीय प्रायर इंस्पेक्टर (पाँच आयाम) |
| **dsh-score index** (यह रिपॉज़िटरी) | सार्वजनिक, वर्ज़न-बाउंड एविडेंस लेयर |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | ऐप के अंदर का कंज़्यूमर: सार्वजनिक रजिस्ट्री पढ़ता है; स्थानीय स्कोरिंग नहीं |
| **[dsh-kit](https://github.com/PerryLink/dsh-kit)** | परिवार के लिए एक-कमांड स्टार्टर पैक |
| **[PerryLink](https://github.com/PerryLink)** | 40+ Apache-2.0 DSH प्लगइन्स |

## ⭐ अगर इससे मदद मिली

यह प्रोजेक्ट [DSH प्लगइन परिवार](https://github.com/PerryLink) का हिस्सा है (40+ प्लगइन, सभी Apache-2.0)। अगर यह उपयोगी लगे, तो **एक स्टार अगले व्यक्ति को इसे खोजने में मदद करता है** — इसके पीछे कुछ भी बंद नहीं है।

## लाइसेंस

Apache-2.0. [LICENSE](LICENSE) देखें।
