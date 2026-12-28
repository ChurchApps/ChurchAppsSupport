---
title: "Docker के साथ स्व-होस्टिंग"
description: "अपने Linux सर्वर पर B1Admin, सदस्य पोर्टल और API इंस्टॉल और प्रबंधित करें।"
---

# Docker के साथ स्व-होस्टिंग

B1Admin, सदस्य पोर्टल और API को एक Linux कंप्यूटर पर चलाएँ जिसे आप प्रबंधित करते हैं, जैसे होम सर्वर, ऑफ़िस सर्वर या VPS। इंस्टॉलर Docker, एप्लिकेशन, स्वचालित HTTPS और रात्रि बैकअप सेट करता है। स्टैक SQLite उपयोग करता है और उसके लिए अलग डेटाबेस सर्वर की ज़रूरत नहीं है।

## इंस्टॉल {#install}

सरल इंस्टॉलेशन पथ **Omarchy** और **Ubuntu 24.04** को सपोर्ट करता है। सर्वर पर एक टर्मिनल खोलें और चलाएँ:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

इंस्टॉलर ऑपरेटिंग सिस्टम पहचानता है और Docker तथा ChurchApps सेवाएँ इंस्टॉल करता है। किसी अन्य Linux सिस्टम पर `sudo` के साथ चलाने पर यह **स्वचालित सेटअप Omarchy और Ubuntu को सपोर्ट करता है।** संदेश के साथ रुक जाता है। उन सिस्टमों पर, Compose v2.24.4 या नए वाला Docker Engine स्वयं इंस्टॉल करें और [B1Admin गाइड](https://github.com/ChurchApps/B1Admin/blob/main/README.md) के मैन्युअल चरणों का पालन करें। यह इंस्टॉलेशन `/opt/b1church` में रखता है। डिफ़ॉल्ट रूप से पोर्ट 80 और 443 सभी IPv4 इंटरफ़ेस पर खुले हैं। किन डिवाइसों से सर्वर तक पहुँच हो सकती है यह नियंत्रित करने के लिए अपने फ़ायरवॉल का उपयोग करें।

इंस्टॉलेशन पूरा होने पर यह एक निजी सेटअप लिंक प्रिंट करता है। उस लिंक को उसी कंप्यूटर पर ब्राउज़र में खोलें जहाँ आपने इंस्टॉलर चलाया था, फिर 30 मिनट के भीतर पंजीकरण करें। इस लिंक के माध्यम से बना पहला खाता सर्वर एडमिनिस्ट्रेटर बन जाता है। पूरा लिंक निजी रखें, `#` के बाद की हर चीज़ सहित। यदि पंजीकरण से पहले लिंक समाप्त हो जाए, तो सर्वर पर `sudo b1 setup-link` चलाकर दूसरा बनाएँ।

आप बिना मेल सर्वर कॉन्फ़िगर किए `alex@gmail.com` जैसे ईमेल पते से पंजीकरण कर सकते हैं। यह पता लॉगिन नाम के रूप में उपयोग होता है। आउटगोइंग ईमेल के बिना, पासवर्ड रीसेट ईमेल, निमंत्रण और पता सत्यापन उपलब्ध नहीं होते। ऐप के भीतर की सूचनाएँ फिर भी काम करती हैं। ईमेल डिलीवरी की ज़रूरत हो तो बाद में अपनी SMTP सेवा सेट करें।

इंस्टॉलर को रिलीज़ और Docker images डाउनलोड करने के लिए बाहर जाने वाले इंटरनेट एक्सेस की ज़रूरत है। बाइबल पढ़ने और खोज के लिए ChurchApps API उपयोग होता है। इंस्टॉल करने के लिए API key या खाते की ज़रूरत नहीं है।

### Server Admin पहुँच दें {#grant-server-admin-access}

यदि आपने सामान्य साइन-अप पेज से पंजीकरण किया है, तो चर्च बनाने से आपको सर्वर पहुँच नहीं मिलती। सभी चर्चों में पूरी पहुँच देने के लिए, इच्छित एडमिनिस्ट्रेटर के Profile पृष्ठ पर खाता ID और साइन-इन पता पुष्टि करें। नीचे दिए कमांड में दोनों प्लेसहोल्डर बदलें और एडमिनिस्ट्रेटर से फिर से साइन इन करवाएँ।

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## डोमेन उपयोग करें {#use-a-domain}

आप अपने स्थानीय नेटवर्क पर सर्वर उपयोग करना शुरू कर सकते हैं। इंटरनेट से पहुँच के लिए, इसे एक स्थिर सार्वजनिक IP पता दें, `church.example.org` जैसा DNS **A** रिकॉर्ड बनाएँ जो उस पते की ओर इंगित करे, और अपने राउटर और फ़ायरवॉल के माध्यम से TCP पोर्ट 80 और 443 की अनुमति दें। AAAA रिकॉर्ड तभी जोड़ें जब IPv6 कॉन्फ़िगर और पहुँच योग्य हो। DNS सर्वर की ओर इंगित होने और पोर्ट पहुँच योग्य होने पर बंडल किया गया Caddy सेवा HTTPS प्रमाणपत्र स्वचालित रूप से प्राप्त और नवीनीकृत करती है।

**नई इंस्टॉलेशन के लिए**, उदाहरण डोमेन बदलें और बुनियादी इंस्टॉल कमांड के बजाय यह कमांड उपयोग करें।

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**मौजूदा इंस्टॉलेशन के लिए**, `/opt/b1church/.env` में निम्न प्रविष्टियाँ संपादित करें। फ़ाइल निजी रखें, क्योंकि उसमें गोपनीय जानकारी है।

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

परिवर्तन लागू करने के लिए `/opt/b1church` से `sudo docker compose up -d --no-build` चलाएँ। प्रमाणपत्र जाँचें और किसी अन्य डिवाइस से `https://church.example.org/admin/` पर साइन इन करें।

## पुश सूचनाएँ {#push-notifications}

वेब push सक्षम करने के लिए, सर्वर पर VAPID key pair बनाएँ।

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

दोनों keys Web Push सेटिंग्स में सहेजें और private key गोपनीय रखें। क्लाइंट को मेल खाती public key उपयोग करनी होगी। SMTP, Pexels, YouTube, Vimeo और reCAPTCHA जैसे अन्य एकीकरण वैकल्पिक हैं। credentials दर्ज करते समय HTTPS या localhost उपयोग करें।

## डेटा, बैकअप, और फ़ाइल स्टोरेज {#data-backups-and-file-storage}

इंस्टॉलेशन application data, अपलोड की गई फ़ाइलें, secrets और बैकअप Docker volumes और निजी इंस्टॉलेशन डायरेक्टरी में रखता है। `sudo b1 backup` कमांड डेटाबेस, फ़ाइलों, keys और सेटिंग्स वाला checksum युक्त स्नैपशॉट बनाता है। एक एन्क्रिप्टेड प्रति सर्वर से दूर रखें। बैकअप और पुनर्स्थापन के निर्देशों के लिए [B1Admin गाइड](https://github.com/ChurchApps/B1Admin/blob/main/README.md) देखें।

## सर्वर प्रबंधित करें {#manage-the-server}

अपनी B1Admin साइट पर **Server Admin → Host management** खोलें, ताकि स्थिति जाँच सकें, एकीकरण कॉन्फ़िगर कर सकें, बैकअप शेड्यूल या ले सकें, स्नैपशॉट पुनर्स्थापित कर सकें, और अपग्रेड या रोलबैक कर सकें। रखरखाव के दौरान यदि Admin डिस्कनेक्ट हो जाए, तो फिर से कनेक्ट करें और दोबारा प्रयास से पहले स्थिति जाँचें। स्नैपशॉट के बाद किए गए परिवर्तन रिस्टोर या रोलबैक करने पर हट जाते हैं।

आप सर्वर पर टर्मिनल में भी ये कमांड चला सकते हैं।

| कार्य | कमांड |
| --- | --- |
| स्वास्थ्य, डिस्क स्थान और बैकअप जाँचें | `sudo b1 doctor` |
| संस्करण और चल रही सेवाएँ जाँचें | `sudo b1 status` |
| वर्तमान stable रिलीज़ पर अपग्रेड करें | `sudo b1 update` |
| सेवाएँ रीस्टार्ट करें | `sudo b1 restart` |
| स्थानीय रूप से पासवर्ड रीसेट करें | `sudo b1 reset-password` |
| कोई भी पंजीकरण करने से पहले नया सेटअप लिंक बनाएँ | `sudo b1 setup-link` |
| बैकअप बनाएँ | `sudo b1 backup` |
| नवीनतम स्नैपशॉट पर रोलबैक करें | `sudo b1 rollback` |
| बैकअप पुनर्स्थापित करें | `sudo b1 restore` |
| ChurchApps अनइंस्टॉल करें और अपना डेटा रखें | `sudo b1 uninstall` |

अपग्रेड पहले बैकअप लेता है। डिफ़ॉल्ट रूप से रात्रि बैकअप सर्वर समय के अनुसार रात 3 बजे चलते हैं। उनकी स्थिति `sudo b1 doctor` से जाँचें। दूसरी प्रति के लिए, एन्क्रिप्टेड ड्राइव माउंट करें और root के स्वामित्व वाली, `700` अनुमतियों वाली एक निजी डायरेक्टरी बनाएँ। अपनी डायरेक्टरी का पथ उपयोग करते हुए `sudo b1 backup-target /mnt/backup/churchapps` चलाएँ, फिर `sudo b1 backup`। एन्क्रिप्शन गंतव्य प्रदान करता है।

Uninstall `Continue with uninstall? [y/N]` पूछता है। रद्द करने के लिए Enter दबाएँ, या जारी रखने के लिए `y` या `yes` टाइप करें। यह ChurchApps को रोकता है और उसके containers और system services हटाता है। आपका डेटा, अपलोड की गई फ़ाइलें, सेटिंग्स और बैकअप सुरक्षित रहते हैं।

### नए सर्वर पर पुनर्स्थापित करना {#restore-on-a-new-server}

खाली Docker storage वाले नए सर्वर पर एक विश्वसनीय बैकअप माउंट करें। उदाहरण पथ को स्नैपशॉट डायरेक्टरी से बदलें। केवल भरोसेमंद बैकअप उपयोग करें, क्योंकि उनमें executable फ़ाइलें और credentials होते हैं।

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

कोई भी कस्टम बैकअप शेड्यूल या बाहरी गंतव्य फिर से लागू करें। ट्रैफ़िक नए सर्वर पर ले जाने से पहले साइन-इन और अपलोड की गई फ़ाइलें जाँचें।

## मौजूदा इंस्टॉलेशन {#mysql-installations}

**MySQL इंस्टॉलेशन** के लिए अलग माइग्रेशन की ज़रूरत है। वर्तमान इंस्टॉलर MySQL डेटाबेस परिवर्तित नहीं करता। पुराना डिप्लॉयमेंट, volumes और बैकअप अक्षुण्ण रखें।

`/opt/b1church` में **पूर्व मानक SQLite इंस्टॉलेशन** के लिए, माइग्रेट करने से पहले एक स्वतंत्र बैकअप लें। कस्टम Compose overlays के लिए अलग योजना चाहिए।

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## वैकल्पिक चेक-इन और ट्रांसफ़र साइटें {#optional-clients}

source build में B1Checkin वेब kiosk और B1Transfer import/export टूल भी उसी सर्वर पर अपनी अलग साइटों के रूप में चल सकते हैं। इंस्टॉल कमांड में `--checkin`, `--transfer`, या दोनों जोड़ें। ये विकल्प इंस्टॉल को source build में बदल देते हैं, जिसमें अधिक समय और मेमोरी लगती है (इंस्टॉलर नीचे लगभग 6 GB RAM से कम होने पर चेतावनी देता है), और इन्हें `--version` के साथ नहीं जोड़ा जा सकता।

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| विकल्प | स्थानीय पता | `--domain church.example.org` के साथ |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

प्रत्येक सक्षम subdomain के लिए DNS रिकॉर्ड बनाएँ, जो उसी सर्वर की ओर इंगित करें। इंस्टॉलर समाप्त होने पर हर साइट का पता प्रिंट करता है। B1Admin में **Settings** फिर सक्षम साइटों के **Import/Export** और **B1Checkin** लिंक दिखाता है। हर साइट का अपना साइन-इन होता है; लिंक आपका B1Admin सत्र साथ नहीं ले जाते। सारा डेटा मौजूदा API volumes में रहता है। मौजूदा इंस्टॉलेशन में ये साइटें जोड़ने के लिए, [वैकल्पिक क्लाइंट निर्देश](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md) देखें।

B1Transfer को किसी भी ChurchApps API के विरुद्ध स्वयं build और होस्ट भी किया जा सकता है। देखें [B1Transfer स्वयं होस्ट करें](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md)।

B1 Church Checkin ऐप स्टोर से आने वाला ऐप भी अलग बिल्ड की ज़रूरत के बिना आपके सर्वर का उपयोग कर सकता है। टैबलेट पर अपना API पता दर्ज करें, जैसे `https://church.example.org/api`। देखें [Using Your Own B1 Server](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server)। ऐप से क्रैश रिपोर्ट अब भी ChurchApps को जाती हैं, और अपडेट अब भी ऐप स्टोर और ChurchApps से आते हैं, इसलिए यदि किसी स्टेशन को केवल आपके नेटवर्क से संपर्क करना हो, तो `--checkin` साइट या अपना स्वयं का बिल्ड उपयोग करें।

## Lessons.church API {#lessons-api}

इंस्टॉलर Lessons.church शामिल नहीं करता। अपना LessonsApi चलाने के लिए, [LessonsApi repository](https://github.com/ChurchApps/LessonsApi) से उसकी Docker image build करें और उसे वही `jwt` और `encryption` key फ़ाइलें दें जो आपका ChurchApps API उपयोग करता है, ताकि दोनों पर साइन-इन काम करे। यह अपना SQLite डेटाबेस और अपलोड की गई फ़ाइलें एक स्थायी `/data` volume पर रखता है; पहली बार शुरू होने पर खाली डेटाबेस बनाता है और बाद के शुरू होने पर उसे अपग्रेड करता है। हर डेटाबेस के लिए एक container चलाएँ, बैकअप के लिए volume कॉपी करने से पहले उसे रोकें, और रिवर्स प्रॉक्सी के पीछे होने पर `CONTENT_ROOT` को उसके `/content` पथ के सार्वजनिक HTTPS पते पर सेट करें। image में कोई curriculum या Scripture डेटा नहीं है; तैयार-चलने योग्य वीडियो फ़ाइलें अपलोड करें। कमांड के लिए repository का README देखें।

## स्थानीय स्रोत से build करना {#building-from-source}

विकास बिल्ड के लिए, [B1Admin operator guide](https://github.com/ChurchApps/B1Admin/blob/main/README.md) और [वैकल्पिक क्लाइंट निर्देश](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md) देखें। जो source revisions आप build करते हैं उन्हें रिकॉर्ड करें, ताकि recovery के दौरान images फिर से बना सकें।

## समस्या निवारण

- यदि इंस्टॉलर बताए कि पोर्ट occupied हैं, तो पोर्ट 80 या 443 पर सेवा पहचानने के लिए `sudo ss -ltnp` उपयोग करें।
- यदि HTTPS शुरू नहीं होता, तो पुष्टि करें कि DNS रिकॉर्ड सर्वर की ओर इंगित है और TCP पोर्ट 80 और 443 उस तक पहुँच सकते हैं। `sudo b1 logs caddy` से logs जाँचें।
- `sudo b1 doctor` से सेवा और बैकअप स्थिति जाँचें, और `sudo b1 logs` से हाल के logs देखें।
- यदि अपग्रेड विफल हो, तो `sudo b1 status` देखें। ज़रूरत हो तो `sudo b1 rollback` से नवीनतम स्नैपशॉट पुनर्स्थापित करें।
