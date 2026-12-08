# Claude vs Ubiquitous AI vs TinyCrew

## Same-prompt outputs

Three landing pages produced from the same prompt. Click a screenshot to open the live page.

| Ubiquitous AI — Synapse Labs | TinyCrew — Obsidian Labs | Claude — Meridian AI Lab |
| :---: | :---: | :---: |
| [![Ubiquitous AI — Synapse Labs](assets/ubiquitous-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) | [![TinyCrew — Obsidian Labs](assets/tinycrew-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) | [![Claude — Meridian AI Lab](assets/claude-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/claude-output.html) |
| [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) · [HTML](site/ubiquitous-output.html) | [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) · [HTML](site/tinycrew-output.html) | [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/claude-output.html) · [HTML](site/claude-output.html) |






![Token totals from the usage log](assets/token-totals.png)

**Same prompt. Blind test.** Exact token counts from Ryan Jordan's run. Totals come from [`data/detail-16.csv`](data/detail-16.csv) (the original export was named `detail (16).csv`), December 6, 2026 run.

| System | Calls | Input | Output | Total |
| --- | ---: | ---: | ---: | ---: |
| Claude (claude-haiku-5-5) | 12 | 709,714 | 15,053 | **724,767** |
| [Ubiquitous AI](https://www.ubiquitousai.dev/) | 2 | 9,968 | 6,087 | **16,055** |
| TinyCrew | 1 | 1,404 | 9,592 | **10,996** |
| All three | 15 | 721,086 | 30,732 | 751,818 |

TinyCrew's figure covers the single log row confirmed as this run.

Claude was the slowest and the worst in this run.

Derived from those totals (724,767 ÷ 10,996 ≈ 65.9, and 724,767 ÷ 16,055 ≈ 45.1): Claude used about **66×** the tokens of TinyCrew, and about **45×** the tokens of Ubiquitous AI.

## December 7, 2026 runs

Details and file list: [`runs/2026-12-07/`](runs/2026-12-07/README.md). Totals are summed from the newest log export, [`runs/2026-12-07/logs/detail-export-d-through-17-44-38-complete.csv`](runs/2026-12-07/logs/detail-export-d-through-17-44-38-complete.csv).

### Reproduce today's test

Use these sites to run the same tests yourself:

- **Ubiquitous AI:** [ubiquitousai.dev](https://www.ubiquitousai.dev/)
- **Claude:** [Claude Code](https://claude.com/product/claude-code)

**Today's same-prompt outputs (YouTube-style video sites):**

- [Streamly — Video Platform](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamly-video-platform.html)
- [StreamHub](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamhub.html)
- [StreamTube](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamtube.html)
- [Streamly — Video discovery](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamly-video-discovery.html)

The [Rock Benchmark](https://rockbench.dev) was not used for every test, only some.

### Same prompt, timing comparison (16:04 to 16:24)

| Run | Calls | Input | Output | Total | Cached input | Logged cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Code (claude-haiku-5-5) | 14 | 1,031,794 | 34,652 | **1,066,446** | 899,377 | $0.042578 |
| Tiny Crew (Luna 5.6) | 2 | 5,558 | 4,269 | **9,827** | 2,746 | $0.005882 |
| Ubiquitous (Haiku 5.5) | 2 | 29,053 | 33,595 | **62,648** | 0 | $0.019706 |
| Ubiquitous (Luna 5.6) | 2 | 7,858 | 4,080 | **11,938** | 3,852 | $0.005976 |

### Chat token test, same short messages (17:35 to 17:44)

| Tool | Calls | Input | Output | Total | Cached input | Logged cost |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude (Desktop chat, claude-haiku-5-5) | 10 | 342,679 | 1,707 | **344,386** | 278,968 | $0.024428 |
| Tiny Crew (Luna 5.6) | 6 | 3,385 | 318 | **3,703** | 0 | $0.001066 |
| Ubiquitous (Luna 5.6) | 6 | 15,080 | 349 | **15,429** | 11,350 | $0.001582 |

Logs and reports are in [`runs/2026-12-07/logs/`](runs/2026-12-07/logs/) and [`runs/2026-12-07/reports/`](runs/2026-12-07/reports/).

### Test details from today's reports

**Tools and models** (as named in the reports):

| Tool | API key in log | Model |
| --- | --- | --- |
| Claude Code | `claude` | Claude Haiku 5.5 (claude-haiku-5-5) |
| Claude Desktop (chat) | `claude` | Claude Haiku 5.5 (claude-haiku-5-5) |
| Tiny Crew | `tiny crew1` | Luna 5.6 (gpt-5.6-luna) |
| Ubiquitous | `new` | Haiku 5.5 (claude-haiku-5-5) and Luna 5.6 (gpt-5.6-luna) |

**Chat token test: sequence of messages** ([report](runs/2026-12-07/reports/chat-token-test-same-short-messages-three-tools-updated.md)):

1. "hi"
2. Asked how I was. Reply: "I'm good. How are you?"
3. "What's the weather in Toronto today?"
4. "Thank you."
5. "Thank you" (repeated, two further messages sent after the four above)

Neither Claude nor the Luna tools returned the weather.

**Claude chat breakdown:**

| Part | Calls | Input | Output | Cached input |
| --- | ---: | ---: | ---: | ---: |
| "hi" run (17:35) | 2 | 40,108 | 149 | 0 |
| Four messages (17:37 to 17:38) | 6 | 218,328 | 1,463 | 194,883 |
| Two further thank-you messages (17:44) | 2 | 84,243 | 95 | 84,085 |
| Claude chat overall | 10 | 342,679 | 1,707 | 278,968 |

**Timing: same-prompt test** ([timing report](runs/2026-12-07/reports/timing-comparison-same-prompt-three-tools.md)):

| Run | Calls | Sum of call latencies | Wall-clock, first to last call (report) |
| --- | ---: | ---: | ---: |
| Claude Code (Haiku 5.5), 16:06:22 to 16:10:06 | 14 | **171.703 s** | roughly 4 minutes |
| Tiny Crew (Luna 5.6), 16:06:34 to 16:06:55 | 2 | 22.757 s | roughly 49 seconds |
| Ubiquitous (Haiku 5.5), 16:18:28 to 16:18:33 | 2 | 127.142 s | roughly 36 seconds |
| Ubiquitous (Luna 5.6), 16:24:00 to 16:24:01 | 2 | 21.354 s | roughly 22 seconds |

The sums of call latencies are taken from the log. For Tiny Crew and both Ubiquitous runs they match the timing report. For Claude Code the report says "about 176.8 s", but its own 14 listed latencies add up to 171.703 s, the same as the log. The sums are not wall-clock run times.

**Cost: today's Claude Code run** ([cost report](runs/2026-12-07/reports/cost-difference-by-model-claude-code-run.pdf)):

The log records **$0.042578** for the 14 Claude Code calls (1,031,794 input, 34,652 output, 899,377 cached input). The cost report estimates the same run at different rates. These are rough estimates, not billed amounts:

| Basis | Model or rate | Input price (per million) | Output price (per million) | Total for this run |
| --- | --- | ---: | ---: | ---: |
| Your actual cost (blended) | Blended rate across all accounts | about $0.0175 (combined) | about $0.0175 (combined) | about $0.02 |
| List price | Claude Sonnet 5.5 | $2.00 | $10.00 | about $2.41 |
| List price | Claude Fable 5 | $11.00 | $55.00 | about $13.26 |
| List price | GPT-6 Astra | $10.00 | $50.00 | about $12.05 |
| List price | GPT-5.6 Luna | $0.20 | $1.20 | about $0.25 |

- Fable 5 costs about $13.24 more than the blended rate for this run, GPT-6 Astra about $12.03 more, and GPT-5.6 Luna about $0.23 more.
- Cached tokens make up most of the input. The list-price estimates price all input at the full input rate, so they may overstate the cost.

**Account usage notes** (separate from the token test, [report](runs/2026-12-07/reports/account-usage-notes.md)):

| Account | Period | Requests | Tokens | Cost shown |
| --- | --- | ---: | ---: | ---: |
| OpenCode | all time | 81,116 | 6.369 billion | $22.01 |
| Kilo Code | last year | 18,229 | about 1.5 billion | $0.00 |
| AIHubMix | past year | 23,000 | 876 million | $124.93 |
| OpenRouter | this year | 4,810 | 364 million | $12.21 |
| Combined (rough) | | about 127,000 | about 9.1 billion | about $159.15 |

The same models may be routed through more than one account, so the combined total is a rough sum.

**Discrepancies between the reports and the logs:**

- **Claude Code latency total.** The timing report says "about 176.8 s". Its own 14 listed latencies, which match the log row for row, add up to **171.703 s**.
- **17:38:01 Claude chat call.** The two "same short messages on three tools" reports list 42,042 input tokens. The log and the Claude Desktop report list **42,041**. The four-message total of 218,328 matches 42,041.
- **Claude chat cached total.** The updated chat report says 279,000 cached. The log sums to **278,968**.
- **Calls no report assigns.** The key `new` also logged 2 claude-haiku-5-5 calls at 16:07:30 and 16:07:36 (70,861 in, 18,039 out) and 3 gpt-5.6-luna calls from 16:16:55 to 16:17:14 (9,354 in, 3,598 out). The key `tiny crew1` logged 1 call at 16:41:12 (6,613 in, 413 out). The timing report leaves out a `tiny crew1` call at 16:04:29, which it says came from a different agent set up by mistake. None of these are in the tables above.

### Watch the test: December 7, 2026

[![Claude vs Tiny Crew vs Ubiquitous Test #claude #claudecode (video)](https://img.youtube.com/vi/SEcVo5GhkK4/maxresdefault.jpg)](https://youtu.be/SEcVo5GhkK4)

**[Watch today's screen recording on YouTube →](https://youtu.be/SEcVo5GhkK4)**

## Watch the test: December 6, 2026

[![CLAUDE VS TINY CREW VS UBIQUITOUS (video)](https://img.youtube.com/vi/9i285IiSSLc/maxresdefault.jpg)](https://youtu.be/9i285IiSSLc)

**[Watch the full screen recording on YouTube →](https://youtu.be/9i285IiSSLc)**

## Same-prompt outputs

Three landing pages produced from the same prompt. Click a screenshot to open the live page.

| Ubiquitous AI — Synapse Labs | TinyCrew — Obsidian Labs | Claude — Meridian AI Lab |
| :---: | :---: | :---: |
| [![Ubiquitous AI — Synapse Labs](assets/ubiquitous-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) | [![TinyCrew — Obsidian Labs](assets/tinycrew-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) | [![Claude — Meridian AI Lab](assets/claude-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/claude-output.html) |
| [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) · [HTML](site/ubiquitous-output.html) | [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) · [HTML](site/tinycrew-output.html) | [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/claude-output.html) · [HTML](site/claude-output.html) |


## Run it yourself

**[Open the live benchmark checker →](https://rockbench.dev/tool.html)**

Or use the GitHub Pages demo, which embeds the same checker:

**[https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/)**

The checker lives on [Rock Bench](https://rockbench.dev). Ubiquitous AI is at [ubiquitousai.dev](https://www.ubiquitousai.dev/).

## Methodology

- **Blind test.** Systems were scored on the output they produced, not on a preview of the answer key.
- **Same prompt for every system.** Each run used the same prompt; no system got a different wording or a hint the others did not.
- **No answers given in advance.** The expected output was not supplied in the prompt.
- **Independently verified.** Results can be re-checked by anyone who re-runs the same prompt and compares the output.
- **Deterministically hashed.** The output is hashed with SHA-256, so anyone can re-hash the text and compare the digest.
- **Raw usage log.** The run’s usage export is in [`data/detail-16.csv`](data/detail-16.csv).

## How to reproduce

1. Open the [live checker](https://rockbench.dev/tool.html) (or the [Pages demo](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/)).
2. Give each system the same prompt. Do not include the expected answer in the prompt.
3. Paste or upload the raw output (exact bytes matter; a screenshot cannot be hashed).
4. Compare the SHA-256 digest, and record the token count reported by that system.

## Related links

- [Rock Bench](https://rockbench.dev) and the [live checker](https://rockbench.dev/tool.html)
- [Rock Benchmark repo](https://github.com/ryanjordan11/the-rock-benchmark)
- [Ubiquitous AI](https://www.ubiquitousai.dev/)
- [This repo's demo page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/)
- [Ubiquitous AI — Synapse Labs](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) ([HTML](site/ubiquitous-output.html))
- [TinyCrew — Obsidian Labs](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) ([HTML](site/tinycrew-output.html))
- [Claude — Meridian AI Lab](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/claude-output.html) ([HTML](site/claude-output.html))
