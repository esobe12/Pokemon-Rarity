# Report: Pokémon Card Rarity, Age, and Market Value

**Edgar Soberon** · INFO 4617 Final Project  
**Repository:** [https://github.com/esobe12/Pokemon-Rarity](https://github.com/esobe12/Pokemon-Rarity)

**Research question:** To what extent are Pokémon card rarity and age associated with their current market value?

## Abstract

This project studies how printed rarity and calendar age relate to current retail market prices for English Pokémon Trading Card Game (TCG) cards. Using polite requests to the PokéWallet API (TCGPlayer-linked market prices), I built cleaned one-time snapshots of (1) a vintage-heavy pull centered on early Wizards of the Coast sets and (2) a modern window of eleven English main expansions from about six years ago through Delta Reign. Across 1,751 modern cards, median prices rise sharply from Common/Uncommon/Rare into Ultra+ and Secret/Special buckets, while Spearman correlation between set age and price is only weakly positive (about 0.22). A chase-card comparison that keeps the five highest-priced cards in each set shows that vintage tops sell for much more than modern tops in absolute dollars, but within each cohort age still does not strongly predict price. Vintage chase cards are mostly labeled Rare (holo-era language); modern chase cards are mostly Secret/Special and Ultra+. Overall, the evidence supports the proposal expectation: rarity (and era-specific rarity language and set composition) associates more clearly with present-day market value than age alone.

## Introduction

Pokémon cards sit at the intersection of hobby collecting, nostalgia, and online secondary markets. Headline sales of graded Charizard and modern special illustration rares can exceed many people’s expectations of what a piece of cardboard should cost, which invites a simple but testable question: when we look at ordinary catalog market prices rather than auction extremes, how much of the price pattern tracks printed rarity, and how much tracks how old the set is?

The research question for this project is: **To what extent are Pokémon card rarity and age associated with their current market value?** I explore whether cards from older sets have higher prices and whether rarity explains price differences compared with cards in newer sets. The question matters to collectors deciding what to keep or sell, to buyers comparing “chase” cards across eras, and more broadly as a small case study of how collectible markets assign value when scarcity labels and nostalgia both operate at once.

I expected rarer cards to sell for more than common cards in a current-price snapshot. I did **not** expect age alone to be the strongest predictor. Age is shared by every card in a set (one release date), so if set composition and rarity tiers differ across eras, a naïve age–price story can be misleading. The analyses below treat age as set-level time since release and rarity as both the API’s printed string and a coarse bucket used for tables and plots.

## Background and expectations

Printed rarity in the Pokémon TCG has changed language over time. Early Wizards of the Coast sets often used Common, Uncommon, and Rare (including holographic rares that collectors treat as chase cards). Contemporary Scarlet & Violet–era sets use a denser ladder that includes Double Rare, Ultra Rare, Illustration Rare, Special Illustration Rare, Secret Rare, and related labels. A fair comparison therefore needs both the raw rarity string and a collapsed “rarity bucket” so that “Holo Rare” in 1999 and “Special Illustration Rare” in 2024 can be discussed without pretending the print codes are identical.

Market value in this project means **current TCGPlayer market price** as reported through PokéWallet at collection time—not graded PSA/BGS auction results, not sealed-product boxes, and not a claim about how prices moved over decades. Graded million-dollar sales exist in both old and new eras; they are interesting context but are not the unit of analysis here. The snapshot design matches the proposal: one-time prices, not a longitudinal trading history.

## Data

### Source and ethics

Data come from the [PokéWallet API](https://pokewallet.io/api-docs) (`https://api.pokewallet.io`), authenticated with an API key stored locally as `PokeEDU_KEY` (never committed). Requests used the course-style User-Agent `WebDataScience/1.0 (edgar.soberonmunoz@colorado.edu)` and pauses between calls, with backoff on rate-limit responses. The free tier’s request budgets (on the order of 100 requests per hour and 1,000 per day) shaped how many sets could be pulled in a session.

I preferred an official API over scraping storefront HTML. Fields retained are card catalog attributes and market prices—no seller identities or personal information. Sealed products were dropped so that rows represent cards.

An earlier proposal draft listed Scrydex as a possible primary source. Cost and access made PokéWallet the practical primary path; that substitution is documented in the repository README and notebooks.

### Snapshots in the repository

Two PokéWallet cleaning pipelines sit under `data/`:

1. **Vintage-heavy snapshot (collected 2026-11-16 UTC).** Cleaned table: `data/processed/cards_clean_pokewallet.csv` (**568** cards, **5** sets). Sets include Base Set, Base Set 2, Base Set (Shadowless), Fossil, and SM Base Set. Most of this pull is WOTC-era product near ~27 years old, so it alone cannot fairly test “old versus new” age bands; it remains useful as a vintage reference and for chase-card comparisons.
2. **Modern window (collected 2026-11-30 UTC).** Cleaned table: `data/processed/cards_clean_pokewallet_modern.csv` (**1,751** cards, **11** English main expansions from about six years ago through **Delta Reign**). Sets include Chilling Reign, Fusion Strike, Silver Tempest, Crown Zenith, Scarlet & Violet Base, Obsidian Flames, Paradox Rift, Surging Sparks, Destined Rivals, Pitch Black, and Delta Reign.

Raw JSON responses, samples, and a data dictionary live under `data/raw_pokewallet/`, `data/raw_pokewallet_modern/`, `data/sample/`, and `data/data_dictionary.md`. A small earlier TCGdex pull also remains for transparency but is not the basis of the final findings.

### Cleaning rules

The data cleaning process excluded graded cards, sealed products, and invalid records. Each card was required to have a valid identifier, name, set, rarity, release date, and positive TCGPlayer `market_price`. When multiple finish variants were available, the highest positive market price was selected.

Additional variables were created for the analysis, including `age_years` (years since the set's release), `rarity_bucket` (Common, Uncommon, Rare, Ultra+, Secret/Special, and Other), and `era` (age-based categories for modern cards). Both the raw and cleaned datasets are available in the repository's [`data` directory](https://github.com/esobe12/Pokemon-Rarity/tree/main/data).

To address ethical considerations, this study relied exclusively on publicly available card catalog and market pricing information. No personal buyer or seller information was collected. API credentials were kept private, and requests were spaced out to minimize unnecessary strain on the service.

## Methods

Collection used `GET /sets` to list expansions, then filtered to English main sets in the target windows and paged `GET /search?q=<set_code>` for card rows with prices. Scripts and notebooks encode polite pauses and status checks (`collect.py` / `clean.py` for the earlier TCGdex path; PokéWallet workflows in `analysis.ipynb`, `PokeData-1.ipynb`, and `analysis_modern_sets.ipynb`).

To compare different rarity systems, I grouped labels into Common, Uncommon, Rare, Ultra+, Secret/Special, and Other. I calculated median prices rather than relying on means because a small number of unusually expensive cards can distort averages. I also grouped modern cards into age bands and compared their median prices.

Spearman rank correlation was used to measure the direction and strength of the monotonic association between age and price. A coefficient near zero indicates little rank association, while positive values indicate that older cards tend to rank higher in price. Scatterplots use base-10 logarithmic prices to make both inexpensive and expensive cards visible. For example, a log price of 2 corresponds to $100 and a log price of 3 corresponds to $1,000.

Finally, I selected the five highest-priced cards from each set, producing a subset of 80 cards. This allowed me to examine chase cards separately from the broader market. The analysis is documented in [`analysis_modern_sets.ipynb`](analysis_modern_sets.ipynb), [`Comparison.ipynb`](Comparison.ipynb), and [`Comparison Top 5.ipynb`](Comparison%20Top%205.ipynb).

Dependency list: `requirements.txt`. Setup uses a local `.env` copied from `.env.example`.

## Findings

### Modern sets: rarity steps up; age does not

In the modern cleaned table (n = 1,751), median current market prices by rarity bucket were approximately:

| Rarity bucket | n | Median market price (USD) |
|---------------|---|---------------------------|
| Common | 626 | 0.25 |
| Uncommon | 439 | 0.27 |
| Rare | 254 | 0.33 |
| Ultra+ | 303 | 1.34 |
| Secret/Special | 124 | 7.78 |

Common through Rare sit near pocket-change medians. Ultra+ jumps to about $1.34, and Secret/Special to about $7.78. That ladder matches the everyday experience of opening modern packs: most cards are cheap; a thin upper tier carries most of the “hit” value.

Age bands within the same modern window tell a flatter story. Medians by band were roughly $0.27 (under 1 year), $0.28 (1–3 years), $0.30 (3–5 years), and $0.36–$0.37 (5–6 years). Spearman correlation of age versus price was about **0.22**—a weak positive association, not a strong age premium.

![Figure 1. Modern sets: median price by rarity and age vs log price](figures/rarity_age_vs_price_modern.png)

**Figure 1.** For English main sets from the last ~6 years through Delta Reign, median current market price rises across rarity buckets, while age vs price is only weakly related.

Interpretation: within English main sets released in the last ~six years through Delta Reign, **rarity associates with current market value much more clearly than age**. That is consistent with the proposal’s prior expectation.

### Vintage snapshot as context

The 568-card vintage-heavy table is dominated by ~27-year-old WOTC-era sets plus SM Base Set. Median prices by bucket show a large Rare median (about $27.70) relative to Common/Uncommon (under $2), reflecting how early “Rare” holos function as chase cards in collector language. Spearman age versus price in this snapshot is essentially null (about −0.01), which is unsurprising when almost all cards share a narrow old age range. This pull alone cannot answer whether “older is more valuable” across eras; it mainly shows within-era rarity structure and supplies vintage rows for comparison notebooks.

![Figure 2. Vintage-heavy snapshot: rarity and age vs price](figures/rarity_age_vs_price.png)

**Figure 2.** Vintage-heavy PokéWallet snapshot: median price by rarity bucket and age vs log10 market price.

### Full-cohort vintage versus modern scatters

`Comparison.ipynb` overlays both cleaned tables in age-versus-log10-price space. Vintage points cluster near ~27 years; modern points span ~0–6 years. Because age is defined at set level, cards from the same set form vertical stacks: shared age, different prices. Higher rarity points tend to sit higher on the log-price axis. Trend lines within each cohort are nearly flat or only weakly positive. The visual message matches the tables: **era and rarity structure matter; years-since-release alone do not draw a steep slope inside each cohort**.

![Figure 3. Vintage vs modern age–price scatter](figures/compare_age_vs_price_old_new.png)

**Figure 3.** Combined age vs log10 current market price, colored by cohort (vintage vs modern).

![Figure 4. Within-cohort age–price panels](figures/compare_age_vs_price_panels.png)

**Figure 4.** Side-by-side cohort scatters with trend lines.

![Figure 5. Age vs price colored by rarity](figures/compare_age_vs_price_by_rarity.png)

**Figure 5.** Age vs log10 price with points colored by rarity bucket.

### Top five cards per set

To focus on chase cards rather than bulk commons, `Comparison Top 5.ipynb` retains the five highest-priced cards in each set (80 rows: 25 vintage + 55 modern).

| Cohort | n | Median price (USD) | Mean set age (years) | Spearman age vs price |
|--------|---|--------------------|----------------------|------------------------|
| Vintage | 25 | 208.87 | 27.5 | −0.03 |
| Modern | 55 | 26.88 | 3.0 | 0.12 |

Absolute medians differ by nearly an order of magnitude: vintage tops are far more expensive in this snapshot. Yet within each cohort, age–price rank correlation remains weak. The old-versus-new dollar gap should not be read as “each extra year adds value” inside the top-five slice; it reflects different eras, print runs, nostalgia demand, and which cards sit at the top of each set.

Rarity mix among those top-five cards sharpens the labeling story:

| Rarity bucket | Vintage % | Modern % |
|---------------|-----------|----------|
| Rare | 76.0 | 5.5 |
| Ultra+ | 12.0 | 38.2 |
| Secret/Special | 8.0 | 56.4 |
| Common | 4.0 | 0.0 |

Vintage chase cards are mostly **Rare** (including holo rares). Modern chase cards are mostly **Secret/Special** and **Ultra+**. Extreme examples in the table include Shadowless Charizard near $2,000+ and modern alternate-art secrets near $1,000—illustrative tails, not the medians.

![Figure 6. Top 5 cards per set: age vs price](figures/top5_age_vs_price.png)

**Figure 6.** Top five highest-priced cards in each set: age vs log10 market price by cohort.

![Figure 7. Rarity mix among top-5 cards](figures/top5_rarity_mix.png)

**Figure 7.** Rarity-bucket mix among top-five cards per set, vintage vs modern.

## Discussion

### What the results support

The findings support my original expectation that rarity is associated with market value and that age alone is insufficient to explain price differences. A modern card does not necessarily become valuable simply because it is older. Similarly, vintage cards can have very different values despite being released around the same time. For collectors and shop owners, rarity and release era provide useful context, but neither guarantees a particular price.

### Limitations

There are several limitations. First, the study uses market-price snapshots rather than historical price trajectories. It cannot determine whether individual cards appreciated or depreciated after release. Second, the selected sets do not cover every expansion, and the large age gap between the cohorts limits generalization to intermediate release periods. The vintage cohort also has a particularly narrow age range.

Third, card condition, character popularity, artwork, print quantities, actual pull rates, reprints, nostalgia, and consumer demand were not controlled. Rarity labels are not direct measurements of physical scarcity, and the same label can have different meanings across eras. Fourth, the two snapshots were collected on different dates, so short-term market movements may influence the comparison. TCGPlayer market prices should not be interpreted as guaranteed sale prices.

The analysis is descriptive. Comparing medians and rank correlations does not isolate the effects of age and rarity while holding other variables constant. Selecting the top five cards also introduces a deliberate selection toward expensive cards, so those findings should not be generalized to all cards.

### Future work

If I continued this project, I would collect historical prices for the same cards, include more expansions across intermediate years, and incorporate condition, character popularity, and supply information. A multivariable model could then help assess the separate associations of these factors with market price. I would also investigate whether particular Pokémon or artwork styles are associated with unusually high prices within the same rarity category.

## Conclusion

This project examined the relationship between Pokémon card rarity, age, and current market value using 2,319 records (568 vintage and 1,751 modern) across vintage and modern sets. The results show that modern rarity categories have substantial differences in median price, while the relationship between age and price within the modern sample is weak. Vintage chase cards have higher median prices than modern chase cards in the selected sets, but the within-cohort correlations do not support age as a strong standalone indicator of value.

Overall, rarity provides a clearer descriptive signal of modern card prices than age alone. Release era and changing rarity classifications are also important when interpreting vintage cards. The findings do not establish causation or predict future appreciation, but they offer a data-driven way for collectors and buyers to understand the limitations of judging a card's value solely by how old it is.

## How to reproduce

```bash
git clone https://github.com/esobe12/Pokemon-Rarity.git
cd Pokemon-Rarity
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # add PokeEDU_KEY if re-collecting from the API
jupyter notebook "Comparison Top 5.ipynb"
```

Cleaned CSVs under `data/processed/` are enough to re-run comparison and modern analysis notebooks without calling the API. Re-collection requires a PokéWallet key and polite rate-limited requests as in the notebooks.

## AI use disclosure

I used Cursor AI to assist with troubleshooting code and uploading files to this repository.

## References

- PokéWallet API documentation: [https://pokewallet.io/api-docs](https://pokewallet.io/api-docs)
- TCGPlayer market prices (via PokéWallet fields): vendor market-price values as returned at snapshot time
- Project repository: [https://github.com/esobe12/Pokemon-Rarity](https://github.com/esobe12/Pokemon-Rarity)
- Soberon, E. Project proposal: `proposal.md` and `Pokemon_Research.pdf` in this repository
- Course context: INFO 4617 Web Data Science / final project portfolio guidelines (repository README, proposal, runnable notebook with outputs, written report)
