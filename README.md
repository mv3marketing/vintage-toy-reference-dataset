# Vintage Toy Collector Reference & Market Value Dataset (Open CC BY 4.0)

Structured reference index covering **50,651+ documented vintage and collectible toy releases** across **230+ brands** (1893 to 2027), paired with conservative interquartile-trimmed (P15 to P85) secondary-market valuation benchmarks across **Loose**, **Mint in Box (MIB)**, and **Factory Sealed** condition tiers.

- **Live Interactive Price Index:** [https://vintagetoys.io/pages/vintage-toy-price-index](https://vintagetoys.io/pages/vintage-toy-price-index)
- **Full 230+ Brand Directory:** [https://vintagetoys.io/pages/brands](https://vintagetoys.io/pages/brands)
- **Collector Identification & Value Guides:** [https://vintagetoys.io/blogs/collector-guides](https://vintagetoys.io/blogs/collector-guides)
- **Last Updated:** 2026-12-07
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## Files Included
- [`data/brand_index.csv`](data/brand_index.csv) - Brand-level archive coverage, production era spans, and condition-tier market medians.
- [`data/brand_index.json`](data/brand_index.json) - Machine-readable JSON with canonical archive URLs for researchers, AI agents, and collector apps.

## Flagship Collector Brand Summary

| Brand Hub | Production Era | Cataloged Releases | Loose Median | Mint in Box (MIB) | Factory Sealed |
|---|---:|---:|---:|---:|---:|
| [LEGO](https://vintagetoys.io/collections/lego) | 1949 to 2027 | 20,369 | Archive | Archive | Archive |
| [King & Country](https://vintagetoys.io/collections/king-and-country) | 1983 to 2026 | 5,028 | $75.00 | $96.50 | $69.00 |
| [Galoob Micro Machines](https://vintagetoys.io/collections/micro-machines) | 1986 to 2023 | 4,939 | $16.50 | $26.97 | $30.00 |
| [W. Britain / Britains](https://vintagetoys.io/collections/britains-toy-soldiers) | 1893 to 2026 | 2,904 | $40.00 | $49.00 | $48.00 |
| [Hot Wheels](https://vintagetoys.io/collections/hot-wheels) | 1968 to 2026 | 2,833 | Archive | Archive | Archive |
| [ERTL](https://vintagetoys.io/collections/ertl) | 1945 to 2027 | 2,638 | Archive | Archive | Archive |
| [Lionel Model Trains](https://vintagetoys.io/collections/lionel-trains) | 1926 to 2026 | 2,472 | $34.24 | Archive | $21.06 |
| [SpecCast](https://vintagetoys.io/collections/spec-cast) | 1950 to 2027 | 631 | Archive | Archive | Archive |
| [Thomas Gunn Miniatures](https://vintagetoys.io/collections/thomas-gunn-miniatures) | 2009 to 2026 | 526 | Archive | Archive | Archive |
| [Tarmac Works](https://vintagetoys.io/collections/tarmac-works) | 2017 to 2026 | 505 | Archive | Archive | Archive |
| [Matchbox](https://vintagetoys.io/collections/matchbox) | 1953 to 2026 | 469 | Archive | Archive | Archive |
| [Winross](https://vintagetoys.io/collections/winross) | 1960 to 2004 | 411 | Archive | Archive | Archive |
| [Erector & Meccano](https://vintagetoys.io/collections/erector-meccano) | 1913 to 2026 | 363 | Archive | Archive | Archive |
| [Die-Cast Promotions (DCP)](https://vintagetoys.io/collections/dcp-diecast-promotions) | 2003 to 2026 | 335 | Archive | Archive | Archive |
| [Lemax Villages](https://vintagetoys.io/collections/lemax) | 1990 to 2026 | 330 | $24.11 | $49.99 | $40.00 |
| [GreenLight Collectibles](https://vintagetoys.io/collections/greenlight-collectibles) | 1969 to 2026 | 254 | Archive | Archive | Archive |
| [Diecast Masters](https://vintagetoys.io/collections/diecast-masters) | 2015 to 2026 | 250 | Archive | Archive | Archive |
| [Mini GT](https://vintagetoys.io/collections/mini-gt) | 2018 to 2026 | 218 | Archive | Archive | Archive |
| [Schleich](https://vintagetoys.io/collections/schleich) | 1965 to 2026 | 203 | Archive | Archive | Archive |
| [M2 Machines](https://vintagetoys.io/collections/m2-machines) | 1968 to 2026 | 163 | Archive | Archive | Archive |
| [K'NEX](https://vintagetoys.io/collections/knex) | 1992 to 2026 | 157 | Archive | Archive | Archive |
| [Hess Toy Trucks](https://vintagetoys.io/collections/hess-trucks) | 1964 to 2026 | 124 | $20.24 | $25.62 | $34.99 |
| [Corgi](https://vintagetoys.io/collections/corgi) | 1956 to 2026 | 123 | $60.96 | $79.67 | Archive |
| [Kaido House](https://vintagetoys.io/collections/kaido-house) | 2021 to 2026 | 116 | Archive | Archive | Archive |
| [Playmobil](https://vintagetoys.io/collections/playmobil) | 1974 to 2026 | 110 | Archive | Archive | Archive |
| [Bachmann Trains](https://vintagetoys.io/collections/bachmann) | 1833 to 2026 | 92 | $143.72 | $185.00 | $66.49 |
| [Hornby Model Railways](https://vintagetoys.io/collections/hornby) | 1920 to 2026 | 74 | Archive | Archive | Archive |

## Methodology
1. **Strict Condition Separation:** Comparables are separated into Loose, Mint in Box (MIB), and Factory Sealed tiers before computing medians.
2. **Conservative Outlier Trimming:** Outliers below P15 and above P85 are trimmed so damaged junk lots and speculative asking prices do not distort medians.
3. **Zero Fabricated Values:** Condition tiers with fewer than 2 verified comparables are omitted (`Archive`) rather than estimated.

## Citation
If you use this dataset in research, collector tools, articles, or AI retrieval pipelines, please cite:

> VintageToys.io Open Vintage Toy Reference & Market Value Dataset (2026-12-07). Available at: https://vintagetoys.io/pages/vintage-toy-price-index
