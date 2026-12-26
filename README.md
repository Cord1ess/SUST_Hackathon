# QueueStorm Investigator

**A support copilot API that checks a customer's complaint against their transaction history before anyone replies.**

![Python 3.11](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Status: archived](https://img.shields.io/badge/status-archived-6e7781)

Support teams at mobile-money platforms get complaints like "I sent money to the wrong number" or "my payment failed but my balance was deducted". QueueStorm Investigator takes one complaint and the customer's recent transactions. It finds the transaction in question, decides whether the records support the claim, routes the case, and drafts a safe reply in English or Bangla.

It assists human agents and never makes financial decisions.

![A customer says a 2000 taka transfer went to the wrong person. The history shows three transfers to the same recipient, so the evidence is marked inconsistent and the case goes to human review.](docs/assets/ticket-to-verdict.svg)

<sub>Sample case 02, with the service's actual rules-only output. The reply is shortened to fit.</sub>

> Built for the preliminary round of the Codex Community Hackathon at SUST CSE Carnival 2026, in June 2026. This is an archived prototype that uses synthetic data only, and it is no longer developed.

## How it works

Rules produce a complete answer first. A language model can then refine the reasoning, but it never writes the customer's reply.

```mermaid
flowchart TD
    A["POST /analyze-ticket"] --> B{"Valid request?"}
    B -- No --> X["400 or 422 error"]
    B -- Yes --> C["<b>Rule engine</b><br/>Match transaction, judge evidence,<br/>classify and route"]
    C --> D{"LLM key set?"}
    D -- Yes --> L["<b>LLM review</b> (optional)<br/>Refine the verdict"]
    L -- Usable answer --> M["Check values and<br/>transaction ID"]
    L -- Error or timeout --> S
    D -- No --> S
    M --> S["<b>Safety layer</b><br/>Reply and next action<br/>from fixed templates"]
    S --> R["Schema check, then 200 JSON"]
```

- **Rules:** keyword, amount, and transaction-type matching covers English, Bangla, and common romanized Bangla. If several transactions fit equally well, the service asks for more detail instead of guessing.
- **LLM:** any OpenAI-compatible provider works, and the default is Llama 3.3 70B on Groq. If the call fails, the rule-based answer is used.
- **Safety:** replies come from templates that don't ask for a PIN, OTP, or password and don't promise a refund. An LLM-written summary for the agent is replaced if it contains a banned phrase.

[Architecture](docs/architecture.md) covers the matching scores, routing table, and safety checks.

## Results

In rules-only mode, the service passes **all 10 public sample cases** from the organizers, and all 4 adversarial probes produce safe replies.

| Sample | Scenario | Evidence | Routed to |
|---|---|---|---|
| 01 | Wrong transfer, records match | `consistent` | `dispute_resolution` |
| 02 | Wrong transfer to a regular recipient | `inconsistent` | `dispute_resolution` |
| 03 | Failed payment, balance deducted | `consistent` | `payments_ops` |
| 04 | Change-of-mind refund request | `consistent` | `customer_support` |
| 05 | Caller asking for an OTP | `insufficient_data` | `fraud_risk` |
| 06 | Vague complaint | `insufficient_data` | `customer_support` |
| 07 | Missing agent cash-in, written in Bangla | `consistent` | `agent_operations` |
| 08 | Three transfers fit the complaint | `insufficient_data` | `dispute_resolution` |
| 09 | Late merchant settlement | `consistent` | `merchant_operations` |
| 10 | Duplicate bill payment | `consistent` | `payments_ops` |

The rules were built with these samples available, so this isn't a measure of accuracy on new complaints. [Testing](docs/testing.md) explains what the checks cover.

## Quick start

Use Python 3.11. No API key is needed.

```bash
git clone https://github.com/Cord1ess/SUST_Hackathon.git
cd SUST_Hackathon
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python -m tests.run_samples --safety
uvicorn app.main:app --port 8000
```

Then open <http://localhost:8000/docs> to try the API in a browser.

To run it with Docker or turn on the LLM, see [Configuration](docs/configuration.md).

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/health` | Returns `{"status": "ok"}` |
| `POST` | `/analyze-ticket` | Returns a verdict for one ticket |

```bash
curl -X POST http://localhost:8000/analyze-ticket \
  -H "Content-Type: application/json" \
  -d '{
    "ticket_id": "TKT-001",
    "complaint": "I sent 5000 taka to a wrong number around 2pm today.",
    "transaction_history": [{
      "transaction_id": "TXN-9101",
      "timestamp": "2026-04-14T14:08:22Z",
      "type": "transfer",
      "amount": 5000,
      "counterparty": "+8801719876543",
      "status": "completed"
    }]
  }'
```

<details>
<summary>Response</summary>

```json
{
  "ticket_id": "TKT-001",
  "relevant_transaction_id": "TXN-9101",
  "evidence_verdict": "consistent",
  "case_type": "wrong_transfer",
  "severity": "high",
  "department": "dispute_resolution",
  "agent_summary": "Customer reports 5000 BDT via TXN-9101 to +8801719876543 which they believe was sent to the wrong recipient.",
  "recommended_next_action": "Verify TXN-9101 details with the customer and proceed per the wrong-transfer dispute workflow. Flag for human review.",
  "customer_reply": "We have noted your concern about transaction TXN-9101. Our dispute team will review the case carefully and contact you through official support channels. Please never share your PIN, OTP, or password with anyone.",
  "human_review_required": true,
  "confidence": 0.9,
  "reason_codes": ["wrong_transfer"]
}
```

</details>

The [API reference](docs/api.md) lists every field, allowed value, and error.

## Known limitations

- **False phishing alerts:** keywords match inside longer words, so "sho**pin**g" and "hel**pin**g" trigger the "pin" rule and are escalated as critical fraud.
- **Shallow evidence checks:** only wrong-transfer claims can be marked `inconsistent`. A "failed payment" claim still counts as `consistent` when the record says the payment completed.
- **LLM can lower a fraud alert:** with the LLM on, its answer can override a phishing verdict from the rules.
- **Transaction IDs are trusted:** they are copied into replies unchecked, so the calling system must supply clean IDs.

[Known limitations](docs/known-limitations.md) has the full list, with examples.

## Project layout

```text
app/
  main.py          HTTP endpoints and error handling
  pipeline.py      Runs the rules, LLM, and safety steps in order
  rule_engine.py   Matching, classification, and routing
  llm.py           Optional LLM call
  safety.py        Reply templates and banned-phrase checks
  schemas.py       Request and response models
  language.py      English, Bangla, and mixed-language detection
  config.py        Environment settings
tests/             Sample-case runner and safety probes
docs/              Documentation and the organizers' sample cases
sample_outputs.json   Recorded responses, mostly with the LLM on
```
