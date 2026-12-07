# December 7, 2026 runs: Claude vs Tiny Crew vs Ubiquitous

Today's logs and reports, added next to the December 6 run ([`data/detail-16.csv`](../../data/detail-16.csv)). Every total below was summed from the newest log export, [`logs/detail-export-d-through-17-44-38-complete.csv`](logs/detail-export-d-through-17-44-38-complete.csv). The four detail exports are cumulative copies of the same log: export a ⊂ b ⊂ c ⊂ d, and rows that appear in more than one export are identical.

The reports name the tools **Claude** (Claude Code and Claude Desktop chat, API key `claude`, claude-haiku-5-5), **Tiny Crew** (API key `tiny crew1`, Luna 5.6) and **Ubiquitous** (API key `new`, run on both Haiku 5.5 and Luna 5.6).

## Watch the test: December 7, 2026

[![Claude vs Tiny Crew vs Ubiquitous Test #claude #claudecode (video)](https://img.youtube.com/vi/SEcVo5GhkK4/maxresdefault.jpg)](https://youtu.be/SEcVo5GhkK4)

**[Watch today's screen recording on YouTube →](https://youtu.be/SEcVo5GhkK4)**

The December 6 screen recording is [here](https://youtu.be/9i285IiSSLc).

## Reproducing the results

To reproduce the December 7 results, use [ubiquitousai.dev](https://www.ubiquitousai.dev/) for Ubiquitous, and [Claude Code](https://claude.com/product/claude-code) for the Claude runs. The [Rock Benchmark](https://rockbench.dev) was not used for every test, only some.

**Today's same-prompt outputs (YouTube-style video sites):**

- [Streamly — Video Platform](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamly-video-platform.html)
- [StreamHub](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamhub.html)
- [StreamTube](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamtube.html)
- [Streamly — Video discovery](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamly-video-discovery.html)


## Test 1: Same prompt, timing comparison (16:04 to 16:24)

Call windows are the ones listed in [`reports/timing-comparison-same-prompt-three-tools.md`](reports/timing-comparison-same-prompt-three-tools.md).

| Run | Calls | Input | Output | Total | Cached input | Logged cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Code (claude-haiku-5-5), 16:06:22 to 16:10:06 | 14 | 1,031,794 | 34,652 | **1,066,446** | 899,377 | $0.042578 |
| Tiny Crew (Luna 5.6), 16:06:34 to 16:06:55 | 2 | 5,558 | 4,269 | **9,827** | 2,746 | $0.005882 |
| Ubiquitous (Haiku 5.5), 16:18:28 to 16:18:33 | 2 | 29,053 | 33,595 | **62,648** | 0 | $0.019706 |
| Ubiquitous (Luna 5.6), 16:24:00 to 16:24:01 | 2 | 7,858 | 4,080 | **11,938** | 3,852 | $0.005976 |

Derived: Claude Code used about 108.5× the tokens of Tiny Crew (1,066,446 ÷ 9,827), about 17.0× Ubiquitous on Haiku (÷ 62,648) and about 89.3× Ubiquitous on Luna (÷ 11,938).

The Claude Code figures (14 calls, 1,031,794 input, 34,652 output, 899,377 cached) match [`reports/cost-difference-by-model-claude-code-run.pdf`](reports/cost-difference-by-model-claude-code-run.pdf). The timing report leaves out the `tiny crew1` call at 16:04:29, which it says came from a different agent set up by mistake.

## Test 2: Chat token test, same short messages (17:35 to 17:44)

Call windows are the ones listed in [`reports/chat-token-test-same-short-messages-three-tools-updated.md`](reports/chat-token-test-same-short-messages-three-tools-updated.md). Messages: "hi", a reply to "how are you", "What's the weather in Toronto today?", "Thank you.", and two more "Thank you" messages.

| Tool | Calls | Input | Output | Total | Cached input | Logged cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude (Desktop chat, claude-haiku-5-5), all messages | 10 | 342,679 | 1,707 | **344,386** | 278,968 | $0.024428 |
| Tiny Crew (Luna 5.6) | 6 | 3,385 | 318 | **3,703** | 0 | $0.001066 |
| Ubiquitous (Luna 5.6) | 6 | 15,080 | 349 | **15,429** | 11,350 | $0.001582 |

Sequence of messages ([chat report](reports/chat-token-test-same-short-messages-three-tools-updated.md)):

1. "hi"
2. Asked how I was. Reply: "I'm good. How are you?"
3. "What's the weather in Toronto today?"
4. "Thank you."
5. "Thank you" (repeated, two further messages sent after the four above)

Neither Claude nor the Luna tools returned the weather.

Claude chat breakdown:

| Part | Calls | Input | Output | Cached input |
| --- | ---: | ---: | ---: | ---: |
| "hi" run (17:35) | 2 | 40,108 | 149 | 0 |
| Four messages (17:37 to 17:38) | 6 | 218,328 | 1,463 | 194,883 |
| Two further thank-you messages (17:44) | 2 | 84,243 | 95 | 84,085 |

## Timing: same-prompt test

Source: [timing report](reports/timing-comparison-same-prompt-three-tools.md) and the newest log export.

| Run | Calls | Sum of call latencies | Wall-clock, first to last call (report) |
| --- | ---: | ---: | ---: |
| Claude Code (Haiku 5.5), 16:06:22 to 16:10:06 | 14 | **171.703 s** | roughly 4 minutes |
| Tiny Crew (Luna 5.6), 16:06:34 to 16:06:55 | 2 | 22.757 s | roughly 49 seconds |
| Ubiquitous (Haiku 5.5), 16:18:28 to 16:18:33 | 2 | 127.142 s | roughly 36 seconds |
| Ubiquitous (Luna 5.6), 16:24:00 to 16:24:01 | 2 | 21.354 s | roughly 22 seconds |

The sums of call latencies are taken from the log. For Tiny Crew and both Ubiquitous runs they match the timing report. For Claude Code the report says "about 176.8 s", but its own 14 listed latencies add up to 171.703 s, the same as the log. The sums are not wall-clock run times.

## Cost: today's Claude Code run

Source: [cost report](reports/cost-difference-by-model-claude-code-run.pdf). The log records **$0.042578** for the 14 Claude Code calls (1,031,794 input, 34,652 output, 899,377 cached input). The cost report estimates the same run at different rates. These are rough estimates, not billed amounts:

| Basis | Model or rate | Input price (per million) | Output price (per million) | Total for this run |
| --- | --- | ---: | ---: | ---: |
| Your actual cost (blended) | Blended rate across all accounts | about $0.0175 (combined) | about $0.0175 (combined) | about $0.02 |
| List price | Claude Sonnet 5.5 | $2.00 | $10.00 | about $2.41 |
| List price | Claude Fable 5 | $11.00 | $55.00 | about $13.26 |
| List price | GPT-6 Astra | $10.00 | $50.00 | about $12.05 |
| List price | GPT-5.6 Luna | $0.20 | $1.20 | about $0.25 |

- Fable 5 costs about $13.24 more than the blended rate for this run, GPT-6 Astra about $12.03 more, and GPT-5.6 Luna about $0.23 more.
- Cached tokens make up most of the input. The list-price estimates price all input at the full input rate, so they may overstate the cost.

## Account usage notes (separate from the token test)

Source: [account usage notes](reports/account-usage-notes.md). These figures come from account dashboards and are not part of the same-prompt comparison.

| Account | Period | Requests | Tokens | Cost shown |
| --- | --- | ---: | ---: | ---: |
| OpenCode | all time | 81,116 | 6.369 billion | $22.01 |
| Kilo Code | last year | 18,229 | about 1.5 billion | $0.00 |
| AIHubMix | past year | 23,000 | 876 million | $124.93 |
| OpenRouter | this year | 4,810 | 364 million | $12.21 |
| Combined (rough) | | about 127,000 | about 9.1 billion | about $159.15 |

The same models may be routed through more than one account, so the combined total is a rough sum.

## Files

### Logs (`logs/`)

| File | Rows | Covers up to |
| --- | ---: | --- |
| [detail-export-a-through-17-35-05.csv](logs/detail-export-a-through-17-35-05.csv) | 387 | 2026-12-07 17:35:05 |
| [detail-export-b-through-17-38-01.csv](logs/detail-export-b-through-17-38-01.csv) | 393 | 2026-12-07 17:38:01 |
| [detail-export-c-through-17-41-31.csv](logs/detail-export-c-through-17-41-31.csv) | 405 | 2026-12-07 17:41:31 |
| [detail-export-d-through-17-44-38-complete.csv](logs/detail-export-d-through-17-44-38-complete.csv) | 407 | 2026-12-07 17:44:38 (newest, used for the totals) |
| [kilo-code-usage-1y-2026-12-07.csv](logs/kilo-code-usage-1y-2026-12-07.csv) | 6 months | Kilo Code monthly usage cited by the account usage notes |

### Reports (`reports/`)

| Report | Formats |
| --- | --- |
| Timing comparison, same prompt across three tools | [md](reports/timing-comparison-same-prompt-three-tools.md) · [pdf](reports/timing-comparison-same-prompt-three-tools.pdf) |
| Chat token test, short messages in Claude Desktop | [md](reports/chat-token-test-short-messages-claude-desktop.md) · [docx](reports/chat-token-test-short-messages-claude-desktop.docx) · [pdf](reports/chat-token-test-short-messages-claude-desktop.pdf) |
| Chat token test, same short messages on three tools | [md](reports/chat-token-test-same-short-messages-three-tools.md) · [pdf](reports/chat-token-test-same-short-messages-three-tools.pdf) |
| Chat token test, same short messages on three tools (updated) | [md](reports/chat-token-test-same-short-messages-three-tools-updated.md) · [pdf](reports/chat-token-test-same-short-messages-three-tools-updated.pdf) |
| Cost difference by model, worked example from today's Claude Code run | [docx](reports/cost-difference-by-model-claude-code-run.docx) · [pdf](reports/cost-difference-by-model-claude-code-run.pdf) |
| Account usage notes (separate from the token test) | [md](reports/account-usage-notes.md) · [docx](reports/account-usage-notes.docx) · [pdf a](reports/account-usage-notes-a.pdf) · [pdf b](reports/account-usage-notes-b.pdf) |

## Discrepancies between the reports and the logs

- **Claude Code latency total.** The timing report gives "about 176.8 s". Its own 14 listed latencies, which match the log row for row, add up to **171.703 s**.
- **17:38:01 Claude chat row.** The two "same short messages on three tools" reports list 42,042 input tokens. The log and the Claude Desktop report list **42,041**. The four-message total of 218,328 matches 42,041.
- **Claude chat cached total.** The updated report says 279,000 cached. The log sums to **278,968**.
- **Rows not assigned by any report.** The key `new` also logged 2 claude-haiku-5-5 calls at 16:07:30 and 16:07:36 (70,861 in, 18,039 out) and 3 gpt-5.6-luna calls from 16:16:55 to 16:17:14 (9,354 in, 3,598 out). The `tiny crew1` key logged 1 call at 16:41:12 (6,613 in, 413 out). None of these are in the timing report's lists, so they are left out of the tables above.
