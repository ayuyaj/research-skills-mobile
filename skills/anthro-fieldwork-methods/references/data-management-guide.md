# Data Management Guide

How to plan storage, security, transcription, de-identification, sharing, retention and deletion for qualitative and ethnographic fieldwork.

---

## 1. The data management plan (DMP)

A DMP says how data will be collected, organised, stored, secured, shared and kept or deleted. For qualitative research it must handle unstructured data (audio, notes, photos), methods that change during fieldwork, and strong confidentiality duties.

**When required**: many funders (in the US, NSF and NIH; in Europe, Horizon Europe; the Wellcome Trust) and many universities require one for research with people. For a school project, no one may demand it, but writing a short one is good practice and examiners and teachers value it.

**How qualitative DMPs differ**: unstructured data; data types that appear unexpectedly (treat the DMP as living); context and story details can identify people without names; participants may agree to some uses but not others.

### The main risk: deductive disclosure

The biggest risk is not hacking but **deductive disclosure**: in a small community, a mix of role, event and story identifies someone to insiders even with every name removed. "The midwife who opposed the clinic merger" is one person, and her neighbours know it (Tolich 2004; Kaiser 2009). In a school, "the Year 10 girl who quit the football team after the argument with the coach" is also one person.

- Protect the *scene*, not just the name: judge each quoted or described episode by whether an insider could recognise the person.
- **Internal confidentiality** matters as much as external: the people best able to recognise participants are other participants. What interviewees said about each other needs the tightest handling.
- Field notebooks are both data and identification keys; protect and carry them like recordings.
- **Naming is a consent decision, not a default.** Some people want credit for their words. Record each person's preference and honour it, after a conversation about the risks of being named.

### DMP template

```
DATA MANAGEMENT PLAN: [Study title]

1. DATA TYPES AND FORMATS
   - Audio recordings: [format, e.g. M4A from phone]
   - Video: [if any]
   - Photos: [format, consent needed]
   - Field notes: [handwritten / digital]
   - Interview transcripts: [format]
   - Focus group transcripts: [format]
   - Analytical memos: [format]
   - Consent forms: [paper / digital]
   - Background details collected: [if any]

2. DATA COLLECTION
   - Recording device and procedure
   - File naming convention: [specify]
   - Details recorded with each file: [date, participant code, method, place]

3. STORAGE AND SECURITY
   - Main storage: [where, encryption]
   - Backup: [where, how often]
   - Who has access: [names or roles]
   - Storage during fieldwork: [procedure]

4. DE-IDENTIFICATION
   - Pseudonym system: [how assigned]
   - What is removed: [names, places, organisations, dates]
   - When: [during transcription / after]
   - Master key: [where stored, who can see it, when deleted]

5. TRANSCRIPTION
   - Who transcribes: [student / helper / tool]
   - Conventions: [verbatim / cleaned / notation]
   - Quality check: [review process]
   - Timing: [how soon after collection]

6. SHARING AND ACCESS
   - Will data be shared: [yes/no, why]
   - Where: [if any]
   - Conditions: [open / restricted / delayed]
   - What participants agreed to

7. RETENTION AND DELETION
   - How long kept: [period, per which rule]
   - What is deleted when: [recordings, master key, raw notes]
   - How: [secure deletion, shredding]
   - Record of deletion: [date and what]
```

---

## 2. Storage and security

| Option | Advantages | Considerations |
|---|---|---|
| School or university storage | Managed security and backup, follows rules | May be hard to reach in the field |
| Encrypted external drive | Portable, no internet needed | Can be lost or stolen |
| Institutional cloud (school Google or Microsoft account) | Accessible, backed up | Check the school's policy |
| Personal or commercial cloud | Flexible | May not meet data protection rules (e.g. GDPR in Europe) |

**Encryption** (scrambling data so only someone with the key can read it):
- *At rest*: full-disk encryption on computers (FileVault on Mac, BitLocker on Windows, or VeraCrypt). Phones: use a strong screen lock; most recent Android phones and iPhones encrypt their storage when a lock is set. Check your phone's security settings.
- *In transit*: send identifiable data only by secure, approved channels; never unencrypted email.

**In the field**: keep at least two copies and back up daily, stored separately; keep local copies when there is no internet and upload when possible; lock away notebooks, drives and recorders.

**Access**: give each team member only the data their role needs (least privilege). For multi-site projects, agree one transfer method and one naming scheme before fieldwork. Check data protection laws and data sovereignty requirements (rules about where data may be stored and who controls it).

**Paper**: keep consent forms locked and separate from data; lock notebooks away; shred paper with identifiers when no longer needed.

---

## 3. File organisation and naming

Pattern: `[ParticipantCode]_[Method]_[Date]_[Version].[ext]`

| Code | Data type | Example |
|---|---|---|
| INT | Interview | `P01_INT_20250315_v1.docx` |
| FG | Focus group | `FG02_TRANS_20250320_v2.docx` |
| OBS | Observation | `OBS_SiteA_20250318.docx` |
| MEMO | Analytical memo | `MEMO_ThemeX_20250401.docx` |
| AV | Audio/video | `P07_AV_20250401.m4a` |

Rules: no spaces (use underscores); dates as YYYYMMDD; version numbers for revisions; never real names.

### Folder structure

```
ProjectName/
├── 01_RawData/ (Audio, Video, Photos, FieldNotes_Handwritten)
├── 02_Transcripts/ (Interviews, FocusGroups, FieldNotes_Typed)
├── 03_DeIdentified/ (Transcripts, FieldNotes)
├── 04_Analysis/ (Codebooks, Coding, Memos)
├── 05_ConsentForms/
├── 06_Instruments/ (InterviewGuides, ObservationProtocols, FocusGroupGuides)
├── 07_Admin/ (Approvals, ParticipantLog, MasterKey [restricted])
└── README (project description, file naming key)
```

**Data inventory**: track file name, type, participant code, collection date, transcription date, de-identification status, storage location and processing status. **Instrument versions**: number each version, keep a change log, and record which participants were interviewed with which version.

---

## 4. Transcription

- **Verbatim**: every utterance including false starts, fillers and repetitions. Standard for anthropological interviews.
- **Intelligent verbatim**: removes fillers and false starts. Fine when the focus is content rather than speech patterns.

### Notation

| Symbol | Meaning |
|---|---|
| (.) | Brief pause (under 1 second) |
| (..) | Longer pause (1-3 seconds) |
| (...) | Extended pause (3+ seconds) |
| [laughs] | Non-verbal sounds |
| [inaudible] | Cannot be understood |
| [crosstalk] | Overlapping speech |
| CAPS | Emphasis or raised voice |
| -- | Self-correction or interruption |
| ... | Trailing off |

### Transcript header

```
Transcript ID: [code]
Date of interview: [date]
Duration: [minutes]
Participant: [pseudonym]
Interviewer: [name/code]
Location: [general, not specific]
Language: [language(s)]
Transcribed by: [name] | Date: [date]
Reviewed by: [name] | Date: [date]
```

**Translation**: transcribe in the original language first; translate passages as needed; back-translate key passages to check; keep original-language quotes in footnotes when concepts do not translate; record the translator's qualifications and dialect.

**Quality**: check transcripts against the audio; offer participants a chance to review (member checking); if several people transcribe, compare a sample.

**Automatic transcription and outside help**: automatic speech-to-text apps and outside transcribers both receive your recordings, which is a disclosure. Check consent covers it and the school allows it; use secure transfer; check every transcript against the audio; make sure no copies are kept by the service where possible.

---

## 5. De-identification and confidentiality

| Level | Description |
|---|---|
| Identifiable | Direct identifiers present (name, address, face) |
| Potentially identifiable | Indirect details that identify in combination |
| De-identified | Direct identifiers removed; indirect ones reduced |
| Anonymised | Re-identification not reasonably possible |

Full anonymisation of qualitative data is often impossible; aim for an acceptably low risk.

**What to change**: names, place names, organisation names, specific dates, unique roles or titles, physical descriptions, unique events.

**Pseudonyms**: assign at transcription; use consistently in all documents; choose culturally fitting names. Where people agreed to be named (e.g. oral history), real names may be kept.

**Places and context**: use general descriptions for small communities; consider composite places when detail is needed but identification would harm; check whether combined details narrow things down.

**Master key**: the list linking real names, codes, pseudonyms, contact details and consent dates. Store it separately from the data, protected, with access only for the lead researcher. Delete it at the end of the retention period and record the deletion.

### De-identification checklist

- [ ] All personal names replaced with pseudonyms
- [ ] Place names generalised or changed
- [ ] Organisation names removed or generalised
- [ ] Dates generalised where appropriate
- [ ] Unique identifying details removed or altered
- [ ] Transcript headers contain only codes
- [ ] Audio and video files named with codes, not names
- [ ] Master key stored separately with restricted access
- [ ] Consent forms stored separately from data
- [ ] A second person checked for remaining identifiers

---

## 6. Sharing and archiving

**Share when**: data is thoroughly de-identified, topics are not sensitive, participants agreed, and data has reuse value. **Do not share when**: topics are sensitive, communities are small, participants did not agree, or community data rules forbid it.

Repositories used by researchers include the Qualitative Data Repository (QDR), ICPSR and the UK Data Service, plus university repositories. Preparing a deposit: final de-identification review, metadata, a README, access conditions, a persistent identifier (DOI). Most school projects should not share raw data at all.

**Indigenous data sovereignty**: the CARE principles (Collective benefit, Authority to control, Responsibility, Ethics) and OCAP principles (Ownership, Control, Access, Possession; First Nations in Canada). Agree community data arrangements before fieldwork and give copies to the community.

---

## 7. Retention and deletion

Typical university rules: NSF three years after the final report; many institutions five to seven years after publication; ethics approvals set their own timelines. For a school project, follow the school's or examiner's rules (for example, keep until marks are final), then delete.

| Data | Delete when | Method |
|---|---|---|
| Audio/video recordings | After transcripts are checked and the retention period ends | Secure deletion (also empty "recently deleted" folders and cloud copies) |
| Master key | After the retention period or when no longer needed | Secure deletion and a note of the date |
| Raw notes with identifiers | After de-identified versions are checked | Shredding or secure deletion |
| Consent forms | After the retention period | Shredding |

Keep: de-identified transcripts, codebooks, memos, instruments, approval records.

---

## 8. Data handling workflow

```mermaid
flowchart LR
    A[Data collection: audio, notes] --> B[Transcription]
    B --> C[De-identification]
    C --> D[Secure storage: protected, backed up]
    C --> E[Analysis]
    D --> F[Archive or deletion]
    E --> G[Findings and reports]
```

- Transcribe within one to two weeks while context is fresh.
- De-identify before sharing data with anyone helping with coding.
- Protect and back up from the moment of collection.
- Analyse de-identified copies; keep identified data only for checking.
- Follow the retention schedule.

---

## 9. Checklists

### Before fieldwork

- [ ] DMP drafted and approved
- [ ] File naming convention written down
- [ ] Folder structure created on protected storage
- [ ] Devices locked and encrypted
- [ ] Backup tested
- [ ] Pseudonym system and master key template ready
- [ ] Transcription rules written
- [ ] Confidentiality agreements for helpers, if any
- [ ] Secure transfer method tested
- [ ] Recording equipment tested, backup ready
- [ ] Participant log and data inventory created
- [ ] Ethics approval checked for data requirements
- [ ] Community data agreements, if applicable
- [ ] Team trained on data handling

### During fieldwork

**Daily**: back up recordings and notes; check recordings are audible; assign codes and update the participant log; name files by the convention; secure devices overnight.

**Weekly**: upload to approved storage; update the inventory; start transcribing; type up handwritten notes; check device protection; confirm consent forms are stored separately.

### After fieldwork

- [ ] All recordings moved to approved secure storage
- [ ] Field notes typed and filed
- [ ] Transcription completed and checked against audio
- [ ] De-identification done and checked by a second person
- [ ] Master key secured, access restricted
- [ ] Inventory finalised
- [ ] Consent forms filed and secured
- [ ] Copies given to the community, if agreed
- [ ] Field devices cleared after transfer is confirmed
- [ ] Deletion schedule written down
- [ ] Approval body told the project is finished, if required

**Sources named in this guide**: Kaiser, K. (2009) "Protecting Respondent Confidentiality in Qualitative Research", *Qualitative Health Research* 19(11): 1632-1641; Tolich, M. (2004) "Internal Confidentiality: When Confidentiality Assurances Fail Relational Informants", *Qualitative Sociology* 27(1): 101-106.
