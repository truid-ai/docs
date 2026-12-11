
## Prerequisites for NADRA MBVS / BVS

For NADRA verification (**MBVS** or **BVS**), TruID needs the user's **CNIC number** and
**mobile number** to perform the NADRA call. These two values must be provided up front —
pass them during the **generate-token** call so they are associated with the session
before face/fingerprint capture and the subsequent NADRA verification take place.

-   **CNIC number** — the 13-digit citizen number (CNIC) to be verified against the
	National Citizen Database.
-   **Mobile number** — the citizen's registered contact number, required by NADRA for the
	verification request.

Without both values passed at the generate-token step, the NADRA MBVS/BVS call cannot be
made.

-   Sample generate-token call with the CNIC and mobile number:
	``` curl
	curl --location --request POST '<truID backend URL>/generate-token/' \
	--header 'Authorization: Api-Key <API-KEY goes here>' \
	--header 'Content-Type: application/json' \
	--data-raw '{
		"cnic": "6117171856949",
		"mobile_number": "03123456789"
	}'
	```
	This returns the token used to create the verification session:
	``` json
	{
		"token": "<token>"
	}
	```

## Getting Data From server

-   Session data can be queried using this endpoing.
	``` curl
	curl --location --request GET '<truID backend URL>/sessions/<session-id>' --header 'Authorization: Api-Key <API-KEY goes here>'
	```
	This returns the session object, the structure of which is 
	``` json
	{
		"agent": null,
		"chosen_agent": null,
		"report": {
			"latitude": 33.6460517,
			"longitude": 72.9963649,
			"ip_address": "127.0.0.1",
			"user_agent": "M2012K11AG",
			"undertaking": {
				"report": {},
				"status": true
			},
			"face_liveness": {
				"report": [
					{
						"key": "image_integrity",
						"value": "done",
						"children": [
							{
								"key": "face_present",
								"value": "done"
							}
						]
					},
					{
						"key": "face_integrity",
						"value": "done",
						"children": [
							{
								"key": "correct_action_performed",
								"value": "done"
							}
						]
					},
					{
						"key": "visual_authenticity",
						"value": "done",
						"children": [
							{
								"key": "face_match",
								"value": "done"
							}
						]
					}
				],
				"status": true,
				"retries": 1,
				"challenge": "left",
				"challenge_pose": "left"
			},
			"data_extraction": {
				"status": true
			},
			"document_capture": {
				"report": {
					"card": "SmartCNIC",
					"ocr_retries": 1,
					"extracted_data": {
						"Name": "string",
						"Gender": "string",
						"Father Name": "string",
						"Date of Birth": "string",
						"Date of Issue": "string",
						"Date of Expiry": "string",
						"Country of Stay": "string",
						"Identity Number": "string",
                                                "Permanent Address": "string",
                                                "Temporary Address": "string"
					},
					"document_report": {
						"key": "data_validation",
						"value": "done",
						"children": [
							{
								"key": "issue_date_validation",
								"value": true
							},
							{
								"key": "expiry_date_validation",
								"value": true
							},
							{
								"key": " age_validation",
								"value": true
							},
							{
								"key": "gender_validation",
								"value": true
							},
							{
								"key": " id_number_validation",
								"value": true
							}
						]
					}
				},
				"status": true
			},
			"fingerprint_capture": {
				"report": {
					"hand": "right_4",
					"ring": 60,
					"index": 60,
					"thumb": null,
					"little": 60,
					"middle": 60,
					"retries": 0
				},
				"status": true
			},
			"nadra_verification": {
				"status": true,
				"report": {
					"method": "mbvs",
					"citizen_number": "",
					"fingerprint": {
						"matched": true,
						"matched_finger_index": 1,
						"result": "MATCH",
						"code": 100,
						"message": "successful",
						"timestamp": "2026-09-14T11:39:14.052311Z"
					},
					"face": {
						"attempted": true,
						"matched": true,
						"result": "MATCH",
						"code": 100,
						"message": "successful",
						"timestamp": "2026-09-14T11:39:14.052311Z"
					},
					"citizen_data": <citizen data will be returned according to contract with NADRA>,
					"session_id": "1001100000000195841",
					"timestamp": "2026-09-14T11:39:14.052311Z"
				}
			},
			"document_authenticity": {
				"report": [
					{
						"key": "visual_authenticity",
						"value": true,
						"children": [
							{
								"key": "template conformance",
								"value": true
							},
							{
								"key": "document_originality",
								"value": true
							}
						]
					},
					{
						"key": "data_validation",
						"value": "done",
						"children": [
							{
								"key": "issue_date_validation",
								"value": true
							},
							{
								"key": "expiry_date_validation",
								"value": true
							},
							{
								"key": " age_validation",
								"value": true
							},
							{
								"key": "gender_validation",
								"value": true
							},
							{
								"key": " id_number_validation",
								"value": true
							}
						]
					}
				],
				"status": true
			},
			"id_to_selfie_matching": {
				"report": {},
				"status": true
			},
			"document_backside_capture": {
				"report": {},
				"status": true
			}
		},
		"created_at": "2022-09-14T11:39:14.052311Z",
		"status": "Verified",
		"reference_frame": base64_string or null,
		"face_frame": base64_string or null,
		"agent_frame": null,
		"agent_pose_frame": null,
		"back_frame": base64_string or null,
		"pose_frame": null,
		"parsed_user_agent": "M2012K11AG",
		"authentication_video": null,
		"id": 5245,
		"time_consumed": "161.634052",
		"meta": "meta"
	}
	```

## NADRA MultiBioVeriSys (MBVS) Verification

After the **face** and **fingerprint** are captured, TruID calls NADRA's
MultiBioVeriSys (MBVS v1.2) service to verify the captured biometrics (photograph +
fingerprint) against the National Citizen Database. The outcome is written back into the
session under the `nadra_verification` key of `report`.

### `nadra_verification` structure

```json
"nadra_verification": {
	"status": true,                       // overall match: true only when BOTH face and fingerprint matched
	"report": {
		"method": "mbvs",                 // verification method used
		"citizen_number": "",             // citizen number (CNIC) verified
		"fingerprint": {
			"matched": true,              // true if the fingerprint modality matched
			"matched_finger_index": 1,    // 1-10 index of the finger that matched (0 if none)
			"result": "MATCH",            // "MATCH" | "NOT_MATCH"
			"code": 100,                  // NADRA response code (see table below)
			"message": "successful",      // NADRA response message
			"timestamp": "2026-09-14T11:39:14.052311Z"
		},
		"face": {
			"attempted": true,            // whether facial verification was attempted
			"matched": true,              // true if the facial modality matched
			"result": "MATCH",            // "MATCH" | "NOT_MATCH"
			"code": 100,                  // NADRA response code (see table below)
			"message": "successful",      // NADRA response message
			"timestamp": "2026-09-14T11:39:14.052311Z"
		},
		"citizen_data": <citizen data will be returned according to contract with NADRA>, // present on success, else null
		"session_id": "1001100000000195841", // NADRA MBVS session id (billable entry)
		"timestamp": "2026-09-14T11:39:14.052311Z"
	}
}
```

Finger index mapping for `matched_finger_index`:

| Index | Finger | Index | Finger |
| ----- | ------------ | ----- | ----------- |
| 1 | RIGHT_THUMB | 6 | LEFT_THUMB |
| 2 | RIGHT_INDEX | 7 | LEFT_INDEX |
| 3 | RIGHT_MIDDLE | 8 | LEFT_MIDDLE |
| 4 | RIGHT_RING | 9 | LEFT_RING |
| 5 | RIGHT_LITTLE | 10 | LEFT_LITTLE |

### Result scenarios

-   **Both matched (success)** — `status: true`, both `face.result` and
	`fingerprint.result` are `"MATCH"`, `code` is `100`, and `citizen_data` holds the
	NADRA citizen record. The MBVS session is closed by NADRA.

	```json
	"nadra_verification": {
		"status": true,
		"report": {
			"method": "mbvs",
			"fingerprint": { "matched": true, "result": "MATCH", "code": 100, "message": "successful" },
			"face": { "matched": true, "result": "MATCH", "code": 100, "message": "successful" },
			"citizen_data": <citizen data will be returned according to contract with NADRA>,
			"session_id": "1001100000000195841"
		}
	}
	```

-   **Face matched, fingerprint did not** — `status: false`, `face.result: "MATCH"`,
	`fingerprint.result: "NOT_MATCH"`, `code` is `122`. TruID retries the remaining fingers
	from NADRA's allowed list (up to 8 attempts total) before reporting failure.

	```json
	"nadra_verification": {
		"status": false,
		"report": {
			"method": "mbvs",
			"fingerprint": { "matched": false, "result": "NOT_MATCH", "code": 122, "message": "facial/fingerprint modalities could not be verified" },
			"face": { "matched": true, "result": "MATCH", "code": 122 },
			"citizen_data": null
		}
	}
	```

-   **Fingerprint matched, face did not** — `status: false`,
	`fingerprint.result: "MATCH"`, `face.result: "NOT_MATCH"`, `code` is `127`. In this
	case TruID will retry with a **face recapture one more time**, re-sending only the
	photograph (the matched fingerprint is not sent again) against the same MBVS session.

	```json
	"nadra_verification": {
		"status": false,
		"report": {
			"method": "mbvs",
			"fingerprint": { "matched": true, "result": "MATCH", "code": 127 },
			"face": { "matched": false, "result": "NOT_MATCH", "code": 127, "message": "facial/fingerprint modalities could not be verified" },
			"citizen_data": null
		}
	}
	```

### NADRA MBVS response codes

| Code | Message |
| ---- | --------------------------------------------------------------- |
| 100 | successful |
| 104 | invalid session id |
| 106 | invalid franchisee id |
| 107 | invalid citizen number |
| 108 | citizen verification Service is down. Please try again later. |
| 109 | exception: System has encountered an exception. |
| 110 | citizen number is not verified |
| 111 | fingerprints does not exist in citizen database |
| 112 | error generating session id |
| 115 | invalid service provider transaction id |
| 116 | citizen number does not exist in test data lookup |
| 118 | finger verification has been exhausted for current finger. |
| 119 | verification limit for current citizen number has been exhausted |
| 120 | invalid input finger template |
| 121 | invalid finger index |
| 122 | facial/fingerprint modalities could not be verified |
| 123 | invalid finger template type |
| 124 | contact number is not valid |
| 127 | facial/fingerprint modalities could not be verified |
| 142 | cnic does not exists in NADRA database |
| 151 | no request found against citizen number/transaction id |
| 152 | last verification was not successful |
| 175 | transaction id already exist |
| 176 | citizen number does not exist client lookup data |
| 180 | daily verification limit has been exhausted for testing |
| 184 | invalid area name |
| 186 | invalid longitude |
| 187 | invalid latitude |
| 201 | session has been expired |
| 202 | verification was successful therefore session has been expired |
| 260 | invalid client branch id |
| 261 | invalid client session id |
| 262 | invalid client machine identifier |
| 263 | invalid client timestamp |
| 300 | verification not allowed after office hours and on holidays |
| 317 | total verification quota has been exhausted |
| 318 | daily verification quota has been exhausted |
| 319 | contact number is not registered against citizen |

## NADRA BVS (Biometric Verification System) Verification

BVS is NADRA's **Biometric Verification System** and performs **fingerprint-only**
verification against the National Citizen Database (no facial modality). TruID uses BVS
when only fingerprint verification is required.

### Capture and retry flow

1.  TruID captures both four-finger slaps — **`left_4`** (left index, middle, ring, little)
	and **`right_4`** (right index, middle, ring, little).
2.  NADRA BVS is called with the captured fingerprints.
3.  If **not matched**, TruID retries once more with **`left_4`, `right_4`**.
4.  If still **not matched**, TruID retries with **`left_thumb`, `right_thumb`**.
5.  If none of the attempts match, the verification is reported as failed.

### `nadra_verification` structure (BVS)

```json
"nadra_verification": {
	"status": true,                       // true only when the fingerprint matched
	"report": {
		"method": "bvs",                  // verification method used (fingerprint only)
		"citizen_number": "",             // citizen number (CNIC) verified
		"fingerprint": {
			"matched": true,              // true if any captured finger matched
			"matched_finger_index": 2,    // 1-10 index of the finger that matched (0 if none)
			"result": "MATCH",            // "MATCH" | "NOT_MATCH"
			"code": 100,                  // NADRA response code (see MBVS table above)
			"message": "successful",      // NADRA response message
			"timestamp": "2026-09-14T11:39:14.052311Z"
		},
		"citizen_data": <citizen data will be returned according to contract with NADRA>, // present on success, else null
		"session_id": "1001100000000195841", // NADRA BVS session id (billable entry)
		"timestamp": "2026-09-14T11:39:14.052311Z"
	}
}
```

> Note: BVS has **no `face` block** in the report — only the `fingerprint` modality is
> verified. The response codes are the same as the NADRA MBVS response codes listed above.

### Result scenarios

-   **Matched (success)** — `status: true`, `fingerprint.result: "MATCH"`, `code` is `100`,
	and `citizen_data` holds the NADRA citizen record. The BVS session is closed by NADRA.

	```json
	"nadra_verification": {
		"status": true,
		"report": {
			"method": "bvs",
			"fingerprint": { "matched": true, "matched_finger_index": 2, "result": "MATCH", "code": 100, "message": "successful" },
			"citizen_data": <citizen data will be returned according to contract with NADRA>,
			"session_id": "1001100000000195841"
		}
	}
	```

-   **Not matched** — `status: false`, `fingerprint.result: "NOT_MATCH"`. Reported only
	after all retry attempts (`left_4`/`right_4` twice, then `left_thumb`/`right_thumb`) have
	been exhausted without a match.

	```json
	"nadra_verification": {
		"status": false,
		"report": {
			"method": "bvs",
			"fingerprint": { "matched": false, "matched_finger_index": 0, "result": "NOT_MATCH", "code": 110, "message": "citizen number is not verified" },
			"citizen_data": null
		}
	}
	```

