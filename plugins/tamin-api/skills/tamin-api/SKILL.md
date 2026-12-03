---
name: tamin-api
description: Help developers integrate with the official Iran Social Security Organization (Tamin) e-prescription APIs. Use for clinician authorization, eligibility, service catalogs, prescription submission and recovery, referrals, and facility fulfillment in any application.
---

# Tamin E-Prescription API

Use this skill to choose the wire contract, map application data, diagnose failures, and design pilot verification. The principal source is Tamin's 54-page Electronic Prescription Services Guide v1.9.7 (Solar Hijri 1405/04/20). The accompanying 2026-08-17 Insomnia export has 64 requests across authentication, reference data, prescribing, referrals, and nursing. The facility fulfillment flow comes from the separate Paraclinic Web API Guide v2.0.4. The August 2026 technical session supplies operational observations, explicitly marked below. Use examples to understand payload shape and the relevant official contract to check environment-specific behavior.

Identify the operation, environment, caller role, and identifiers before building a request. The API distinguishes prescribing by a clinician from fulfillment by a pharmacy or facility. A local login or phone OTP does not grant Tamin prescribing access.

## Clinician authorization

Prerequisites are a provisioned client, a registered redirect URI, access to the target environment, and an active clinician account. Use `account-pilot.tamin.ir` for pilot and `account.tamin.ir` for production.

1. Generate a fresh random PKCE verifier per login. Compute the S256 challenge as unpadded Base64URL of SHA-256 over the verifier's ASCII bytes. Bind the verifier, state, and callback to the same login session.
2. Redirect the clinician to `GET /auth/server/authorize` with `client_id`, `redirect_uri`, `response_type=code`, `code_challenge`, `code_challenge_method=S256`, and the session's state. The clinician signs in at Tamin.
3. Validate callback state and exchange the authorization code in the backend. Form-encode `grant_type=authorization_code`, `code`, `code_verifier`, `client_id`, and the same `redirect_uri` in `POST /auth/server/token`. The external Tamin form uses `application/x-www-form-urlencoded`.
4. The v2 flow uses `POST /auth/server/v2/token` and adds `audience` (the clinician's national code in the documented scenario). For renewal send `grant_type=refresh_token`, `refresh_token`, `client_id`, and `audience` as shown in the v1.9.7 examples on pp. 10–12. Those pages use inconsistent response-token naming. Verify the actual response keys and expiry against the provisioned client. The export request labeled as refresh is an authorization-code exchange.
5. Associate the token and reported expiry with the clinician and environment. Send `Authorization: Bearer <access_token>` to the service. Treat an HTML login or redirect page as distinct from a successful JSON API result.

**Session observation.** The ordinary PKCE exchange worked, with the code copied manually for the demo. `GET /auth/signout` returned HTML and the token still worked afterward. Test token renewal and server-side invalidation separately. Keep interactive reauthorization available when renewal fails. The contact did not identify an independent clinician eligibility API within the prescribing contract. A separate service inventory mentioned OTP and `inquiryDoctor`; confirm whether any such service belongs to the access granted to your application.

## Eligibility and reference data

Use `ep-test.tamin.ir` for prescription pilot endpoints and `soa.tamin.ir` for production. The production prescribing prefix is `/interface/epresc/SendEpresc/v2`. Each row shows the full pilot path and the production suffix unless the production path is explicitly marked full.

| Operation | Pilot | Production |
| --- | --- | --- |
| Eligibility GET | `/api/v2/patients/deserve-info/{requestBy}/{siamId}/{docId}/{patientId}` | Full path `/interface/epresc/patient/v2/deserve-info/{siamId}/{docId}/{patientId}` |
| Prescription types GET | `/api/v2/ws-prescription-type` | `/prescription-type` |
| Service types GET | `/api/v2/ws-service-type` | `/service-type` |
| Services GET | `/api/v2/ws-services?serviceType={type}` | `/services?service-type={type}` |
| Lab tariffs GET | `/api/v2/ws-par-taref` | `/par-taref` |
| Medication amount GET | `/api/v2/ws-drug-amount` | `/drug-amount` |
| Medication administration route GET | `/api/v2/ws-drug-usage` | `/drug-usage` |
| Medication timing GET | `/api/v2/ws-drug-instruction` | `/drug-instruction` |
| Physiotherapy plan and condition GET | `/api/v2/ws-ph-plan`, `/api/v2/ws-ph-illness` | `/ph-plan`, `/ph-illness` |
| Complaint and ICD-10 GET | `/api/complaint`, `/api/icd10/getAll` | `/complaint`, `/icd10/getAll` |
| Specialty GET | Export uses `/api/specials` | `/special/getAll` |
| Validate item rules POST | `/api/v2/check-rules-in-detail` | `/check-rules-in-detail` |

The export has the full `ws-drug-amount` spelling where the PDF truncates it. The PDF also shows an alternate pilot specialty path containing `/getAll`. Verify those paths in your pilot rather than propagating a transcription difference into production.

Check eligibility before prescribing. `patientId` is the patient's national code, `docId` is the clinician's medical council number, and pilot `requestBy` is the clinician's national code. Use the center's SIAM registration ID for a clinic. For an office, the v1.9.7 guide p. 26 describes using the medical council number in the SIAM slot. Distinguish an ineligible patient from authorization failure or service unavailability. Item-level coverage requires its own evidence.

## Select and map items

- Send the selected record's `wsSrvCode` as `srvId.srvCode`. A `gSrvCode` identifies the generic drug and may map to multiple ERX product codes. Preserve identifiers as strings, including leading zeros. Select the coding system from the record, since a numeric prefix alone cannot establish that distinction.
- Keep the catalog type and coding system with each imported item. The session showed Latin drug names and nullable metadata. If you enrich Persian or brand names using another catalog, such as a licensed data source from the Food and Drug Administration or Maksa, validate the code mapping and data version.
- Select `timesAday.drugAmntId` and `drugInstruction.drugInstId` for the medication form using the corresponding lists. Treat these as separate numeric IDs. Repeated prescriptions also require the effective date as documented.
- Lab items use service type `02` and `srvId.parTarefGrp.parGrpCode`. Example groups are `001` pathology, `002` genetics, `003` global genetics, and `004` clinical diagnostics. Apply each item's own group. Different lab tariff groups can coexist in one lab prescription according to the session. Send lab and radiology in separate requests.
- Imaging codes `03`, `04`, `05`, and `06` denote radiology, ultrasound, CT, and MRI respectively. Physiotherapy uses `13` with plan and condition fields from the dedicated sample.
- The optional `terminology` field identifies alternate Ministry of Health paraclinic codes. Omit it for the default catalog when the chosen example omits it. Check exact casing and ordering against the PDF p. 19 and a pilot request before enabling an alternate vocabulary.
- For dental services, use the appropriate with-tooth or without-tooth catalog, FDI tooth numbering where required, and the dental rules request. The checker uses the selected item, patient, clinician, tooth and current items in `allGridData`. The session demonstrated age and tooth-related rules. It did not establish general drug-interaction coverage.

## Submit a prescription

Send JSON to `POST https://ep-test.tamin.ir/api/v2/SendEpresc` in pilot or `POST https://soa.tamin.ir/interface/epresc/SendEpresc/v2` in production. The prescription header is the top level of the JSON. HTTP headers carry authorization and the content type.

| Field | Mapping |
| --- | --- |
| `patient`, `mobile` | Patient national code and phone as required by the prescription type |
| `docId`, `docNationalCode`, `docMobileNo` | Medical council number, national code, and registered clinician phone |
| `clientId` | Pilot prescription body uses clinician national code. OAuth `client_id` is a separate value. |
| `prescDate`, `expireDate` | Eight-digit Solar Hijri dates. Use the current pilot date for tests and choose an expiry valid for the prescription type. |
| `prescType.prescTypeId` | 1 medication, 2 paraclinic, 3 visit, 5 services, 6 referred services, 7 referral, 8 feedback, 9 hospitalization order |
| `noteDetailEprscs` | Array of items. A visit-only prescription has no service items. |
| `srvId.srvCode`, `srvId.srvType.srvType` | Service code and zero-padded service type from the correct catalog |
| `srvQty`, `dateDo`, `dose`, `repeat` | Positive quantity, effective date, additional instruction, and repeat data as applicable. PDF uses `dateDo`; some export examples use `dateDO`. Verify the accepted wire spelling for your case. |

Example pilot medication body. Replace all placeholder strings and the numeric examples with values appropriate to the authorized pilot identity and selected drug.

```json
{
  "patient": "<patientNationalCode>",
  "mobile": "<patientMobile>",
  "docId": "<medicalCouncilNumber>",
  "docNationalCode": "<doctorNationalCode>",
  "docMobileNo": "<doctorMobile>",
  "clientId": "<doctorNationalCode>",
  "prescDate": "<jalaliToday>",
  "expireDate": "<jalaliExpiry>",
  "prescType": { "prescTypeId": 1 },
  "noteDetailEprscs": [{
    "srvId": { "srvCode": "<selectedWsSrvCode>", "srvType": { "srvType": "01" } },
    "srvQty": 1,
    "timesAday": { "drugAmntId": 123 },
    "drugInstruction": { "drugInstId": 456 }
  }]
}
```

In the result, distinguish `head_EPRSC_ID` for subsequent operations from the patient-facing `trackingCode`. The session showed `data.result.trackingCode`. Read business fields such as `complemantary_Msg`, `error_Code`, and `error_Msg` with their wire spelling. Reads may use a `status/family/reason/traceId/data` envelope. Evaluate the business result even when HTTP succeeds.

## Read, edit, remove, and recover

| Operation | Pilot | Production suffix |
| --- | --- | --- |
| GET read | `/api/v2/ep/{headerID}/{docNationalCode}/{docId}/detail` | `/{headerID}/{docId}` |
| POST edit | `/api/v2/ep/update/{headerID}/{docNationalCode}/{docId}` | `/edit/{headerID}/{docId}` |
| POST remove | `/api/v2/ep/{headerID}/{docNationalCode}/{docId}` | `/remove/{headerID}/{docId}` |

Use the original clinician and client. Editable prescriptions can be changed once before a pharmacy or paraclinic center acts on them. Visits and medical services cannot be edited under the documented flow. Send the full intended item array. Adding, changing, or omitting an entry respectively adds, updates, or removes it. Removal is documented through the end of the registration day. The contact reported a pilot lab edit problem. The medication edit demo re-read the prescription to check replacement.

If submission times out after dispatch, record an unknown outcome and retain the operation ID, caller, environment, time, and available Tamin identifiers. Read the prescription by header ID if available. Otherwise reconcile through the supported portal or provider assistance before another send. A background retry should resume the original operation and check whether it already registered. Verify who sends patient notifications for your contract. In the integration discussed in the session materials, Tamin sent the tracking SMS.

## Referrals and feedback

1. The source clinician submits type 7. Each `noteDetailsReferralList` entry includes `docSpecReferred.specCode` from the specialty list, ICD-10 codes in `icd10s[].icdId`, and SNOMED CT complaint codes in `complaints[].id`. Also map `message`, `referralHijriDate`, and `quantity`. The contact stated a referral date between tomorrow and three months ahead. Quantity 3 was a sample choice. Retain the tracking code.
2. The destination clinician checks available referrals with `GET /api/v2/referral/count/{nationalCode}/{docId}` in pilot. Read by tracking code via `GET /api/v2/ep/findNoteReferral/{nationalCode}/{docId}/{trackingCode}`. The two-argument `findNoteReferral/{masterId}/{nationalCode}` is a separate read. Confirm identity roles for the specific route. The PDF covers referrals on pp. 16–25 and 34–43.
3. In pilot, get `/api/referral-feedback/question-list` and `/api/referral-feedback/answer-list`. Submit type 8 with a top-level `referralFeedbackList`. Each entry has `questionId`, `answerId.drugAnswerId`, and `comments`. The example also includes top-level `comments`.
4. Set `referralFeedbackId` from the verified referral linkage. The demo pointed to `data.id` and later discussed master and parent IDs. The representative deferred confirmation. Keep record ID, master ID, parent ID, prescription header ID, and tracking code separately. Confirm by reading the destination clinician's feedback back on the same referral under the source identity.
5. Pilot follow-up examples include `/api/v2/referral/referredList/{nationalCode}` for referrals with recent feedback (three days), `/api/noteDetailsReferral/forward/{referralId}` for feedback entries, and `/api/noteDetailsReferral/noteheads/{id}/{masterParent}` for details.

## Facility fulfillment and nursing

For paraclinic fulfillment use the authorized facility identity and Bearer JWT. RequestList takes patient national code, tracking code, and `parID`. Read the prescription, prescriber, type, requested quantity, and `QTY_REMAINING`. Submit RequestParPresc with the authorized facility, prescription ID, and completed items within that balance. Retain the confirmation ID and result. ReferRequest returns the item to the clinician with a reason. RegisterTheDiagnosis, DeleteParPresc, and document retrieval are separate operations. Dialysis, physiotherapy sessions, and radiotherapy have type-specific workflows. A session is distinct from initial fulfillment.

The fulfillment manual uses `/medportal/api/` in places and samples use `/api/ParaClinic/` or related service paths, including `https://darmanapi.tamin.ir/api/ParaClinic/ParaEPresc/RequestList` in the August export. Check the provisioned host, facility roles, parameter casing and Asnd/Asnad spelling in the applicable contract before building a client.

The export includes pilot `GET /api/v2/cartable-nurse/get-all/{siamId}/{nationalCode}` and `POST /ep/api/v2/cartable-nurse/save`. The PDF separately documents hospitalization workflows. Nursing could not be exercised during the meeting because a suitable SIAM ID was unavailable. Obtain facility access and test with authorized pilot data.

## Technical session evidence

| Approximate time | Observation to retain |
| --- | --- |
| 00:00–07:30 | The clinician needed an existing Tamin account. Ordinary PKCE worked. A request labeled as refresh used the authorization-code grant and audience. Signout returned HTML, and the existing token remained usable in the demo. |
| 07:30–15:00 | Use current-date pilot data and check eligibility first. Patient data was masked. The prescribing portal worked while the fulfillment portal was unavailable in that segment. The spoken explanation of patient versus clinician national code for read/edit differed from the PDF. The demo reused the same national code for both roles. |
| 15:00–21:30 | Dental rules included age and tooth. The medication edit array was re-read after submission. The contact reported a pilot lab edit issue. |
| 21:30–31:30 | The contact explained generic and product codes, the submitted `wsSrvCode`, nullable catalog fields, optional alternate coding, mixed lab tariff groups, and form-specific medication instructions. |
| 31:30–47:30 | The demo created and retrieved a referral, chose specialty, complaint and diagnosis codes, and built the feedback question/answer payload. |
| 47:30–51:24 | The referral master/parent mapping still needed a pilot check. Nursing needed a facility SIAM ID. The representative pointed developers to the portal announcements for new services. |

## Pilot acceptance

- Verify PKCE, authorized reads, expiry, refresh, and signout with an authorized account. Record observed status and timing without credentials or medical data.
- Use distinct clinician and patient national codes. Compare eligibility, submit, read, and edit against the portal.
- Test two products under one generic code. Compare the selected product code, quantity, instructions, internal ID, and tracking code after readback.
- Submit lab items from two tariff groups and a separate imaging prescription. Compare permitted and completed quantities with an authorized facility.
- Change one item and omit another to check replacement. Test same-day removal on a separate prescription.
- Simulate a lost response after registration. Verify reconciliation and one final prescription before resending.
- Complete referral and feedback under the two roles. Verify linkage by readback. Test nursing only once a suitable facility identity is available.

Use synthetic fixtures for local development. Keep credentials, authorization codes, tokens, cookies, national IDs, phone numbers, and patient data out of shared samples and logs. A bundled sample documents a shape. It provides no account or access to Tamin.