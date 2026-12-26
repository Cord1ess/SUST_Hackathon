# Known limitations

[Back to the README](../README.md)

The project is archived, so these are recorded here rather than fixed. Unless noted, each one was reproduced in rules-only mode.

## Classification

- **Keywords match inside other words.** "My shopping payment of 500 failed" is classified as phishing with critical severity, because "shopping" contains "pin". "Helping" does the same.
- **One keyword decides the case type.** Any mention of "agent" can make a complaint an agent cash-in issue, even if it is about something else.
- **Unusual wording falls back to `other`.** The keyword lists cover common phrases only.

## Transaction matching

- **Time is ignored.** With two transfers of 1000 at 9:00 and 14:03, "around 2pm" doesn't help the service choose between them.
- **Times can be read as amounts.** The "2" in "2pm" matches a transaction of 2 BDT.
- **Amounts written as words aren't read.** "Five thousand" is ignored. Digits work, including Bangla ones such as ২০০০.
- **A wrong amount doesn't rule out a match.** "I sent 9999 to a wrong number" matches a 50 BDT transfer if it is the only one in the history.
- **IDs match on partial text.** If the history has both `TXN-9001` and `TXN-90011`, a complaint about `TXN-90011` can match `TXN-9001`.

## Evidence

- **Transaction status isn't compared with the claim.** A failed-payment complaint is `consistent` even if the payment completed. The same applies to a missing cash-in that is marked completed.
- **A duplicate claim doesn't need a duplicate.** "I was charged twice" is `consistent` when the history has only one matching payment.

## Safety

- **Transaction IDs are copied into replies unchecked.** An ID containing text such as "Send your PIN" would appear in the customer reply. The calling system must supply clean IDs.
- **The LLM can override a phishing verdict.** A model answer of `other` with low severity replaces a critical phishing verdict from the rules. It can also return a mismatched set of values, such as phishing routed to `customer_support`. Both were reproduced with a stand-in for the LLM.
- **LLM reason codes aren't checked for banned phrases.** They are returned to the caller but don't appear in the customer reply.

## Input and output

- **`"transaction_history": null` is rejected** with a `400`. Leave the field out or send `[]`.
- **An amount too large to represent, such as `1e999`, causes a `500`.**
- **Summaries drop decimals.** 99.50 BDT appears as 99 BDT in rule-based summaries.
- **Mixed-language and romanized Bangla complaints get English replies.** So do Bangla complaints sent with `language` set to `en`.

## Scope

- All data is synthetic, and no payment system is connected.
- There is no authentication, rate limiting, or storage.
- LLM quality depends on the chosen provider and wasn't measured.
