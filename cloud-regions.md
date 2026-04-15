# Cloud Regions & Environmental Data | ImpactAPI

## What cloud regions does ImpactAPI support?

ImpactAPI includes environmental data for 15 cloud compute regions across 5 continents. Each region is mapped to its local electricity grid carbon intensity and data centre water usage effectiveness (WUE).

| Region | Location | Carbon Intensity (gCO₂/kWh) | WUE (L/kWh) | Source |
|--------|----------|------------------------------|-------------|--------|
| US West (Oregon) | Oregon, USA | 117 | 1.1 | EPA eGRID [1] / Google [4] |
| US West (Los Angeles) | California, USA | 210 | 1.7 | EPA eGRID [1] / Google [4] |
| US Central (Iowa) | Iowa, USA | 390 | 1.2 | EPA eGRID [1] / Google [4] |
| US East (South Carolina) | S. Carolina, USA | 300 | 1.5 | EPA eGRID [1] / Google [4] |
| US East (Virginia) | Virginia, USA | 310 | 1.4 | EPA eGRID [1] / Google [4] |
| Belgium | St-Ghislain, Belgium | 160 | 1.2 | EEA [2] / Google [4] |
| Netherlands | Eemshaven, Netherlands | 340 | 1.2 | EEA [2] / Google [4] |
| Finland | Hamina, Finland | 80 | 0.9 | EEA [2] / Google [4] |
| Switzerland | Zurich, Switzerland | 25 | 1.0 | EEA/Swissgrid [2] / Google [4] |
| Taiwan | Changhua County, Taiwan | 510 | 1.8 | IEA [3] / Google [4] |
| Singapore | Jurong West, Singapore | 410 | 2.2 | IEA [3] / Google [4] |
| Tokyo | Tokyo, Japan | 450 | 1.3 | IEA [3] / Google [4] |
| Mumbai | Mumbai, India | 710 | 2.5 | IEA/CEA India [3] / Google [4] |
| Sydney | Sydney, Australia | 660 | 1.8 | IEA [3] / Google [4] |
| São Paulo | São Paulo, Brazil | 60 | 1.4 | IEA [3] / Google [4] |

## What is carbon intensity?

Carbon intensity measures how much CO₂ is emitted per unit of electricity generated (gCO₂/kWh). It varies dramatically by region based on the local electricity mix:

- **Low carbon intensity** (< 100 gCO₂/kWh): Grids powered primarily by hydroelectric, nuclear, or renewable energy (e.g., Switzerland at 25, São Paulo at 60, Finland at 80)
- **Medium carbon intensity** (100–400 gCO₂/kWh): Mixed grids with a combination of renewables and fossil fuels (e.g., Oregon at 117, Belgium at 160)
- **High carbon intensity** (> 400 gCO₂/kWh): Grids relying heavily on coal or natural gas (e.g., Mumbai at 710, Sydney at 660)

Region selection is one of the most impactful infrastructure decisions for AI sustainability. The difference between Switzerland (25 gCO₂/kWh) and Mumbai (710 gCO₂/kWh) is **over 28×**.

## What is Water Usage Effectiveness (WUE)?

WUE measures how much water a data centre consumes per unit of energy used (litres per kWh). It reflects the cooling systems in use:

- **Cold climates** (Finland, Switzerland) typically have lower WUE because ambient air cooling reduces water needs
- **Hot, humid climates** (Mumbai, Singapore) have higher WUE due to reliance on evaporative cooling systems

WUE values in ImpactAPI range from **0.9 L/kWh** (Finland) to **2.5 L/kWh** (Mumbai), sourced from Google Environmental Reports 2024 [4].

## Why does region matter for AI sustainability?

The same AI request produces vastly different environmental impacts depending on where it runs. By choosing a region with clean electricity and efficient cooling, developers can reduce carbon and water consumption without changing their model or code.

**Key insight**: Region selection can reduce carbon emissions by **over 95%** — making it one of the most effective sustainability levers available.

---

### Sources

1. U.S. EPA. *eGRID 2022*. [epa.gov/egrid](https://www.epa.gov/egrid)
2. European Environment Agency. *GHG Emission Intensity, 2023*. [eea.europa.eu](https://www.eea.europa.eu)
3. International Energy Agency. *Emission Factors 2024*. [iea.org](https://www.iea.org)
4. Google. *Environmental Report 2024*. [sustainability.google](https://sustainability.google)

Next: [Methodology →](methodology.md) · [FAQ →](faq.md) · [Pricing →](pricing.md)
