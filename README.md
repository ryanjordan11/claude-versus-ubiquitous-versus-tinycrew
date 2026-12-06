# Claude vs Ubiquitous AI vs TinyCrew

**Same prompt. Blind test.** Token counts from Ryan Jordan's run:

| System | Tokens used |
| --- | ---: |
| Claude | ~729,000 |
| [Ubiquitous AI](https://www.ubiquitousai.dev/) | ~16,000 |
| TinyCrew | ~10,000 |

Claude was the slowest and the worst in this run.

Derived from those counts (729,000 ÷ 10,000 and 729,000 ÷ 16,000): Claude used about **72.9×** the tokens of TinyCrew, and about **45.6×** the tokens of Ubiquitous AI.

## Same-prompt outputs

Three landing pages produced from the same prompt. Click a screenshot to open the live page.

| Ubiquitous AI — Synapse Labs | TinyCrew — Obsidian Labs | Output C (model label pending) — Meridian AI Lab |
| :---: | :---: | :---: |
| [![Ubiquitous AI — Synapse Labs](assets/ubiquitous-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) | [![TinyCrew — Obsidian Labs](assets/tinycrew-output.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) | [![Output C (model label pending) — Meridian AI Lab](assets/meridian-ai-lab-sales-site.png)](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/meridian-ai-lab-sales-site.html) |
| [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/ubiquitous-output.html) · [HTML](site/ubiquitous-output.html) | [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/tinycrew-output.html) · [HTML](site/tinycrew-output.html) | [Live page](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/meridian-ai-lab-sales-site.html) · [HTML](site/meridian-ai-lab-sales-site.html) |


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
- [Output C (model label pending) — Meridian AI Lab](https://ryanjordan11.github.io/claude-versus-ubiquitous-versus-tinycrew/site/meridian-ai-lab-sales-site.html) ([HTML](site/meridian-ai-lab-sales-site.html))
