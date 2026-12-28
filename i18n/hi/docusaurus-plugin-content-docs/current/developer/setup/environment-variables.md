---
title: "पर्यावरण चर"
description: "ChurchApps प्रोजेक्ट्स के लिए .env फ़ाइलें सेट करें, साझा डेमो API या लोकल API चुनें, और B1 Admin, B1.church, B1 Checkin तथा अन्य के लिए वेरिएबल भरें।"
---

# पर्यावरण चर

<div class="article-intro">

हर ChurchApps प्रोजेक्ट स्थानीय कॉन्फ़िगरेशन के लिए `.env` फ़ाइल का उपयोग करता है। हर प्रोजेक्ट में एक नमूना फ़ाइल होती है, जिसे आप कॉपी करके अपनी ज़रूरत के अनुसार बदलते हैं। इस पृष्ठ में API, वेब ऐप और मोबाइल ऐप के पर्यावरण चर दिए गए हैं, साथ ही यह भी बताया गया है कि डेमो और लोकल API लक्ष्य के बीच कैसे चुनाव करें।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- अपने प्रोजेक्ट की [पूर्वापेक्षाएँ](./prerequisites.md) इंस्टॉल करें
- वह प्रोजेक्ट रिपॉज़िटरी क्लोन करें जिस पर आप काम करना चाहते हैं
- [प्रोजेक्ट अवलोकन](./project-overview.md) देखें ताकि समझ सकें कि आपके प्रोजेक्ट को कौन-से API मॉड्यूल चाहिए

</div>

## सामान्य पैटर्न

1. प्रोजेक्ट रूट में `dotenv.sample.txt` या `.env.sample` खोजें।
2. उसे `.env` नाम से कॉपी करें।
3. ज़रूरत के अनुसार मान संपादित करें।

```bash
# .env.sample वाले प्रोजेक्ट का उदाहरण
cp .env.sample .env

# dotenv.sample.txt वाले प्रोजेक्ट का उदाहरण
cp dotenv.sample.txt .env
```

:::warning
**`.env` फ़ाइलों को कभी भी वर्ज़न कंट्रोल में कमिट न करें।** इनमें डेटाबेस क्रेडेंशियल, API कुंजियाँ और JWT सीक्रेट जैसी गोपनीय जानकारी होती है। सभी ChurchApps प्रोजेक्ट्स में `.env` को `.gitignore` में शामिल किया गया है, फिर भी कमिट करने से पहले अच्छी तरह जाँच लें।
:::

## API लक्ष्य चुनना

सबसे महत्वपूर्ण निर्णय यह है कि आपका फ़्रंटएंड API कॉल किस पते पर भेजे। इसके दो विकल्प हैं:

### विकल्प 1: डेमो API (फ़्रंटएंड डेवलपमेंट के लिए अनुशंसित)

साझा डेमो वातावरण का उपयोग करें। इसके लिए किसी लोकल API या डेटाबेस सेटअप की ज़रूरत नहीं है। यह `main` शाखा का नवीनतम कोड चलाता है, और इसका नमूना डेटा हर रात फिर से भरा जाता है।

```bash
# बेस URL पैटर्न
https://api.demo.churchapps.org/{module}

# मॉड्यूल URL के उदाहरण
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
स्टेजिंग वातावरण (`api.staging.churchapps.org`, `api.staging.lessons.church` और संबंधित होस्ट) बंद किया जा चुका है। कुछ नमूना `.env` फ़ाइलों में अब भी स्टेजिंग URL हो सकते हैं; उन्हें इस पृष्ठ पर दिए डेमो या लोकल मानों से बदल दें। अब कोई साझा गैर-प्रोडक्शन Lessons API उपलब्ध नहीं है -- जब आपको एक चाहिए, तब [LessonsApi](https://github.com/ChurchApps/LessonsApi) को लोकली चलाएँ (यह पोर्ट `8090` पर सुनता है)।
:::

### विकल्प 2: लोकल API

मशीन पर Api प्रोजेक्ट चलाएँ। यह अपना SQLite डेटाबेस स्वयं बनाता है, इसलिए और कुछ इंस्टॉल करने की ज़रूरत नहीं है। देखें [API लोकल सेटअप](../api/local-setup.md) मार्गदर्शिका।

```bash
# बेस URL पैटर्न
http://localhost:8084/{module}

# मॉड्यूल URL के उदाहरण
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## API पर्यावरण चर

मुख्य **Api** प्रोजेक्ट बिना किसी कॉन्फ़िगरेशन के स्थानीय रूप से चलता है। `.env.sample` वैकल्पिक सेटिंग्स की सूची देता है। `yarn dev` `.env` फ़ाइल नहीं पढ़ता, इसलिए शुरू करने से पहले जिन वेरिएबल की ज़रूरत हो उन्हें अपने shell में export करें। यहाँ मुख्य वेरिएबल दिए गए हैं:

### साझा सेटिंग्स

| वेरिएबल | विवरण | उदाहरण |
|----------|-------------|---------|
| `SERVER_PORT` | लोकल डेव सर्वर के लिए HTTP पोर्ट | `8084` |
| `CORS_ORIGIN` | अनुमत CORS ऑरिजिन (लोकल डेव के लिए `*`) | `*` |

API पहली बार शुरू होने पर अपना JWT secret और encryption key बनाता है, और उन्हें अपने डेटा के साथ रखता है। अपलोड की गई फ़ाइलें डिस्क पर संग्रहीत होती हैं।

### डेटाबेस स्टोरेज {#database-storage}

स्थानीय विकास के लिए डेटाबेस को किसी सेटिंग की ज़रूरत नहीं है। फ़ाइलें Api फ़ोल्डर के भीतर `.storage/development` में रहती हैं (देखें [Database](../api/database.md))।

अपने खुद होस्ट किए गए सर्वर पर, ये तय करते हैं कि डेटा कहाँ जाए:

| वेरिएबल | विवरण | उदाहरण |
|----------|-------------|---------|
| `API_SQLITE_HOME` | डेटाबेस फ़ाइलों के लिए फ़ोल्डर | `/data` |
| `API_KEYS_DIR` | जनरेट की गई keys के लिए फ़ोल्डर | `/keys` |

ये दोनों `yarn dev` के लिए सेट न करें, क्योंकि इनके साथ वह शुरू होने से इनकार करता है।

:::warning
MySQL अब समर्थित नहीं है। जब तक `DATABASE_URL`, कोई `*_CONNECTION_STRING` वेरिएबल, या `MYSQL_` से शुरू होने वाला कोई वेरिएबल सेट है, API शुरू नहीं होगा।
:::

### WebSocket सेटिंग्स

| वेरिएबल | विवरण | उदाहरण |
|----------|-------------|---------|
| `SOCKET_URL` | WebSocket URL जिससे क्लाइंट कनेक्ट होते हैं | `ws://localhost:8084` |

WebSocket कनेक्शन HTTP पोर्ट साझा करते हैं। वेब ऐप्स अब भी पोर्ट `8087` पर लोकल WebSocket खोजते हैं, इसलिए जब आप किसी लोकल API के विरुद्ध एक चलाएँ, तो उसे `8084` की ओर इंगित करें, नहीं तो चैट और दूसरी लाइव सुविधाएँ कनेक्ट नहीं होंगी:

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## वेब ऐप पर्यावरण चर

### B1Admin (React + Vite)

नमूना फ़ाइल: `.env.sample`

| वेरिएबल | विवरण | उदाहरण (डेमो) |
|----------|-------------|----------------|
| `REACT_APP_STAGE` | वातावरण का नाम | `demo` |
| `PORT` | डेव सर्वर का पोर्ट | `3101` |
| `REACT_APP_API_BASE` | सभी ChurchApps API के लिए एकल बेस URL (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` अपने आप जोड़ दिए जाते हैं) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | कंटेंट डिलीवरी URL | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Google Analytics ID (वैकल्पिक) | `UA-123456789-1` |

लोकल API डेवलपमेंट के लिए, बेस URL को अपने लोकल स्टैक की ओर इंगित करें:

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

नमूना फ़ाइल: `.env.sample`

| वेरिएबल | विवरण | उदाहरण (डेमो) |
|----------|-------------|----------------|
| `NEXT_PUBLIC_API_BASE` | सभी ChurchApps API के लिए एकल बेस URL (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` अपने आप जोड़ दिए जाते हैं) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | कंटेंट डिलीवरी URL | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Google Analytics ID (वैकल्पिक) | `UA-123456789-1` |

:::info
Next.js में, जो भी पर्यावरण चर ब्राउज़र में उपलब्ध होना चाहिए, उस पर `NEXT_PUBLIC_` उपसर्ग (prefix) होना अनिवार्य है। केवल सर्वर पर उपयोग होने वाले वेरिएबल को इस उपसर्ग की ज़रूरत नहीं होती।
:::

### LessonsApp (Next.js)

नमूना फ़ाइल: `dotenv.sample.txt`

| वेरिएबल | विवरण | उदाहरण (लोकल LessonsApi) |
|----------|-------------|----------------------------|
| `STAGE` | वातावरण का चरण (लोकल डेवलपमेंट के लिए खाली छोड़ें या `dev` रखें) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | Lessons API URL | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | कंटेंट डिलीवरी URL | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | साइन-इन के लिए उपयोग होने वाला ChurchApps API बेस (केवल तभी लागू होता है जब `STAGE` खाली हो या `dev` हो) | `https://api.demo.churchapps.org` |

---

## मोबाइल ऐप पर्यावरण चर

### B1Checkin (React Native / Expo) {#b1checkin-react-native--expo}

नमूना फ़ाइल: `dotenv.sample.txt`

| वेरिएबल | विवरण | उदाहरण |
|----------|-------------|---------|
| `EXPO_PUBLIC_STAGE` | तय करता है कि ऐप किस API सेट से कनेक्ट होगा: `dev` (लोकल API `http://127.0.0.1:8084` पर), `staging`, `selfhost`, या production के लिए खाली | `dev` |
| `EXPO_PUBLIC_API_ROOT` | केवल `selfhost` के लिए: आपके API का बेस पता | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | केवल `selfhost` के लिए: अपलोड की गई फ़ाइलों का बेस पता | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | केवल `selfhost` के लिए: चर्च की B1App साइट का पता | `https://church.example.org` |

B1Checkin केवल Membership और Attendance API मॉड्यूल तथा कंटेंट डिलीवरी URL का उपयोग करता है; हर चरण के लिए उनके पते `src/helpers/EnvironmentHelper.ts` में सेट हैं। टैबलेट पर दर्ज सर्वर पता (`src/helpers/ServerHelper.ts`) चरण को ओवरराइड करता है।

:::info
Expo केवल `EXPO_PUBLIC_` से शुरू होने वाले वेरिएबल ही ऐप बंडल में शामिल करता है। `.env` बदलने के बाद `yarn start --clear` से डेव सर्वर फिर से शुरू करें।
:::

---

## त्वरित संदर्भ: नमूना फ़ाइलों के स्थान

| प्रोजेक्ट | नमूना फ़ाइल |
|---------|-------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
