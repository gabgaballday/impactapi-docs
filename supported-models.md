# Supported AI Models | ImpactAPI

## Which AI models does ImpactAPI support?

ImpactAPI includes built-in profiles for 8 models across 4 major AI providers:

| Provider | Model | Input (per 1M tokens) | Output (per 1M tokens) |
|----------|-------|-----------------------|------------------------|
| OpenAI [5] | GPT-4o | $2.50 | $10.00 |
| OpenAI [5] | GPT-4o Mini | $0.15 | $0.60 |
| OpenAI [5] | GPT-4 Turbo | $10.00 | $30.00 |
| Anthropic [6] | Claude 3.5 Sonnet | $3.00 | $15.00 |
| Anthropic [6] | Claude 3 Haiku | $0.25 | $1.25 |
| Google [7] | Gemini 1.5 Pro | $3.50 | $10.50 |
| Google [7] | Gemini 1.5 Flash | $0.075 | $0.30 |
| Meta | Llama 3.1 70B | $0.88 | $0.88 |

Pricing data is sourced from official provider rate cards and updated regularly.

## How does cost tracking work?

ImpactAPI calculates API costs based on token usage (input and output) using each model's published pricing. Pass your model and token counts, and the SDK returns the estimated cost.

## Which model has the lowest environmental impact?

Smaller, faster models generally consume significantly less energy per inference than large models. Using an appropriately sized model when accuracy permits is one of the most effective ways to reduce AI carbon emissions.

As a general principle:
- **Flash/Mini models** have the lowest environmental footprint per request
- **Large models** (GPT-4 Turbo, Claude 3.5 Sonnet, Gemini 1.5 Pro) consume more energy but deliver higher capability
- The right choice depends on your use case — ImpactAPI helps you quantify the tradeoff

## How are new models added?

ImpactAPI is updated regularly to include new models as they are released. Model profiles include pricing and characteristics needed for sustainability calculations.

## Can I use custom or fine-tuned models?

Currently, ImpactAPI includes built-in profiles for the 8 models listed above. Custom model support — allowing you to define your own parameters — is planned for a future release.

---

### Sources

5. OpenAI. *API Pricing*. [openai.com/pricing](https://openai.com/pricing)
6. Anthropic. *API Pricing*. [anthropic.com/pricing](https://www.anthropic.com/pricing)
7. Google. *Gemini API Pricing*. [ai.google.dev/pricing](https://ai.google.dev/pricing)

Next: [Cloud Regions →](cloud-regions.md) · [Methodology →](methodology.md) · [Pricing →](pricing.md)
