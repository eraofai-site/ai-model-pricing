# AI Model Pricing Dataset

Verified API pricing data (`models.json` and `models.csv`) for 12 major AI models across OpenAI, Anthropic, Google, and DeepSeek.

- **Interactive sortable table and chart:** [eraofai.site/models/](https://eraofai.site/models/)
- **Last verified:** 2026-12-18

## Why this repo exists

Provider pricing pages use different layouts and units. This repo keeps the standard paid API rates in one plain JSON and CSV file so you can pull them into spreadsheets, scripts, or cost checks without scraping four different websites.

Every price in this dataset links directly to the official provider pricing page. Unpublished values are stored as `null` (`—` in the table) instead of guessed.

## Pricing Table (USD per 1M Tokens)

Blended price uses the standard 3:1 input-to-output formula: `(3 * Input + Output) / 4`.

| Model | Provider | Weights | Context | Input / 1M | Output / 1M | 3:1 Blended | Cached In |
|---|---|---|---:|---:|---:|---:|---:|
| GPT-6 Luna | OpenAI | Proprietary | 272K+ | $0.10 | $0.50 | $0.20 | — |
| Claude Haiku 5.5 | Anthropic | Proprietary | 1M | $0.10 | $0.50 | $0.20 | $0.01 |
| DeepSeek V4.1 Flash | DeepSeek | Open Weights | 1M | $0.30 | $1.20 | $0.525 | $0.006 |
| Gemini 3.8 Flash | Google | Proprietary | 2M+ | $0.75 | $3.75 | $1.50 | $0.075 |
| DeepSeek V4 Pro | DeepSeek | Open Weights | 1M | $1.32 | $3.96 | $1.98 | $0.044 |
| GPT-6.1 Sol | OpenAI | Proprietary | 272K+ | $2.00 | $10.00 | $4.00 | — |
| Claude Sonnet 5.5 | Anthropic | Proprietary | 1M | $2.00 | $10.00 | $4.00 | $0.10 |
| Gemini 4 Argon | Google | Proprietary | 2M+ | $2.00 | $10.00 | $4.00 | $0.10 |
| Claude Opus 5.5 | Anthropic | Proprietary | 1M | $4.00 | $20.00 | $8.00 | $0.20 |
| Gemini 4 Carbon | Google | Proprietary | 2M+ | $4.00 | $20.00 | $8.00 | — |
| GPT-6 Astra | OpenAI | Proprietary | 272K+ | $10.00 | $50.00 | $20.00 | $0.10 |
| Claude Fable 5.2 | Anthropic | Proprietary | 1M | $10.00 | $50.00 | $20.00 | $0.25 |

## Files in this Repo

- `models.json` — full dataset with verification date, notes, and official source URLs.
- `models.csv` — flat CSV table ready for Excel, Google Sheets, or Python pandas.

## Primary Sources

- [OpenAI API Pricing](https://openai.com/api/pricing/)
- [Anthropic Pricing](https://www.anthropic.com/pricing)
- [Google Gemini API Pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [DeepSeek API Pricing](https://api-docs.deepseek.com/quick_start/pricing)

## Spot a Price Change?

AI providers change token rates often. Open an issue in this repo with the official pricing link, or submit a correction at [eraofai.site/contact/](https://eraofai.site/contact/).

## License

MIT License — free to use in personal or commercial projects. Attribution to [EraOfAI](https://eraofai.site/models/) is appreciated.
