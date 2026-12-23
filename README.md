# ai-visibility-probe

An open-source command-line tool that asks AI assistants a set of prompts you choose, then measures how often your brand is mentioned, where it ranks against competitors, and which of your pages get cited.

> **Status:** early. Each piece is being built as a funded bounty on [openbounty.ai](https://openbounty.ai). Payments are in mock mode during the openbounty MVP.

## Getting started

Requirements: Node 22+ and API keys for the providers you want to probe (your own keys; nothing is sent anywhere else).

```bash
git clone https://github.com/mikejmorgan-ai/ai-visibility-probe
cd ai-visibility-probe
npm test
```

Setup for live runs (once #2 lands): copy `.env.example` to `.env` and set the keys you have. See [prompts/example.yaml](prompts/example.yaml) for the prompt-set shape.

## Roadmap

| Piece | Issue |
|---|---|
| Prompt-set format and validator | #1 |
| Provider adapters (OpenAI, Anthropic, Perplexity) | #2 |
| Mention and citation extractor plus visibility score | #3 |
| JSON and HTML reports with run-over-run diffs | #4 |
| Curated prompt sets for five industries | #5 |

## Responsible use

Runs use the operator's own API keys and follow each provider's terms. Results reflect model outputs at one point in time; treat scores as a trend signal, not ground truth.

## License

MIT © 2026 AI Venture Holdings LLC. All rights reserved by AIVH LLC except as granted by the MIT License.
