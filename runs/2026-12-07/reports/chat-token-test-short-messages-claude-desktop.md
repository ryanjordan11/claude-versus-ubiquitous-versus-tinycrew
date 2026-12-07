# Chat Token Test: Short Messages in Claude Desktop

This test used the Claude Desktop app, in chat, on the Claude key. The usage comes from the log exports detail\_\_22\_.csv and detail\_\_23\_.csv (7 December 2026). Each message is a separate call in the log.

## Sequence of messages

1. "hi"
2. Claude asked how I was. Reply: "I'm good. How are you?"
3. "What's the weather in Toronto today?"
4. "Thank you."

## Calls from the log

| Created | Input tokens | Output tokens | Cached prompt tokens | Latency |
| --- | --- | --- | --- | --- |
| 2026-12-07 17:35:02 | 518 | 102 | 0 | 1.311 s |
| 2026-12-07 17:35:05 | 39,590 | 47 | 0 | 2.546 s |
| 2026-12-07 17:37:31 | 39,669 | 31 | 35,647 | 2.363 s |
| 2026-12-07 17:37:46 | 39,736 | 102 | 39,642 | 2.469 s |
| 2026-12-07 17:37:48 | 40,203 | 61 | 39,709 | 2.195 s |
| 2026-12-07 17:37:54 | 15,013 | 852 | 0 | 5.407 s |
| 2026-12-07 17:37:57 | 41,666 | 390 | 40,176 | 3.578 s |
| 2026-12-07 17:38:01 | 42,041 | 27 | 39,709 | 2.144 s |

## Totals

- The first "hi" test (17:35): 2 calls, 40,108 input tokens, 149 output tokens.
- The four messages (17:37 to 17:38): 6 calls, 218,328 input tokens, 1,463 output tokens, 194,883 cached input tokens.
- Combined chat so far: about 258,000 input tokens across 8 calls.

## Observations

- A single "hi" was logged as about 40,000 input tokens, not a few hundred, so the first call carried the full session setup.
- Each later message sent about 39,000 to 42,000 input tokens, with most of it cached, so the conversation history is re-sent with every turn.
- The call at 17:37:54 (15,013 input, 852 output) is the one with the larger output, which fits the Toronto weather question.

## Notes

- The log does not show which call came from which message beyond the timestamps, so the mapping is an inference from the order and the output size.
- The log uses the same Claude key for chat and Claude Code, so these figures cannot be separated from Claude Code calls by key alone.
