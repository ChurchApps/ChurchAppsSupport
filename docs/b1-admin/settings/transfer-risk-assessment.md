---
title: "Transfer Risk Assessment"
description: "ChurchApps' compliance record for UK/EEA-to-US transfers of church data in B1 Admin, covering safeguards, sub-processors, and access controls."
---

# Transfer Risk Assessment

<div class="article-intro">

This document records ChurchApps' assessment of risks associated with international transfers of personal data from the UK/EEA to the United States, as required under UK GDPR and EU GDPR. This is an internal compliance record maintained by ChurchApps as data processor.

</div>

**Last reviewed:** December 2026

## 1. Transfer Details

| Item | Detail |
|---|---|
| **Data Exporter** | Churches using ChurchApps (Data Controllers) located in the UK/EEA |
| **Data Importer** | ChurchApps (Data Processor), operating from the United States |
| **Categories of Data Subjects** | Church members, attendees, visitors, donors, volunteers, children (managed by parents/administrators) |
| **Categories of Personal Data** | Names, email addresses, phone numbers, postal addresses, dates of birth, gender, marital status, profile photos, donation records, attendance records, group memberships, volunteer assignments, messaging history, sign-in records, and any custom fields, notes, forms, and documents a church adds |
| **Sensitive Data** | Church membership and attendance can reveal religious belief (GDPR Article 9). Churches can also enter health data, most often children's allergies in name tag notes. Giving records and private messages are also stored. Full card and bank account numbers are never stored. |
| **Purpose of Transfer** | Providing church management software services (member management, donations, attendance tracking, communications, volunteer scheduling, event registration) |
| **Destination Country** | United States |
| **Transfer Mechanism** | EU Standard Contractual Clauses (SCCs) and UK International Data Transfer Addendum (IDTA), incorporated via the AWS Data Processing Addendum. Other sub-processors rely on their own agreements, listed below |

## 2. Sub-Processors

| Sub-Processor | Role | Location | Transfer Mechanism |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Infrastructure hosting, data storage, content delivery (us-east-2 region) | United States | AWS DPA with SCCs (automatically included in AWS Service Terms) |
| **Vercel** | Hosting for the b1.church websites and member app, and AI website tools | United States | Being confirmed |
| **Sentry** | Error reports and recordings of some visits, with text hidden | United States | Being confirmed |
| **Google** (Analytics, reCAPTCHA, Maps, push notifications) | Usage counts, robot checks, maps, notifications | United States | Being confirmed |
| **HubSpot** | Contact records for churches that sign up | United States | Being confirmed |
| **Mautic** | Contact records for churches that sign up, and sign-in counts for church leaders | Being confirmed | Being confirmed |
| **OpenRouter** and **OpenAI**, with the AI companies OpenRouter connects to | Help chat, AI people search, AI website and sermon tools | United States | Being confirmed |
| **Expo** and **Apple** | Push notifications | United States | Being confirmed |
| **OpenStreetMap** | Finds a church's address on the map (no member data) | United Kingdom and EU | Not needed for member data |
| **Stripe**, if the church uses it | Payment processing for donations | United States | Stripe DPA with SCCs |

Churches can also connect other payment, texting, and file storage services under their own agreement with that service. See [Data Security](./data-security.md#sub-processors) for the list and what each one receives.

With Stripe, card details are sent directly from the giver's browser or phone to Stripe. ChurchApps never stores full card or bank account numbers.

## 3. Risk Assessment

### 3.1 Encryption

- **In transit:** All data is encrypted using TLS/HTTPS for all communications between users and ChurchApps servers.
- **At rest:** Data stored on AWS is encrypted at rest using AWS-managed encryption.

### 3.2 Access Controls

- Production server access is limited to two individuals who are members of the ChurchApps board of directors.
- Developers, volunteers, and other board members do not have access to production servers or databases.
- Database servers are behind a firewall and are not directly accessible from the internet.
- Automated jobs also reach the servers to release updates and maintain the databases.
- Each church can only access its own data through application-level access controls.

### 3.3 Data Segregation

Each church's data is stored in its own database file, separate from every other church's. A shared database holds login accounts (with hashed passwords), the list of churches, and which churches each login belongs to. A church's file holds that church's membership, giving, attendance, messaging, task, and content records together.

### 3.4 Data Minimization

- Full card and bank account numbers are not stored.
- Passwords are stored using one-way hashing and cannot be retrieved.
- Churches control what data they collect from their members.

### 3.5 Data Subject Rights

ChurchApps provides technical tools enabling churches to fulfill data subject requests:

- **Access & Portability:** Full data export in machine-readable JSON format.
- **Erasure:** Anonymization across all modules, replacing personal data with generic values while preserving aggregate records required for financial reporting. Backup copies can still hold the person for up to 30 days.
- **Restriction:** Inactive membership status excludes individuals from search, directory, reports, and messaging while retaining their record.
- **Rectification:** Members and administrators can edit personal information through the application.

### 3.6 Breach Notification

ChurchApps commits to notifying affected churches within 72 hours of becoming aware of a personal data breach, as documented in the [Terms of Service](https://churchapps.org/terms) (Section 11.6).

### 3.7 US Government Access Risk

The primary risk associated with US-hosted data is potential access by US government authorities under FISA Section 702 or Executive Order 12333. This risk is assessed as **low** for the following reasons:

- ChurchApps processes church records, which have little intelligence value, although they can reveal religious belief.
- Data subjects are church members and attendees — not categories typically targeted by surveillance programs.
- AWS's DPA includes commitments regarding government access requests and transparency reporting.
- The EU-US Data Privacy Framework (established 2023) provides additional safeguards for data transfers to certified US organizations.

## 4. Overall Risk Conclusion

The records are sensitive. They can reveal religious belief, and they include children's details, some health details, giving, and private messages. A breach could cause real harm, so the safeguards matter more than the low intelligence value of the data. They are:

- Standard Contractual Clauses for the storage of church records on AWS
- Encryption in transit and at rest
- Sign-in to production servers limited to two authorized individuals
- A separate database file for each church
- No storage of full card or bank account numbers or readable passwords
- Technical tools for exercising data subject rights

With these safeguards, the remaining risk from storing church records in the United States is assessed as **low to medium**. The agreements marked "Being confirmed" in section 2 are not yet part of this conclusion.

## 5. Review Schedule

This assessment will be reviewed annually or when there is a material change to the data processing, sub-processors, or legal framework governing international data transfers.
