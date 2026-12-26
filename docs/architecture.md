# Architecture

[Back to the README](../README.md)

The service is stateless. Each request passes through the rule engine, an optional LLM review, and a safety layer. [`app/pipeline.py`](../app/pipeline.py) runs the steps in order.

## 1. Rule engine

[`app/rule_engine.py`](../app/rule_engine.py) always runs and always produces a complete verdict.

### Classification

The complaint is searched for keywords in English, Bangla script, and romanized Bangla. When several case types match, the first one in this list wins:

1. `phishing_or_social_engineering`
2. `duplicate_payment`
3. `agent_cash_in_issue`
4. `merchant_settlement_delay`
5. `payment_failed`
6. `wrong_transfer`
7. `refund_request`

If nothing matches, the case type is `other`. Phishing cases skip transaction matching and are escalated straight away.

### Transaction matching

If the complaint contains a transaction ID from the history, that transaction is used. Otherwise each transaction is scored:

| Signal | Points |
|---|---:|
| Amount appears in the complaint | 3 |
| Type matches a word in the complaint, such as "sent" or "recharge" | 2 |
| Failed transaction, for a failed-payment complaint | 2 |
| Cash-in, for an agent cash-in complaint | 2 |
| Settlement, for a settlement complaint | 2 |
| Transfer, for a wrong-transfer complaint | 1 |

The highest score wins, and a transaction with no points is never matched. If several transactions tie, the result depends on the case:

- **Duplicate payment:** the latest of the tied transactions is chosen as the suspected duplicate.
- **Anything else:** no transaction is chosen. The verdict is `insufficient_data`, and the reply asks the customer for more detail.

### Evidence verdict

| Verdict | When it is used |
|---|---|
| `consistent` | A transaction was matched |
| `inconsistent` | A wrong-transfer claim, but the history has at least two other transfers to the same recipient |
| `insufficient_data` | No match, a tie, a vague complaint, or a phishing report |

### Routing

| Case type | Department | Severity | Human review |
|---|---|---|---|
| `wrong_transfer` | `dispute_resolution` | high | Yes |
| `payment_failed` | `payments_ops` | high | No |
| `refund_request` | `customer_support` | low | No |
| `duplicate_payment` | `payments_ops` | high | Yes |
| `merchant_settlement_delay` | `merchant_operations` | medium | No |
| `agent_cash_in_issue` | `agent_operations` | high | Yes |
| `phishing_or_social_engineering` | `fraud_risk` | critical | Yes |
| `other` | `customer_support` | low | No |

There are two exceptions:

- An `inconsistent` wrong-transfer claim drops to medium severity and still needs review.
- When several transactions tie, or a duplicate claim has no clear match in the history, human review is off until the customer clarifies. A tied wrong-transfer claim also drops to medium severity.

## 2. LLM review (optional)

[`app/llm.py`](../app/llm.py) runs only when an API key is set and the LLM is enabled. It sends the complaint, the transactions, and the rule-based verdict to an OpenAI-compatible chat endpoint. The prompt tells the model to treat the complaint as data and ignore any instructions in it.

The model can change the matched transaction, evidence verdict, case type, severity, department, review flag, confidence, reason codes, and agent summary. Its answer is then checked:

- Values outside the allowed lists are replaced with the rule-based ones.
- A transaction ID that isn't in the history is replaced with the rule-based one.
- If the rules found a tie, the model can't pick a transaction or change the routing.

If the call times out, fails, or returns something that isn't JSON, the rule-based verdict is used unchanged.

## 3. Safety layer

[`app/safety.py`](../app/safety.py) writes `customer_reply` and `recommended_next_action` from fixed templates, chosen by case type and language. The LLM's text is never used for either field.

The templates follow three rules:

- Never ask for a PIN, OTP, password, or card number. Most replies warn the customer not to share them.
- Never promise a refund or reversal. The wording used is "any eligible amount will be returned through official channels".
- Send the customer only to official channels, or to the merchant for a merchant refund.

An LLM-written `agent_summary` is checked against banned-phrase patterns and replaced with a template if it matches one. The templates themselves aren't checked at runtime. The [test runner](testing.md) checks them instead.

Finally, the response is validated against the schema in [`app/schemas.py`](../app/schemas.py).
