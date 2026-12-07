# Account Usage Notes (separate from the token test)

These figures come from account dashboards, shown in screenshots and in the usage CSV. They are not part of the same-prompt comparison.

## OpenCode account

Source: dashboard screenshot.

- Period: all time
- Cost: $22.01
- Requests: 81,116
- Tokens: 6.369 billion
- Top models by cost: GPT-5.2 ($7.71), GPT-5 ($6.90), gpt-5.2-codex ($5.21)
- Billing: one subscription of $5, dated 26 July. No credits or invoices shown.

The account owner has not been charged for tokens, although the dashboard shows a cost of $22.01. This gap is to be checked with the provider.

## Kilo Code account

Source: dashboard screenshot and usage CSV (usage-1y-2026-12-07.csv).

- Period: last year
- Cost: $0.00 on the dashboard (the CSV totals about $0.0003)
- Requests: 18,229
- Tokens: about 1.48 billion input and 7.8 million output (the dashboard shows 1.5 billion)
- Usage by feature: Unknown 92.0%, Jetbrains Plugin 8.0%
- Billing: no subscription, no credits and no invoices shown

The account owner has not been charged. The usage is free to them, but the provider's billing should be checked to confirm why the usage is not shown as cost.

## AIHubMix account

Source: dashboard screenshot.

- Period: past year
- Total spend: $124.93
- Requests: 23K
- Token volume: 876M
- Cache hit rate: 81.7%
- Top API keys: new (332.7M tokens), ssite (216.1M), oct20 (129.8M), AIHubMix Desktop · Ryan's MacBook Pro (76.9M), claude (55.8M)
- Top apps: Unknown app (522M), Kilo Code (129.2M), OpenCode (120.9M), Claude Code (55.7M), Vercel AI SDK (47.2M)

The key "AIHubMix Desktop · Ryan's MacBook Pro" (76.9M tokens) is the key used for the test runs.

## OpenRouter account

Source: dashboard screenshot.

- Period: this year
- Total spend: $12.21
- Requests: 4.81K
- Token volume: 364M
- Cache hit rate: 75.2%
- Top API keys: site (278M tokens), opc (77.3M), knj (4.39M), cherr (2.45M), one (1.16M)
- Top apps: Kilo Code (278M), OpenCode (78.5M), Poolside (4.39M), Unknown (2.62M), Command OS (461K)

## Comparison

| Account | Requests | Tokens | Cost shown |
| --- | --- | --- | --- |
| OpenCode | 81,116 | 6.369 billion | $22.01 |
| Kilo Code | 18,229 | about 1.5 billion | $0.00 |
| AIHubMix | 23,000 | 876 million | $124.93 |
| OpenRouter | 4,810 | 364 million | $12.21 |

## Combined totals (rough)

- Tokens: about 9.1 billion
- Requests: about 127,000
- Spend shown: about $159.15

These are sums of dashboard figures. The same models may be routed through more than one account, so the combined total is a rough sum rather than an exact count.
