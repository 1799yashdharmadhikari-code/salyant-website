# B2B Prospect Contact Privacy Notice — Review Draft

> **Status: NOT APPROVED FOR PUBLICATION.** This is an implementation draft for legal and operational review. It does not change the live website privacy policy, authorise marketing, or make any contact marketing-eligible. Do not set the n8n `uk_privacy_notice_live_version` setting until the open items at the end are completed and this notice is approved and published.

**Draft owner:** Salyant Ltd  
**Proposed controller contact:** contact@salyant.co.uk  
**Company:** Salyant Ltd, company number 16837676, registered in England and Wales  
**Registered office:** 128 City Road, London EC1V 2NX  
**Proposed scope:** UK business-to-business prospect research and direct marketing using named professional contacts.

## 1. Who this notice applies to

This notice is intended for people whose professional contact details Salyant obtains from public business sources when identifying organisations that may benefit from Salyant's AI automation, workflow automation, AI SDR or related business services.

It supplements, and does not replace, the existing website privacy policy. It applies only if Salyant proceeds with this prospect-research and business-contact activity.

## 2. Personal data we may process

Depending on the source and the contact, this may include:

- a person's name, professional role, seniority and publicly stated business responsibilities;
- their published business email address and the organisation with which they are associated;
- public business information, such as the organisation's name, website, registered status, company number, sector and relevant publicly described operations;
- the URL, page extract, source type and date used to substantiate a person's role or published business email;
- limited email-verification indicators, such as syntax validity, mail-domain/MX availability, SMTP connection and deliverability indicators, catch-all status, role-mailbox indicators and the date of the check;
- outreach, reply, objection, suppression and delivery-status records needed to manage communications and demonstrate compliance.

We do not intend to collect special-category data or criminal-offence data for prospecting. If such information is encountered incidentally, it must not be used for prospect profiling and should be excluded or deleted in accordance with the approved retention procedure.

Salyant's current prospecting controls are intended to use published professional contact details supported by organisation-controlled or other official source evidence. Guessed or pattern-generated email addresses must not be treated as published contact details.

## 3. Sources of the information

Information may be obtained from:

- the organisation's own website, including official team, leadership, contact and company-information pages;
- Companies House and other official company or public registers;
- other public business sources only where their use has been separately approved and the source is recorded.

We record the source used for a person's role and the source used for their business email separately. A search result, third-party directory entry or an unverified inference is not, by itself, sufficient proof that a particular person uses a particular email address.

## 4. Why we use the information

Subject to the checks described in this notice, Salyant may use the information to:

- identify organisations whose publicly described business activities appear relevant to Salyant's services;
- identify professional contacts whose published responsibilities are relevant to the organisation's potential requirements;
- check the quality, provenance and business relevance of a contact record;
- prepare and, where all applicable gates have passed, send relevant business-to-business communications about Salyant's services;
- manage replies, requests for information, objections and suppression instructions;
- maintain duplicate-prevention, delivery, security and compliance records.

Prospect research, email drafting and classification may use automated or AI-assisted tools. These tools support research and drafting; Salyant remains responsible for the processing and for the decision to use a contact. We do not intend to make solely automated decisions that produce legal or similarly significant effects about a person.

## 5. Lawful basis and electronic marketing rules

### UK GDPR

Where a named person's professional details are personal data, Salyant must identify and record an appropriate UK GDPR lawful basis before using those details for direct marketing.

Salyant proposes to rely on **legitimate interests** under Article 6(1)(f) only where a documented legitimate-interests assessment (LIA) has been completed and passed for the relevant processing. The assessment must consider Salyant's purpose, whether the processing is necessary and proportionate, the person's reasonable expectations and rights, the source and context of the data, and the likely impact on the person.

A general business interest or the fact that information is publicly available is not, by itself, a completed LIA. Where the LIA does not pass, the contact must not be used for this activity.

### PECR and business email

PECR's electronic-mail rules distinguish corporate subscribers from individual subscribers. Limited companies and LLPs are examples of corporate subscribers. Sole traders and some types of partnership are treated as individual subscribers.

Salyant's operational rule is:

- unsolicited marketing email to a verified corporate subscriber may proceed without PECR consent only where the UK GDPR basis and all other controls also pass;
- marketing email to an individual subscriber must not proceed on the basis of public-source contact information alone. It requires valid, documented consent or a separately verified applicable soft opt-in;
- where subscriber type is uncertain, the contact is held and no marketing email is sent.

Every marketing email must identify Salyant and provide a simple, effective way to object or opt out. An objection to direct marketing must be honoured promptly and the person must not be re-entered into prospecting.

## 6. Privacy information when details come from public sources

Where Salyant obtains personal data from a source other than the person concerned, Salyant must actively provide the applicable privacy information within a reasonable period and no later than one month after obtaining the data. Where Salyant plans to communicate with the person, the information must be provided no later than the first communication.

The first communication should therefore make the privacy information easy to find, identify the relevant source of the professional contact details and explain why Salyant is contacting the person. Salyant must not rely on a website link alone without making the person aware of the notice.

## 7. Email verification

Salyant may use an email-verification service to assess address syntax, domain mail configuration and limited SMTP deliverability indicators. These checks are used to assess contact-data quality; they are not themselves marketing communications and must not be treated as permission to send an email.

Only the minimum information required for verification should be supplied to the verification provider. The exact provider, data fields, storage period and any international transfers must be confirmed in the processor and data-flow inventory before this notice is published.

## 8. Who may receive or process the data

Salyant may use service providers acting on its behalf for secure hosting, database storage, workflow automation, public-source research, AI-assisted extraction and drafting, email verification, email delivery, security and operational monitoring.

### Integrations identified in the current UK SDR workflow configuration

The following integrations are visible in the saved n8n workflow configuration. This is a technical inventory, not a completed legal sub-processor register. The contracting entity, role, processing location, retention, transfer mechanism and applicable data-processing terms for each provider must be checked before publication.

| Integration | Configured function in the UK SDR | Data that may be involved | Publication checks still required |
|---|---|---|---|
| **n8n and PostgreSQL** | Workflow orchestration, prospect/contact records, source evidence, eligibility, verification logs, draft and queue records | Names, professional roles, business emails, company details, source evidence, verification and communication status | Confirm the n8n hosting entity, database host/location, backup and execution-log retention, administrator access, DPA and transfer safeguards. The main n8n host is on AWS infrastructure; the actual PostgreSQL endpoint/location is not exposed by the workflow credential name alone. |
| **LangSearch API** | Public-web search and search-result retrieval for company/domain discovery and research | Search terms, company names/domains and, where a query is person-specific, professional names or roles | Confirm provider legal entity, region, retention, use of submitted queries, contractual role and transfer safeguards. |
| **Groq API** | AI-assisted query generation, bulk triage, ICP assessment, research, page selection, executive extraction and qualification through the UK SDR AI Router | Prompts and selected public-page text; this may include named professional details and published business contact information | Confirm the provider's processing terms, region, retention, training/use restrictions, subprocessors and UK transfer mechanism. Apply data minimisation to prompts. |
| **Salyant crawl service** (`crawl.salyant.co.uk`) | Direct-page and rendered/deep crawling of selected company websites | Website URLs and returned page content; pages may contain names, roles and published business email addresses | Confirm the service's underlying hosting, operator access, logs, storage/retention, backup arrangements and any sub-processors. The workflow uses an AWS Crawl4AI bearer credential, but that credential name alone does not prove the service's full hosting or contractual arrangement. |
| **Reacher email-verification service** (`verifyengine.vps.webdock.cloud`) | Syntax, MX and SMTP reachability checks for candidate business email addresses | Candidate business email address and verification indicators/results | Reacher is self-hosted on a Webdock VPS. Confirm Webdock's contracting entity, server region, access/logging, backup, retention and DPA/transfer position. Confirm whether Reacher application logs retain submitted addresses and for how long. |
| **Companies House public API** | Company search, officer and persons-with-significant-control lookups | Public company records, including company identifiers and officer/PSC names and roles | Treat Companies House as the public-register source/independent public authority, not automatically as Salyant's processor. Confirm applicable API terms and record source references. |
| **SMTP email delivery** | Delivery of an approved first-contact business email by the UK sender | Recipient address, sender address, subject, message body, delivery metadata and reply handling | The saved workflow uses the SMTP identities `ai@thesalyantway.co.uk` and `automate@salyant.net`. The underlying SMTP provider/legal entity and server region are not identifiable from the workflow node configuration; confirm the account host, DPA, retention, subprocessors and transfer safeguards before activation. |
| **Telegram Bot API** | Internal operational notifications for sender status/failure | The UK sender's saved draft has been changed to send only aggregate/status information; it no longer includes recipient name, email, company, subject or message body in the success/failure alerts | Confirm the Telegram account owner, bot configuration, chat membership, hosting/retention and contractual role. Do not reintroduce recipient or message content into alerts without a fresh data-minimisation and privacy review. |

Apollo People Search and Apollo Bulk Email Enrichment nodes are present in the discovery workflow but are **disabled**; they are not part of the currently enabled discovery path. They must be assessed separately before being enabled or used.

The public website is hosted separately from the prospecting workflow. The existing website privacy policy describes website enquiries, bookings and consented analytics; it does not by itself describe the prospecting data flows above.

**Before publication, this section must be reconciled with the current contracts, account plans, data-processing terms, sub-processor lists and actual infrastructure configuration.** The workflow-visible names above do not establish the legal contracting entity, controller/processor allocation, location, adequacy or transfer safeguards.

## 9. International transfers

**Before publication, this section must be completed from the actual live vendor inventory.** It must identify the countries or international organisations to which prospect data may be transferred and the applicable UK transfer mechanism or adequacy basis for each relevant transfer.

## 10. How long we keep the data

**Before publication, Salyant must set and implement a defined retention schedule** for prospect records, source evidence, email-verification results, draft communications, delivery records and suppression records.

The schedule should distinguish ordinary prospect records from the minimum information retained on a suppression list to prevent a person who has objected from being contacted again. Records must not be kept indefinitely merely because storage is available.

## 11. Your rights and how to object

Depending on the circumstances, individuals may have rights to access, correct, erase or restrict personal data, and to object to processing. Individuals have an absolute right to object to the use of their personal data for direct marketing.

To ask a question, exercise a right or object to direct marketing, contact **contact@salyant.co.uk**. A direct-marketing objection must be recorded in Salyant's suppression controls and honoured across relevant systems. Salyant must not require a person to explain why they object.

Individuals may also complain to the UK Information Commissioner's Office at https://ico.org.uk/.

## 12. Changes to this notice

Salyant will review this notice when its prospecting purposes, data sources, systems, service providers or retention practices materially change. The published version and revision date must be recorded so that the n8n compliance controls can reference the correct live notice version.

---

## Publication and automation release checklist — all items required

This draft is **not release-ready** until each item below has been completed and reviewed:

1. **Vendor and data-flow inventory:** confirm the actual providers used by UK prospect discovery, Companies House lookup, AI-assisted extraction/drafting, hosting/database, email verification and email delivery; record provider roles, relevant data fields, processing locations and transfer safeguards.
2. **Retention schedule:** agree and implement retention periods for prospect records, verification evidence, draft records, sending evidence and suppression records.
3. **LIA procedure:** identify who is authorised to assess and sign off each LIA, the evidence required, review triggers and how a failed/uncertain assessment is handled.
4. **Subscriber-classification procedure:** verify corporate versus individual subscriber status using evidence; do not infer it solely from an email domain or job title.
5. **Article 14 delivery:** confirm the first-contact email actually presents the notice link and the relevant source information; confirm the one-month deadline is monitored even where no email is sent.
6. **Operational consistency:** reconcile this notice with the live website policy, actual workflow behaviour, privacy records, opt-out/suppression procedure and vendor contracts.
7. **Approval and publication:** obtain the required legal/privacy review, publish the approved notice, record its exact version and only then set `uk_privacy_notice_live_version` to that published version.
8. **Eligibility backfill:** assess existing contacts individually. Do not bulk-mark contacts as eligible, set `lia_status='passed'` without a documented assessment, or create a live eligibility row from source evidence alone.

**Release rule:** until all applicable items are complete, leave `uk_privacy_notice_live_version` unset, leave `cold_followup_marketing_eligibility` unchanged, and keep the sender blocked by the existing eligibility checks.
