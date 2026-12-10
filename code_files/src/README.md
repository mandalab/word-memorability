# src/

Analysis notebooks. All of them read the tables in `../consolidated_data/` and should be run from inside this folder (paths are relative).

## Files

| Notebook | What it does | Paper results |
|---|---|---|
| `main.ipynb` | H1 (cross-language memorability correlation) and H2 (semantic-network features vs memorability) | Section 3.1, Tables 2–4, Tables S2, S3, S7–S10, Figure S1 |
| `loanword_subsample_analysis.ipynb` | Cross-language correlations for the 25 loanwords, compared with 1,000 size-matched draws of non-loanword pairs | Table 5 |
| `variance_compression_test.ipynb` | Wilcoxon signed-rank test of mean memorability, Fligner–Killeen / Levene tests and bootstrap SD ratio for spread | Section 3.1 (intrusion-error paragraph on distributions) |
| `free_association_spearman.ipynb` | Network features on the directed USF and SWOW free-association graphs and their Spearman correlations with English memorability | Tables S5–S6 |
| `model_comparison.ipynb` | OLS models of English memorability from embedding vs USF vs SWOW network features; Vuong, Steiger and nested F-tests; per-feature unique variance | Table 6 |
| `regression_analysis.ipynb` | Joint OLS model per language (all network features plus frequency), with semipartial R² and cross-validation | Supplementary analysis, not reported in the main text |
| `eng_vs_hindi_glove.ipynb` | Per-language OLS models of structural features on the 1-1 translation set, and cross-language transfer | Supplementary analysis, not reported in the main text |

Note: despite its filename, `eng_vs_hindi_glove.ipynb` uses the GloVe-Wikipedia network for English and the FastText-Common-Crawl network for Hindi, the same networks as the rest of the analysis.

## `main.ipynb`

Reads `eng_all_data.pkl`, `hindi_all_data.pkl` and `translations.csv` (see [`../consolidated_data/README.md`](../consolidated_data/README.md)).

### Hypothesis 1: cross-language correlation

Spearman correlation between English and Hindi memorability under six ways of handling words with more than one translation:

| Scenario | Anchor | Handling | N |
|---|---|---|---|
| 1 | Hindi | Average English scores when a Hindi word has two English translations (main analysis) | 221 |
| 2 | Hindi | Drop Hindi words with more than one English translation | 219 |
| 3 | English | Average Hindi scores when an English word has two Hindi translations | 214 |
| 4 | English | Drop English words with more than one Hindi translation | 205 |
| 5 | English | As Scenario 3, excluding English words with a loanword translation | 189 |
| 6 | Hindi | Only the 25 loanwords | 25 |

Each scenario also reports cross-language correlations of the network features (Scenario 1 gives Table 4). The section ends with descriptive statistics, the ceiling check (memorability ≥ 0.95) and the paired *t*-test with Cohen's *d*.

### Hypothesis 2: network features and memorability

For each language, Spearman correlations between observed memorability and seven features (Predicted Memorability (All), Predicted Memorability (Random), degree, PageRank, average path length, local clustering, word frequency), with Benjamini–Hochberg FDR correction within language. The tables are rendered as figures.

This is followed by:

- **Multicollinearity diagnostics:** VIFs and Pearson / Spearman correlations of each feature with word frequency (Tables S8–S9).
- **Partial correlations** controlling for word frequency (Pearson, with Fisher-z 95% CIs): English in Table 3, Hindi in Table S10.
- **Correlation matrices** of all features for each language (Figure S1). These cells also save `corr_eng.*` and `corr_hindi.*` image files in this folder.

## Notes

- `itables` is used only to display DataFrames interactively; the cell that imports it can be removed if the package is not installed.
- Cells in `main.ipynb` depend on the helper cell that builds `english_to_hindi` / `hindi_to_english`, so run the notebook from the top.
- In `free_association_spearman.ipynb`, the paper reports the unweighted PageRank row (`PageRank (unweighted)`), and the FDR values in Tables S5–S6 are computed over the six features shown in those tables.
