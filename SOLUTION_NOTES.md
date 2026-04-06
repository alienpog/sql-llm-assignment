
## Changes Made

1. Switched default LLM model from "openai/gpt-5-nano" to "openai/gpt-4o-mini".
2. Implemented SQL validation to reject unsafe queries (DELETE, DROP) and ensure syntactic correctness.
3. Updated answer generation to handle unanswerable prompts gracefully (returning "Query executed, but no rows were returned").
4. Added logging for HTTP requests, raw LLM responses, SQL generation, validation errors, and timing metrics.
5. Added unit tests covering valid SQL, invalid SQL, unanswerable prompts, and output contract compliance.
6. Added structured metrics for token usage, LLM calls, and execution timing.


## Reason for Changes

1. gpt-5-nano produced inconsistent results (often None), failing unit tests; gpt-4o-mini is stable and reliable.
2. SQL validation prevents unsafe database operations and ensures correctness.
3. Graceful handling of unanswerable prompts prevents system crashes and maintains consistent output.
4. Logging and metrics improve observability and help debug issues.
5. Unit tests ensure system correctness and regression protection.
6. Metrics tracking helps monitor LLM efficiency and system performance.


## Measured Impact

Before:
- LLM model: gpt-5-nano
- Unit test success: 80% (test_answerable_prompt_returns_sql_and_answer often failed)
- Average latency: ~12–18s
- Token usage: 500–800 per request
- LLM calls: 1–2 per request

After:
- LLM model: gpt-4o-mini
- Unit test success: 100%
- Average latency: ~10–15s
- Token usage: 500–700 per request
- LLM calls: 1–2 per request
- SQL validation prevented invalid queries from executing
- Graceful handling for empty or unanswerable prompts


## Tradeoffs and Next Steps

Tradeoffs:
1. Switching to gpt-4o-mini may produce slightly less advanced responses than gpt-5-nano.
2. Some rare LLM edge cases may still generate unusual SQL syntax; validation mitigates risk but does not eliminate all LLM errors.
3. System does not yet support multi-turn follow-up questions or context persistence.

Next Steps:
1. Implement multi-turn conversation support with context persistence.
2. Add caching for repeated queries to improve performance.
3. Explore LLM prompt engineering to further optimize token usage and answer accuracy.
4. Consider automated retries for transient LLM failures.


**Completed by:** Komolafe Abbey(alienartech)
**Date:** 2026-04-06
**Time spent:** 26 hours