# Getting Started with ImpactAPI

> **Status: Coming Soon** — The npm package is not yet published. [Pre-order early access →](https://impactapi.lovable.app/pricing)

## How do I install ImpactAPI?

ImpactAPI is a single npm package with zero dependencies:

```bash
npm install impactapi
```

The package works in Node.js, Deno, Bun, and modern browsers. No API key or account is required for the open-source SDK.

## What can I measure?

After installing, ImpactAPI lets you:

- **Estimate carbon emissions** from any AI API call based on regional electricity grid data from the EPA [1], EEA [2], and IEA [3]
- **Estimate water consumption** using data centre cooling efficiency data from Google Environmental Reports [4]
- **Calculate API costs** across all supported models using official provider pricing
- **Compare regions** to find the most sustainable location for your AI workloads

## How does it work?

ImpactAPI uses a simple three-step approach:

1. **Estimate energy** consumed during model inference
2. **Calculate carbon** by combining energy with regional grid carbon intensity
3. **Calculate water** by combining energy with data centre cooling efficiency (WUE)

All calculations are performed locally using bundled environmental data. See the [Methodology](methodology.md) page for full details.

## How does region selection work?

Region selection dramatically affects your carbon footprint. Electricity grids powered by renewable energy produce significantly less carbon than coal-heavy grids. ImpactAPI includes data for 15+ cloud regions so you can make informed decisions about where to deploy.

For example, running the same AI workload in Zurich (25 gCO₂/kWh) [2] versus Mumbai (710 gCO₂/kWh) [3] results in a **28× difference** in carbon emissions.

See [Cloud Regions](cloud-regions.md) for the full list of supported regions.

## What happens if I don't specify a region?

ImpactAPI uses conservative global averages to avoid under-reporting environmental impact. Specifying your actual cloud region always gives more accurate results.

## Pre-Order Early Access

ImpactAPI is currently available for pre-order. Secure your early access and prepaid API credits before public launch.

👉 [View pricing and tiers →](https://impactapi.lovable.app/pricing)

---

### Sources

1. U.S. EPA. *eGRID 2022*. [epa.gov/egrid](https://www.epa.gov/egrid)
2. European Environment Agency. *GHG Emission Intensity, 2023*. [eea.europa.eu](https://www.eea.europa.eu)
3. International Energy Agency. *Emission Factors 2024*. [iea.org](https://www.iea.org)
4. Google. *Environmental Report 2024*. [sustainability.google](https://sustainability.google)

Next: [Supported Models →](supported-models.md) · [Cloud Regions →](cloud-regions.md) · [Methodology →](methodology.md)
