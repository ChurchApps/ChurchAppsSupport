---
title: "रिपोर्ट"
description: "B1 Admin में जन्मदिन, उपस्थिति रुझान, दान के कुल योग, और ऑडिट लॉग के लिए अंतर्निहित रिपोर्ट खोजें और चलाएँ, आप जिस अनुभाग में हैं उसके आधार पर।"
---

# रिपोर्ट

<div class="article-intro">

B1 Admin आपके congregation, उपस्थिति और दान के बारे में डेटा निकालने के कई तरीके देता है। रिपोर्टिंग एक एकल Reports पेज के बजाय ऐप के संबंधित अनुभागों में बनी हुई है।

</div>

## प्रशिक्षण वीडियो {#training-video}

<YouTube id="WGhXBPTf_Ac" title="B1 में रिपोर्ट चलाना" next="B1 में Integrations जोड़ना" nextUrl="/docs/b1-admin/integrations" />

## रिपोर्ट कहाँ खोजें {#where-to-find-reports}

### लोग {#people}
- **[जन्मदिन और वर्षगाँठ सूचियाँ](./birthday-report.md)** -- आगामी जन्मदिन या वर्षगाँठों की सूची पाने के लिए **People → Advanced Search** में Birth Month या Anniversary Month से फ़िल्टर करें, या पता के अनुसार **Birthdays by Month** और **Anniversaries by Month** रिपोर्ट चलाएँ (नीचे देखें)।

### उपस्थिति {#attendance}
- **[उपस्थिति रिपोर्ट](./attendance-reports.md)** -- उपस्थिति रुझान और समूह उपस्थिति डेटा **Attendance** अनुभाग में मिलते हैं।
- **[Engagement Report](./engagement-report.md)** -- एक अवधि की तुलना उससे पहले की अवधि से करें: पहली बार आए आगंतुक जो लौट आए, वे लोग जो उपस्थित होना बंद कर चुके हैं, और समूह व स्वयंसेवक भागीदारी। यह **Attendance > All years** के अंतर्गत **Engagement** टैब पर मिलती है।

### दान {#donations}
- **[दान सारांश](./donation-summary.md)** -- दान के कुल योग और फ़ंड विवरण **Donations** अनुभाग में मिलते हैं।

### सेटिंग्स {#settings}
- **[ऑडिट लॉग](./audit-log.md)** -- आपके चर्च प्रबंधन सिस्टम में सभी बदलावों और कार्रवाइयों को ट्रैक करें (**Settings → Audit Log** के अंतर्गत मिलता है)।

## पते के अनुसार रिपोर्ट चलाना

B1 की अंतर्निहित रिपोर्ट **admin.b1.church/reports/`<name>`** पर खुलती हैं। इनकी मेनू में कोई प्रविष्टि नहीं होती, इसलिए जिन्हें आप उपयोग करते हैं उन्हें बुकमार्क कर लें। हर रिपोर्ट पेज पर रिपोर्ट का शीर्षक और विवरण दिखता है, दाईं ओर रिपोर्ट के ड्रॉपडाउन और तारीखों वाला **Filter Report** पैनल, और एक **Run Report** बटन; परिणाम बाईं ओर तालिका या चार्ट के रूप में आते हैं, और जहाँ रिपोर्ट यह देती है वहाँ प्रिंट और **Download Options** भी होते हैं। कोई रिपोर्ट केवल उन लोगों के लिए लोड होती है जिनके पास उसके लिए ज़रूरी अनुमति है।

| पता | रिपोर्ट | फ़िल्टर | आवश्यकता |
|---|---|---|---|
| `/reports/birthdays` | **Birthdays by Month** -- चुने गए महीने में जन्मदिन वाले सभी लोग | **Month**, **Group** | View People |
| `/reports/anniversaries` | **Anniversaries by Month** -- चुने गए महीने में वर्षगाँठ वाले सभी लोग | **Month**, **Group** | View People |
| `/reports/attendanceTrend` | [Attendance Trend](./attendance-reports.md#attendance-trend) -- हर सप्ताह की visits | Campus, Service, Service Time, Group, तारीखें | View Attendance |
| `/reports/headcountTrend` | **Headcount Trend** -- हर सप्ताह के हाथ से दर्ज किए गए [headcount](../attendance/headcount-entry.md) कुल, लाइन चार्ट और तालिका के रूप में | Campus, Service, Service Time, Group | View Attendance |
| `/reports/groupAttendance` | [Group Attendance](./attendance-reports.md#group-attendance) -- हर group session में कौन उपस्थित था | Campus, Service, तारीखें | View Attendance |
| `/reports/dailyGroupAttendance` | [Group attendance by day](./attendance-reports.md#daily-group-attendance) -- एक group की हर दिन की गिनती | Campus, Service, Service Time, Group | View Attendance |
| `/reports/donationSummary` | [Donation Summary](./donation-summary.md) -- fund के अनुसार giving कुल | Fund, तारीखें | View Donation Summaries |
| `/reports/lapsedGivers` | [Lapsed Givers](../donations/donation-reports.md#lapsed-givers) -- जिन लोगों ने एक अवधि में दिया पर उसके बाद नहीं दिया | Period तारीखें | View Donations |

[Engagement Report](./engagement-report.md) की कोई अपनी पता-पंक्ति नहीं है; इसे **Attendance > All years > Engagement** से खोलें। उपस्थिति और दान रिपोर्ट उनके अपने अनुभागों (**Attendance > All years** और **Donations > Summary**) से भी पहुँची जा सकती हैं, और उन्हें चलाने का आम तरीका यही है।

:::info
रिपोर्ट का डेटा लगातार डेटा प्रविष्टि पर निर्भर करता है। सबसे सटीक परिणामों के लिए सुनिश्चित करें कि आपकी टीम [उपस्थिति ट्रैक कर रही है](../attendance/tracking-attendance.md), [दान दर्ज कर रही है](../donations/recording-donations.md), और [लोगों के रिकॉर्ड](../people/adding-people.md) अद्यतन रख रही है।
:::
