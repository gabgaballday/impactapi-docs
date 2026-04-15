# Frequently Asked Questions | ImpactAPI

## General

### What is ImpactAPI?

ImpactAPI is an open-source JavaScript/TypeScript SDK that estimates the approximate environmental footprint of AI API calls. It tracks three metrics: energy consumption (Wh), carbon emissions (gCO₂), and water consumption (ml). All calculations run locally using publicly sourced environmental data.

### What problem does ImpactAPI solve?

As AI adoption scales, so does its environmental impact. The IEA projects data centre electricity consumption could more than double by 2026 [3]. ImpactAPI gives developers and organisations visibility into the carbon, water, and energy cost of their AI usage — enabling informed decisions about model selection and cloud region deployment.

### Is ImpactAPI a compliance tool?

No. ImpactAPI is a measurement and awareness tool. It is not a legal compliance tool and should not be used as a substitute for professional compliance advice. It provides directional estimates for sustainability awareness.

## Environmental Impact

### How is carbon per API call calculated?

Carbon emissions are calculated using the formula:

```
Carbon (gCO₂) = Energy (kWh) × Carbon Intensity (gCO₂/kWh)
```

Energy is estimated from model inference characteristics. Carbon intensity data comes from EPA eGRID 2022 [1] for US regions, EEA 2023 [2] for Europe, and IEA 2024 [3] globally. See the [Methodology](methodology.md) for worked examples.

### How is water consumption calculated?

Water consumption is derived from energy usage and data centre cooling efficiency:

```
Water (ml) = Energy (kWh) × WUE (L/kWh) × 1000
```

WUE (Water Usage Effectiveness) values are sourced from Google Environmental Reports 2024 [4], ranging from 0.9 L/kWh in Finland to 2.5 L/kWh in Mumbai.

### Why does region matter so much?

The same AI request can produce vastly different carbon emissions depending on the local electricity grid. Switzerland has 25 gCO₂/kWh [2] while Mumbai has 710 gCO₂/kWh [3] — a **28× difference**. Choosing a clean-energy region is one of the most impactful infrastructure decisions for AI sustainability.

### How accurate are the energy estimates?

Energy estimates are approximations designed for directional awareness rather than precise metering. They are derived from publicly available model inference research. Real-world consumption varies based on hardware, load, and infrastructure. See the [Methodology](methodology.md) for details.

## Developer Questions

### Which AI models are supported?

ImpactAPI includes profiles for 8 models: GPT-4o, GPT-4o Mini, GPT-4 Turbo (OpenAI [5]), Claude 3.5 Sonnet, Claude 3 Haiku (Anthropic [6]), Gemini 1.5 Pro, Gemini 1.5 Flash (Google [7]), and Llama 3.1 70B (Meta). See [Supported Models](supported-models.md) for pricing details.

### What cloud regions are supported?

ImpactAPI supports 15+ cloud regions spanning North America, Europe, Asia-Pacific, Australia, and South America. Carbon intensity ranges from 25 gCO₂/kWh (Zurich) to 710 gCO₂/kWh (Mumbai). See [Cloud Regions](cloud-regions.md) for the full list.

### What happens if I don't specify a region?

ImpactAPI uses conservative global averages to avoid under-reporting environmental impact. Specifying your actual cloud region always provides more accurate results.

### Is the SDK free?

Yes. The ImpactAPI SDK is open source under the MIT licence, has zero dependencies, and requires no account or API key. All environmental data is bundled into the package. The npm package is coming soon.

### Does ImpactAPI send any data externally?

No. ImpactAPI runs entirely locally with no network requests, no telemetry, and no tracking. All calculations happen in your runtime using bundled lookup tables.

### Can I use ImpactAPI with custom or fine-tuned models?

Currently, ImpactAPI includes built-in profiles for 8 models. Custom model support — allowing you to define your own parameters — is planned for a future release.

## Pre-Order & Pricing

### Is ImpactAPI available to purchase now?

Yes. ImpactAPI is currently **available for pre-order**. Early access includes prepaid API credits for future usage. [View pricing →](https://impactapi.lovable.app/pricing)

### What am I paying for?

You are securing early access to the Sustainability Impact API along with prepaid credits for future usage. This allows you to integrate, test, and build before public release.

### What pre-order tiers are available?

- **Builder Tier (£29)**: £75 prepaid API credits, beta access, core endpoints, developer community access. Limited to first 50 users.
- **Founding Partner Tier (£249)**: £400 non-expiring prepaid API credits, priority access, advanced endpoints, founder feedback loop, preferred future pricing. Limited to first 25 users.

See [Pricing](pricing.md) for full details.

### Is this a lifetime deal?

No. This is a one-time early access purchase that includes credits and priority access. Once the platform launches, standard subscription and usage-based pricing will apply.

### Will I need to pay again later?

Only after your included credits are used. At that point, you can choose to continue using the API through standard pricing plans.

---

### Sources

1. U.S. EPA. *eGRID 2022*. [epa.gov/egrid](https://www.epa.gov/egrid)
2. European Environment Agency. *GHG Emission Intensity, 2023*. [eea.europa.eu](https://www.eea.europa.eu)
3. International Energy Agency. *Emission Factors 2024*. [iea.org](https://www.iea.org)
4. Google. *Environmental Report 2024*. [sustainability.google](https://sustainability.google)
5. OpenAI. *API Pricing*. [openai.com/pricing](https://openai.com/pricing)
6. Anthropic. *API Pricing*. [anthropic.com/pricing](https://www.anthropic.com/pricing)
7. Google. *Gemini API Pricing*. [ai.google.dev/pricing](https://ai.google.dev/pricing)

© 2026 ImpactAPI. Built for transparency.
