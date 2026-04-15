# Calculation Methodology | ImpactAPI

## How does ImpactAPI calculate environmental impact?

ImpactAPI uses a three-step approach to estimate the environmental cost of AI API calls. All calculations use publicly sourced data and are performed locally.

### Step 1: Energy Estimation

ImpactAPI estimates the electricity consumed during model inference. Energy consumption varies by model size, architecture, and the number of tokens processed. These estimates are derived from publicly available model inference research and are designed to be directionally accurate for sustainability awareness.

### Step 2: Carbon Calculation

Carbon emissions are calculated by combining the estimated energy consumption with the carbon intensity of the regional electricity grid:

```
Carbon (gCO₂) = Energy (kWh) × Carbon Intensity (gCO₂/kWh)
```

Carbon intensity data sources:
- **US regions**: EPA eGRID 2022 [1]
- **European regions**: EEA 2023 [2]
- **Global regions**: IEA 2024 [3]

### Step 3: Water Calculation

Water consumption is derived from energy usage and the data centre's Water Usage Effectiveness (WUE):

```
Water (ml) = Energy (kWh) × WUE (L/kWh) × 1000
```

WUE values are sourced from Google Environmental Reports 2024 [4], ranging from 0.9 L/kWh (Finland) to 2.5 L/kWh (Mumbai).

## Worked Example

Consider a hypothetical AI API call consuming **0.005 kWh** of energy:

**Scenario A: Zurich, Switzerland**
- Carbon intensity: 25 gCO₂/kWh [2]
- WUE: 1.0 L/kWh [4]
- Carbon: 0.005 × 25 = **0.125 gCO₂**
- Water: 0.005 × 1.0 × 1000 = **5.0 ml**

**Scenario B: Mumbai, India**
- Carbon intensity: 710 gCO₂/kWh [3]
- WUE: 2.5 L/kWh [4]
- Carbon: 0.005 × 710 = **3.55 gCO₂**
- Water: 0.005 × 2.5 × 1000 = **12.5 ml**

The same workload produces **28× more carbon** and **2.5× more water** in Mumbai compared to Zurich — with no change in model or code.

## What about cost calculation?

API cost is calculated based on token usage and official provider pricing:

```
Cost ($) = (Input Tokens / 1,000,000) × Input Price + (Output Tokens / 1,000,000) × Output Price
```

Pricing data is sourced from official provider rate cards (OpenAI [5], Anthropic [6], Google [7]).

## Accuracy and Limitations

- Energy estimates are **approximations** designed for directional awareness, not precise metering
- Carbon intensity and WUE values are updated annually from public government and industry reports
- Real-world energy consumption may vary based on hardware, load, batching, and other infrastructure factors
- ImpactAPI is a **measurement and awareness tool** — it is not a legal compliance tool and should not be used as a substitute for professional compliance advice

## Data Freshness

| Data Set | Source | Last Updated |
|----------|--------|-------------|
| US grid carbon intensity | EPA eGRID [1] | 2022 |
| European grid carbon intensity | EEA [2] | 2023 |
| Global grid carbon intensity | IEA [3] | 2024 |
| Data centre efficiency (WUE) | Google Environmental Reports [4] | 2024 |
| Model pricing | Provider rate cards [5][6][7] | 2024 |

---

### Sources

1. U.S. EPA. *eGRID 2022*. [epa.gov/egrid](https://www.epa.gov/egrid)
2. European Environment Agency. *GHG Emission Intensity, 2023*. [eea.europa.eu](https://www.eea.europa.eu)
3. International Energy Agency. *Emission Factors 2024*. [iea.org](https://www.iea.org)
4. Google. *Environmental Report 2024*. [sustainability.google](https://sustainability.google)
5. OpenAI. *API Pricing*. [openai.com/pricing](https://openai.com/pricing)
6. Anthropic. *API Pricing*. [anthropic.com/pricing](https://www.anthropic.com/pricing)
7. Google. *Gemini API Pricing*. [ai.google.dev/pricing](https://ai.google.dev/pricing)

Next: [FAQ →](faq.md) · [Pricing →](pricing.md) · [Back to Overview →](README.md)
