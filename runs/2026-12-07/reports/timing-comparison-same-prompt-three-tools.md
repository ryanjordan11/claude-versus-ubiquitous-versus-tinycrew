# Timing Comparison: Same Prompt Across Three Tools

Source: end-to-end latency for each call, taken from the log exports detail\_\_20\_.csv and detail\_\_21\_.csv (7 December 2026). Only the calls used in the token comparison are included.

## Claude Code (API key: claude, Claude Haiku 5.5)

Calls: 14. Run from 16:06:22 to 16:10:06.

| Created | End-to-end latency |
| --- | --- |
| 2026-12-07 16:06:22 | 1.28 s |
| 2026-12-07 16:06:29 | 6.738 s |
| 2026-12-07 16:08:16 | 106.851 s |
| 2026-12-07 16:08:23 | 6.921 s |
| 2026-12-07 16:08:29 | 5.211 s |
| 2026-12-07 16:09:21 | 4.635 s |
| 2026-12-07 16:09:25 | 4.312 s |
| 2026-12-07 16:09:31 | 5.305 s |
| 2026-12-07 16:09:37 | 5.841 s |
| 2026-12-07 16:09:43 | 4.81 s |
| 2026-12-07 16:09:51 | 4.678 s |
| 2026-12-07 16:09:57 | 6.634 s |
| 2026-12-07 16:10:02 | 4.621 s |
| 2026-12-07 16:10:06 | 3.866 s |

Total of call latencies: about 176.8 s.

## Tiny Crew (API key: tiny crew1, Luna 5.6)

Calls: 2. Run from 16:06:34 to 16:06:55.

| Created | End-to-end latency |
| --- | --- |
| 2026-12-07 16:06:34 | 2.031 s |
| 2026-12-07 16:06:55 | 20.726 s |

Total of call latencies: 22.757 s.

Note: the call at 16:04:29 came from a different agent that was set up by mistake, so it is not included.

## Ubiquitous, Haiku 5.5 (API key: new)

Calls: 2. Run from 16:18:28 to 16:18:33.

| Created | End-to-end latency |
| --- | --- |
| 2026-12-07 16:18:28 | 121.94 s |
| 2026-12-07 16:18:33 | 5.202 s |

Total of call latencies: 127.142 s.

## Ubiquitous, Luna 5.6 (API key: new)

Calls: 2. Run from 16:24:00 to 16:24:01.

| Created | End-to-end latency |
| --- | --- |
| 2026-12-07 16:24:00 | 20.034 s |
| 2026-12-07 16:24:01 | 1.32 s |

Total of call latencies: 21.354 s.

## Summary

| Run | Calls | Total of call latencies |
| --- | --- | --- |
| Tiny Crew (Luna 5.6) | 2 | 22.757 s |
| Ubiquitous (Luna 5.6) | 2 | 21.354 s |
| Ubiquitous (Haiku 5.5) | 2 | 127.142 s |
| Claude Code (Haiku 5.5) | 14 | 176.8 s |

These are the sums of individual call latencies, not wall-clock run times. Wall-clock times from the first to the last call were roughly 4 minutes for Claude Code, 49 seconds for Tiny Crew, 36 seconds for Ubiquitous on Haiku and 22 seconds for Ubiquitous on Luna, as recorded in the timestamps.
