# Pokémon Card Rarity, Age, and Market Value

**Edgar Soberon** · INFO 4617 Final Project  
**Repository:** [https://github.com/esobe12/Pokemon-Rarity](https://github.com/esobe12/Pokemon-Rarity)

## What this project is

**Research question:** To what extent are Pokémon card rarity and age associated with their current market value?

I compare English Pokémon TCG cards from a vintage-heavy PokéWallet snapshot and a modern window of main sets (about the last six years through **Delta Reign**). Using current TCGPlayer market prices from the PokéWallet API, I look at median prices by rarity, age bands, vintage-versus-modern scatters, and a top-five-cards-per-set chase comparison. The written analysis is in [`report.md`](report.md).

**Short answer from the analyses:** rarity (and era-specific rarity labels) associates with current market value more clearly than age alone.

## Repository contents

| Path | Purpose |
|------|---------|
| [`README.md`](README.md) | Project overview, setup, data provenance |
| [`proposal.md`](proposal.md) | Research proposal |
| [`report.md`](report.md) | Written analysis (~2,000–3,000 words) |
| [`Comparison Top 5.ipynb`](Comparison%20Top%205.ipynb) | Primary notebook with visible outputs (top-5 chase comparison) |
| [`Comparison.ipynb`](Comparison.ipynb) | Full-cohort vintage vs modern scatters (outputs visible) |
| [`analysis.ipynb`](analysis.ipynb) / [`PokeData-1.ipynb`](PokeData-1.ipynb) | PokéWallet collect/clean/analyze notebooks with outputs |
| [`analysis_modern_sets.ipynb`](analysis_modern_sets.ipynb) | Modern-sets analysis code (≤6 years → Delta Reign) |
| [`collect.py`](collect.py) / [`clean.py`](clean.py) | Earlier polite collection + cleaning scripts |
| [`data/`](data/) | Raw snapshots, cleaned CSVs, samples, data dictionary |
| [`figures/`](figures/) | Saved plots |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`Pokemon_Research.pdf`](Pokemon_Research.pdf) | Original proposal PDF |

## Where the data came from

**Source:** [PokéWallet API](https://pokewallet.io/api-docs) (`https://api.pokewallet.io`), which exposes TCGPlayer-linked card catalog fields and `market_price` values.

- Auth: `X-API-Key` from env var `PokeEDU_KEY` (see `.env.example`; `.env` is gitignored).
- User-Agent: `WebDataScience/1.0 (edgar.soberonmunoz@colorado.edu)` with pauses between requests.
- No seller/personal data—only card attributes and market prices.
- Sealed products were excluded during cleaning.

### Cleaned tables

| File | What it is |
|------|------------|
| [`data/processed/cards_clean_pokewallet_modern.csv`](data/processed/cards_clean_pokewallet_modern.csv) | **1,751** cards, **11** English main sets (~6 years → Delta Reign). Collected 2026-11-30 (UTC). |
| [`data/processed/cards_clean_pokewallet.csv`](data/processed/cards_clean_pokewallet.csv) | **568** vintage-heavy cards, **5** sets (Base Set, Base Set 2, Shadowless, Fossil, SM Base). Collected 2026-11-16 (UTC). |
| [`data/processed/top5_by_set_comparison.csv`](data/processed/top5_by_set_comparison.csv) | Top 5 priced cards per set across both cohorts (80 rows). |

Raw JSON: `data/raw_pokewallet/`, `data/raw_pokewallet_modern/`. Samples: `data/sample/`. Column meanings: [`data/data_dictionary.md`](data/data_dictionary.md).

**Modern sets (11):** Chilling Reign, Fusion Strike, Silver Tempest, Crown Zenith, Scarlet & Violet Base, Obsidian Flames, Paradox Rift, Surging Sparks, Destined Rivals, Pitch Black, Delta Reign.

## How to set up and run

```bash
git clone https://github.com/esobe12/Pokemon-Rarity.git
cd Pokemon-Rarity
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**Analyze without calling the API** (recommended for graders)—cleaned CSVs are already in `data/processed/`:

```bash
jupyter notebook "Comparison Top 5.ipynb"
# also: jupyter notebook Comparison.ipynb
```

**Re-collect from PokéWallet** (optional; needs a key and respects rate limits):

```bash
cp .env.example .env
# edit .env and set PokeEDU_KEY=pk_live_...
jupyter notebook analysis.ipynb
# or: jupyter notebook analysis_modern_sets.ipynb
```

## Findings (summary)

### Modern sets (n = 1,751)

| Rarity bucket | n | Median USD |
|---------------|---|------------|
| Common | 626 | 0.25 |
| Uncommon | 439 | 0.27 |
| Rare | 254 | 0.33 |
| Ultra+ | 303 | 1.34 |
| Secret/Special | 124 | 7.78 |

Age-band medians stay near $0.27–$0.37. Spearman age vs price ≈ **0.22** (weak). Figure: [`figures/rarity_age_vs_price_modern.png`](figures/rarity_age_vs_price_modern.png).

### Top 5 per set (vintage vs modern)

| Cohort | n | Median USD | Spearman age vs price |
|--------|---|------------|------------------------|
| Vintage | 25 | 208.87 | −0.03 |
| Modern | 55 | 26.88 | 0.12 |

Vintage chase cards are mostly labeled **Rare**; modern chase cards are mostly **Secret/Special** / **Ultra+**. Figures: [`figures/top5_age_vs_price.png`](figures/top5_age_vs_price.png), [`figures/top5_rarity_mix.png`](figures/top5_rarity_mix.png).

Full write-up: [`report.md`](report.md).

## AI use disclosure

Cursor (AI-assisted coding) helped with collection/cleaning code, debugging, repository assembly, and drafting the report from notebook results. Analyses and wording were reviewed before submission. API keys were not committed.
