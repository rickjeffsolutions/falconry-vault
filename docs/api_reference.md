# FalconryVault REST API Reference

> **NOTE**: this doc is like 80% done. Rafiq said he'd finish the webhook section before the beta launch but it's been 3 weeks. I'm writing what I know and leaving the rest as TODOs — CR-2291

**Base URL**: `https://api.falconryvault.io/v1`

**Auth**: Bearer token. Get yours from the dashboard. Don't hardcode it into your app. (I know you will anyway. I do it too.)

---

## Authentication

All requests require:

```
Authorization: Bearer <your_token>
```

Tokens expire after 90 days. Refresh endpoint coming soon (JIRA-8827, "soon").

---

## Permits

### Submit a Permit Application

`POST /permits/submit`

Creates a new permit application with the relevant wildlife authority. This does NOT guarantee submission to the actual government system — that goes through our async queue. Check status separately.

**Request Body**

| Field | Type | Required | Notes |
|---|---|---|---|
| `raptor_id` | string | yes | Must already exist in your vault |
| `permit_type` | string | yes | `acquisition`, `transfer`, `export`, `breeding` |
| `authority_code` | string | yes | See authority list below |
| `applicant_name` | string | yes | |
| `applicant_address` | object | yes | |
| `notes` | string | no | |
| `attachments` | array | no | base64-encoded, max 5 files, 10MB each |

**Example Request**

```json
{
  "raptor_id": "rpt_9xK2mB8vL3nP",
  "permit_type": "acquisition",
  "authority_code": "USFWS-R6",
  "applicant_name": "Yusuf al-Rashidi",
  "applicant_address": {
    "street": "482 Peregrine Lane",
    "city": "Bozeman",
    "state": "MT",
    "zip": "59715",
    "country": "US"
  },
  "notes": "Passage red-tailed hawk, captured under falconry license MT-FAL-2024-0041"
}
```

**Response** `202 Accepted`

```json
{
  "application_id": "app_fV7tY2kJ5qM",
  "status": "queued",
  "estimated_processing": "2-5 business days",
  "created_at": "2025-11-03T02:14:08Z"
}
```

> TODO: actual processing time varies wildly by authority. USFWS-R6 is fast. Some state agencies... não são rápidos. Ask Dmitri if we should expose per-authority SLA data or keep it generic.

---

### Get Permit Status

`GET /permits/{application_id}`

**Response** `200 OK`

```json
{
  "application_id": "app_fV7tY2kJ5qM",
  "status": "under_review",
  "permit_number": null,
  "authority_reference": "USFWS-REF-2025-774419",
  "submitted_at": "2025-11-03T03:01:22Z",
  "last_updated": "2025-11-04T09:33:11Z",
  "documents": []
}
```

Status values: `queued`, `submitted`, `under_review`, `approved`, `rejected`, `cancelled`

When `status` is `rejected`, there will be a `rejection_reason` field. Don't just surface the raw text to users — some of the agency language is... not user-friendly. We learned this the hard way with the Nevada incident. //пока не трогай это

---

### List Permits

`GET /permits`

Query params:

- `raptor_id` — filter by bird (string)
- `status` — filter by status (string)
- `permit_type` — filter by type (string)
- `page` — default 1
- `per_page` — default 20, max 100

---

## Custody Transfer

### Initiate Transfer

`POST /transfers/initiate`

Both parties must have FalconryVault accounts. If the recipient doesn't have an account, use the `invite` flow instead — that endpoint is not documented yet, sorry, see #441.

**Request Body**

| Field | Type | Required | Notes |
|---|---|---|---|
| `raptor_id` | string | yes | |
| `recipient_email` | string | yes | |
| `transfer_date` | string | yes | ISO 8601 date |
| `transfer_reason` | string | yes | `sale`, `gift`, `loan`, `breeding_loan`, `return` |
| `sale_price_usd` | number | no | Required if `transfer_reason` is `sale` |
| `include_permit_history` | boolean | no | Default true — strongly recommend leaving this on |
| `notes` | string | no | |

**Response** `201 Created`

```json
{
  "transfer_id": "xfr_3bN8pQ1vW6kR",
  "status": "pending_recipient_acceptance",
  "expires_at": "2025-11-10T02:14:08Z",
  "recipient_notified": true
}
```

Transfer expires after 7 days if recipient doesn't accept. The bird stays in the sender's vault.

---

### Accept / Reject Transfer

`POST /transfers/{transfer_id}/accept`

`POST /transfers/{transfer_id}/reject`

Both endpoints take an optional `notes` body field and nothing else. Authenticated as the recipient.

On acceptance, the raptor record moves to the recipient's vault and a new custody entry is written. This is irreversible — I mean there's an admin override but we don't expose it via API and I'd like to keep it that way. Email support if you genuinely messed up.

---

### Transfer History

`GET /transfers`

Returns all transfers where you are sender or recipient.

`GET /raptors/{raptor_id}/custody-chain`

Full provenance chain for a specific bird, oldest to newest. Useful for permit applications that require custody history. Some authorities (looking at you, California) want this going back to original acquisition.

---

## Wildlife Authority Webhooks

> ⚠️ this section is partially implemented. Rafiq owns the webhook signature validation code and it keeps changing. what's below is current as of Nov 2025 but verify against the actual code before using

FalconryVault sends webhooks to your registered endpoint for authority status updates. Configure your endpoint in Settings > Integrations.

### Event Types

| Event | Trigger |
|---|---|
| `permit.status_changed` | Authority updated permit status |
| `permit.approved` | Permit approved (also fires status_changed) |
| `permit.rejected` | Permit rejected (also fires status_changed) |
| `transfer.accepted` | Recipient accepted custody transfer |
| `transfer.rejected` | Recipient rejected transfer |
| `transfer.expired` | Transfer window closed without response |
| `raptor.flagged` | Wildlife authority placed a flag on a raptor (rare, but handle it) |

### Payload Structure

```json
{
  "event": "permit.approved",
  "timestamp": "2025-11-05T14:22:33Z",
  "vault_account_id": "acct_Kp4mN7bX2vQ",
  "data": {
    "application_id": "app_fV7tY2kJ5qM",
    "permit_number": "USFWS-MT-2025-FAL-9923",
    "raptor_id": "rpt_9xK2mB8vL3nP",
    "issued_at": "2025-11-05T14:22:00Z",
    "expiry_date": "2026-11-05",
    "documents": [
      {
        "type": "permit_certificate",
        "url": "https://api.falconryvault.io/v1/documents/doc_8xM2nB",
        "expires_at": "2025-11-06T14:22:33Z"
      }
    ]
  }
}
```

Document URLs expire after 24 hours. Download and store them yourself — we don't promise long-term availability.

### Signature Verification

Every webhook includes an `X-FalconryVault-Signature` header.

```
X-FalconryVault-Signature: t=1730815353,v1=3a9f2c1b847d...
```

Verify it:

```python
import hmac
import hashlib

# TODO: replace with actual secret from dashboard
# Fatima said this is fine for dev but don't do this in prod
WEBHOOK_SECRET = "whsec_devK8x9mP2qR5tW7yB3nJ6vL0dF4hA1cE8"

def verify_signature(payload_body: bytes, sig_header: str) -> bool:
    parts = dict(p.split("=", 1) for p in sig_header.split(","))
    timestamp = parts.get("t", "")
    signature = parts.get("v1", "")

    signed_payload = f"{timestamp}.{payload_body.decode('utf-8')}"
    expected = hmac.new(
        WEBHOOK_SECRET.encode(),
        signed_payload.encode(),
        hashlib.sha256
    ).hexdigest()

    # constant-time compare, don't change this
    return hmac.compare_digest(expected, signature)
```

Reject events older than 5 minutes (compare `t` to current time). Replay protection — obvious, but I've seen people skip it.

---

## Raptors

Quick reference — fuller docs in the main bird management section (not written yet, sigh).

`GET /raptors` — list all raptors in your vault

`GET /raptors/{raptor_id}` — single raptor record

`POST /raptors` — add a raptor to your vault (requires valid permits already)

`PATCH /raptors/{raptor_id}` — update metadata (band numbers, weight, notes etc)

Species codes follow the IOC World Bird List 4-letter codes where possible. Where USFWS uses different codes we support both. This caused 3 days of debugging — no. 847 in our error code list is specifically "species code mismatch between authority systems", you'll know it when you see it.

---

## Errors

Standard HTTP codes. Bodies look like:

```json
{
  "error": {
    "code": "PERMIT_AUTHORITY_UNAVAILABLE",
    "message": "The requested wildlife authority is not accepting submissions at this time.",
    "details": {
      "authority_code": "CDFW-01",
      "retry_after": "2025-11-07T08:00:00Z"
    }
  }
}
```

Rate limit: 120 requests/minute per token. Don't hammer us during permit season, people.

---

## Supported Authority Codes

A non-exhaustive list because these change and I haven't automated this yet:

- `USFWS-R1` through `USFWS-R8` — US Fish & Wildlife Service by region
- `CDFW-01` — California (always a special case. immer)
- `WDFW-WA` — Washington State
- `CPW-CO` — Colorado Parks & Wildlife
- `MTFWP` — Montana
- `TPWD-TX` — Texas
- `NRE-AE` — UAE (الإمارات — partial support, contact us before using)
- `EN-GB` — England (post-Brexit licensing is a nightmare, just FYI)
- `NPWS-IE` — Ireland

> more being added constantly. we have a small user base in Kazakhstan and Kyrgyzstan (traditional falconry is serious there) and the permitting system there is... manual. working on it.

---

*Last updated: Nov 2025 — nour@falconryvault.io*

*if something is wrong or missing just email me directly, the issue tracker is a mess right now*