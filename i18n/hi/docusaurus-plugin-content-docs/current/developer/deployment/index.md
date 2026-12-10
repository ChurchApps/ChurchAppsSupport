---
title: "डिप्लॉयमेंट"
description: "पता करें कि हर ChurchApps प्रोजेक्ट कहाँ डिप्लॉय होता है, AWS Lambda APIs और S3 web apps से लेकर Expo mobile builds और Railway या Docker पर self-hosted B1 Admin तक।"
---

# डिप्लॉयमेंट

<div class="article-intro">

ChurchApps प्रोजेक्ट के प्रकार के अनुसार अलग-अलग डिप्लॉयमेंट रणनीतियाँ उपयोग करता है। APIs AWS Lambda पर डिप्लॉय होते हैं, web apps CloudFront के साथ S3 पर static साइट्स के रूप में डिप्लॉय होते हैं, और mobile apps Expo EAS और ऐप स्टोरों के माध्यम से बनाए और वितरित किए जाते हैं।

</div>

## प्रोजेक्ट प्रकार के अनुसार डिप्लॉयमेंट

| प्रोजेक्ट प्रकार | डिप्लॉयमेंट लक्ष्य | टूलिंग |
|-------------|-------------------|---------|
| [APIs](./apis.md) | AWS Lambda | CloudFormation टेम्पलेट + `deploy/deploy.mjs` (Node.js 24.x रनटाइम) |
| [Web Apps](./web-apps.md) | S3 + CloudFront | Static build, S3 sync, CloudFront invalidation |
| [Mobile Apps](./mobile.md) | ऐप स्टोर | Expo EAS Build + OTA Updates |
| [Self-Hosting (Railway)](./railway-template.md) | Railway | एक-क्लिक टेम्पलेट: MySQL + Api + B1Admin + B1App |
| [Self-Hosting (Docker)](./docker.md) | कोई भी Docker होस्ट | एक-लाइन इंस्टॉलर; पूर्व-निर्मित GHCR images + Caddy, `./deploy/b1` अपग्रेड/बैकअप/रोलबैक |
| [Caddy Custom-Domain Proxy](./caddy-proxy.md) | Windows EC2 (Elastic IP `3.23.251.61`) | स्टैटिक Caddyfile + WinSW सेवा + शेड्यूल्ड मैप सिंक |
| FreeShow | सीधा डाउनलोड | Electron Builder (क्रॉस-प्लेटफ़ॉर्म बाइनरी) |

## वातावरण

| वातावरण | उद्देश्य |
|-------------|-------------------|
| `dev` | स्थानीय विकास |
| `demo` | सार्वजनिक डेमो इंस्टेंस; `main` पर हर push पर डिप्लॉय होता है, इसलिए यह प्री-प्रोडक्शन परीक्षण का भी काम करता है |
| `prod` | उत्पादन (Production) |

:::info
हर वातावरण के अपने API endpoints, डेटाबेस और कॉन्फ़िगरेशन होते हैं। वातावरण-विशिष्ट सेटिंग्स स्थानीय रूप से `.env` फ़ाइलों से और डिप्लॉय किए गए वातावरणों में AWS SSM Parameter Store से प्रबंधित होती हैं।
:::
