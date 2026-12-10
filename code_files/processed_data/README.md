# processed_data/

Intermediate outputs of `process_raw_data/` (derivable from `raw_data/` by running those notebooks) and one analysis table written by `src/loanword_subsample_analysis.ipynb`.

## Files

| File | Shape | Description |
|---|---|---|
| `words_df.csv` | 221 × 765 | Per-trial recall matrix — output of `process_raw_data/main.ipynb` |
| `hindi_memorability.csv` | 221 × 2 | Per-word Hindi memorability scores — output of `process_raw_data/memorability_calculation.ipynb` |
| `table7_loanword_subsample_matched.csv` | 8 × 13 | Loanword vs size-matched non-loanword cross-language correlations (paper Table 5) — output of `src/loanword_subsample_analysis.ipynb` |

## `words_df.csv` — schema

| Column | Description |
|---|---|
| `word` | Hindi target word (one of 221) |
| `participant_1` … `participant_763` | Per-(word, participant) recall outcome: `1` = recalled correctly (FuzzyWuzzy ratio ≥ 50), `0` = presented but not recalled, blank = not presented to this participant |
| `response_sum` | Row sum of `1`s across participants — i.e., number of participants who recalled the word correctly. This is the numerator of the memorability score. |

Participant columns are numbered in the order participants first appear in `raw_data.csv` after the proficiency filter; the mapping from `participant_N` back to `_id` is not saved, so these files contain no participant identifiers.

Each row has between 40 and 45 non-blank cells: every word was presented as a target to at least 40 of the 763 participants.

## `hindi_memorability.csv` — schema

| Column | Description |
|---|---|
| `word` | Hindi target word |
| `memorability` | `response_sum / number_of_presentations` for that word; the fraction of presentations on which the word was correctly recalled |

This is the canonical Hindi memorability table used downstream. Aggregate statistics:

- **Mean memorability:** 0.789
- **SD:** 0.098
- **N:** 221

This per-word memorability score is also stored as the `mem_score` column of [`../consolidated_data/hindi_all_data.pkl`](../consolidated_data/hindi_all_data.pkl), alongside the semantic-network features used in the H2 analyses.

## `table7_loanword_subsample_matched.csv` — schema

One row per quantity (memorability and each network feature). Columns: number of loanword pairs (`n_loanword`), loanword Spearman ρ (`rho_loanword`), size of the non-loanword pool, number of draws, mean / SD / 2.5th and 97.5th percentiles of ρ across size-matched non-loanword draws, mean ρ of the first 10 draws, full-sample ρ and N, and `p_null_ge_loan` (proportion of draws with ρ ≥ the loanword ρ; p_emp in the paper).
