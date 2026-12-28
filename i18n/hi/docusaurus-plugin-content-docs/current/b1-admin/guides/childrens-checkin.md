---
title: "मार्गदर्शिका: बच्चों की सेवकाई के लिए चेक-इन सेट करें"
description: "B1 Admin में बच्चों का चेक-इन सेट करें: परिवारों को जोड़ें, आयु-आधारित समूह बनाएं, सेवाएं कॉन्फ़िगर करें, और B1 Checkin कियोस्क के लिए नेम टैग प्रिंट करें।"
---

# बच्चों की सेवकाई के लिए चेक-इन सेट करें

<div class="article-intro">

यह मार्गदर्शिका आपको आपके चर्च में बच्चों का चेक-इन सिस्टम चालू करने के लिए आवश्यक हर चीज़ से गुज़ारती है -- डेटाबेस में परिवार दर्ज करने से लेकर आयु के अनुकूल समूह कॉन्फ़िगर करने और रविवार सुबह नेम टैग प्रिंट करने तक। अंत में, माता-पिता एक कियोस्क टैबलेट पर अपने बच्चों को चेक-इन कर सकेंगे और मेल खाता सुरक्षा टैग प्राप्त कर सकेंगे।

</div>

## प्रशिक्षण वीडियो {#training-video}

<YouTube id="Ep9CBUcJwPI" title="Setting Up Children's Check-In in B1" next="Recording and Tracking Attendance in B1" nextUrl="/docs/b1-admin/attendance/recording-attendance" />

<div class="prereqs">
<h4>शुरू करने से पहले</h4>

- [admin.b1.church](https://admin.b1.church) पर अपना चर्च खाता बनाएं
- सुनिश्चित करें कि आपके पास एडमिन एक्सेस है -- आवश्यकता हो तो [Roles & Permissions](../people/roles-permissions.md) देखें
- वैकल्पिक: यदि आप किसी अन्य सिस्टम से माइग्रेट कर रहे हैं तो परिवारों की CSV फ़ाइल तैयार करें

</div>

## चरण 1: अपने डेटाबेस में परिवार जोड़ें {#step-1-add-families-to-your-database}

चेक-इन काम करने से पहले, सिस्टम को आपके परिवारों के बारे में जानना होगा। हर बच्चे को परिवार (household) सुविधा के माध्यम से माता-पिता से जोड़ना आवश्यक है।

कम से कम एक परिवार जोड़ने के लिए [Adding People](../people/adding-people.md) मार्गदर्शिका का पालन करें। ध्यान रखें कि:

- पहले माता-पिता को जोड़ें
- हर बच्चे को जोड़ें
- [household editor](../people/adding-people.md#managing-households) का उपयोग करके उन्हें एक ही परिवार में जोड़ें

:::tip
यदि आपको कुछ मुट्ठी भर से अधिक परिवार जोड़ने हैं, तो उन्हें एक-एक करके जोड़ने के बजाय [CSV Import](../people/importing-data.md) उपकरण का उपयोग करें। आप मिनटों में अपनी पूरी निर्देशिका आयात कर सकते हैं।
:::

## चरण 2: बच्चों के समूह बनाएं {#step-2-create-childrens-groups}

समूह उन कक्षाओं को परिभाषित करते हैं जिनमें बच्चे चेक-इन करते हैं। आमतौर पर आप हर आयु सीमा के लिए एक समूह चाहेंगे।

[Creating Groups](../groups/creating-groups.md) मार्गदर्शिका का पालन करके ऐसे समूह बनाएं जैसे:

- **Nursery** (आयु 0–2)
- **Preschool** (आयु 3–5)
- **Elementary** (आयु 6–10)

आप नामों और आयु सीमाओं को अपनी सेवकाई की संरचना के अनुसार बदल सकते हैं। फिर हर समूह की सेटिंग खोलें (समूह पेज पर **Edit** पर क्लिक करें) और:

- **Track Attendance** को **Yes** पर सेट करें ताकि समूह में चेक-इन हो सके
- **Print Nametag** चालू करें (और यदि आप पिकअप टैग प्रिंट करते हैं तो **Parent Pickup**)
- वैकल्पिक रूप से **Age & Grade** सीमाएं सेट करें ताकि कियोस्क सही कमरा सुझाए -- देखें [Check-In Safety](../attendance/checkin-safety.md)

## चरण 3: परिसर और सेवाएं कॉन्फ़िगर करें {#step-3-configure-campuses-and-services}

चेक-इन विशिष्ट सेवा समयों से जुड़ा होता है। आपको कम से कम एक परिसर और एक सेवा कॉन्फ़िगर करनी होगी।

[Attendance Setup](../attendance/setup.md) मार्गदर्शिका का पालन करके:

1. **People > Attendance** पर जाएं और **Setup** पर क्लिक करें
2. अपना परिसर जोड़ें (जैसे, "Main Campus")
3. एक सेवा जोड़ें (जैसे, "Sunday Morning")
4. सेवा समय जोड़ें (जैसे, "9:00 AM") और वैकल्पिक रूप से एक [चेक-इन शेड्यूल](../attendance/setup.md#setting-a-check-in-schedule) जोड़ें ताकि चेक-इन हर सेवा से पहले अपने आप खुले और उसके बाद बंद हो
5. हर बच्चों के समूह को सेवा समय से जोड़ें: समूह खोलें, **Edit** पर क्लिक करें, **Add Service Time** में समय चुनें, और प्लस बटन पर क्लिक करें

## चरण 4: चेक-इन ऐप सेट करें {#step-4-set-up-the-check-in-app}

अब एक टैबलेट पर चेक-इन ऐप इंस्टॉल करके सब कुछ जोड़ें।

1. **B1 Checkin ऐप** इंस्टॉल करें -- डाउनलोड लिंक के लिए [Check-In](../attendance/check-in.md) लेख देखें
2. ऐसे खाते से साइन इन करें जिसके पास **Checkin** attendance अनुमति (या **Edit Attendance**) हो -- देखें [Check-In Kiosk Accounts](../settings/roles-permissions.md#check-in-kiosk-accounts)
3. जब ऐप पूछे तो किओस्क का **Admin PIN** सेट करें
4. अपनी सेवा चुनें
5. किओस्क की [Admin Settings](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations) में एक स्टेशन मोड चुनें: लॉबी में परिवार के किओस्क के लिए **Self Check-in**, किसी स्वयंसेवक डेस्क के लिए **Assisted Check-in**, या केवल पिकअप वाले स्टेशन के लिए **Checkout**

विस्तृत सेटअप चरणों के लिए पूरा [Check-In](../attendance/check-in.md) लेख देखें।

:::tip
रविवार सुबह के लिए दो वैकल्पिक बातें: [Label Designer](../attendance/labels.md) में अपने नेम टैग डिज़ाइन करें (यह बच्चे की आयु या ग्रेड, एक स्वयंसेवक बैज, और जिस वयस्क ने उन्हें चेक-इन किया उसका नाम और फ़ोन प्रिंट कर सकता है), और एक [check-in announcement](../attendance/check-in.md#check-in-announcement) सेट करें जिसे परिवार चुनने से पहले कियोस्क पर देखते हैं।
:::

## चरण 5: अपना हार्डवेयर प्राप्त करें {#step-5-get-your-hardware}

आपको कियोस्क के लिए एक टैबलेट और नेम टैग के लिए वैकल्पिक रूप से एक नेटवर्क लेबल प्रिंटर चाहिए।

कम से कम:
- **एक iPad, Android, या Amazon Fire टैबलेट** -- [अनुशंसित टैबलेट](../attendance/check-in.md#recommended-hardware) देखें
- **एक लेबल प्रिंटर जो आपके नेटवर्क से जुड़ता है** — एक Brother QL मॉडल जैसे QL-1110NWB, या एक Zebra नेटवर्क लेबल प्रिंटर। ZPL या TSPL समझने वाले अन्य नेटवर्क लेबल प्रिंटर भी काम करते हैं
- **लेबल** — Brother प्रिंटर के लिए Brother DK-1201 (1.1" x 3.5"), या किसी भी अन्य लेबल प्रिंटर के लिए 1.1" x 3.5" लेबल

:::warning
B1 Checkin ऐप टैबलेट के समान नेटवर्क पर मौजूद केवल प्रिंटरों पर प्रिंट करता है। केवल USB या केवल Bluetooth वाले प्रिंटर काम नहीं करेंगे। देखें [Printer Setup](../../b1-checkin/getting-started/printer-setup.md#supported-printers-and-labels)।
:::

## चरण 6: एक परीक्षण चेक-इन करें {#step-6-run-a-test-check-in}

रविवार सुबह से पहले, एक परीक्षण रन करें:

1. अपने टैबलेट पर B1 Checkin ऐप खोलें
2. अपना परिसर और सही सेवा समय चुनें
3. आपके द्वारा जोड़े गए परिवारों में से एक को खोजें
4. एक बच्चे को चेक-इन करें और जांचें:
   - उपस्थिति B1 Admin में **People > Attendance** के अंतर्गत दिखती है
   - यदि प्रिंटर उपयोग कर रहे हैं, तो नेम टैग सही तरीके से प्रिंट होता है
   - बच्चे का सत्र B1 Admin में **Checked In** समय और **Checked In By** दिखाता है (देखें [Check-In Details](../attendance/recording-attendance.md#check-in-details))
5. एक Assisted Check-in या Checkout स्टेशन पर, बच्चे को चेक आउट करें और पुष्टि करें कि सत्र अब **Checked Out** और **Picked Up By** दिखाता है। देखें [Checking Out](../../b1-checkin/check-in/checking-out.md)।
6. B1 Admin में **People > Attendance** खोलें और **Live Check-in** पर क्लिक करें। सेवा चुनें और पुष्टि करें कि बच्चे की कमरे की गिनती और **Pickup history** टैब सही दिखते हैं। रविवार को आपकी टीम यहीं कमरों पर नज़र रखेगी, माता-पिता को पेज करेगी, और इवैकुएशन सूची प्रिंट करेगी। देखें [Live Check-in](../attendance/live-check-in.md)।

:::tip
लॉन्च से पहले अपने स्वागत दल के स्वयंसेवकों को चेक-इन प्रक्रिया का प्रशिक्षण दें। आमतौर पर एक त्वरित 5 मिनट का वॉकथ्रू ही काफ़ी होता है।
:::

## आप तैयार हैं! {#youre-done}

आपकी बच्चों की सेवकाई का चेक-इन तैयार है। माता-पिता अपने परिवार को खोज सकते हैं, अपने बच्चों को चुन सकते हैं, और कियोस्क पर चेक-इन कर सकते हैं। उपस्थिति B1 Admin में स्वतः दर्ज होती है।

## संबंधित लेख {#related-articles}

- [Adding People](../people/adding-people.md) — आगंतुक परिवारों को जोड़ते रहें
- [Creating Groups](../groups/creating-groups.md) — अपने बच्चों के समूह प्रबंधित करें
- [Attendance Setup](../attendance/setup.md) — परिसर और सेवाएं कॉन्फ़िगर करें
- [Check-In](../attendance/check-in.md) — विस्तृत चेक-इन ऐप सेटअप और हार्डवेयर
- [Live Check-in](../attendance/live-check-in.md) — सेवा के दौरान कमरों और पिकअप की निगरानी करें
- [Tracking Attendance](../attendance/tracking-attendance.md) — चेक-इन रिपोर्ट देखें
