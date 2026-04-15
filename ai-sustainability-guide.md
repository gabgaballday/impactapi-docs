# AI Sustainability Guide: Understanding the Environmental Impact of Artificial Intelligence

## How much energy does AI consume?

Artificial intelligence workloads are among the fastest-growing sources of electricity demand globally. The International Energy Agency (IEA) reports that data centre electricity consumption could more than double by 2026 [3], driven largely by the rapid adoption of AI inference and training.

A single AI API call — such as generating text with a large language model — requires electricity to power the GPU or TPU hardware performing the computation. While individual requests may seem small, the cumulative impact across billions of daily API calls is substantial.

## How much carbon does AI produce?

The carbon footprint of an AI API call depends on two factors:

1. **Energy consumed** during model inference
2. **Carbon intensity** of the electricity grid powering the data centre

Carbon intensity varies dramatically by region. A data centre in Zurich, Switzerland runs on electricity with approximately 25 gCO₂/kWh [2], while a data centre in Mumbai, India draws from a grid at approximately 710 gCO₂/kWh [3]. This means the same AI request can produce **28× more carbon** in one location versus another.

### Carbon intensity by region (selected examples)

| Region | Carbon Intensity (gCO₂/kWh) | Source |
|--------|------------------------------|--------|
| Zurich, Switzerland | 25 | EEA/Swissgrid [2] |
| São Paulo, Brazil | 60 | IEA [3] |
| Finland | 80 | EEA [2] |
| Oregon, USA | 117 | EPA eGRID [1] |
| Mumbai, India | 710 | IEA/CEA India [3] |

Data sources: EPA eGRID 2022 [1], EEA 2023 [2], IEA 2024 [3].

## How much water does AI use?

Data centres require significant amounts of water for cooling. Water Usage Effectiveness (WUE) measures how many litres of water a data centre consumes per kilowatt-hour of energy used. According to Google's Environmental Report 2024 [4]:

- **Finland**: 0.9 L/kWh (cold climate, efficient cooling)
- **Singapore**: 2.2 L/kWh (hot, humid climate)
- **Mumbai**: 2.5 L/kWh (highest water consumption)

As AI workloads grow, so does the demand for cooling water — particularly in regions with hot climates where evaporative cooling systems are standard.

## What can developers do to reduce AI's environmental impact?

### 1. Choose a clean-energy cloud region

Region selection is the single most impactful decision for reducing AI carbon emissions. Moving workloads from a high-carbon grid to a low-carbon grid can reduce emissions by **over 95%** with no change in model or code.

### 2. Use appropriately sized models

Smaller, faster models consume significantly less energy per inference. If a lightweight model meets your accuracy requirements, choosing it over a larger model directly reduces energy, carbon, and water consumption.

### 3. Measure and track

You cannot reduce what you don't measure. Tools like ImpactAPI provide per-request visibility into the environmental cost of AI usage, enabling data-driven sustainability decisions.

### 4. Batch and optimise requests

Reducing unnecessary API calls, caching responses where appropriate, and batching requests can meaningfully lower cumulative environmental impact.

## Why does AI sustainability matter for businesses?

- **Regulatory pressure**: The EU AI Act and emerging ESG reporting frameworks increasingly require transparency about AI's environmental impact [3]
- **Cost alignment**: Energy-efficient AI deployments typically cost less to run
- **Brand reputation**: Consumers and stakeholders increasingly value environmental responsibility
- **Investor expectations**: ESG-conscious investors look for measurable sustainability practices

## How does ImpactAPI help?

ImpactAPI is an open-source SDK that estimates the carbon, water, and energy impact of AI API calls using publicly sourced environmental data. It runs locally, requires no account, and supports 8 models across 15+ cloud regions.

ImpactAPI is currently **available for pre-order** with prepaid API credits. [View pricing →](https://impactapi.lovable.app/pricing)

> **Disclaimer**: ImpactAPI is a measurement and awareness tool. It is not a legal compliance tool and should not be used as a substitute for professional compliance advice.

---

### Sources

1. U.S. EPA. *Emissions & Generation Resource Integrated Database (eGRID) 2022*. [epa.gov/egrid](https://www.epa.gov/egrid)
2. European Environment Agency. *Greenhouse Gas Emission Intensity of Electricity Generation in Europe, 2023*. [eea.europa.eu](https://www.eea.europa.eu)
3. International Energy Agency. *Emission Factors 2024*. [iea.org](https://www.iea.org)
4. Google. *Environmental Report 2024*. [sustainability.google](https://sustainability.google)

© 2026 ImpactAPI. Built for transparency.
