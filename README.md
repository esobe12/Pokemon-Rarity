# Pokémon Card Rarity, Age, and Market Value

**Edgar Soberon** · INFO 4617 Final Project

**Research question:** To what extent are Pokémon card rarity and age associated with their current market value? I explore whether cards from older sets have higher prices and whether rarity explains price differences compared with cards in newer sets. Using PokéWallet API snapshots of English cards with current TCGPlayer market prices, I clean tidy tables and compare median prices by rarity and release era, plus the age–price relationship. I expect rarer cards to sell for more than common cards, but I do not expect age alone to be the strongest predictor.

## Repository contents

| Path | Purpose |
|------|---------|
| [`proposal.md`](proposal.md) | Research proposal |
| [`Comparison Top 5.ipynb`](Comparison%20Top%205.ipynb) | Top-5-per-set vintage vs modern comparison |
| [`Comparison.ipynb`](Comparison.ipynb) | Full-cohort vintage vs modern scatters |
| [`analysis_modern_sets.ipynb`](analysis_modern_sets.ipynb) | Modern-sets analysis (last ~6 years → Delta Reign) |
| [`analysis.ipynb`](analysis.ipynb) | Earlier PokéWallet notebook |
| [`figures/top5_age_vs_price.png`](figures/top5_age_vs_price.png) | Top-5 cards: age vs log price |
| [`data/`](data/) | Raw snapshots, cleaned tables, samples, dictionary |
| [`report.md`](report.md) | Written report draft |
| [`requirements.txt`](requirements.txt) | Python dependencies |

## Data

**Source:** [PokéWallet API](https://pokewallet.io/api-docs) (`https://api.pokewallet.io`). Auth via `X-API-Key` / env var `PokeEDU_KEY`. User-Agent: `WebDataScience/1.0 (edgar.soberonmunoz@colorado.edu)` with pauses between requests.

### Modern window (primary for age comparison)

**Collected:** 2026-11-30 (UTC). English main expansions from ~**6 years ago through Delta Reign (`DLR`)**.

**Sets in the cleaned table (11):** Chilling Reign, Fusion Strike, Silver Tempest, Crown Zenith, Scarlet & Violet Base, Obsidian Flames, Paradox Rift, Surging Sparks, Destined Rivals, Pitch Black, Delta Reign.

**Counts:**
- **1,751** raw/cleaned card rows with positive TCGPlayer `market_price` in [`data/processed/cards_clean_pokewallet_modern.csv`](data/processed/cards_clean_pokewallet_modern.csv)
- Raw JSON under [`data/raw_pokewallet_modern/`](data/raw_pokewallet_modern/)
- Sample: [`data/sample/cards_clean_pokewallet_modern_sample.csv`](data/sample/cards_clean_pokewallet_modern_sample.csv)

### Earlier snapshots (still in repo)

- Vintage-heavy PokéWallet pull (2026-11-16): [`data/raw_pokewallet/`](data/raw_pokewallet/), [`data/processed/cards_clean_pokewallet.csv`](data/processed/cards_clean_pokewallet.csv)
- TCGdex pull: [`data/raw/`](data/raw/), [`data/processed/cards_clean.csv`](data/processed/cards_clean.csv)

API keys are **not** committed (`.env` gitignored). No seller/personal data—only card catalog and market prices.

## Methods

1. **Collect:** `GET /sets`, select English main sets in the target window (forced codes through `DLR`), then page `GET /search?q=<set_code>` for current TCGPlayer prices.
2. **Clean:** keep cards (drop sealed), require rarity + release date + positive `market_price`, derive `age_years`, bucket rarity and age bands.
3. **Analyze:** median price by rarity and by age band; Spearman age–price correlation; save figure.

```bash
cp .env.example .env   # PokeEDU_KEY=pk_live_...
pip install -r requirements.txt
jupyter notebook analysis_modern_sets.ipynb
```

## Findings

### Modern sets (≤6 years through Delta Reign) — n = 1,751

| Rarity bucket | n | Median market price (USD) |
|---------------|---|---------------------------|
| Common | 626 | 0.25 |
| Uncommon | 439 | 0.27 |
| Rare | 254 | 0.33 |
| Ultra+ | 303 | 1.34 |
| Secret/Special | 124 | 7.78 |

| Age band | n | Median market price (USD) |
|----------|---|---------------------------|
| under 1 year | 266 | 0.27 |
| 1–3 years | 261 | 0.28 |
| 3–5 years | 830 | 0.30 |
| 5–6 years | 394 | 0.37 |

- **Rarity:** Clear step-up in **current** median price from Common/Uncommon/Rare into Ultra+ and especially Secret/Special—supports rarity associating with market value.
- **Age:** Within this modern window, median prices by age band are similar (about $0.27–$0.37). Spearman correlation of age vs price is about **0.22** (weak positive)—age alone is not a strong predictor compared with rarity.
- **Interpretation:** With Surging Sparks, Pitch Black, Delta Reign, and other recent main sets included, the pattern matches the proposal expectation: **rarity matters more than age** for present-day market value.

**Figure:** [`figures/rarity_age_vs_price_modern.png`](figures/rarity_age_vs_price_modern.png)  
**Caption:** For English main sets from the last ~6 years through Delta Reign, median current market price rises across rarity buckets, while age vs price is only weakly related.

### Top 5 cards per set (vintage vs modern)

[`Comparison Top 5.ipynb`](Comparison%20Top%205.ipynb) keeps only the **5 highest `market_price_usd` cards in each set**, then compares cohorts on age, rarity, and price. Table: [`data/processed/top5_by_set_comparison.csv`](data/processed/top5_by_set_comparison.csv) (80 rows: 25 vintage + 55 modern).

| Cohort | n (top-5 cards) | Median price (USD) | Mean set age (years) | Spearman age vs price |
|--------|-----------------|--------------------|----------------------|------------------------|
| Vintage | 25 | 208.87 | 27.5 | −0.03 |
| Modern | 55 | 26.88 | 3.0 | 0.12 |

**Rarity mix among top-5 cards (%):**

| Rarity bucket | Vintage | Modern |
|---------------|---------|--------|
| Rare | 76.0 | 5.5 |
| Ultra+ | 12.0 | 38.2 |
| Secret/Special | 8.0 | 56.4 |
| Common | 4.0 | 0.0 |

- Vintage chase cards are mostly labeled **Rare** (WOTC-era holos); modern chase cards are mostly **Secret/Special** and **Ultra+**.
- Vintage top-5 medians are much higher (~$209 vs ~$27), but **within each cohort** age vs price stays weak—so the old-vs-new gap is more about era/set composition and rarity labeling than “years alone.”
- Highest in this slice: Shadowless Charizard (~$2,172), followed by other vintage holos and modern alt-art secrets (e.g. Gengar VMAX AA Secret ~$993).

Figures: [`figures/top5_scatter_by_rarity.png`](figures/top5_scatter_by_rarity.png), [`figures/top5_age_vs_price.png`](figures/top5_age_vs_price.png), [`figures/top5_rarity_mix.png`](figures/top5_rarity_mix.png).

### Full-cohort vintage vs modern scatters

[`Comparison.ipynb`](Comparison.ipynb) overlays both cleaned tables in age vs log10 current-price scatters.

- Vintage cards cluster near ~27 years; modern cards span ~0–6 years through Delta Reign.
- Within each set, points stack vertically (shared set age) while prices vary; higher-rarity points sit higher on the price axis.
- Trend lines within each cohort are nearly flat / weakly positive—again suggesting **rarity** (and set composition) matter more than age alone for current market value.

Figures: [`figures/compare_age_vs_price_old_new.png`](figures/compare_age_vs_price_old_new.png), [`figures/compare_age_vs_price_panels.png`](figures/compare_age_vs_price_panels.png), [`figures/compare_age_vs_price_by_rarity.png`](figures/compare_age_vs_price_by_rarity.png).

### Earlier vintage snapshot (context)

The 2026-11-16 pull was almost all 20+ year-old WOTC-era cards, so it could not compare old vs new eras. Kept in the repo for transparency; the modern window above is the better test of the age question.

## How to reproduce

```bash
pip install -r requirements.txt
jupyter notebook "Comparison Top 5.ipynb"
# or: jupyter notebook Comparison.ipynb
# or: jupyter notebook analysis_modern_sets.ipynb
```
