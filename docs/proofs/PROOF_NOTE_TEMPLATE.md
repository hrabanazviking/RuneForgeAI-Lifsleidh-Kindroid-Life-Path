# Proof note template

Copy this template for every proof note in this directory. The format follows the [development kickoff](../07_DEVELOPMENT_KICKOFF.md) and the proof protocol in the [validation specification](../06_VALIDATION_AND_BENCHMARKS.md): for every slice record the requirement ID, commit, OS/arch/hardware, binary version, provider/model revision, test command, redacted configuration, timestamps, expected vs observed, a measurable artifact, the result, limitations and the next action.

No fake success. Mock tests prove only local logic; provider mocks do not prove live service behaviour; cross-compilation is not platform proof.

    Slice: LF-###
    Commit:
    Platform / hardware:
    Provider and model versions:
    Configuration (redacted):
    Test command:
    Expected:
    Observed:
    Evidence:
    Result: PASS | FAIL | UNKNOWN | ABSENT
    Limits / follow-up:

Every campaign report must distinguish what was implemented, what was tested with mocks, what was tested live, and what is still missing. No unsupported claims of consciousness, unlimited performance, access to inaccessible memory fields, provider features, exact long-context runtime or platform stability.
