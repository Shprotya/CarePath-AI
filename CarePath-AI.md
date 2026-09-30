# CarePath AI

*A concept for digitising school-based medical care in Ireland. By Yelyzaveta (Lisa) Kareieva. Developed for the itag AtlanTec AI Challenge 2026.*

> **In one sentence:** CarePath AI gives Irish schools the legal infrastructure (the letters, the forms, the records and the reminders) that makes it safe and easy for them to say yes to a child's health needs.

---

## 1. The problem

In Ireland, thousands of children need medication during the school day. The current system is paper-based, manual and broken at several points:

- Parents fill out the same Board of Management (BoM) request and indemnity form from scratch every year, with no guidance, no template and no confirmation that it was received.
- There is no standard digital way to communicate a child's care needs to the specific authorised person at school.
- Teachers and SNAs rely on memory or informal phone alarms, and both fail regularly in a busy classroom.
- The national phone ban (Circular 0044/2025) removed the last informal workaround: a phone alarm in the child's bag.
- When a dose is missed, there is no record, no escalation and no notification to the parent.

> **The founding insight:** a child in Donegal Town carries her phone to school with an alarm set because her teacher forgets. Phones are banned. The school previously refused to store emergency medication. The family has filled in the same paper form three times, and nothing has changed.

### Why existing tools don't solve it

- **Aladdin**, the dominant school management system in Ireland, handles attendance and communications, but has no medication management, no care plan workflow and no reminder system for SNAs.
- No Irish app digitises the BoM request, indemnity and care plan into a single workflow.
- No tool guides a principal through the legal steps required before a volunteer can be assigned.

---

## 2. The solution

CarePath AI is a multi-role, legally compliant platform that digitises the full administrative lifecycle of school-based medical care: from the parent's first request to the SNA's daily confirmation.

**What makes it different from earlier attempts:**

- The AI **never reads, interprets or paraphrases medical documents.** The parent types all medical instructions word for word from the doctor's letter.
- The AI drafts **administrative and legal communication** only: the BoM letter, follow-up letters and incident notes.
- **Every AI output needs human approval** before anything is sent or saved.
- The platform follows the actual Irish workflow: parent request → BoM review → volunteer assignment → care plan activation → daily reminders → confirmation log.

---

## 3. Who uses it

| Persona | Who they are | What they need |
| --- | --- | --- |
| **Parent / Guardian** | Primary user. Child has daily or emergency medication needs. Not legally trained. | Simple upload, guided form generation, clear status updates, confidence their child is safe. |
| **School Principal** | Gatekeeper. Coordinates BoM approval, finds a volunteer, confirms training. | A dashboard of pending requests, clear steps, one-click volunteer assignment. |
| **SNA / Volunteer Teacher** | Daily care giver. Legally a volunteer. | A timed alert, a clear care card, one button to confirm a dose, emergency instructions always visible. |
| **Board of Management** | Employer and legal authority. Authorises medication, notifies insurers, keeps records. | A digital archive of signed indemnity forms, training logs and administration records. |

---

## 4. How AI is used

The AI solves real administrative problems that currently cost parents hours and cause schools to delay or refuse care.

> **Legal boundary:** the AI never reads, summarises or paraphrases a prescription or diagnosis. This avoids GDPR special category data concerns and ensures only exact, doctor-written instructions reach the school.

1. **BoM letter generator.** The parent answers a short guided questionnaire (child's name, medication, timing, what happens if a dose is missed, emergency contacts). The AI drafts a formal letter in the language Irish school policy requires, ready to send in one click.
2. **Care card formatter.** The parent types the doctor's instructions verbatim. The AI formats them into a clean, colour-coded one-page card: what to give, when, what to watch for, what to do in an emergency. It formats and presents, it does not interpret. The parent approves it first.
3. **Follow-up letter generator.** If the BoM hasn't replied within a set number of days, the AI drafts a polite, formal follow-up for the parent to send, keeping the paper trail intact.
4. **Escalation incident report.** If a dose is missed and the principal is notified, the AI drafts a short incident report for the BoM records.

---

## 5. How it works, step by step

**Phase 1: Parent onboarding**

1. The parent registers: their details, the child's name and date of birth, GP details, two emergency contacts. No diagnosis and no prescription text at this stage.
2. The parent gives explicit GDPR consent via a clear checkbox stating what data is collected, why, how long it is held and that it can be deleted at any time.
3. The parent types the medication instructions exactly as the GP wrote them and attaches the original prescription. The AI does not read the attachment. It is stored for the human reviewer only.
4. The AI generates the BoM request letter and combined indemnity form, pre-filled. The parent edits the letter and digitally signs the indemnity.

**Phase 2: BoM review**

5. The request goes to the principal's dashboard. The parent sees a live tracker: *Submitted → BoM reviewing → Volunteer assigned → Care plan active.*
6. The principal reviews the request and GP document, confirms BoM authorisation, selects a willing volunteer and confirms training. A training timestamp is logged.

**Phase 3: Care plan activation**

7. The volunteer is notified, views the care card and confirms they've read it. The care plan becomes active.
8. The parent's tracker updates to *Active*, showing the assigned person and confirmed medication times.

**Phase 4: Daily operation**

9. At the scheduled time, the SNA gets an alert (child's name, what to give, notes). They administer the dose and tap **Confirm**, which logs a timestamp.
10. The parent gets a quiet notification, e.g. *"Medication confirmed at 12:04pm."* Parents only hear more if something goes wrong.
11. If there is no confirmation within 10 minutes, a second alert is sent. After 20 minutes, the principal is alerted. If still unresolved, the parent is notified. At each stage the AI drafts an incident note.

**Phase 5: Emergency**

12. The SNA always has an **Emergency** button showing the parent's exact instructions in large text, a one-tap call to the parent's emergency contact, and a second button to call 112.

---

## 6. Tech stack

| Layer | Technology | Why |
| --- | --- | --- |
| Frontend | React (web) + React Native (mobile) | Single codebase, familiar to most developers, fast prototyping |
| Backend | Python + Flask | Simple, well documented |
| AI engine | Claude API (Anthropic) | Strong at document drafting and instruction following |
| Database | SQLite (prototype) → PostgreSQL (production) | Zero setup for a prototype; PostgreSQL for scale |
| Notifications | APScheduler + SMTP email (prototype) | No extra services needed |
| File storage | Local filesystem (prototype) → Google Cloud Storage | Scales with production |
| Authentication | Email + password (prototype) | Keeps the prototype simple |
| Hosting | Google Cloud Platform | Free credits; easy to demo live |

---

## 7. Business model

**Target customer:** Irish primary and secondary schools, or the patron bodies that manage groups of schools (CPSMA, Educate Together, ETBs). This is a B2B institutional sale, not a consumer app.

**Revenue**

- **School subscription:** €300–€600 per school per year, covering unlimited child profiles, all AI features, secure hosting and annual renewal automation.
- **Patron body licensing:** €5,000–€15,000 per year for a body managing 20+ schools under one contract.
- **Future:** an integration API for Aladdin and other school systems, charged as a per-school add-on.

**Why schools would pay:** it reduces the principal's administrative burden, gives insurers a digital paper trail, reduces legal exposure, and helps schools say yes to families they currently have to turn away.

**Market size:** roughly 3,300 primary and 730 secondary schools in Ireland. At an average of €400 per school, that is about €1.6 million per year in Ireland alone, before expanding to markets like the UK (around 24,000 schools).

---

## 8. Scalability

- The Flask backend can be containerised with Docker and deployed on Google Cloud Run, scaling automatically with traffic.
- The Claude API scales with usage, with no infrastructure to manage.
- SQLite converts to PostgreSQL with minimal code changes.
- The multi-role dashboard (parent / principal / SNA / BoM) is already built for institutional use, so adding schools is a configuration change, not a rebuild.
- The same platform suits other countries with similar voluntary medication frameworks, such as the UK, Australia and Canada.
- For production: FastAPI with an Angular or Next.js frontend.

---

## 9. Legal requirements

### GDPR

| Requirement | What the app must do |
| --- | --- |
| Explicit consent | An unticked checkbox at registration stating exactly what data is collected, why, how long it is kept and who can see it. Not buried in terms and conditions. |
| Special category data | Child health data falls under GDPR Article 9. It can only be collected with explicit parental consent for a stated purpose. |
| Data minimisation | Collect only what is necessary: medication name, dose, timing and emergency steps. No diagnosis unless it directly affects care. |
| Right to erasure | A visible button lets a parent delete their child's profile and all associated data at any time. |
| Retention | Data is deleted 30 days after the profile is deactivated or deletion is requested. |
| No AI medical interpretation | The AI never reads, paraphrases or summarises the prescription. The original is stored as-is for the human BoM reviewer. |
| Age of digital consent | 16 in Ireland. All children on the platform are under 16, so parental consent is mandatory for every profile. |
| EU data storage | All data is hosted on EU servers (GCP Dublin region). |

### EU AI Act: minimal risk positioning

| Requirement | How CarePath AI complies |
| --- | --- |
| Transparency | Every AI-generated letter is labelled: *"This letter was drafted by AI. Please review carefully before sending."* |
| Human oversight | No AI output takes effect until a parent, principal or SNA clicks Approve. |
| No medical decision-making | The AI never decides, recommends or interprets medication. It formats instructions written by a registered GP. |
| No manipulation of vulnerable groups | No dark patterns and no urgency manipulation. |

### Irish school policy

- The combined BoM request and indemnity form must match the format Irish schools use (based on CPSMA/IPB insurance requirements).
- No staff member is obligated to participate; the volunteer workflow is genuinely opt-in.
- Training confirmation is logged before the care plan activates (DES Circular 0030/2014).
- Every administration of medication is timestamped, satisfying written record requirements.
- Emergency instructions shown to the SNA are the parent's exact words from the GP letter, with no AI rewording.

### What data is collected

| Collected | Not collected |
| --- | --- |
| Child's full name, date of birth, school and class | Diagnosis or condition name (unless essential to the emergency procedure) |
| Parent/guardian name, email, phone | Any data not needed for the care plan |
| Two emergency contacts; GP name and phone | Data shared with third parties or advertisers |
| Medication name, dose, timing, symptoms to watch for and emergency procedure, all typed from the GP letter | Parent's financial information |
| GP letter as an attachment, for human BoM review only | Biometric data; anything the AI has read or paraphrased from the GP letter |

---

## 10. Prototype scope

**Built first:**

- Parent registration with GDPR consent checkbox
- Medication details form (typed manually, no AI document reading)
- AI-generated BoM letter, reviewed and approved by the parent in an editable text box
- Digital indemnity signature (checkbox with timestamp)
- SNA dashboard: care card, timed alert, tap to confirm dose
- Parent status tracker
- Parent confirmation notification
- Escalation logic: second alert after 10 minutes, principal alert after 20
- Emergency button with instructions and one-tap call to the parent

**Deliberately left out:** annual renewal, BoM chatbot, Aladdin integration, push notifications (email for the demo), a native mobile app, and a full authentication system.
