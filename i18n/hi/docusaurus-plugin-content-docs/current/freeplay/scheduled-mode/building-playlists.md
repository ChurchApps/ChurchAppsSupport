---
title: "Providers जोड़ना और Playlists बनाना"
description: "FreePlay Admin में जुड़े कंटेंट प्रोवाइडर सेट करें, फिर शेड्यूल्ड TV स्क्रीन के लिए प्लेलिस्ट बनाएँ, व्यवस्थित करें और पूर्वावलोकन करें।"
---

# Providers जोड़ना और Playlists बनाना

<div class="article-intro">

Playlist छवियों और videos का एक loop है जिसे आप calendar पर रखते हैं। FreePlay Admin में आप अपने content providers को पूरे चर्च के लिए एक बार जोड़ते हैं। फिर उन providers से files चुनकर playlists बनाते हैं।

</div>

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- [admin.freeplay.church](https://admin.freeplay.church) पर FreePlay Admin में sign in करें
- उस किसी भी provider account का login रखें जिसे आप जोड़ना चाहते हैं, जैसे Dropbox या OneDrive

</div>

## Providers जोड़ना {#connecting-providers}

**Providers** पेज आपके content sources को दो section में सूचीबद्ध करता है:

- **Connected** - Providers जिन्हें आप अभी उपयोग कर सकते हैं। Public providers जिन्हें sign-in की ज़रूरत नहीं, जैसे Lessons.church और Bible Project, हमेशा यहां **Public · no sign-in needed** के रूप में दिखते हैं। Linked accounts पर **Account linked** और link कब expire होगा, यह दिखता है।
- **Available** - Providers जिन्हें उपयोग करने से पहले आपको sign in करना होगा।

किसी provider को जोड़ने के लिए:

1. **Providers** पर जाएं।
2. **Available** के अंतर्गत provider खोजें और **Connect** पर click करें।
3. उस provider के साथ अपने account में sign in करें:
   - **Dropbox**, **Google Drive**, **OneDrive**, और **GO! Curriculum** एक sign-in popup खोलते हैं। पंक्ति यह बताती है, जैसे **Sign in with Google · opens a popup**। यदि कुछ नहीं दिखता, तो admin.freeplay.church के लिए popups की अनुमति दें। Popup बंद करने से sign-in रद्द हो जाता है।
   - **SignPresenter** और **B1.Church** एक link और एक code दिखाते हैं। Link पर जाएं, code दर्ज करें (उसके बगल में copy बटन है), और access को approve करें। Dialog **Waiting for you to authorize...** कहता है और जब आप पूरा कर लेंगे तो अपने आप अपडेट हो जाता है।
4. जब आप **Account linked successfully!** देखें, तो provider **Connected** में चला जाता है।

Connected providers के अधिकतम तीन actions होते हैं:

- **Browse** - Dialog में provider के folders देखें, वही दृश्य जो playlist items जोड़ते समय मिलता है
- **Refresh** - Provider का sign-in नवीनीकरण करें। केवल linked accounts के लिए दिखता है
- **Unlink** - Account को तुरंत disconnect करें, बिना पुष्टि के। जिन playlists में उसकी files हैं वे वैसी ही रहती हैं, लेकिन उसे फिर से connect करने तक screens उन files को नहीं ला सकतीं

Public providers में केवल **Browse** होता है, क्योंकि sign in करने को कुछ नहीं है।

:::info
FreePlay Admin में provider connections पूरे चर्च के होते हैं, किसी एक व्यक्ति या एक TV के नहीं। Scheduled screens अपनी files इन connections के माध्यम से पाती हैं, इसलिए आपको हर TV पर हर provider में अलग से sign in करने की ज़रूरत नहीं है।
:::

**FreeShow** को **On your church network · each TV finds it itself** के रूप में सूचीबद्ध किया गया है। FreePlay Admin में इसके लिए कुछ connect करने को नहीं है।

### कस्टम Providers {#custom-providers}

यदि आपका चर्च अपनी मीडिया लाइब्रेरी एक provider फ़ाइल (एक `https://` पते पर `.json` फ़ाइल) के रूप में प्रकाशित करता है, तो उसे **Providers** पेज के सबसे नीचे **Custom** अनुभाग में जोड़ें। कस्टम provider जोड़ने, रीलोड करने, या हटाने के लिए आपको **Edit Church Settings** अनुमति चाहिए।

1. **Add custom provider** पर क्लिक करें।
2. फ़ाइल का पता **Provider JSON URL** में चिपकाएँ और **Add provider** पर क्लिक करें। FreePlay Admin पहले फ़ाइल लोड करके जाँचता है, और यदि न कर सके तो बताता है। **How to make one** लिंक [कस्टम provider गाइड](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) खोलता है।
3. Provider provider सूचियों में **Custom** टैग के साथ दिखता है। उसे किसी भी दूसरे provider की तरह कनेक्ट करें। जिसे sign in की ज़रूरत न हो, वह तुरंत browse करने के लिए तैयार है।

**Custom** अनुभाग में हर कस्टम provider अपना नाम और पता दिखाता है। फ़ाइल बदलने के बाद बदलाव पाने के लिए **Reload** करें, और **Remove** पुष्टि के बाद उसे हटाता है। जिन स्क्रीन को उसके किसी फ़ोल्डर पर सेट किया गया है, वे उनसे फ़ाइलें लोड करना बंद कर देती हैं। **Couldn't reach this URL · the last saved copy is in use** का अर्थ है कि FreePlay Admin के पिछली बार कोशिश करने पर फ़ाइल लोड नहीं हो सकी।

यह सूची B1 Admin के साथ साझा है: यहां जोड़ा गया कस्टम provider B1 Admin की Content Providers सेटिंग्स में भी दिखता है, और वहां जोड़ा गया यहां। देखें [Adding a Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider)।

## Playlists पेज

**Playlists** पेज हर playlist को एक table में उसके **Name**, **Items** की संख्या, कुल **Duration**, **Used by** (किसी group के लिए **Default loop · Lobby**, **2 schedules**, या **Not scheduled**), और अंतिम **Updated** समय के साथ सूचीबद्ध करता है। सूची को फ़िल्टर करने के लिए **Search playlists** का उपयोग करें। हर पंक्ति में ये actions होते हैं:

- **Present** - Playlist को आपके browser में full screen चलाएं। केवल तभी दिखता है जब playlist में items हों
- **Edit** - Playlist editor खोलें। नाम पर click करने से भी यही होता है
- **Duplicate** - "(copy)" नाम से एक प्रति बनाएं और उसे खोलें

## Playlist बनाना

1. **Playlists** पर जाएं और **Add playlist** पर click करें।
2. एक **Name** दर्ज करें, उदाहरण के लिए "Welcome loop"।
3. **Add playlist** पर click करें। Playlist editor खुलता है।

## Items जोड़ना

Playlist editor बाईं ओर आपके playlist के **Items** और दाईं ओर **Add from provider** दिखाता है।

1. दाईं ओर एक provider tab चुनें। केवल connected providers सूचीबद्ध होते हैं। किसी और source को जोड़ने के लिए **Connect another** पर click करें, जो **Providers** पेज खोलता है।
2. Folders में जाने के लिए उन पर click करें। वापस ऊपर जाने के लिए breadcrumb trail का उपयोग करें। खाली folder पर **Nothing in this folder.** लिखा होता है।
3. Playlist के अंत में जोड़ने के लिए किसी file पर click करें। हर file card पर **Image**, **Video**, या **Audio** लिखा होता है, और provider अवधि बताए तो वह भी। Playlist में पहले से मौजूद files पर चेक का निशान होता है।
4. वर्तमान folder में सब कुछ एक साथ जोड़ने के लिए **Add all** पर click करें। बटन दिखाता है कि कितनी files अभी playlist में नहीं हैं, जैसे **Add all (6)**।
5. Editor के ऊपर **Save** पर click करें। वहां का सारांश **Items · 8 · 2:30** लिखता है।

:::warning
**Save** पर click करने तक बदलाव सहेजे नहीं जाते। बिना सहेजे निकलने के लिए **Cancel** पर click करें।
:::

## Items को व्यवस्थित करना

बाईं ओर **Items** सूची में:

- **Reorder** - किसी item को बाईं ओर के handle से खींचें
- **Image timing** - छवियां डिफ़ॉल्ट रूप से 10 सेकंड दिखती हैं। किसी छवि के आगे सेकंड की संख्या बदलें (न्यूनतम 1 सेकंड)
- **Videos** - Videos **Plays to end** दिखाते हैं और अपनी पूरी लंबाई तक चलते हैं, और provider अवधि बताए तो उसके बाद लंबाई दिखती है
- **Remove** - किसी item को playlist से हटाएं

हर item अपना thumbnail, शीर्षक, और कहां से आया है, दिखाता है, जैसे **Dropbox · Lobby / welcome.jpg**। ऊपर का सारांश items की संख्या और playlist की कुल लंबाई दिखाता है, जिसमें जहां provider अवधि बताए वहां हर video की लंबाई गिनी जाती है।

## नाम बदलना, Duplicate करना और Delete करना

Editor के बाईं ओर का panel पहले तीन thumbnails का एक ढेर, items की संख्या और कुल लंबाई, और दिखाता है कि playlist कहां उपयोग हो रही है: हर उस group के लिए एक **Default loop · Lobby** pill जो उसे loop करता है, और **Used by 2 schedules** या **Not on a schedule yet**, साथ में आखिरी बार सहेजने का समय। इसमें ये actions भी हैं:

- **Present** - Playlist को अपने browser में चलाएं। Playlist खाली होने पर यह बंद रहता है
- **Rename** - Playlist का नाम बदलें। नया नाम तुरंत सहेजा जाता है
- **Duplicate** - अलग से edit करने के लिए एक प्रति बनाएं
- **Delete** - पुष्टि के बाद playlist हटाएं। जो schedules इसे चलाते हैं, वे group के default loop पर वापस चले जाते हैं

## Browser में Playlist Present करना

Playlist को अपने browser में full screen चलाने के लिए **Present** पर click करें। यह playlist का पूर्वावलोकन करने, या किसी projector से जुड़े laptop से उसे चलाने के लिए उपयोगी है। Playlist loop करती है। Controls bar दिखाने के लिए माउस हिलाएं, जो उदाहरण के लिए **Welcome loop · 2 of 8 — Welcome.jpg** के साथ **Next:** और एक progress bar दिखाता है, और कुछ सेकंड बाद फिर छिप जाता है। ये keys उपयोग करें:

| Key | Action |
|---|---|
| **Space** | Pause या resume |
| **←** / **→** | पिछला या अगला item |
| **F** | Fullscreen चालू/बंद करें |
| **Esc** | बाहर निकलें |

## संबंधित लेख

- **[Calendar का Scheduling](./scheduling-the-calendar.md)** - अपनी playlist को screen group के calendar पर रखें
- **[Screens और Groups का प्रबंधन](./managing-screens.md)** - किसी playlist को group का default loop बनाएं
- **[Content Providers](../content-providers/index.md)** - वे providers जिन्हें आप सीधे TV पर जोड़ सकते हैं
