---
title: "कस्टमाइज़ेशन"
description: "B1 Admin कस्टमाइज़ेशन पैक लिखें: एक JSON फ़ाइल जो किसी भी ChurchApps ऑब्जेक्ट में कस्टम फ़ील्ड जोड़ती है और उन्हें स्क्रीन, फ़ॉर्म और तालिकाओं पर रखती है।"
---

# कस्टमाइज़ेशन

<YouTube id="F22CIuyo8zg" title="B1 में अपनी Customizations बनाना" />

चर्च का कस्टमाइज़ेशन **एक JSON फ़ाइल** (एक "पैक") होता है। उस एक फ़ाइल में आप यह परिभाषित करते हैं:

1. किसी भी ChurchApps ऑब्जेक्ट (लोग, समूह, फ़ंड, दान, अभियान, इवेंट और अन्य) पर **कस्टम फ़ील्ड**, जो `objects.<objectType>.fields` के अंतर्गत होते हैं।
2. **हर वह जगह** जहाँ ये फ़ील्ड दिखते हैं: रिकॉर्ड स्क्रीन पर बैज, विवरण और कार्ड, संपादन फ़ॉर्म में इनपुट, इनलाइन फ़ॉर्म और पॉप-अप डायलॉग, तालिका के कॉलम, और ऐसे बटन जो लिंक खोलते हैं या मान कॉपी करते हैं।

पैक लिखने में न कोई कोड लगता है, न डिप्लॉय करना पड़ता है और न ऐप अपडेट करना पड़ता है। आप **Settings → Customizations** में JSON चिपकाकर या अपलोड करके पैक लागू करते हैं (या कोई स्टार्टर पैक लोड करके उसे संपादित कर सकते हैं)। B1Admin `@churchapps/customizations` से पैक की जाँच करता है और जब तक हर त्रुटि ठीक नहीं होती, उसे प्रकाशित नहीं होने देता। हर त्रुटि का सटीक JSON पथ भी दिखाया जाता है। पैक चर्च के डेटाबेस में संस्करण इतिहास के साथ सहेजे जाते हैं, और एक क्लिक में पिछले संस्करण पर वापस लौटा जा सकता है।

कस्टमाइज़ेशन अनुभाग ने पुराने **Custom Fields** अनुभाग की जगह ले ली है, और हर चर्च के मौजूदा व्यक्ति-फ़ील्ड **Custom Person Fields** (`legacy-person-fields`) नाम के एक पैक में स्थानांतरित कर दिए गए थे। इसी अनुभाग में **Titles** सूची भी रहती है। दोनों के बारे में जानकारी के लिए [Custom Fields](./custom-fields.md) देखें।

> ### मुख्य नियम: JSON में परिभाषित फ़ील्ड अपने आप कहीं नहीं दिखते
>
> `objects.<entity>.fields` में कोई फ़ील्ड घोषित करने से केवल उसके लिए स्टोरेज बनता है। उसे जब तक आप कहीं रखते नहीं, कुछ नहीं दिखता। हर फ़ील्ड को स्पष्ट रूप से वहाँ रखें जहाँ आप उसे देखना या संपादित करना चाहते हैं:
>
> | यह करने के लिए... | फ़ील्ड को यहाँ रखें... |
> |---|---|
> | रिकॉर्ड पर दिखाना | किसी ओवरव्यू स्क्रीन स्लॉट में, जैसे `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | रिकॉर्ड के साथ संपादित करना | किसी एडिट स्क्रीन स्लॉट में: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | रिकॉर्ड पेज पर ही संपादित करना | कार्ड के अंदर एक `form` ब्लॉक, एक `inlineEdit` ब्लॉक, या ऐसा `openModal` एक्शन जिसमें फ़ॉर्म हो |
> | सूची में दिखाना | `tables.<tableId>` में एक कॉलम, जैसे `people.directory`, `funds.list`, `groups.list` |
> | किसी लिंक या बटन में उपयोग करना | किसी `action` (`openUrl`, `copyToClipboard`, `navigate`) में `{custom.<key>}` टेम्प्लेट |
>
> जो फ़ील्ड आप घोषित करते हैं पर कहीं रखते नहीं, वह सुरक्षित रहता है पर दिखता नहीं। यह जानबूझकर किया गया है, ताकि आप तय कर सकें कि हर स्क्रीन पर क्या दिखे।

यह गाइड स्वयं-पूर्ण है: [नियम](#rules), [तीन पूर्ण उदाहरण](#example-1-background-checks) जिन्हें आप सीधे कॉपी कर सकते हैं, और हर स्क्रीन, स्लॉट, तालिका, ब्लॉक, इनपुट, एक्शन, आइकन और फ़ंक्शन का पूरा [संदर्भ](#top-level-manifest-customizationmanifest)। एडिटर में ऑटोकम्प्लीट के लिए JSON Schema `@churchapps/customizations/schema/customization.v1.schema.json` पर प्रकाशित है।

---

## पैक कैसे लिखें

1. **एक id और नाम चुनें।** `id` एक स्थायी स्लग है (`grace-child-safety`)। `name` वह है जो एडमिन देखते हैं।
2. **अपने फ़ील्ड घोषित करें** `objects.<objectType>.fields` के अंतर्गत। हर फ़ील्ड का एक स्थायी `key` (`bg_check_status`), `label` और `type` होता है।
3. **हर फ़ील्ड को रखें।** हर फ़ील्ड के लिए तय करें कि वह कहाँ **संपादित** होगा (एडिट स्क्रीन स्लॉट या इनलाइन `form` में) और कहाँ **दिखेगा** (बैज, विवरण, कार्ड, तालिका कॉलम)। ऊपर की तालिका देखें।
4. **जाँचें।** JSON को **Settings → Customizations → Add Pack** में चिपकाएँ। टाइप करते समय त्रुटियाँ और चेतावनियाँ अपने JSON पथ के साथ दिखती हैं। आप यह कमांड भी चला सकते हैं: `npx churchapps-customizations validate my-pack.json --strict`।
5. **प्रकाशित करें**, फिर जाँचने के लिए कोई रिकॉर्ड खोलें। कभी भी संपादित करके फिर से प्रकाशित कर सकते हैं; हर संस्करण सुरक्षित रहता है, और **History** में एक क्लिक से वापस लौटा जा सकता है। यदि कोई पैक किसी स्क्रीन को खराब कर दे, तो Settings → Customizations में **Safe Mode** चालू करें ताकि आपके ब्राउज़र में हर पैक रुक जाए।

शून्य से खाली फ़ाइल के बजाय नीचे दिए किसी उदाहरण से या बिल्ट-इन स्टार्टर पैक से (एडिटर में **Load starter pack**) शुरू करें।

### AI सहायक का उपयोग

चूँकि पैक एक सख्त, पूरी तरह दस्तावेज़ीकृत स्कीमा का पालन करते हैं, इसलिए AI सहायक आपके लिए एक पैक लिख या अपडेट कर सकता है। उसे यह पेज दें (इसका टेक्स्ट कॉपी करके, या यदि सहायक वेब ब्राउज़ कर सकता है तो इसका पता देकर) और सादे शब्दों में बताएँ कि आपको क्या चाहिए, उदाहरण के लिए: *"इस गाइड का उपयोग करते हुए एक B1Admin कस्टमाइज़ेशन पैक लिखें जो लोगों में एक T-shirt size फ़ील्ड जोड़े, हमें उसे person edit form पर संपादित करने दे, और people directory में उसे एक कॉलम के रूप में दिखाए।" किसी मौजूदा पैक में बदलाव करना हो तो Settings → Customizations में **Download .json** से फ़ाइल लेकर सहायक को वह फ़ाइल भी दें।

सहायक का उत्तर एडिटर में चिपकाएँ। B1Admin उसे किसी भी दूसरे पैक की तरह जाँचेगा, इसलिए यदि सहायक से कोई गलती हुई हो तो आपको ठीक करने के लिए सटीक पथ दिखेगा (या आप त्रुटियाँ सहायक को वापस बता सकते हैं)। यदि उसने जो फ़ील्ड घोषित किया वह कहीं न दिखे, तो उसे मुख्य नियम याद दिलाएँ।

---

## उदाहरण 1: बैकग्राउंड चेक {#example-1-background-checks}

व्यक्ति के बैकग्राउंड चेक की स्थिति, तिथि और आवेदन आईडी के लिए व्यक्ति फ़ील्ड। व्यक्ति रिकॉर्ड पर एक स्थिति बैज, एक बटन जो Protect My Ministry में चेक खोलता है, एक **Child Safety** कार्ड जिसमें मान अपडेट करने के लिए इनलाइन फ़ॉर्म है, और लोग डायरेक्टरी में एक **BG Check** कॉलम।

```json
{
  "engine": 1,
  "id": "grace-background-checks",
  "name": "Background Checks",
  "description": "Track each person's background check, show its status, and link to Protect My Ministry.",
  "version": "1.0.0",
  "allowedHosts": ["app.protectmyministry.com"],
  "objects": {
    "person": {
      "fields": [
        {
          "key": "bg_check_status",
          "label": "Background Check",
          "type": "select",
          "choices": [
            { "value": "Not Started", "color": "default" },
            { "value": "Pending", "color": "warning" },
            { "value": "Cleared", "color": "success" },
            { "value": "Expired", "color": "error" }
          ]
        },
        { "key": "bg_check_date", "label": "Background Check Date", "type": "date", "helperText": "Date the most recent check cleared" },
        { "key": "pmm_applicant_id", "label": "PMM Applicant ID", "type": "text", "validation": { "maxLength": 50 } }
      ]
    }
  },
  "screens": {
    "person.overview": {
      "sections": { "order": ["attendance", "giving", "groups", "custom:safety"] },
      "slots": {
        "identity.badges": [
          {
            "type": "badge",
            "bind": "custom.bg_check_status",
            "showIf": "isNotEmpty(custom.bg_check_status)",
            "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" }
          }
        ],
        "identity.actions": [
          {
            "type": "action",
            "label": "View Background Check",
            "icon": "VerifiedUser",
            "variant": "outlined",
            "action": "openUrl",
            "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
            "target": "_blank",
            "showIf": "isNotEmpty(custom.pmm_applicant_id)"
          }
        ],
        "summary.top": [
          {
            "type": "alert",
            "severity": "error",
            "title": "Background Check Expired",
            "text": "{person.name.first} shouldn't serve with children until a new check clears.",
            "showIf": "custom.bg_check_status == 'Expired'"
          }
        ],
        "summary.sections": [
          {
            "id": "safety",
            "type": "card",
            "title": "Child Safety",
            "icon": "Shield",
            "children": [
              {
                "type": "form",
                "submitLabel": "Update Screening",
                "permissions": ["MembershipApi.People.Edit"],
                "fields": [
                  { "bind": "custom.bg_check_status", "input": "select", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.bg_check_date", "input": "date", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.pmm_applicant_id", "input": "text", "grid": { "xs": 12, "sm": 4 } }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "people.directory": {
      "mode": "patch",
      "columns": [
        {
          "id": "bgStatus",
          "label": "BG Check",
          "bind": "custom.bg_check_status",
          "display": "badge",
          "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" },
          "after": "membershipStatus",
          "sortable": true
        },
        { "id": "bgDate", "label": "BG Check Date", "bind": "custom.bg_check_date", "display": "date", "after": "bgStatus", "defaultVisible": false }
      ]
    }
  }
}
```

हर फ़ील्ड कहाँ रहता है:

| फ़ील्ड | कहाँ संपादित होता है | कहाँ दिखता है |
|---|---|---|
| `bg_check_status` | Child Safety कार्ड का फ़ॉर्म | पहचान बैज, समाप्ति अलर्ट, **BG Check** कॉलम |
| `bg_check_date` | Child Safety कार्ड का फ़ॉर्म | **BG Check Date** कॉलम (डिफ़ॉल्ट रूप से बंद; उपयोगकर्ता कॉलम पिकर में इसे चालू करते हैं) |
| `pmm_applicant_id` | Child Safety कार्ड का फ़ॉर्म | **View Background Check** बटन का लिंक |

## उदाहरण 2: फ़ंड GL खाता कोड

एक जनरल-लेजर कोड, एक विभाग और एक प्रतिबंधित-फ़ंड चिह्न के लिए फ़ंड फ़ील्ड। फ़ंड एडिट फ़ॉर्म पर इनपुट, फ़ंड पेज पर विवरण ग्रिड और बैज, एक **Copy GL Code** बटन, और फ़ंड सूची में तीन कॉलम।

```json
{
  "engine": 1,
  "id": "grace-gl-codes",
  "name": "Fund GL Account Codes",
  "description": "Map each fund to a general-ledger account code and department, and flag restricted funds.",
  "version": "1.0.0",
  "objects": {
    "fund": {
      "fields": [
        {
          "key": "gl_account_code",
          "label": "GL Account Code",
          "type": "text",
          "placeholder": "4010-100",
          "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use the format 4010-100" }
        },
        { "key": "department", "label": "Department", "type": "select", "choices": ["General", "Missions", "Youth", "Children", "Facilities"] },
        { "key": "restricted_fund", "label": "Restricted Fund", "type": "boolean", "defaultValue": false, "helperText": "Donor-restricted gifts" }
      ]
    }
  },
  "screens": {
    "fund.edit": {
      "slots": {
        "fields.extra": [
          { "input": "heading", "text": "Accounting" },
          { "bind": "custom.gl_account_code", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.department", "input": "select", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.restricted_fund", "input": "switch", "grid": { "xs": 12 } }
        ]
      }
    },
    "fund.overview": {
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Restricted'", "showIf": "custom.restricted_fund == true", "defaultColor": "warning" },
          { "type": "badge", "bind": "custom.department", "showIf": "isNotEmpty(custom.department)", "defaultColor": "info" }
        ],
        "header.actions": [
          {
            "type": "action",
            "label": "Copy GL Code",
            "icon": "ContentCopy",
            "variant": "text",
            "action": "copyToClipboard",
            "text": "{custom.gl_account_code}",
            "showIf": "isNotEmpty(custom.gl_account_code)"
          }
        ],
        "overview.details": [
          {
            "type": "keyValueGrid",
            "columns": 3,
            "items": [
              { "type": "text", "label": "GL Account Code", "bind": "custom.gl_account_code", "variant": "monospace", "emptyText": "Not set" },
              { "type": "text", "label": "Department", "bind": "custom.department", "emptyText": "Not set" },
              { "type": "boolean", "label": "Restricted", "bind": "custom.restricted_fund", "trueLabel": "Restricted", "falseLabel": "Unrestricted" }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "funds.list": {
      "mode": "patch",
      "columns": [
        { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
        { "id": "department", "label": "Department", "bind": "custom.department", "display": "badge", "defaultColor": "info", "after": "glCode", "sortable": true },
        { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "trueLabel": "Restricted", "falseLabel": "", "after": "department", "align": "center" }
      ],
      "defaultSort": { "column": "name", "direction": "asc" }
    }
  }
}
```

## उदाहरण 3: छोटे समूह का विवरण

समूह फ़ील्ड एक मीटिंग कक्ष, बाल-देखभाल और पाठ्यक्रम लिंक के लिए। समूह एडिट फ़ॉर्म पर इनपुट, समूह पेज पर एक बैज और एक **Group Details** कार्ड (सदस्यों की सूची से पहले), और समूह सूची में एक **Room** कॉलम।

```json
{
  "engine": 1,
  "id": "grace-small-groups",
  "name": "Small Group Details",
  "description": "Record each small group's room, childcare and curriculum.",
  "version": "1.0.0",
  "objects": {
    "group": {
      "fields": [
        { "key": "room", "label": "Meeting Room", "type": "text", "validation": { "maxLength": 40 } },
        { "key": "childcare_provided", "label": "Childcare Provided", "type": "boolean", "defaultValue": false },
        { "key": "curriculum_url", "label": "Curriculum Link", "type": "url", "placeholder": "https://" }
      ]
    }
  },
  "screens": {
    "group.edit": {
      "slots": {
        "fields.extra": [
          { "bind": "custom.room", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.childcare_provided", "input": "switch", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.curriculum_url", "input": "url", "grid": { "xs": 12 } }
        ]
      }
    },
    "group.overview": {
      "sections": { "order": ["custom:group-details", "members"] },
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Childcare'", "showIf": "custom.childcare_provided == true", "defaultColor": "success" }
        ],
        "overview.sections": [
          {
            "id": "group-details",
            "type": "card",
            "title": "Group Details",
            "icon": "MenuBook",
            "children": [
              {
                "type": "keyValueGrid",
                "columns": 3,
                "items": [
                  { "type": "text", "label": "Room", "bind": "custom.room", "emptyText": "Not set" },
                  { "type": "boolean", "label": "Childcare", "bind": "custom.childcare_provided", "trueLabel": "Provided", "falseLabel": "Not provided" },
                  { "type": "link", "label": "Curriculum", "bind": "custom.curriculum_url", "target": "_blank", "emptyText": "None linked" }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "groups.list": {
      "mode": "patch",
      "columns": [
        { "id": "room", "label": "Room", "bind": "custom.room", "after": "name", "sortable": true }
      ]
    }
  }
}
```

### बिल्ट-इन स्टार्टर पैक

`STARTER_PACKS` में बारह पूर्ण पैक शामिल हैं। हर एक में शून्य त्रुटियाँ और शून्य चेतावनियाँ हैं, और हर एक अपने घोषित हर फ़ील्ड को रखता है। एडिटर में **Load starter pack** से कोई पैक लोड करके उसे पढ़ सकते हैं या अपने अनुसार ढाल सकते हैं:

| पैक id | यह क्या करता है |
|---|---|
| `background-checks` | व्यक्ति फ़ील्ड `bg_check_status`, `bg_check_date` और `pmm_applicant_id`। एक स्थिति बैज, शर्त-आधारित **View** और **Order Background Check** बटन, 700 दिन बाद नवीनीकरण अलर्ट, एक इनलाइन **Child Safety & Screening** फ़ॉर्म कार्ड, और लोग डायरेक्टरी में एक **BG Check** कॉलम जोड़ता है। |
| `accounting-gl-codes` | फ़ंड फ़ील्ड `gl_account_code`, `restricted_fund` और `department`। फ़ंड एडिट फ़ॉर्म पर इनपुट, फ़ंड पेज पर बैज और विवरण, और फ़ंड सूची में कॉलम जोड़ता है। |
| `small-group-details` | समूह फ़ील्ड `childcare_provided`, `curriculum_url` और `meeting_notes`। समूह एडिट फ़ॉर्म पर इनपुट, एक बैज, एक लिंक कॉपी करने का बटन और समूह पेज पर विवरण कार्ड, और समूह सूची में कॉलम जोड़ता है। |
| `pastoral-care` | व्यक्ति फ़ील्ड `baptism_date`, `salvation_date`, `care_priority` और `pastoral_shepherd`। व्यक्ति एडिट फ़ॉर्म पर इनपुट, एक देखभाल-प्राथमिकता बैज और व्यक्ति पेज पर **Pastoral Care** कार्ड जोड़ता है। |
| `kids-medical` | व्यक्ति फ़ील्ड `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` और `emergency_contact_phone`। व्यक्ति एडिट फ़ॉर्म पर इनपुट, एक **Allergies** बैज और अलर्ट, एक **Call Emergency Contact** बटन, एक **Medical & Emergency** कार्ड, और लोग डायरेक्टरी में एलर्जी और आपातकालीन फ़ोन कॉलम जोड़ता है। |
| `guest-follow-up` | व्यक्ति फ़ील्ड `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` और `next_steps`। व्यक्ति जोड़ने और एडिट फ़ॉर्म पर इनपुट, एक **Follow Up** मेनू (कॉल, ईमेल, और एक **Log Follow-Up** डायलॉग), एक रिमाइंडर अलर्ट, एक **Guest Follow-Up** कार्ड, और लोग डायरेक्टरी में पहली-विज़िट और फ़ॉलो-अप कॉलम जोड़ता है। |
| `volunteer-onboarding` | व्यक्ति फ़ील्ड `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` और `volunteer_agreement_signed`। व्यक्ति एडिट फ़ॉर्म पर इनपुट, एक ऑनबोर्डिंग प्रगति कार्ड, त्वरित-संपादन फ़ॉर्म वाला एक **Volunteer Profile** कस्टम व्यू, और लोग डायरेक्टरी में कौशल और शर्ट-आकार कॉलम जोड़ता है। |
| `membership-leadership` | व्यक्ति फ़ील्ड `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` और `leadership_term_end`। नाम के उपसर्ग का लेबल बदलकर **Title** करता है, व्यक्ति एडिट फ़ॉर्म पर इनपुट, एक भूमिका बैज, कार्यकाल समाप्ति अलर्ट, एक **Membership & Leadership** कार्ड, और लोग डायरेक्टरी में सदस्यता-तिथि और भूमिका कॉलम जोड़ता है। |
| `giving-statements` | व्यक्ति फ़ील्ड `statement_delivery`, `statement_email` और `statement_addressee`, और दान फ़ील्ड `in_kind_item` और `receipt_requested`। व्यक्ति और दान एडिट फ़ॉर्म पर इनपुट, व्यक्ति के दान पेज पर विवरण-वरीयताएँ और दाता-नंबर एक्शन, और लोग डायरेक्टरी, बैच दान और व्यक्ति दान तालिकाओं में कॉलम जोड़ता है। |
| `batch-deposits` | दान बैच फ़ील्ड `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` और `reconciled`। एक **Record Count & Deposit** डायलॉग, बैच पेज पर गिनती/दर्ज/अंतर आँकड़े और बेमेल अलर्ट, बैच सूची में जमा कॉलम, और डैशबोर्ड पर Giving के बाद क्रमबद्ध एक **Offering Counting Checklist** कार्ड जोड़ता है। |
| `service-plan-production` | प्लान फ़ील्ड `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` और `production_notes`। सेवा प्लान पर बैज, एक **Production Details** डायलॉग, इनलाइन संपादन वाला एक **Sermon** कार्ड और एक **Production Notes** कार्ड, और प्लान सूची में उपदेश कॉलम जोड़ता है। |
| `task-event-tracking` | टास्क फ़ील्ड `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` और `estimated_hours`, और इवेंट फ़ील्ड `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` और `room_condition_notes`। टास्क इनपुट, प्राथमिकता बैज, टास्क सूची में इनलाइन **Acknowledged** स्विच और प्राथमिकता कॉलम, साथ ही इवेंट पर एक **Setup & Room Check** डायलॉग, सेटअप विवरण, कक्ष-स्थिति रेटिंग और अपेक्षित उपस्थिति आँकड़ा जोड़ता है। |

---

## नियम {#rules}

`validateCustomizationManifest` इन सभी नियमों को लागू करता है:

1. **डेटा, कोड नहीं।** कहीं भी JavaScript, HTML या CSS नहीं। हर डायनामिक मान एक सैंडबॉक्स्ड **expression** (`showIf`, `expr`) है, या `{expression}` भागों वाला **template**।
   - **`==` और `!=`** का उपयोग करें। **`===` और `!==` सिंटैक्स त्रुटियाँ हैं।** `==` सख्त है, सिवाय इसके कि `null` और अनुपस्थित मान बराबर माने जाते हैं (`custom.x == null` सत्य है जब `x` कभी सेट नहीं हुआ।)
   - **कोई मेथड कॉल नहीं।** `s.toLowerCase()` के बजाय `lower(s)` लिखें; `list.map(...)` के बजाय `map(list, x => x.id)`। केवल [बिल्ट-इन फ़ंक्शन](#built-in-functions) मौजूद हैं।
2. **अज्ञात कुंजियाँ हर जगह त्रुटि हैं।** वैलिडेटर सबसे निकट की मान्य कुंजी सुझाता है (`unknown field "colour". Did you mean "color"?`)।
3. **केवल कैटलॉग के id।** स्क्रीन id, स्लॉट नाम, सेक्शन id, तालिका id, बिल्ट-इन कॉलम id, आइकन, विजेट/इनपुट/एक्शन प्रकार और फ़ंक्शन [कैटलॉग](#catalogs) से ही आने चाहिए। टाइपो त्रुटियाँ हैं, चुपचाप अनदेखे नहीं होते।
4. **कस्टम फ़ील्ड घोषित करें, फिर उन्हें रखें।** हर फ़ील्ड को `objects.<objectType>.fields` के अंतर्गत रखें और उसे `custom.<key>` के रूप में पढ़ें। घोषित फ़ील्ड B1 Admin में तब तक **कहीं नहीं** दिखता जब तक कोई स्लॉट, फ़ॉर्म, तालिका कॉलम या एक्शन उसे उपयोग न करे, इसलिए हर फ़ील्ड को वहाँ रखें जहाँ वह संपादित होता है और जहाँ दिखता है। (`memberApp` अलग है: यह B1 ऐप में सदस्य की अपनी प्रोफ़ाइल पर किसी व्यक्ति का फ़ील्ड रखता है।) जो `custom.<key>` अघोषित है वह एक **चेतावनी** है, त्रुटि नहीं, क्योंकि हो सकता है कोई दूसरा पैक उसे घोषित करता हो।
5. **फ़ील्ड की कुंजियाँ स्थायी होती हैं।** `key` को `/^[a-z][a-z0-9_]*$/` से मेल खाना चाहिए (जैसे `bg_check_status`)। मान कुंजी से सहेजे जाते हैं, इसलिए कुंजी का नाम बदलने से मौजूदा डेटा अनाथ हो जाता है। इसके बजाय `label` बदलें।
6. **केवल सुरक्षित URL।** `openUrl` एक्शन और `link`/`image` के `url` टेम्प्लेट को **शाब्दिक** `https://<host>`, `mailto:`, `tel:` या ऐप के भीतर का `/path` से शुरू होना चाहिए। `http://`, `javascript:`, `data:`, `vbscript:`, `file:` और प्रोटोकॉल-रहित `//host` अस्वीकार हैं। होस्ट शाब्दिक रूप से लिखा होना चाहिए (`https://{custom.host}/` नहीं)।
7. **बाहरी होस्ट की अनुमति सूची बनाएँ।** टेम्प्लेट जो भी `https://` होस्ट खोलता है, वह `allowedHosts` में केवल होस्ट नाम के रूप में होना चाहिए (`"app.protectmyministry.com"`, बिना प्रोटोकॉल, पथ या वाइल्डकार्ड के)।
8. **URL में हर `{expression}` अपने आप URL-एन्कोड होता है।** जैसे `a/b?c` का मान `a%2Fb%3Fc` बन जाता है, इसलिए फ़ील्ड का डेटा कभी गंतव्य नहीं बदल सकता। URL टेम्प्लेट में मानों को `urlEncode()` में न लपेटें; इससे वे दो बार एन्कोड हो जाएँगे।
9. **हर ब्लॉक का `type` होता है, सिवाय फ़ॉर्म के इनपुट के।** फ़ॉर्म ब्लॉक के `fields` के अंदर, और सीधे **एडिट-स्क्रीन** स्लॉट में, इनपुट को `{ "bind": "custom.key", "input": "select" }` के रूप में लिखा जा सकता है। बाकी जगहों पर इनपुट को `{ "type": "form", "fields": [...] }` के अंदर होना चाहिए। एडिट स्क्रीन पर कभी फ़ॉर्म ब्लॉक न रखें, क्योंकि उसमें पहले से एक फ़ॉर्म है।
10. **विकल्प।** `select` और `multiSelect` फ़ील्ड को `choices` चाहिए। `select`, `multiSelect` और `radio` इनपुट को भी `choices` चाहिए, जब तक वे ऐसे select फ़ील्ड से न जुड़े हों जो उन्हें घोषित करता है।
11. **सेक्शन कार्ड को id चाहिए।** सेक्शन स्लॉट (जैसे `person.overview` पर `summary.sections`) में कार्ड को `id` चाहिए, तभी `sections.order` उसे `"custom:<id>"` के रूप में रख सकता है।
12. **अनुमतियाँ** `KNOWN_PERMISSIONS` से `"<Api>.<ContentType>.<Action>"` स्ट्रिंग होती हैं, जैसे `"MembershipApi.People.Edit"`। `permissions` वाला ब्लॉक केवल उन उपयोगकर्ताओं को दिखता है जिनके पास सभी अनुमतियाँ हों। अज्ञात अनुमति एक चेतावनी है, क्योंकि उसे कोई उपयोगकर्ता नहीं रखेगा। `"MembershipApi.Domain.Admin"` साइन-इन के समय व्यक्तिगत अनुमतियों में विस्तारित हो जाती है और उपयोगकर्ता की अनुमतियों में कभी नहीं दिखती, इसलिए जिसकी ज़रूरत हो वही विशिष्ट अनुमति लिखें।
13. **मान्य `id`।** पैक का `id` `/^[a-z0-9][a-z0-9-]*$/` से मेल खाना चाहिए और `engine` `1` होना चाहिए।

---

## शीर्ष स्तर का मैनिफ़ेस्ट (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| फ़ील्ड | आवश्यक | प्रकार | विवरण |
|---|---|---|---|
| `engine` | हाँ | `1` | इंजन संस्करण (`CUSTOMIZATION_ENGINE_VERSION`)। |
| `id` | हाँ | `string` | पैक स्लग, `/^[a-z0-9][a-z0-9-]*$/`। पैक के संस्करणों में यह समान रहता है। |
| `name` | हाँ | `string` | Settings → Customizations में दिखता है। |
| `description` | नहीं | `string` | पैक क्या करता है। |
| `version` | नहीं | `string` | आपका अपना लेबल (जैसे `"1.2.0"`)। B1Admin हर प्रकाशित संस्करण को भी क्रमांकित करता है। |
| `allowedHosts` | नहीं | `string[]` | बेयर होस्ट नाम जिन्हें `https://` URL टेम्प्लेट खोल सकते हैं। |
| `objects` | नहीं | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | हर ऑब्जेक्ट प्रकार के कस्टम फ़ील्ड। |
| `screens` | नहीं | `{ [screenId]: ScreenCustomization }` | हर स्क्रीन के लिए स्लॉट ब्लॉक, सेक्शन लेआउट, फ़ील्ड ओवरराइड और कस्टम व्यू। |
| `tables` | नहीं | `{ [tableId]: TableCustomization }` | हर तालिका के लिए कॉलम में बदलाव। |
| `$schema` | नहीं | `string` | संपादकों के लिए JSON Schema URL। इंजन इसे अनदेखा करता है। |

---

## कस्टम फ़ील्ड (`objects`) {#custom-fields-objects}

```json
"objects": {
  "fund": {
    "fields": [
      { "key": "gl_account_code", "label": "GL Account Code", "type": "text", "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use ####-###" } },
      { "key": "department", "label": "Department", "type": "select", "choices": ["General", { "value": "Missions", "color": "info" }] }
    ]
  }
}
```

| फ़ील्ड कुंजी | आवश्यक | विवरण |
|---|---|---|
| `key` | हाँ | स्थिर स्लग, `/^[a-z][a-z0-9_]*$/`। हर ऑब्जेक्ट प्रकार में अद्वितीय होना चाहिए। |
| `label` | हाँ | जहाँ भी फ़ील्ड दिखे वहाँ डिफ़ॉल्ट लेबल। |
| `type` | हाँ | नीचे दिए फ़ील्ड प्रकारों में से एक। |
| `choices` | `select` / `multiSelect` के लिए | हर विकल्प या तो `"Text"` है या `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }`। मान अद्वितीय होने चाहिए। |
| `placeholder`, `helperText` | नहीं | इनपुट के संकेत। |
| `defaultValue` | नहीं | नए रिकॉर्ड के लिए प्रारंभिक मान। यह प्रकार से मेल खाना चाहिए: बूलियन, संख्या, चयन विकल्प का मान, या `multiSelect` के लिए एक सरणी। |
| `required` | नहीं | एडिट स्क्रीन पर फ़ील्ड भरना अनिवार्य है। |
| `validation` | नहीं | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`। `pattern` अधिकतम 200 अक्षरों का regex स्रोत (बिना स्लैश) है। |
| `permissions` | नहीं | `{ view?, edit? }`। ये ऑब्जेक्ट के [डिफ़ॉल्ट अनुमतियों](#objects-and-native-fields) से अधिक सख्त हैं और API द्वारा लागू होते हैं। |
| `memberApp` | नहीं | केवल व्यक्ति फ़ील्ड। `"view"` फ़ील्ड को B1 ऐप में सदस्य की अपनी प्रोफ़ाइल पर दिखाता है; `"edit"` सदस्य को उसे बदलने भी देता है, चर्च के होने पर डायरेक्टरी अनुमोदन समूह के माध्यम से। इसके बिना केवल स्टाफ़ फ़ील्ड देखता है। सदस्य `permissions` जो भी कहे, अपना मान हमेशा देखता है। `personRef`, `groupRef`, `fundRef` या `file` फ़ील्ड पर अनुमति नहीं है। देखें [सदस्यों को कोई फ़ील्ड दिखाना](./custom-fields.md#showing-a-field-to-members)। |
| `sort` | नहीं | सामान्य फ़ील्ड सूचियों में क्रम। |

**फ़ील्ड प्रकार:** `text`, `textarea`, `number` (पूर्ण संख्या), `decimal`, `currency`, `boolean`, `date` (`YYYY-MM-DD` में सहेजा गया), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (रिकॉर्ड id सहेजते हैं), और `file`।

**पुराने व्यक्ति-फ़ील्ड प्रकार** माइग्रेशन के लिए इन प्रकारों में मैप होते हैं (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`।

**`validation.pattern`** एक JavaScript regular expression स्रोत है (बिना स्लैश या फ़्लैग, अधिकतम 200 अक्षर)। जो पैटर्न catastrophically backtrack कर सकते हैं, वे अस्वीकार होते हैं: ऐसा दोहराया गया समूह जिसमें कोई और दोहराव या `|` हो, जैसे `(a+)+`, `([a-z]+)*` या `(\w+\s?)+`। `^(\w+\s?)+$` के बजाय `^\w+(\s\w+)*$` लिखें।

पैक प्रकाशित करने से उसके फ़ील्ड बनते या अपडेट होते हैं। वे केवल वहीं दिखते हैं जहाँ पैक उन्हें रखता है (देखें [मुख्य नियम](#मुख्य-नियम-json-में-परिभाषित-फ़ील्ड-अपने-आप-कहीं-नहीं-दिखते))। पैक से फ़ील्ड हटाने पर फ़ील्ड archive हो जाता है। उसके सहेजे गए मान कभी नहीं मिटते।

---

## स्क्रीन (`screens`) {#screens-screens}

```json
"screens": {
  "person.overview": {
    "sections": { "order": ["custom:safety", "attendance"], "hidden": ["deliveryProblems"], "labels": { "giving": "Donations" } },
    "slots": { "identity.badges": [ ... ], "summary.sections": [ ... ] },
    "customViews": [{ "id": "safety", "label": "Safety", "icon": "Shield", "blocks": [ ... ] }]
  },
  "person.edit": {
    "fieldOverrides": { "person.membershipStatus": { "label": "Status" } }
  }
}
```

- **`slots`**: स्लॉट नाम को ब्लॉक की सरणी से मैप करता है। जिन स्लॉट को मैनिफ़ेस्ट नहीं भरता वे कुछ नहीं दिखाते। हर स्लॉट के लिए [स्क्रीन, स्लॉट और सेक्शन](#screens-slots-and-sections) देखें।
- **`sections`**: `order` में बिल्ट-इन सेक्शन id और `custom:<cardId>` id उसी क्रम में होते हैं जिसमें उन्हें दिखाना है। जो सेक्शन आप सूचीबद्ध नहीं करते वे सूचीबद्ध सेक्शनों के बाद अपने मूल क्रम में रहते हैं। `hidden` सेक्शन हटाता है और `labels` उनका नाम बदलता है। केवल `person.overview`, `group.overview` और `dashboard` में सेक्शन होते हैं; कहीं और `sections` त्रुटि है।
- **`fieldOverrides`** (**केवल एडिट स्क्रीन**, जैसे `person.edit`): मूल फ़ील्ड पथ (`"person.membershipStatus"`) या `"custom.<key>"` से कुंजीबद्ध। हर ओवरराइड है `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`। कोई फ़ील्ड एक साथ hidden और required नहीं हो सकता। ओवरव्यू स्क्रीन पर बदलने के लिए कोई मूल फ़ॉर्म नहीं होता, इसलिए वहाँ `fieldOverrides` त्रुटि है।
- **`customViews`**: ड्रिल-इन पेज जो `?view=custom:<id>` पर खुलते हैं, हर एक `{ id, label, icon?, permissions?, blocks }`। ये `person.overview` और `group.overview` पर उपलब्ध हैं।

**एडिट स्क्रीन** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) स्लॉट इनपुट को मूल फ़ॉर्म के अंदर रखती हैं, ताकि वे उसके साथ ही सहेजे जाएँ। ओवरव्यू स्क्रीन पर मान इकट्ठा करने के लिए `form` ब्लॉक, `inlineEdit` ब्लॉक या फ़ॉर्म वाला `openModal` एक्शन उपयोग करें।

---

## ब्लॉक {#blocks}

हर ब्लॉक ये **सामान्य कुंजियाँ** स्वीकार करता है:

| कुंजी | विवरण |
|---|---|
| `id` | अक्षर, अंक, `-` और `_`। एक स्क्रीन के भीतर अद्वितीय होना चाहिए। वे कार्ड जिन्हें `sections.order` रखता है, उनके लिए आवश्यक है। |
| `showIf` | Expression। ब्लॉक तभी रेंडर होता है जब यह सत्य हो। |
| `permissions` | `string[]`। उपयोगकर्ता के पास इन सभी का होना ज़रूरी है। |
| `grid` | `{ xs?, sm?, md?, lg? }`, हर एक 1–12 (MUI Grid कॉलम)। |

### प्रदर्शन विजेट

`{ "type": "<widget>", "bind": "<path>" }` या `{ "type": "<widget>", "expr": "<expression>" }`। `bind` और `expr` में से ठीक एक आवश्यक है। `link` और `image` केवल `url` का उपयोग कर सकते हैं।

| विजेट | क्या दिखाता है | अतिरिक्त कुंजियाँ |
|---|---|---|
| `text` | सादा टेक्स्ट | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | रंगीन चिप | `colorMap` (मान → रंग), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | स्थानीय तिथि | |
| `relativeDate` | "3 दिन पहले" / "2 सप्ताह में" | |
| `age` | तिथि से वर्षों में आयु | |
| `currency` | धनराशि | |
| `number` | प्रारूपित संख्या | |
| `percent` | प्रतिशत अंक: `42` का अर्थ `42%` है (0–1 भिन्न नहीं) | |
| `boolean` | हाँ / नहीं | `trueLabel`, `falseLabel` |
| `email` | `mailto:` लिंक | `copyable` |
| `phone` | `tel:` लिंक | `copyable` |
| `link` | लिंक | `url` (URL टेम्प्लेट) या बाउंड `url` मान; `target` |
| `tagList` | सरणी या कॉमा-अलग टेक्स्ट के लिए चिप | `colorMap`, `defaultColor`, `variant` |
| `rating` | सितारे | `max` |
| `progress` | प्रगति पट्टी | `max` (डिफ़ॉल्ट 100) |
| `image` | छवि | `url` या बाउंड मान। `expr` से आया छवि पता केवल ऐप के भीतर के `/path` या `allowedHosts` में किसी `https://` होस्ट से लोड होता है। |
| `markdown` | रेंडर किया गया Markdown (सैनिटाइज़्ड) | |
| `entityLink` | id से रिकॉर्ड का लिंक | `entityType` (आवश्यक) |

हर विजेट `label` (कैप्शन के रूप में, या `keyValueGrid` में कुंजी के रूप में) और `emptyText` (मान खाली होने पर) भी स्वीकार करता है। `file` फ़ील्ड अपलोड की गई फ़ाइल का लिंक दिखाता है (उसका डिफ़ॉल्ट विजेट `link` है)। `url` कस्टम फ़ील्ड को **बाँधने** वाला `link` (`url` टेम्प्लेट के बजाय) वह `https://` पता खोलता है जो फ़ील्ड में है। होस्ट अनुमति सूची केवल मैनिफ़ेस्ट में लिखे URL टेम्प्लेट पर लागू होती है, और B1Admin रनटाइम पर फिर भी गैर-https मान अस्वीकार करता है।

**रंग:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`।

### लेआउट ब्लॉक

| प्रकार | कुंजियाँ | टिप्पणी |
|---|---|---|
| `card` | `title`?, `subtitle`? (टेम्प्लेट), `icon`?, `children` | शीर्षक वाला कार्ड। सेक्शन स्लॉट में इसे `id` दें। |
| `grid` | `spacing`?, `children` | बच्चे अपने `grid` स्पैन उपयोग करते हैं। |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | `items` में प्रदर्शन विजेट होते हैं। हर आइटम का `label` ही कुंजी है। |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | एक KPI टाइल। |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` और `text` टेम्प्लेट हैं। |
| `divider` | `label`? | |

### इंटरैक्टिव ब्लॉक

| प्रकार | कुंजियाँ | टिप्पणी |
|---|---|---|
| `action` | देखें [एक्शन](#actions-links--buttons)। | एक बटन या लिंक। |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | बटनों की पंक्ति या एक मेनू। |
| `form` | `title`?, `submitLabel`?, `fields` | एक इनलाइन फ़ॉर्म जो वर्तमान रिकॉर्ड के बाँधे गए मान सहेजता है। `fields` में केवल इनपुट हो सकते हैं। |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | एक मान एक पेंसिल बटन के साथ दिखाता है ताकि उसे वहीं संपादित किया जा सके। |

### इनपुट

`form.fields` या एडिट-स्क्रीन स्लॉट के अंदर `{ "bind": "custom.key", "input": "<input>" }`। किसी स्पष्ट इनपुट ब्लॉक के लिए `{ "type": "input", ... }` लिखें।

| कुंजी | विवरण |
|---|---|
| `input` | नीचे दिए इनपुट प्रकारों में से एक। छोड़ा जा सकता है जब `bind` पैक में या किसी मूल फ़ील्ड में घोषित फ़ील्ड का नाम हो: तब यह फ़ील्ड प्रकार के अनुसार डिफ़ॉल्ट होता है (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... देखें `DEFAULT_INPUT_FOR_FIELD_TYPE`)। `heading`, `divider`, `infoText` और अघोषित फ़ील्ड के लिए आवश्यक। |
| `bind` | वह मान-पथ जिसे इनपुट संपादित करता है: `custom.<key>` या कोई संपादन योग्य मूल फ़ील्ड जैसे `person.contactInfo.email`। `heading`, `divider` या `infoText` द्वारा उपयोग नहीं होता। केवल-पढ़ने वाले मूल फ़ील्ड बाँधे नहीं जा सकते। |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | बाँधे गए फ़ील्ड की परिभाषा डिफ़ॉल्ट होती है। |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | `heading` और `infoText` के लिए टेम्प्लेट, या `consentCheckbox` का पूरा सहमति वाक्य (उसके छोटे `label` से अलग)। |
| `min`, `max`, `step` | `number`, `slider` और `rating` के लिए। |

**इनपुट प्रकार:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, और केवल-लेआउट `heading`, `divider` और `infoText`।

जो इनपुट अपने फ़ील्ड प्रकार के अनुकूल नहीं है, वह एक चेतावनी है, जैसे `boolean` फ़ील्ड से बाँधा गया `date` इनपुट। बूलियन के लिए `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` या `radio` उपयोग होते हैं। `personRef` फ़ील्ड `personLookup` लेते हैं, `groupRef` `groupLookup` लेता है, और `fundRef` `fundLookup` लेता है।

---

## एक्शन (लिंक और बटन) {#actions-links--buttons}

```json
{
  "type": "action",
  "label": "View Background Check",
  "icon": "VerifiedUser",
  "variant": "outlined",
  "color": "primary",
  "action": "openUrl",
  "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
  "target": "_blank",
  "showIf": "isNotEmpty(custom.pmm_applicant_id)",
  "permissions": ["MembershipApi.People.View"],
  "confirm": { "title": "Leave B1Admin?", "message": "Open {person.name.display} in PMM?", "confirmLabel": "Open" }
}
```

| `action` | आवश्यक कुंजियाँ | व्यवहार |
|---|---|---|
| `openUrl` | `url` | URL टेम्प्लेट भरता है (हर `{expr}` URL-एन्कोड होता है), उसे `isSafeActionUrl` से जाँचता है, और खोलता है। `target` `_blank` (`rel="noopener noreferrer"` के साथ खुलता है) या `_self` है। |
| `navigate` | `to` | एक पथ टेम्प्लेट पर ऐप के भीतर नेविगेशन, जो एकल `/` से शुरू होता है, जैसे `"/people/{person.id}?view=custom:safety"`। |
| `copyToClipboard` | `text` | भरा हुआ टेम्प्लेट कॉपी करता है और पुष्टि दिखाता है। |
| `openModal` | `modal: { title, maxWidth?, blocks }` | किसी भी ब्लॉक के साथ एक डायलॉग खोलता है, जिसमें `form` भी शामिल हो सकता है। |
| `startWorkflow` | `workflowId` | वर्तमान व्यक्ति को एक वर्कफ़्लो में नामांकित करता है। केवल व्यक्ति स्क्रीन और तालिकाओं पर काम करता है। |
| `triggerWebhook` | `webhookKey` | वर्तमान रिकॉर्ड के साथ एक `customization.action` इवेंट उस वेबहुक को भेजता है जिसका id या नाम `webhookKey` है (**Settings → Developer → Webhooks**)। यह सर्वर के माध्यम से चलता है, इसलिए कोई गोपनीय जानकारी ब्राउज़र तक नहीं पहुँचती। इसे रिकॉर्ड चाहिए, इसलिए यह `dashboard` पर अनुमति प्राप्त नहीं है। |

अन्य कुंजियाँ: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon` के लिए `icon` आवश्यक है), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` ([आइकन](#icons) में से), और `confirm` (`{ title, message, confirmLabel? }`, जहाँ `message` एक टेम्प्लेट है)। किसी दूसरे एक्शन प्रकार की कुंजी त्रुटि है, जैसे `openUrl` पर `to`।

**URL नियम:**

| URL इससे शुरू होता है | अनुमति है? |
|---|---|
| `https://<literal host>` | हाँ, यदि होस्ट `allowedHosts` में है |
| `mailto:`, `tel:` | हाँ |
| `/path` (ऐप के भीतर) | हाँ |
| `{expression}` (कोई शाब्दिक उपसर्ग नहीं) | नहीं। गंतव्य की जाँच नहीं हो सकती। |
| `https://{expression}` | नहीं। होस्ट शाब्दिक होना चाहिए। |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, या कुछ और | नहीं |
| `\` वाला कोई भी URL (जैसे `/\evil.com`, `/foo\bar`) | नहीं। ब्राउज़र `\` को `/` मानते हैं। |
| `https://user:pass@host` | नहीं |

---

## तालिकाएँ (`tables`) {#tables-tables}

```json
"tables": {
  "funds.list": {
    "mode": "patch",
    "columns": [
      { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
      { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "after": "glCode" },
      { "id": "taxDeductible", "label": "Tax Status" }
    ],
    "defaultSort": { "column": "name", "direction": "asc" },
    "rowActions": [
      { "type": "action", "label": "Ledger", "icon": "Receipt", "variant": "icon", "action": "navigate", "to": "/donations/funds/{row.id}" }
    ]
  }
}
```

- **`mode: "patch"`** (डिफ़ॉल्ट) बिल्ट-इन कॉलम बनाए रखता है। किसी **बिल्ट-इन कॉलम id** को सूचीबद्ध करने से उसका `label`, `display`, `width`, `align`, `sortable` या `hidden` बदलता है, या उसे स्थानांतरित करता है। किसी **नई id** को `bind` या `expr` के साथ सूचीबद्ध करने से कॉलम जुड़ता है। नए कॉलम अंतिम सिस्टम कॉलम (`edit`, `actions`, `deleteOption`) से पहले जोड़े जाते हैं, जब तक `before`/`after` उन्हें न रखें। स्थानांतरण सूची के क्रम में होते हैं और बाद में जोड़े गए कॉलम का संदर्भ दे सकते हैं।
- **`mode: "replace"`** ठीक वही सूचीबद्ध कॉलम सूचीबद्ध क्रम में दिखाता है। सूचीबद्ध बिल्ट-इन id अपना मूल रेंडरिंग रखता है। `before` और `after` अनदेखे जाते हैं।
- **कॉलम कुंजियाँ:** `id`, `label`, `bind` | `expr`, `display` (कोई भी प्रदर्शन विजेट; डिफ़ॉल्ट बाँधे गए फ़ील्ड का विजेट है, तो बाँधा गया `select` एक `badge` है और बाँधा गया `boolean` एक `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList` के लिए), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (पिक्सेल या CSS लंबाई जैसे `"120px"` या `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (पूरी तरह हटा देता है), `defaultVisible` (`false` का अर्थ है कि यह कॉलम पिकर में मिलता है पर डिफ़ॉल्ट रूप से बंद है), `before` / `after`, `permissions`, और `exportable` (CSV निर्यात में शामिल; डिफ़ॉल्ट true है)।
- **पंक्ति का दायरा:** `row` (और ऑब्जेक्ट नाम, जैसे `person`, जो वही रिकॉर्ड है), `custom` (पंक्ति के कस्टम मान), `user` और `church`।
- उपयोगकर्ता अब भी स्वयं कॉलम दिखा या छिपा सकते हैं। **Reset to church default** उन्हें मैनिफ़ेस्ट के लेआउट पर वापस ले जाता है।

---

## Expressions और टेम्प्लेट {#expressions--templates}

### दायरे में नाम

| कहाँ | नाम |
|---|---|
| रिकॉर्ड वाली स्क्रीन (जैसे `person.overview`) | `<objectType>` (जैसे `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| तालिकाएँ (कॉलम, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` साइन-इन उपयोगकर्ता है (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`)। `church` वर्तमान चर्च है (`church.id`, `church.name`, `church.subDomain`)। किसी अज्ञात नाम को पढ़ना त्रुटि है। किसी अज्ञात मूल पथ (जैसे `person.contactInfo.emial`) को पढ़ना एक चेतावनी है।

### सिंटैक्स

- शाब्दिक: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, सरणियाँ `[a, ...b]` और वस्तुएँ `{ a: 1, ...c }`।
- पथ: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`।
- ऑपरेटर: `!`, एकल `-`, `*`, `/`, `%`, `+` (संख्याएँ जोड़ता है, अन्यथा टेक्स्ट जोड़ता है), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, और कोष्ठक। `<`, `>`, `<=` और `>=` तब `false` होते हैं जब किसी एक पक्ष में मान खाली हो (`null`, अनुपस्थित, `''`), इसलिए जिसकी जन्मतिथि नहीं है उसके लिए `age(person.birthDate) < 18` असत्य है।
- लैम्ब्डा: `x => x.id` और `(x, i) => i`। ये केवल `map`, `filter` और `find` के तर्क के रूप में काम करते हैं।
- अनुमति नहीं: `===`, `!==`, `=`, मेथड कॉल, `__proto__`, `prototype` और `constructor`। Expressions अधिकतम 200 स्तर की नेस्टिंग और 2,000 अक्षरों तक सीमित हैं।
- हर मूल्यांकन का एक बजट होता है: 10,000 चरण, रन टाइम पर 200 स्तर की नेस्टिंग (लैम्ब्डा के माध्यम से पुनरावृत्ति सहित), 50,000 अक्षर का बनाया गया टेक्स्ट, और 5,000 आइटम की सूचियाँ। जो expression इसे पार करता है वह विफल होता है, जिससे `showIf` ब्लॉक छिप जाता है बजाय स्क्रीन को जमाने के।

### टेम्प्लेट

टेक्स्ट प्रॉप्स में expressions को ब्रेसेज़ में रखा जाता है: `"Last cleared on {formatDate(custom.bg_check_date)}."`। ये प्रॉप्स टेम्प्लेट हैं: alert `title` और `text`, card `title` और `subtitle`, stat `helperText`, `heading` / `infoText` / `copyToClipboard` का `text`, modal `title`, confirm `message`, `url` और `to`। खाली मान खाली टेक्स्ट के रूप में रेंडर होते हैं। `url` और `to` में हर मान URL-एन्कोड होता है।

### बिल्ट-इन फ़ंक्शन {#built-in-functions}

| फ़ंक्शन | विवरण |
|---|---|
| `daysSince(date)` | `date` से आज तक पूरे दिन (खाली हो तो `null`)। |
| `daysUntil(date)` | आज से `date` तक पूरे दिन। |
| `age(date)` | `date` से पूरे वर्ष, जैसे `age(person.birthDate)`। खाली, अमान्य या भविष्य में हो तो `null`। |
| `yearsSince(date)` | `date` से बीते पूरे वर्ष, जैसे `yearsSince(custom.baptism_date)`। खाली हो तो `null`; भविष्य की तिथियों के लिए ऋणात्मक। |
| `today()` | आज की स्थानीय तिथि `'YYYY-MM-DD'` के रूप में। |
| `formatDate(date, format?)` | `short` (डिफ़ॉल्ट), `long`, `iso`, `monthDay`, `monthYear` या `dateTime`। `YYYY-MM-DD` मान (और API का मध्यरात्रि-UTC रूप, `YYYY-MM-DDT00:00:00.000Z`) स्थानीय तिथियाँ हैं, इसलिए वे कभी एक दिन नहीं खिसकाते। |
| `formatCurrency(amount, code?)` | जैसे `$1,234.50` (डिफ़ॉल्ट `USD`)। |
| `formatNumber(n, decimals?)` | जैसे `1,234`। |
| `lower(s)`, `upper(s)`, `trim(s)` | टेक्स्ट का केस और खाली स्थान। |
| `concat(a, b, ...)` | जुड़ा हुआ टेक्स्ट। यदि पहला तर्क सरणी है, तो एक संयुक्त सरणी लौटाता है। |
| `coalesce(a, b, ...)` | पहला मान जो `null`, अनुपस्थित या `''` न हो। |
| `includes(listOrText, value)` | सदस्यता या उप-स्ट्रिंग जाँच। |
| `len(v)` | सूची या टेक्स्ट की लंबाई, या किसी वस्तु की कुंजियों की संख्या। सूची फ़ंक्शन JSON-एन्कोडेड सूची भी स्वीकार करते हैं, जैसे कच्चा multiSelect मान `'["a","b"]'`। |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | सूची सहायक। कुछ मेल न खाए तो `find` `null` लौटाता है। |
| `join(list, sep?)`, `split(text, sep?)` | `join` का डिफ़ॉल्ट विभाजक `', '` है और `split` का `','` (भाग ट्रिम होते हैं)। |
| `replace(text, search, replacement)` | हर घटना को बदलता है। सादा टेक्स्ट, regex नहीं। |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` और `max` सूची भी स्वीकार करते हैं। |
| `toNumber(v)`, `toString(v)` | `toNumber` मान संख्या न हो तो `null` लौटाता है। `toString` `null` को `''` बना देता है। |
| `urlEncode(v)` | `encodeURIComponent`। URL टेम्प्लेट के अंदर इसकी ज़रूरत नहीं होती। |
| `isEmpty(v)`, `isNotEmpty(v)` | खाली का अर्थ है `null`, अनुपस्थित, केवल खाली स्पेस वाला टेक्स्ट, `[]` या `{}`। |

### सामान्य पैटर्न

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## पैक को मिलाना {#combining-packs}

एक चर्च कई पैक सक्षम कर सकता है, जैसे *Background Checks*, *Accounting GL Codes* और चर्च-विशिष्ट ओवरराइड पैक। `mergeCustomizationManifests` उन्हें उनके सहेजे गए क्रम में मिलाता है, और बाद वाले पैक टकराव में जीतते हैं:

- `allowedHosts` मिलाए जाते हैं (संघ)।
- **फ़ील्ड** `key` से मिलते हैं, और बाद वाली परिभाषा पिछली को बदल देती है।
- **स्लॉट** जुड़ते हैं: हर पैक के ब्लॉक जोड़े जाते हैं।
- **`sections`**: बाद वाला `order` पिछले को बदल देता है, `hidden` सूचियाँ मिलाई जाती हैं, और `labels` मिलते हैं।
- **`fieldOverrides`** गुण-दर-गुण मिलते हैं।
- **`customViews`** `id` से मिलते हैं।
- **`patch` मोड की तालिकाएँ** कॉलम-दर-कॉलम जुड़ती हैं, इसलिए बाद वाला पैक पिछले पैक द्वारा जोड़े गए कॉलम को छिपा या स्थानांतरित कर सकता है। बाद वाली `replace` तालिका पिछले कॉलम हटा देती है। `defaultSort` अंतिम दिया गया मान लेता है। `rowActions` जमा होते हैं और `id` से बदले जाते हैं।

---

## कैटलॉग {#catalogs}

### ऑब्जेक्ट और मूल फ़ील्ड {#objects-and-native-fields}

| ऑब्जेक्ट प्रकार | लेबल | डिफ़ॉल्ट देखने / संपादन की अनुमति | मूल फ़ील्ड (`*` = केवल-पढ़ने योग्य) |
|---|---|---|---|
| `person` | Person | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Household | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Group | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Group Member | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fund | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Donation | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Donation Batch | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Campaign | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Event | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plan | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Task | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Song | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Campus | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### स्क्रीन, स्लॉट और सेक्शन {#screens-slots-and-sections}

| स्क्रीन id | स्क्रीन | रिकॉर्ड | एडिट स्क्रीन | स्लॉट | अंतर्निहित सेक्शन |
|---|---|---|---|---|---|
| `person.overview` | व्यक्ति रिकॉर्ड | `person` | नहीं | `identity.header` — व्यक्ति के नाम के नीचे पहचान कार्ड में<br />`identity.badges` — पहचान कार्ड में सदस्यता स्थिति के बगल में चिप<br />`identity.details` — पहचान कार्ड के संपर्क विवरण में अतिरिक्त पंक्तियाँ<br />`identity.actions` — पहचान कार्ड के नीचे बटन<br />`summary.top` — सारांश कार्डों के ऊपर (अलर्ट, बैनर)<br />`summary.sections` (सेक्शन स्लॉट) — सारांश सेक्शनों के बीच कार्ड; `custom:<id>` से क्रम देने के लिए हर कार्ड को id दें<br />`summary.bottom` — सारांश कार्डों के नीचे | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />`customViews` समर्थित |
| `person.edit` | व्यक्ति संपादित करें | `person` | हाँ | `before.name` — नाम फ़ील्ड के ऊपर इनपुट<br />`after.contact` — संपर्क फ़ील्ड के बाद इनपुट<br />`after.demographics` — सदस्यता स्थिति, जन्मतिथि, लिंग और अन्य जनसांख्यिकी के बाद इनपुट<br />`custom.sections` — फ़ॉर्म के अंत में इनपुट के अतिरिक्त कार्ड<br />`actions` — Save / Cancel के बगल में बटन | — |
| `person.create` | व्यक्ति जोड़ें | `person` | हाँ | `fields.extra` — अंतर्निहित नाम और ईमेल फ़ील्ड के बाद इनपुट | — |
| `person.giving` | व्यक्ति का दान | `person` | नहीं | `header.actions` — दान हेडर में बटन<br />`summary.top` — दान सूची के ऊपर<br />`summary.bottom` — दान सूची के नीचे | — |
| `group.overview` | समूह रिकॉर्ड | `group` | नहीं | `header.badges` — रिकॉर्ड शीर्षक के बगल में चिप<br />`header.actions` — रिकॉर्ड हेडर में बटन<br />`overview.top` — समूह अवलोकन के ऊपर<br />`overview.sections` (सेक्शन स्लॉट) — अवलोकन सेक्शनों के बीच कार्ड; `custom:<id>` से क्रम देने के लिए हर कार्ड को id दें<br />`overview.bottom` — समूह अवलोकन के नीचे | `members`, `sessions`, `calendar`, `health`, `notes`<br />`customViews` समर्थित |
| `group.edit` | समूह संपादित करें | `group` | हाँ | `fields.extra` — अंतर्निहित समूह फ़ील्ड के बाद इनपुट<br />`custom.sections` — फ़ॉर्म के अंत में इनपुट के अतिरिक्त कार्ड | — |
| `fund.overview` | फ़ंड रिकॉर्ड | `fund` | नहीं | `header.badges` — रिकॉर्ड शीर्षक के बगल में चिप<br />`header.actions` — रिकॉर्ड हेडर में बटन<br />`overview.top` — फ़ंड के दान के ऊपर<br />`overview.details` — फ़ंड नाम के नीचे कुंजी/मान विवरण<br />`overview.bottom` — फ़ंड के दान के नीचे | — |
| `fund.edit` | फ़ंड संपादित करें | `fund` | हाँ | `fields.extra` — अंतर्निहित फ़ंड फ़ील्ड के बाद इनपुट | — |
| `donationBatch.overview` | दान बैच | `donationBatch` | नहीं | `header.actions` — बैच हेडर में बटन<br />`summary.top` — बैच के दान के ऊपर<br />`summary.bottom` — बैच के दान के नीचे | — |
| `donation.edit` | दान संपादित करें | `donation` | हाँ | `fields.extra` — अंतर्निहित दान फ़ील्ड के बाद इनपुट | — |
| `campaign.overview` | अभियान रिकॉर्ड | `campaign` | नहीं | `header.badges` — रिकॉर्ड शीर्षक के बगल में चिप<br />`header.actions` — रिकॉर्ड हेडर में बटन<br />`overview.top` — प्रतिज्ञा प्रगति के ऊपर<br />`overview.bottom` — प्रतिज्ञा प्रगति के नीचे | — |
| `campaign.edit` | अभियान संपादित करें | `campaign` | हाँ | `fields.extra` — अंतर्निहित अभियान फ़ील्ड के बाद इनपुट | — |
| `plan.overview` | सेवा प्लान | `plan` | नहीं | `header.badges` — रिकॉर्ड शीर्षक के बगल में चिप<br />`header.actions` — रिकॉर्ड हेडर में बटन<br />`overview.top` — प्लान की वस्तुओं और टीमों के ऊपर<br />`overview.bottom` — प्लान की वस्तुओं और टीमों के नीचे | — |
| `task.overview` | टास्क | `task` | नहीं | `header.badges` — रिकॉर्ड शीर्षक के बगल में चिप<br />`header.actions` — रिकॉर्ड हेडर में बटन<br />`details.extra` — टास्क विवरण में अतिरिक्त पंक्तियाँ<br />`overview.bottom` — टास्क वार्तालाप के नीचे | — |
| `task.edit` | टास्क संपादित करें | `task` | हाँ | `fields.extra` — अंतर्निहित टास्क फ़ील्ड के बाद इनपुट | — |
| `dashboard` | डैशबोर्ड | — | नहीं | `top` — डैशबोर्ड कार्डों के ऊपर<br />`sections` (सेक्शन स्लॉट) — डैशबोर्ड कार्डों के बीच कार्ड; `custom:<id>` से क्रम देने के लिए हर कार्ड को id दें<br />`bottom` — डैशबोर्ड कार्डों के नीचे | `plans`, `tasks`, `groups` |
| `event.overview` | इवेंट | `event` | नहीं | `header.actions` — इवेंट हेडर में बटन<br />`details.extra` — इवेंट विवरण में अतिरिक्त पंक्तियाँ<br />`overview.bottom` — इवेंट विवरण के नीचे | — |
| `registrations.overview` | इवेंट पंजीकरण | `event` | नहीं | `header.actions` — पंजीकरण हेडर में बटन<br />`summary.top` — पंजीकरण सूची के ऊपर<br />`summary.bottom` — पंजीकरण सूची के नीचे | — |

केवल अंतर्निहित सेक्शन (या सेक्शन स्लॉट) वाली स्क्रीन `sections` स्वीकार करती हैं; बाकी पर यह चुपचाप अनदेखा होने के बजाय त्रुटि है।

### तालिकाएँ {#tables}

| तालिका id | तालिका | पंक्तियाँ | बिल्ट-इन कॉलम id |
|---|---|---|---|
| `people.directory` | लोग डायरेक्टरी | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | समूह | `group` | `name`, `memberCount`, `actions` |
| `group.members` | समूह के सदस्य | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | फ़ंड | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | फ़ंड के दान | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | दान बैच | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | बैच के दान | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | व्यक्ति के दान | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | अभियान | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | टास्क | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | सेवा प्लान | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | इवेंट पंजीकरण | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### आइकन {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## सत्यापन और परीक्षण {#validating--testing}

प्रकाशित करने से पहले (या AI से लिखा JSON किसी एडमिन को देने से पहले) सत्यापित करें। हर **त्रुटि** (प्रकाशन रुक जाता है) और हर **चेतावनी** ठीक करें।

```bash
# CLI (पैकेज के साथ इंस्टॉल होता है)
npx churchapps-customizations validate my-pack.json            # मानव-पठनीय, त्रुटियों पर exit 1
npx churchapps-customizations validate my-pack.json --strict   # चेतावनियों पर भी विफल
npx churchapps-customizations validate my-pack.json --json     # पूरा परिणाम + प्रभाव सारांश
```

```ts
import { validateCustomizationManifest, summarizeManifestImpact } from "@churchapps/customizations";

const result = validateCustomizationManifest(JSON.parse(text));
// { valid, errors: [{ path, message, severity }], warnings: [...] }
for (const e of result.errors) console.log(`${e.path}: ${e.message}`);
// e.g. screens['person.overview'].slots['identity.actions'][0].url: host "evil.com" isn't in allowedHosts; add "evil.com" to the manifest's "allowedHosts"

console.log(summarizeManifestImpact(manifest, previousVersion).summaryLines);
// ["+3 custom fields on Person", "Customizes Person record (10 blocks in 4 slots, section layout)", "People directory table: +2 columns", ...]
```
