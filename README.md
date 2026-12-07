# Claude vs Ubiquitous AI vs TinyCrew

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

Use these three sites to run the same tests yourself:

- **Tiny Crew:** [tinycrew.vercel.app](https://tinycrew.vercel.app)
- **Ubiquitous AI:** [ubiquitousai.dev](https://www.ubiquitousai.dev/)
- **Claude:** [Claude Code](https://claude.com/product/claude-code)

**Today's same-prompt outputs (YouTube-style video sites):**

- [Streamly — Video Platform](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamly-video-platform.html)
- [StreamHub](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamhub.html)
- [StreamTube](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamtube.html)
- [Streamly — Video discovery](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/dec7/streamly-video-discovery.html)

The [Rock Benchmark](https://rockbench.dev) was not used for every test, only some.

### Same prompt, timing comparison (16:04 to 16:24)

| Run | Calls | Input | Output | Total |
| --- | ---: | ---: | ---: | ---: |
| Claude Code (claude-haiku-5-5) | 14 | 1,031,794 | 34,652 | **1,066,446** |
| Tiny Crew (Luna 5.6) | 2 | 5,558 | 4,269 | **9,827** |
| Ubiquitous (Haiku 5.5) | 2 | 29,053 | 33,595 | **62,648** |
| Ubiquitous (Luna 5.6) | 2 | 7,858 | 4,080 | **11,938** |

### Chat token test, same short messages (17:35 to 17:44)

| Tool | Calls | Input | Output | Total |
| --- | ---: | ---: | ---: | ---: |
| Claude (Desktop chat, claude-haiku-5-5) | 10 | 342,679 | 1,707 | **344,386** |
| Tiny Crew (Luna 5.6) | 6 | 3,385 | 318 | **3,703** |
| Ubiquitous (Luna 5.6) | 6 | 15,080 | 349 | **15,429** |

Logs and reports are in [`runs/2026-12-07/logs/`](runs/2026-12-07/logs/) and [`runs/2026-12-07/reports/`](runs/2026-12-07/reports/).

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
