# process_raw_data/

Notebooks that turn raw participant sessions into per-word memorability scores.

## Files

| File | Input | Output |
|---|---|---|
| `main.ipynb` | `../raw_data/raw_data.csv`, `../raw_data/words.csv` | `../processed_data/words_df.csv` |
| `memorability_calculation.ipynb` | `../processed_data/words_df.csv` | `../processed_data/hindi_memorability.csv` |

Run in that order.

## `main.ipynb` — what it does

1. **Load** `raw_data.csv` (1,679 sessions) and `words.csv` (221-word vocabulary).
2. **Proficiency filter.** Keep rows with `average_rating >= 4` ⇒ 1,102 sessions.
3. **Parse.** Each row's `target_words` and `responses` column is a stringified list of the form `"['w1,w2,...']"`. The notebook recovers the per-trial words with `row['target_words'][2:-2].split(',')`. The first response (`responses[0]`) is treated as a practice/greeting word and `responses[i+1]` is matched against `targets[i]`.
4. **Fuzzy score recall.** For each trial, the response is matched against the target using `fuzzywuzzy.fuzz.ratio` (a normalized Levenshtein-based string similarity, 0–100). A response is **correct iff ratio ≥ 50** (`THRESHOLD = 50` constant). This tolerates typos, transliteration variants, and diacritic substitutions.
5. **Per-participant quality filter.** A session is kept only if it has `pc >= 2` correct recalls (out of 12 trials). Sessions that fail this filter are dropped silently. This yields the analysis-grade sample of **763 participants**.
6. **Build the wide recall matrix** `words_df`:
   - One row per word in the 221-word vocabulary.
   - One column per kept participant, named `participant_1` … `participant_763` in the order participants are first encountered while iterating `data.iterrows()`.
   - Cell values: `1` (recalled correctly), `0` (presented but not recalled correctly), `NaN` (word was not presented to that participant).
7. **Side outputs** computed inline but not saved:
   - `filtered_df` — the 763 kept participant rows of `raw_data.csv` with an extra `pc` column.
   - `all_counts[word]`, `correct_counts[word]` — per-word presentation and correct-recall totals.
   - `participant_count` — list of per-session correct-recall counts (for the "average words remembered" descriptive stat).
8. **Demographic descriptives** (cells 14–19).
   - `gender` is normalized via regex to `male` / `female` / `other` (the raw column has variants like `Mele `, `Mail`, `Female `).
   - Mean age and its SEM are printed (cell 18), followed by the mean number of correct recalls per participant (cell 19).
9. **Final aggregation** (cell 20):
   - `response_sum` per word = total `1`s across participants.
10. **Save** `processed_data/words_df.csv`.

## `memorability_calculation.ipynb` — what it does

Loads `words_df.csv`, computes for each word:

```python
total = participant_cols.count(axis=1)          # # of participants shown this word
memorability = response_sum / total             # fraction who recalled it correctly
```

Then saves `word, memorability` as `processed_data/hindi_memorability.csv`. This is the per-word Hindi memorability score used downstream (as `mem_score` in `consolidated_data/hindi_all_data.pkl`); it follows the same definition Xie et al. (2020) used for the English scores.
