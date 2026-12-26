# Health Snapshot

A patient-facing SMART on FHIR app for **older adults**. It pulls together their allergies, current medicines, health conditions and latest measurements in large, clear text. They can then share that summary with an emergency room, a walk-in clinic or a new doctor through a QR code, so they don't have to remember everything or fill in another clipboard form.

| | |
| --- | --- |
| **App (start here)** | https://sssayana.github.io/Smart-App/ |
| **Sign-in page** | https://sssayana.github.io/Smart-App/launch.html |
| **Repository** | https://github.com/sssayana/Smart-App |
| **Sandbox** | SMART Health IT R4 sandbox, `https://launch.smarthealthit.org` (synthetic data) |
| **Launch mode** | SMART **patient standalone** launch |

---

## Launch instructions

Nothing needs to be installed or configured. The app is a static site on GitHub Pages, and all sandbox settings are already in the code.

1. Open **https://sssayana.github.io/Smart-App/**. You will see a welcome page titled *"Your medicines and allergies, ready for any doctor"*.
2. Press **Sign in**. This opens `launch.html`, which sends you to the SMART Health IT sandbox.
3. On the sandbox **Patient Login** page, choose **Eleanor Smith** from the *Patient* list. Leave the password as it is (the sandbox accepts any password), then press **Login**.
   - The list shows only three synthetic patients aged 63–73. Eleanor Smith has the fullest record. Thanh Mosciski and Bret Abdul Hayes also work.
4. On the **Authorize App Launch** page, review the read-only permissions and press **Approve**.
5. The sandbox sends you back to the app.

**What a successful launch shows:** a page headed *"Health summary for Eleanor Smith"* (Apr 12, 1958, 68 years old) with:
- a red **Allergies** strip showing *Penicillin, Reaction: Hives*
- **Current medicines**: 10 active prescriptions, sorted A to Z, with dose instructions
- **Health conditions**: 5 active conditions, such as type 2 diabetes and chronic systolic heart failure
- **Latest measurements**: blood pressure 120/70 mmHg (Nov 10, 2026), with *Not recorded* shown for height and BMI

**One thing to try:** press **Share with QR code** in the top bar. After a few seconds a QR code and link appear. Scan the QR code with a phone, or open the link. The SMART Health Link viewer shows the same allergies, medicines, conditions and measurements as an *International Patient Summary*.

To start over, press **Sign out**. This clears the session and its access token.

### Files

| File | Purpose |
| --- | --- |
| `index.html` | The app. Also the OAuth redirect target: it finishes sign-in, reads FHIR data and shows the summary. |
| `launch.html` | Starts the SMART patient standalone launch with `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting check (from the starter). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |
| `launch/launch.html` | The starter's patient-browser launcher. No longer linked or used. |

---

## Requirement 1: Working app and clear purpose

**Who it is for:** older adults, often living with several chronic conditions and taking many medicines, who need care outside their usual clinic, such as the emergency room, a walk-in clinic or a new doctor.

**The problem:** hospital and clinic systems often can't see each other's records. In an emergency, older patients are asked to recall every medicine, dose and allergy from memory, or to fill in another paper intake form. Details get missed, which matters most for allergies and for people taking many medicines.

**What the user can do:**
- Sign in securely and see their **allergies, current medicines, health conditions and latest measurements** on one page, in large, high-contrast text.
- Get a **checklist of things to tell or ask the care team**, generated from their own record. For example: *"I take 10 prescribed medicines. Please check for interactions before giving me anything new."* They can add their own items.
- **Share the summary with a QR code** that staff can scan (see Requirement 6).
- Switch to **larger text** or **print a copy** to bring along.

**What changed from the starter app:** the starter displayed a generic *"My summary"* list (Patient, Problems, Allergies, Medications, Immunizations, Results) and could create a SMART Health Link. I rebuilt it for older adults:

| Area | Starter | Health Snapshot |
| --- | --- | --- |
| Purpose and audience | General patient summary | Older adults going to an ER, walk-in clinic or new doctor |
| Allergies | Plain list | Red "allergy wristband" strip at the top. Amber when nothing is on file, pink when it could not load |
| Medicines | Raw list | Active only, duplicates removed, sorted A to Z, with a count, dose instructions and prescribed date |
| Conditions | All conditions | Active, recurring or relapsed only. Resolved and refuted entries hidden, duplicates removed |
| Measurements | Raw results | Table of the newest blood pressure, heart rate, weight, height and BMI, matched by LOINC code |
| Missing data | Not handled | Three clear states: *found*, *nothing on file*, *could not load* |
| Care-team checklist | None | Suggestions built from the record, plus the user's own questions |
| Accessibility | Default styling | 18px base text, larger-text toggle, WCAG AAA contrast, 48px touch targets, plain language, print layout, phone layout with a fixed share button |
| Patient sign-in | Sandbox list of about 10 patients, including many duplicates | Sandbox list limited to 3 older adults with useful records |
| Scopes | Included Immunization | Only the five resource types the app shows |
| Shared summary (IPS) | Included every raw entry | Uses the same cleaned-up data the patient saw, with an `emptyReason` on empty sections |

---

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox. The FHIR base URL is the `iss` built in `launch.html`: `https://launch.smarthealthit.org/v/r4/sim/<launch settings>/fhir`.

After sign-in, `loadRecord()` in `index.html` (around lines 321–340) runs five requests at the same time with `Promise.all`. Every request uses **`client.patient.id`**, the patient in context returned with the access token, never a hard-coded id.

| Resource | Request | What the app does with it |
| --- | --- | --- |
| **Patient** | `GET Patient/{id}` (`client.patient.read()`) | Name (prefers the `official` name), date of birth with age, and sex |
| **AllergyIntolerance** | `GET AllergyIntolerance?patient={id}` | Hides inactive, resolved or refuted entries. Shows the substance (`code`), reaction (`reaction.manifestation`), *High risk* if `criticality = high`, and the recorded date |
| **MedicationRequest** | `GET MedicationRequest?patient={id}&status=active` | Active prescriptions only. Removes duplicate names, sorts A to Z, shows the count, `dosageInstruction.text` and `authoredOn` |
| **Condition** | `GET Condition?patient={id}` | Keeps `clinicalStatus` active, recurrence or relapse, and drops refuted or entered-in-error. Removes duplicates and shows the onset date |
| **Observation** | `GET Observation?patient={id}&category=vital-signs&_sort=-date&_count=100` | Picks the newest reading for each LOINC code: blood pressure `85354-9` (systolic `8480-6` and diastolic `8462-4` components), heart rate `8867-4`, weight `29463-7`, height `8302-2`, BMI `39156-5` |

**How the resources relate:** every clinical resource points back to the patient through its `subject` or `patient` reference. That is why each search filters by `patient={id}`. Blood pressure is one Observation with two `component` values, not two separate Observations.

**How the responses are used:** a `search()` helper (around line 344) wraps `client.request(query, { pageLimit: 3, flat: true })`, which follows up to 3 pages of the search Bundle and returns a flat array. It returns `{ ok, items }`, so the page can tell *"nothing on file"* apart from *"could not load"* (Requirement 4). The same cleaned-up data then feeds three things: the summary screen, the care-team checklist, and the International Patient Summary used for the QR code.

---

## Requirement 3: SMART workflow and settings

**Library:** [fhir-client.js](https://github.com/smart-on-fhir/client-js) v3.0.1 (`FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`), loaded from jsDelivr.

### Settings (all in `launch.html`, around lines 47–86)

| Setting | Value | Explanation |
| --- | --- | --- |
| **Launch type** | Patient **standalone** launch | The app starts on its own from `launch.html`. No EHR opens it, so the app itself chooses the FHIR server. Patient context comes from the patient the user picks on the sandbox login page. |
| **FHIR server (`iss`)** | `https://launch.smarthealthit.org/v/r4/sim/<base64 settings>/fhir` | The R4 sandbox. The base64 part encodes the sandbox settings: launch type 3 (patient standalone), the three patient ids to offer on the login page, and "show the login page". fhir-client reads `{iss}/.well-known/smart-configuration` to **discover** the sandbox's `authorization_endpoint` and `token_endpoint`. |
| **Client ID** | `my_web_app` | Public identifier that names this app to the authorization server. It is **not a secret**: a browser app cannot keep one, so this is a public client with no client secret. It is also **not an access token**: it identifies the app, while the token is what grants access to the data. |
| **Scopes** | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/Condition.read patient/Observation.read` | `launch/patient`: ask the server to pick a patient during sign-in (patient context). `openid fhirUser`: return an ID token saying who signed in. Each `patient/X.read`: **read-only** access to resource type X, **for that patient only**. There are no write scopes, and only the five types the app shows. The server may grant fewer scopes than requested. If a type is not granted, that search fails and its section shows *"could not be loaded"* instead of crashing the page. |
| **Redirect URI** | `index.html`, which becomes `https://sssayana.github.io/Smart-App/index.html` | Where the sandbox sends the browser after approval, with `?code=…&state=…`. It must exactly match what the app sent in the authorization request (and, in a production EHR, the URI registered for the client), so a code can never be delivered to a site that is not this app. |

### Authorization flow

1. **`FHIR.oauth2.authorize()`** (`launch.html`, around line 70) reads the discovery document, creates a random `state` and a **PKCE** code verifier with its S256 `code_challenge`, saves them in `sessionStorage`, and redirects the browser to the sandbox `authorization_endpoint`.
2. **On the sandbox**, the user picks a patient, presses Login, then Approve. The sandbox redirects to the redirect URI with a one-time **authorization code**.
3. **`FHIR.oauth2.ready()`** (`index.html`, around line 299) runs when `index.html` loads. It checks that `state` matches, then POSTs the code plus the PKCE **code verifier** to the `token_endpoint`. It receives the **access token**, the granted scopes, the `patient` id (patient context) and the `id_token`.
4. `ready()` returns a **client** object that knows the FHIR base URL, the token and the patient. Every `client.request()` adds `Authorization: Bearer <access token>`, and that is how the FHIR requests in Requirement 2 are authorized.

PKCE matters here because a public client has no secret. Even if someone intercepted the authorization code, they could not exchange it for a token without the verifier, which never leaves this browser tab.

---

## Requirement 4: Accurate and understandable information

**How information is presented:** one page in the order a clinician would check: who the patient is, then allergies, medicines, conditions and measurements. It uses large text (18px base, with a toggle for 22px), WCAG AAA contrast (7:1 or higher), plain language, and dates written out (*Mar 15, 2021*). Each item shows where it came from, such as *Prescribed Mar 15, 2021* or *Since Feb 10, 2020*, so the user can see how current it is.

**Missing data is never shown as "none".** Each section handles three cases separately:

| Case | What the user sees |
| --- | --- |
| Data found | The list or table |
| Search worked but returned nothing | Amber note, for example: *"No allergies are on file in this record. This does not mean you have no allergies. Tell your provider about any allergies or reactions you have had."* |
| Search failed (network or permission) | Pink note: *"Your allergies could not be loaded right now. This is a connection problem, not a sign that you have none…"* |
| A single measurement is missing | *Not recorded* in that table row |
| A medicine has no dose text | *Dose instructions not recorded* |

The allergy strip uses colour to reinforce this: **red** = allergies on file, **amber** = nothing on file, **pink** = could not load. The text always says the same thing, so colour is never the only signal. The shared summary (IPS) does the same with `emptyReason`: *"No information available"* vs *"Could not be retrieved"*.

**Limitations communicated to the user:** an *About this summary* box at the bottom says the summary only shows what is in the connected system and may be incomplete or out of date, that "nothing on file" does not mean "none", that it is not medical advice, and that it is a demo with made-up patients. The line under the allergy strip names the data source.

---

## Requirement 5: Responsible development

**Synthetic data:** the app only connects to the SMART Health IT sandbox, which holds synthetic (made-up) patients. No real patient data is used anywhere in the app, the repository or the recording.

**Secret protection:**
- **No secrets in the code.** `my_web_app` is a public client id, and there is no client secret or API key in the repository.
- **Access tokens stay in the browser.** fhir-client keeps the token in `sessionStorage` for this tab only. It is never written to the repository, logged or sent anywhere except as the `Authorization` header to the sandbox FHIR server. **Sign out** clears `sessionStorage`.
- **The sandbox password** is a placeholder the sandbox accepts for demos. No real password is used.
- **The QR code's encryption key** is generated in the browser for each share. The encrypted file is uploaded to the SMART Health Link demo server, but the key sits only in the link's `#` fragment, which browsers never send to servers. The server cannot read the summary.
- **The recording** shows no tokens. I do not open browser storage or network headers, and fhir-client removes the `code` from the address bar after sign-in.

**Limitations:**
- Works only with the SMART Health IT **sandbox** and three synthetic patients listed in `launch.html`. Eleanor Smith's record was added to the public sandbox by another user, so it could change.
- Shows five resource types. Immunizations, lab results and procedures are not shown, and over-the-counter medicines are only prompted for in the checklist.
- Reads up to 3 pages of results per search and the newest 100 vital-sign Observations.
- Removes duplicates by display name, so two different entries with the same name would appear once.
- The QR code uses a **public demo** SMART Health Link server. Links have no passcode or expiry, so it is not suitable for real patient data.
- English only. Not yet tested with older adults themselves.

**Future work:** caregiver (proxy) access, translations, passcode and expiry on shared links, immunizations and recent lab results, and testing with older users.

---

## Requirement 6: Patient-facing "Kill the Clipboard" feature

**Applies:** yes. The app is used by patients, and it shares their record through an **International Patient Summary (IPS)**, a **SMART Health Link** and a **QR code**.

**What it shares:** the same cleaned-up data the patient sees: Patient, active allergies, active medicines, active conditions, and the newest of each vital sign.

**How it works** (`index.html`, `createHealthLink()` around line 569 and `ipsBundle()` around line 608):
1. **Build the IPS**: a FHIR `Bundle` of `type: document`. The first entry is a `Composition` (LOINC `60591-5`, *Patient summary Document*) with four sections: Allergies `48765-2`, Medications `10160-0`, Problems `11450-4` and Vital signs `8716-3`. Each section references its resources, or gives an `emptyReason`.
2. **Encrypt in the browser**: a random 256-bit key, using JWE `dir` + `A256GCM` (library: `jose`).
3. **Host the encrypted file** on the public SMART Health Link demo API (`api.vaxx.link`).
4. **Build the link**: `shlink:/` plus a base64url payload `{ url, key, label }`, opened through the viewer at `viewer.tcpdev.org`. The app draws this link as a QR code and also shows it as text.

**What the recipient sees:** scanning the QR code opens the SMART Health Link viewer. It decrypts the file in the recipient's browser and shows *International Patient Summary (Health Snapshot)* with Patient, Allergies and Intolerances, Medication, Active Problems and Vital Signs, and can save it as a PDF or as FHIR.

**How it reduces repeated data entry:** instead of writing out 10 medicines and an allergy on an intake form, or trying to remember them under stress, the patient shows one code. Staff get structured, standard (FHIR IPS) data they can read right away, or save as FHIR to bring into their system.

**What works now vs planned:**
- *Works:* building the IPS, encrypting it, hosting it, the QR code and link, and opening them in a standard viewer.
- *Planned:* a passcode and expiry for links, a choice of which sections to share, and hosting on a trusted server instead of the public demo.
