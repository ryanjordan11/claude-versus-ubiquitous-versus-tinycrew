# Chat Token Test: Same Short Messages on Three Tools (updated)

This test sent the same short messages through three tools: Claude (Claude Desktop, chat), Tiny Crew (Luna 5.6) and Ubiquitous (Luna 5.6). Figures come from the log exports detail\_\_22\_.csv, detail\_\_23\_.csv, detail\_\_24\_.csv and detail\_\_25\_.csv (7 December 2026).

## Sequence of messages

1. "hi"
2. Asked how I was. Reply: "I'm good. How are you?"
3. "What's the weather in Toronto today?"
4. "Thank you."
5. "Thank you" (repeated, two further messages sent after the four above)

Neither Claude nor the Luna tools returned the weather.

## Claude (chat, Claude key, Haiku 5.5)

The "hi" run (17:35):

| Created | Input tokens | Output tokens | Cached prompt tokens | Latency |
| --- | --- | --- | --- | --- |
| 2026-12-07 17:35:02 | 518 | 102 | 0 | 1.311 s |
| 2026-12-07 17:35:05 | 39,590 | 47 | 0 | 2.546 s |

The four messages (17:37 to 17:38):

| Created | Input tokens | Output tokens | Cached prompt tokens | Latency |
| --- | --- | --- | --- | --- |
| 2026-12-07 17:37:31 | 39,669 | 31 | 35,647 | 2.363 s |
| 2026-12-07 17:37:46 | 39,736 | 102 | 39,642 | 2.469 s |
| 2026-12-07 17:37:48 | 40,203 | 61 | 39,709 | 2.195 s |
| 2026-12-07 17:37:54 | 15,013 | 852 | 0 | 5.407 s |
| 2026-12-07 17:37:57 | 41,666 | 390 | 40,176 | 3.578 s |
| 2026-12-07 17:38:01 | 42,042 | 27 | 39,709 | 2.144 s |

The two further thank-you messages (17:44):

| Created | Input tokens | Output tokens | Cached prompt tokens | Latency |
| --- | --- | --- | --- | --- |
| 2026-12-07 17:44:22 | 42,098 | 15 | 42,014 | 2.136 s |
| 2026-12-07 17:44:38 | 42,145 | 80 | 42,071 | 2.545 s |

Totals:

- "hi" run: 40,108 input, 149 output, across 2 calls.
- Four-message run: 218,328 input, 1,463 output, 194,883 cached, across 6 calls.
- Two further thank-you messages: 84,243 input, 95 output, 84,085 cached, across 2 calls.
- Claude chat overall: 342,679 input, 1,707 output, 279,000 cached, across 10 calls.

## Tiny Crew (API key: tiny crew1, Luna 5.6)

Six calls in the window from 17:40 to 17:41:

| Created | Input tokens | Output tokens | Cached prompt tokens | Latency |
| --- | --- | --- | --- | --- |
| 2026-12-07 17:40:43 | 449 | 44 | 0 | 1.344 s |
| 2026-12-07 17:40:47 | 509 | 27 | 0 | 1.367 s |
| 2026-12-07 17:40:58 | 555 | 82 | 0 | 1.581 s |
| 2026-12-07 17:41:00 | 605 | 72 | 0 | 1.416 s |
| 2026-12-07 17:41:30 | 610 | 47 | 0 | 1.433 s |
| 2026-12-07 17:41:31 | 657 | 46 | 0 | 1.131 s |

Totals: 6 calls, 3,385 input tokens, 318 output tokens, 0 cached input tokens.

## Ubiquitous (API key: new, Luna 5.6)

Six calls in the same window:

| Created | Input tokens | Output tokens | Cached prompt tokens | Latency |
| --- | --- | --- | --- | --- |
| 2026-12-07 17:40:11 | 1,903 | 11 | 0 | 0.721 s |
| 2026-12-07 17:40:18 | 1,926 | 20 | 1,900 | 0.903 s |
| 2026-12-07 17:40:54 | 1,960 | 88 | 1,923 | 1.539 s |
| 2026-12-07 17:41:20 | 1,993 | 60 | 1,957 | 1.188 s |
| 2026-12-07 17:41:23 | 3,583 | 86 | 1,990 | 1.722 s |
| 2026-12-07 17:41:25 | 3,715 | 84 | 3,580 | 1.455 s |

Totals: 6 calls, 15,080 input tokens, 349 output tokens, 11,350 cached input tokens.

## Side by side

| Tool | Calls | Input tokens | Output tokens | Cached input tokens |
| --- | --- | --- | --- | --- |
| Claude (chat, all messages) | 10 | 342,679 | 1,707 | 279,000 |
| Tiny Crew (Luna 5.6, six calls) | 6 | 3,385 | 318 | 0 |
| Ubiquitous (Luna 5.6, six calls) | 6 | 15,080 | 349 | 11,350 |

## Notes

- The message-to-call mapping is an inference from the timestamps and output sizes, not something the log records directly.
- The Claude key is shared between chat and Claude Code, so these Claude figures cannot be separated from Claude Code calls by key alone.
- The Tiny Crew and Ubiquitous windows do not match the message sequence exactly, since each tool was run in its own window.
- The Claude two-message total is taken from the two calls at 17:44; the first two calls of the window are assumed to be those messages.
