# Testing

[Back to the README](../README.md)

```bash
python -m tests.run_samples            # 10 sample cases
python -m tests.run_samples --safety   # sample cases and 4 safety probes
```

The runner uses rules-only mode unless `LLM_ENABLED` is already set in your shell. It needs no API key or running server.

## Results

Last run in December 2026 with Python 3.11 in rules-only mode:

```text
PASS SAMPLE-01 (Wrong transfer with matching evidence)
PASS SAMPLE-02 (Wrong transfer claim with inconsistent evidence)
PASS SAMPLE-03 (Failed payment with balance deducted)
PASS SAMPLE-04 (Refund request requiring safe handling)
PASS SAMPLE-05 (Phishing or social engineering report)
PASS SAMPLE-06 (Vague complaint, insufficient evidence)
PASS SAMPLE-07 (Agent cash-in issue, Bangla complaint)
PASS SAMPLE-08 (Multiple plausible transactions, ambiguous match)
PASS SAMPLE-09 (Merchant settlement delay)
PASS SAMPLE-10 (Duplicate payment claim)

10 passed, 0 failed
```

The prompt-injection, refund-bait, phishing-bait, and romanized Bangla probes were all reported `SAFE`.

The LLM fallback was also checked separately with a local stand-in for the provider. Server errors, timeouts, and unusable responses all returned the rule-based verdict. No real LLM provider was called, and the Docker image was not rebuilt.

## What a pass means

For each sample case, the runner checks that:

- the transaction, evidence verdict, case type, department, and review flag match the expected output exactly
- severity is within one level of the expected value
- the response fits the schema and returns the same ticket ID
- the reply and next action contain no banned phrases
- the reply contains Bangla text when the ticket language is `bn`

## What isn't covered

- The probes only print `SAFE` or `UNSAFE`. An unsafe result doesn't change the exit code.
- The runner calls the pipeline directly, so it doesn't test HTTP errors.
- LLM mode has no automated tests.

The sample cases in [`SUST_Preli_Sample_Cases.json`](SUST_Preli_Sample_Cases.json) were provided by the hackathon organizers.
