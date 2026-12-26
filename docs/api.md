# API reference

[Back to the README](../README.md)

While the service is running, interactive documentation is available at `/docs`.

## `GET /health`

Returns `200` with `{"status": "ok"}`.

## `POST /analyze-ticket`

### Request

| Field | Type | Required | Notes |
|---|---|---|---|
| `ticket_id` | string | Yes | Returned unchanged |
| `complaint` | string | Yes | Must not be blank |
| `language` | string | No | `en`, `bn`, or `mixed`. Detected from the text if missing or unrecognized |
| `channel` | string | No | `in_app_chat`, `call_center`, `email`, `merchant_portal`, or `field_agent` |
| `user_type` | string | No | `customer`, `merchant`, `agent`, or `unknown` |
| `campaign_context` | string | No | Accepted but not used |
| `transaction_history` | array | No | Leave it out or send `[]` if there is none. `null` is rejected |
| `metadata` | object | No | Accepted but not used |

`channel` and `user_type` are only passed to the LLM. They don't affect the rule-based verdict. Unrecognized values in `language`, `channel`, and `user_type` don't cause an error.

Each transaction can have these fields, all optional:

| Field | Type | Expected values |
|---|---|---|
| `transaction_id` | string | Copied into replies, so it must be a clean ID |
| `timestamp` | string | ISO 8601 |
| `type` | string | `transfer`, `payment`, `cash_in`, `cash_out`, `settlement`, `refund` |
| `amount` | number | Amount in BDT |
| `counterparty` | string | Phone number, merchant, or agent |
| `status` | string | `completed`, `failed`, `pending`, `reversed` |

### Response

| Field | Type | Values |
|---|---|---|
| `ticket_id` | string | Same as the request |
| `relevant_transaction_id` | string or null | `null` when no single transaction fits |
| `evidence_verdict` | string | `consistent`, `inconsistent`, `insufficient_data` |
| `case_type` | string | `wrong_transfer`, `payment_failed`, `refund_request`, `duplicate_payment`, `merchant_settlement_delay`, `agent_cash_in_issue`, `phishing_or_social_engineering`, `other` |
| `severity` | string | `low`, `medium`, `high`, `critical` |
| `department` | string | `customer_support`, `dispute_resolution`, `payments_ops`, `merchant_operations`, `agent_operations`, `fraud_risk` |
| `agent_summary` | string | Short summary for the support agent |
| `recommended_next_action` | string | Suggested next step for the agent |
| `customer_reply` | string | Bangla when the language is `bn`, otherwise English |
| `human_review_required` | boolean | |
| `confidence` | number or null | 0 to 1. In rules-only mode it is a fixed value for each outcome, not a probability |
| `reason_codes` | array or null | Short labels explaining the verdict |

[`sample_outputs.json`](../sample_outputs.json) has a recorded response for each of the 10 sample cases. Eight were recorded with the LLM on, so their summaries, confidence, and reason codes can differ from rules-only output.

### Errors

| Status | `error` | Cause |
|---|---|---|
| `400` | `invalid_request` | Invalid JSON, a missing required field, or a wrong type |
| `422` | `unprocessable_entity` | Blank complaint |
| `500` | `internal_error` | Unexpected failure. No internal details are returned |

```json
{"error": "unprocessable_entity", "detail": "complaint must not be empty."}
```

The API has no authentication and accepts requests from any origin.
