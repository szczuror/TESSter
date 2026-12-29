# Sequence Diagram - Running a Verification Test

How the AI agent runs one verification test during a candidate check (UC-01, FR-07). The investigation enforces the test order and plain-language rules, while unavailable archive data never stops the check.

```mermaid
sequenceDiagram
    participant Agent as AI Agent
    participant Inv as Investigation
    participant Test as Verification Test
    participant Archive as Data Archive

    Agent->>+Inv: Run verification test with reason

    alt Rule violated (e.g. centroid test must come first)
        Inv-->>Agent: Reject call and explain what to fix
    else Rules satisfied
        Inv->>+Test: Evaluate candidate
        Test->>+Archive: Request measurement data

        alt Archive unavailable
            Archive-->>Test: Archive unavailable
            Test-->>Inv: Data could not be fetched
            Inv->>Inv: Mark test as skipped
        else Archive answered
            Archive-->>-Test: Measurement data (or none)
            Test-->>-Inv: Test result (passed, failed, unclear, or skipped)
        end

        Inv->>Inv: Save result and note missing data if required
        Inv-->>-Agent: Test result and short finding
    end
```

## Notes

- **Rules checked before running a test:** nearby stars must already have been scanned; if a bright nearby star makes the centroid test required (FR-07), it must run before any other test; the reason must be one plain sentence without links or formatting.
- **Correction loop:** when a rule is violated, the agent receives an explanation and can retry in the right order or rephrase its reason.
- **Already checked:** if the agent asks for a test that has already been run, the investigation returns the saved result without querying the archive again.
- **Unavailable archives:** if a data archive cannot be reached or is not connected yet, the test is recorded as *skipped* and listed under missing data (when required), so the check continues.

## Design decisions

| Problem | Alternatives | Decision | Consequence |
|---|---|---|---|
| Who makes sure the tests run in the right order? | Only the agent's instructions, which the LLM may ignore. | The investigation rejects a wrong call and says what to fix, so the rule always holds. | The agent can correct itself, at the cost of extra LLM calls. |
| What if an archive does not answer? | Stop the whole check. | Mark the test as *skipped* and go on, so the user still gets a report. | Without a required test the verdict cannot be *likely planet*. |
