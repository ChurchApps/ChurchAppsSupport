---
title: "Docker के साथ स्व-होस्टिंग"
description: "Docker और अंतर्निहित SQLite storage के साथ अपनी मशीन पर निजी B1 Admin, मेंबर पोर्टल और API इंस्टॉल करें, फिर b1 कमांड से अपग्रेड और बैकअप करें।"
---

# Docker के साथ स्व-होस्टिंग

<div class="article-intro">

Docker वाली किसी भी मशीन पर -- एक होम सर्वर, एक छोटा VPS, या ऑन-प्रिमाइसेस बॉक्स -- B1 Admin, B1 मेंबर पोर्टल और वेबसाइट, और API का अपना निजी इंस्टेंस चलाएँ। एक कमांड इसे इंस्टॉल करता है, एक कमांड इसे अपग्रेड करता है, और हर अपग्रेड पहले बैकअप लेता है। डेटा SQLite फ़ाइलों में संग्रहीत होता है, इसलिए चलाने के लिए कोई डेटाबेस सर्वर नहीं है। स्व-होस्टिंग अभी बीटा में है।

</div>

## त्वरित शुरुआत

<div class="prereqs">
<h4>आपको क्या चाहिए</h4>

- [Docker Engine](https://docs.docker.com/engine/install/) और Compose v2.24.4 या नए वाला एक Linux मशीन (या WSL या Git Bash वाला macOS / Windows -- `b1` helper एक bash स्क्रिप्ट है) (Docker Desktop में शामिल)
- चलाने के लिए लगभग 2 GB RAM और 5 GB डिस्क, और images build होने के दौरान दोनों की अधिक मात्रा
- बाहर जाने वाला HTTPS एक्सेस। बाइबल पढ़ने और खोज के लिए ChurchApps API उपयोग होता है
- सार्वजनिक साइट के लिए: मशीन की ओर इंगित एक डोमेन नाम, जिसके पोर्ट 80 और 443 पहुँच योग्य हों

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

`http://localhost` पर चलाने के लिए `--domain` छोड़ दें। इंस्टॉलर एक `b1church` फ़ोल्डर बनाता है, एक `.env` लिखता है, GitHub पर स्रोत से API, B1 Admin और B1App images build करता है, और API के स्वस्थ होने की रिपोर्ट तक प्रतीक्षा करता है। ऐसी डायरेक्टरी से चलाएँ जिसमें पहले से `b1church` फ़ोल्डर न हो। API पहली बार शुरू होने पर अपनी डेटाबेस फ़ाइलें और निजी keys बनाता है।

एक मेल खाने वाली SQLite रिलीज़ प्रकाशित होने के बाद, `--version X.Y.Z` जोड़कर build करने के बजाय पहले से बनी images इंस्टॉल कर सकते हैं। पुरानी `stable` images पिछले MySQL संस्करण की हैं और इस इंस्टॉलर के साथ काम नहीं करतीं।

पूरा होने पर:

1. **https://church.example.org/admin** (या http://localhost/admin) खोलें और **Register** पर क्लिक करें।
2. अपना पहला चर्च बनाने के लिए ऐप के भीतर के संकेतों का पालन करें। आप उस चर्च के मालिक हैं। चर्च बनते ही उसकी वेबसाइट और सदस्य पोर्टल **https://church.example.org/** पर लाइव हो जाते हैं।
3. अगर आपको **Server Admin** टूल चाहिए, तो [अपनी server पहुँच स्वयं दें](#grant-server-admin-access)।

:::warning
जब तक आप [ईमेल](#configuration) सेट नहीं करते, जो भी व्यक्ति साइट तक पहुँच सकता है वह किसी भी पते से पंजीकरण कर सकता है, क्योंकि सर्वर उसकी जाँच के लिए संदेश नहीं भेज सकता। मेल और एक्सेस सेट करते समय नया सर्वर फ़ायरवॉल के पीछे रखें।
:::

सब कुछ एक ही डोमेन के पीछे चलता है:

| पथ | सेवा |
|------|------|
| `/` | B1App -- चर्च वेबसाइट और सदस्य पोर्टल |
| `/admin` | B1Admin -- स्टाफ़ डैशबोर्ड |
| `/api` | API, अपलोड की गई फ़ाइलें, और लाइव-अपडेट websocket |

HTTPS स्वचालित है: बंडल किया गया [Caddy](https://caddyserver.com/) प्रॉक्सी `.env` के डोमेन के लिए Let's Encrypt सर्टिफ़िकेट प्राप्त और नवीनीकृत करता है। केवल पोर्ट 80 और 443 खुले हैं। `localhost` इंस्टॉल केवल उसी मशीन से कनेक्शन स्वीकार करता है।

### Server Admin पहुँच दें {#grant-server-admin-access}

पंजीकरण से कोई भी server admin नहीं बनता, पहला खाता भी नहीं। Docker चलाने वाली मशीन से, व्यक्ति के user ID और ईमेल पते का उपयोग करके पहुँच दें। पहले ID खोजने के लिए खाते सूचीबद्ध करें, और व्यक्ति से सीधे पुष्टि करें कि खाता उन्हीं का है:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

फिर पहुँच दें:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

उन्हें साइन आउट करके फिर से साइन इन करने को कहें। फिर उनके लिए **Server Admin** पेज दिखेगा।

## `b1` कमांड

इंस्टॉलर `docker-compose.yml` के बगल में एक `deploy/b1` स्क्रिप्ट छोड़ता है। रोज़मर्रा के काम के लिए बस यही चाहिए:

| कमांड | यह क्या करता है |
|---------|--------------|
| `./deploy/b1 upgrade` | बैकअप लें, नवीनतम source build करें (या कॉन्फ़िगर की गई रिलीज़ खींचें), रीस्टार्ट करें, और API के स्वस्थ होने की पुष्टि करें |
| `./deploy/b1 upgrade X.Y.Z` | वही, किसी प्रकाशित विशिष्ट रिलीज़ के लिए। source से build किए गए इंस्टॉल के लिए नहीं |
| `./deploy/b1 backup` | डेटाबेस, अपलोड की गई फ़ाइलें, keys, और `.env` को `backups/<timestamp>-<id>/` में सहेजें। API थोड़ी देर के लिए रुकता है |
| `./deploy/b1 restore backups/<timestamp>-<id>` | सभी मौजूदा डेटा, फ़ाइलें, keys और सेटिंग्स को एक बैकअप से बदलें |
| `./deploy/b1 rollback` | सबसे नया बैकअप पुनर्स्थापित करता है, उस रिलीज़ सहित जिस पर वह लिया गया था |
| `./deploy/b1 status` | इंस्टॉल की गई संस्करण और कंटेनर स्वास्थ्य |
| `./deploy/b1 logs api` | किसी सेवा के लॉग लाइव देखें |

प्रकाशित रिलीज़ एक संस्करित bundle होती हैं, इसलिए तीनों images हमेशा मेल खाते हैं। रिलीज़ नोट्स [B1Admin releases](https://github.com/ChurchApps/B1Admin/releases) के अंतर्गत हैं।

## कॉन्फ़िगरेशन {#configuration}

सभी सेटिंग्स `docker-compose.yml` के बगल में `.env` में रहती हैं। इंस्टॉलर आवश्यक सेटिंग्स भरता है:

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # Caddy क्या परोसता है; स्थानीय इंस्टॉल के लिए http://localhost
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # ब्राउज़र और ईमेल साइट तक कैसे पहुँचते हैं

# ईमेल -- दृढ़ता से अनुशंसित; इसके बिना सदस्य अपना पासवर्ड स्वयं रीसेट नहीं कर सकते
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

`.env` संपादित करने के बाद, उसे `docker compose up -d --no-build` से लागू करें। वेब ऐप्स ब्राउज़र के पते से पहचानते हैं कि किस API से बात करनी है, इसलिए डोमेन बदलने के लिए केवल `SITE_ADDRESS` और `PUBLIC_URL` अपडेट करने और रीस्टार्ट करने की ज़रूरत है -- कोई रीबिल्ड नहीं।

:::warning
API अपनी sign-in और encryption keys `.env` में नहीं, `api-keys` volume पर रखता है। Encryption key संग्रहीत भुगतान-गेटवे और स्टोरेज credentials की रक्षा करती है, और उसके खोने पर उन्हें कोई पढ़ नहीं सकता। `./deploy/b1 backup` keys और आपका `.env` शामिल करता है, इसलिए हर बैकअप को एक गोपनीय चीज़ मानें।
:::

### बाद में डोमेन पर जाना

अगर आपने `localhost` पर इंस्टॉल किया और बाद में उसे सार्वजनिक करना चाहते हैं: मशीन की ओर DNS इंगित करें, `.env` में `DOMAIN`, `SITE_ADDRESS` (केवल डोमेन), `PUBLIC_URL` (`https://` + डोमेन), और `B1_BIND_ADDRESS=0.0.0.0` सेट करें, फिर `docker compose up -d --no-build`। पहले अनुरोध पर Caddy सर्टिफ़िकेट लाता है।

## ईमेल, Giving, मल्टी-साइट, और एकीकरण

ये Railway इंस्टॉल वाले environment variables ही उपयोग करते हैं, बस Railway डैशबोर्ड के बजाय `.env` में सेट:

- **[ईमेल / SMTP](./railway-template.md#1-email-highly-recommended)** -- Resend, Brevo, और Gmail के लिए प्रदाता वॉकथ्रू
- **[मल्टी-साइट](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** -- प्रति इंस्टेंस असीमित चर्च। `/` वह चर्च परोसता है जिसका slug `DEFAULT_CHURCH_SLUG` है (पहला चर्च `church` है); अतिरिक्त डोमेन को बॉक्स की ओर इंगित करें और B1Admin में **Settings → Domains** के अंतर्गत उन्हें मैप करें
- **[ऑनलाइन giving](./railway-template.md#4-online-giving-stripe--paypal)** -- हर चर्च के लिए एडमिन UI में कॉन्फ़िगर
- **[वैकल्पिक एकीकरण](./railway-template.md#6-optional-feature-integrations)** — `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`। बाइबल खोजों के लिए कोई key नहीं चाहिए; सर्वर उन्हें ChurchApps API से पढ़ता है
- **[Push notifications](#push-notifications)** -- `WEB_PUSH_*`; इंस्टॉलर इन्हें खाली छोड़ता है, इसलिए आप इन्हें जोड़ने तक push बंद रहता है

स्व-होस्टेड इंस्टेंस पर निमंत्रण और अन्य चर्च द्वारा भेजे गए ईमेल अपने आप सक्षम होते हैं (होस्टेड सेवा अपनी प्रेषक प्रतिष्ठा की रक्षा के लिए इन्हें मैन्युअल समीक्षा के पीछे रखती है)।

## Push Notifications {#push-notifications}

सर्वर पर VAPID key pair आने तक ब्राउज़र और मोबाइल वेब push बंद रहते हैं। इंस्टॉलर इसे नहीं बनाता। आप इसे जोड़ने तक, मोबाइल वेब ऐप का Notifications पृष्ठ बताता है कि साइट के लिए push चालू नहीं है।

1. एक key pair बनाएँ। इसके लिए केवल Docker चाहिए:

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. `.env` में दो मान जोड़ें। `WEB_PUSH_SUBJECT` वैकल्पिक है, और यह वह संपर्क पता है जो push सेवाएँ देखती हैं:

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. इन्हें लागू करें:

   ```bash
   docker compose up -d --no-build
   ```

4. पुष्टि के लिए, B1Admin में **Server Admin → Server Health** खोलें (इसके लिए [server admin पहुँच](#grant-server-admin-access) चाहिए)। दोनों Web Push keys कॉन्फ़िगर दिखनी चाहिए। फिर सदस्य मोबाइल वेब ऐप से सूचनाएँ चालू कर सकते हैं।

:::warning
सदस्यों के पंजीकरण के बाद वही keys रखें। उन्हें बदलने से हर मौजूदा सदस्यता अमान्य हो जाती है, और हर डिवाइस को फिर से पंजीकरण करना होता है।
:::

## डेटा, बैकअप, और फ़ाइल स्टोरेज {#data-backups-and-file-storage}

चार नामित Docker volumes सारी स्थिति रखते हैं:

| Volume | सामग्री |
|--------|----------|
| `b1church_api-data` | साझा डेटाबेस, हर चर्च की एक डेटाबेस फ़ाइल, और स्थानीय स्नैपशॉट |
| `b1church_api-keys` | जनरेट की गई sign-in और encryption keys |
| `b1church_api-content` | अपलोड की गई फ़ाइलें -- फ़ोटो, दस्तावेज़, वेबसाइट इमेज |
| `b1church_caddy-data` | TLS सर्टिफ़िकेट |

`./deploy/b1 backup` पहले तीन का, साथ में `.env` का, एक सुसंगत प्रति `backups/` के अंतर्गत एक नए फ़ोल्डर में checksums के साथ लिखता है। यह चलते समय API थोड़ी देर रुकता है। इसे cron से शेड्यूल करें:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

बैकअप फ़ोल्डर मशीन से बाहर कॉपी करें, और पहले उन्हें एन्क्रिप्ट करें। उनमें आपके सदस्यों का डेटा और वे keys हैं जो संग्रहीत credentials खोलती हैं। पुराने बैकअप आपके लिए नहीं हटाए जाते, इसलिए जिनकी अब ज़रूरत नहीं उन्हें हटा दें।

अपलोड की गई फ़ाइलें हमेशा `api-content` volume पर संग्रहीत होती हैं, इसलिए सुनिश्चित करें कि डिस्क में आपके मीडिया के लिए जगह है।

:::warning
लाइव इंस्टॉलेशन पर कभी `docker compose down -v` न चलाएँ। `-v` volumes और उनमें मौजूद सब कुछ मिटा देता है।
:::

### नई मशीन पर पुनर्स्थापित करना {#restoring-on-a-new-machine}

deployment फ़ोल्डर और बैकअप नई मशीन पर कॉपी करें, उन्हीं images का वही संस्करण build करें या खींचें, और उसी Compose project नाम के साथ `./deploy/b1 restore backups/<timestamp>-<id>` चलाएँ। Caddy अपने सर्टिफ़िकेट स्वयं माँगता है। फिर जाँचें कि आप साइन इन कर सकते हैं, अपना चर्च चुन सकते हैं, और एक अपलोड की गई फ़ाइल खोल सकते हैं। केवल भरोसेमंद बैकअप ही पुनर्स्थापित करें।

## अपडेट करना

```bash
./deploy/b1 upgrade
```

क्रम में: बैकअप लेता है, नई images build या खींचता है, कंटेनर रीस्टार्ट करता है, और health check की प्रतीक्षा करता है। अगर कुछ भी विफल होता है, तो यह रुक जाता है और `./deploy/b1 rollback` चलाने को कहता है, जो वह बैकअप पुनर्स्थापित करता है। रोलबैक करने पर बैकअप के बाद दर्ज किया गया सब कुछ खो जाता है।

API अपनी डेटाबेस फ़ाइलें स्वयं अपग्रेड करता है। साझा डेटाबेस API शुरू होते समय अपग्रेड होता है, और हर चर्च की फ़ाइल उस चर्च को सेवा देने से पहले अपग्रेड होती है। कोई अलग डेटाबेस कमांड चलाने की ज़रूरत नहीं है।

अगर आप स्रोत से build करते हैं, तो रोलबैक मशीन पर मौजूद images का उपयोग करता है। नोट करें कि आप कौन-से source संस्करण चला रहे थे, ताकि ज़रूरत पड़ने पर उन्हें दोबारा build कर सकें।

## अगर आपने MySQL संस्करण इंस्टॉल किया था {#mysql-installations}

16 दिसंबर 2026 से पहले किए गए इंस्टॉल अपना डेटा MySQL में रखते हैं। वर्तमान संस्करण उसे नहीं पढ़ सकता, और कोई स्वचालित रूपांतरण नहीं है।

- अपना मौजूदा फ़ोल्डर, Docker volumes और बैकअप जैसे हैं वैसे ही रखें। `docker-compose.yml` या `deploy` फ़ोल्डर को वर्तमान फ़ाइलों से न बदलें।
- अगर आप ऐसा करते हैं, तो नया `b1` कमांड "Legacy MySQL installation detected" के साथ रुक जाता है और कुछ नहीं बदलता।
- SQLite संस्करण आज़माने के लिए उसे किसी दूसरी मशीन पर नए, खाली सर्वर के रूप में इंस्टॉल करें।

## स्थानीय स्रोत से build करना {#building-from-source}

GitHub के बजाय अपने checkouts से build करने के लिए, B1Admin, Api और B1App को साथ-साथ clone करें और B1Admin फ़ोल्डर से यह चलाएँ:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

फिर जनरेट किए गए `.env` में `API_CONTEXT` और `B1APP_CONTEXT` जोड़ें, ताकि बाद के अपग्रेड उन्हीं फ़ोल्डरों का उपयोग करें। इनमें से हर एक एक git ref भी हो सकता है। केवल API चलाने के लिए, देखें [अपने सर्वर पर API चलाएँ](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md)।

## समस्या निवारण

| लक्षण | संभावित कारण | समाधान |
|---------|--------------|-----|
| `api` कंटेनर लूप में रीस्टार्ट होता है | विफल डेटाबेस अपग्रेड, गायब key फ़ाइलें, या environment में पुरानी डेटाबेस सेटिंग्स | `./deploy/b1 logs api` कारण दिखाता है। कुछ भी बदलने से पहले मूल फ़ाइलें और अपने बैकअप रखें |
| `api` लॉग कहता है "does not match the persistent key" | `JWT_SECRET` या `ENCRYPTION_KEY` environment में एक अलग मान के साथ जोड़ा गया था | सेटिंग हटाएँ; API अपनी बनाई हुई keys उपयोग करता है |
| ब्राउज़र सर्टिफ़िकेट चेतावनी दिखाता है | DNS अभी यहाँ इंगित नहीं कर रहा, या पोर्ट 80/443 अवरुद्ध | DNS / फ़ायरवॉल ठीक करें; Caddy अपने आप पुनः प्रयास करता है |
| `/` वेबसाइट के बजाय डैशबोर्ड दिखाता है | अभी कोई चर्च नहीं, या `DEFAULT_CHURCH_SLUG` मेल नहीं खाता | चर्च बनाएँ, या **Settings → Church** से slug सेट करें |
| "Check your email" लेकिन ईमेल नहीं आता | खराब credentials के साथ `MAIL_SYSTEM=SMTP` | credentials ठीक करें, या ईमेल बंद करने के लिए `MAIL_SYSTEM` हटाएँ |
| मोबाइल वेब ऐप कहता है push notifications चालू नहीं हैं | सर्वर पर कोई VAPID keys नहीं | [Push Notifications](#push-notifications) में वर्णित अनुसार जोड़ें |
| चैट / लाइव सुविधाएँ चुप | सामने किसी अन्य प्रॉक्सी द्वारा websocket अवरुद्ध | socket उसी पोर्ट पर `/api/` पर है; `Upgrade` headers की अनुमति दें |
| `install` अस्वीकार: "Existing SQLite data" | किसी पिछले इंस्टॉल ने अपना डेटा वॉल्यूम छोड़ दिया था | मेल खाने वाला `.env` वापस रखें और `./deploy/b1 upgrade` उपयोग करें, या कोई नया project नाम चुनें |
| `b1` अस्वीकार: "Legacy MySQL installation detected" | फ़ोल्डर या project एक MySQL इंस्टॉल का है | देखें [अगर आपने MySQL संस्करण इंस्टॉल किया था](#mysql-installations) |
| बाइबल पढ़ना या खोज विफल | सर्वर `api.churchapps.org` तक नहीं पहुँच सकता | बाहर जाने वाला HTTPS अनुमति दें |

अब भी अटके हैं? `./deploy/b1 logs` के आउटपुट के साथ [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) पर एक issue खोलें।

## संबंधित लेख

- **[Railway पर स्व-होस्टिंग](./railway-template.md)** — साझा ईमेल, डोमेन, multi-site, और giving गाइड
- **[प्रारंभिक सेटअप](../../getting-started/initial-setup.md)** -- आपका चर्च बनने के बाद पहले कदम
- **[Local API Setup](../api/local-setup.md)** -- विकास के लिए स्टैक को सीधे चलाना
