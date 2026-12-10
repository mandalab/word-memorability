# Word Memorability: What generalizes across languages? — Data & Code

Data and analysis code for *"Word Memorability: What generalizes across languages?"* (Kumar, Xie, Bainbridge, & Sreekumar). The study compares target-word memorability in paired-associate cued recall for 214 English nouns (Xie et al., 2020) and their 221 Hindi translations, collected from native Hindi speakers, and relates memorability to the structure of semantic networks in each language.

## Study at a glance

- **Task.** Online cued-recall paired-associates task for native Hindi speakers. Each participant studied 6 word pairs per block, completed a 20-second arithmetic distractor, then was shown each cue and typed the target. Two blocks give **12 cued-recall trials per participant**. Responses were typed with a transliteration keyboard, with no time limit.
- **Stimuli.** 221 Hindi words, translated manually from 300 English nouns in Xie et al. (2020) and checked against Hindi WordNet. 205 English words have one Hindi translation, 9 have two, and 2 pairs of English words share a single Hindi translation, giving 221 Hindi words (see [`consolidated_data/translations.csv`](consolidated_data/translations.csv)).
- **Scoring.** Each response is compared with its target using the FuzzyWuzzy ratio (normalized Levenshtein similarity, 0–100). In `process_raw_data/main.ipynb` a response counts as correct when the ratio is at least `THRESHOLD = 50`. Memorability of a word = correct recalls / number of times the word was shown as a target.
- **Sample.** 1,679 submitted sessions → 1,102 with self-rated Hindi proficiency `average_rating ≥ 4` → **763 participants** after keeping sessions with at least 2 correct recalls out of 12.

## Directory layout

```
code_files/
├── README.md
├── raw_data/                       unprocessed experimental data
│   ├── raw_data.csv                1,679 participant sessions
│   └── words.csv                   221-word Hindi vocabulary
├── process_raw_data/               raw data → per-word Hindi memorability
│   ├── main.ipynb                  raw_data → processed_data/words_df.csv
│   └── memorability_calculation.ipynb   words_df → processed_data/hindi_memorability.csv
├── processed_data/                 outputs of process_raw_data/ (and one analysis table)
│   ├── words_df.csv                221 words × 763 participants recall matrix
│   ├── hindi_memorability.csv      221 words × memorability score
│   └── table7_loanword_subsample_matched.csv   written by src/loanword_subsample_analysis.ipynb
├── consolidated_data/              memorability merged with network features; FA graphs
│   ├── translations.csv            300 English ↔ Hindi mappings
│   ├── eng_all_data.pkl            300 English words + memorability + network features
│   ├── hindi_all_data.pkl          221 Hindi words + memorability + network features
│   ├── eng_free_association.pkl    USF free-association directed graph (networkx)
│   └── eng_free_association_swow.pkl   SWOW free-association directed graph (networkx)
└── src/                            analysis notebooks
    ├── main.ipynb                         H1 and H2 (main results)
    ├── loanword_subsample_analysis.ipynb  loanword vs size-matched non-loanword comparison
    ├── variance_compression_test.ipynb    mean and spread of English vs Hindi memorability
    ├── free_association_spearman.ipynb    correlations on USF / SWOW networks
    ├── model_comparison.ipynb             embedding vs free-association network models
    ├── regression_analysis.ipynb          joint OLS models per language (supplementary)
    └── eng_vs_hindi_glove.ipynb           per-language structural models on 1-1 translations (supplementary)
```

Each folder has its own README with column-level descriptions.

## Pipeline

```
raw_data/raw_data.csv + raw_data/words.csv
        │
        ▼  process_raw_data/main.ipynb  (proficiency filter, fuzzy scoring, recall matrix)
processed_data/words_df.csv
        │
        ▼  process_raw_data/memorability_calculation.ipynb
processed_data/hindi_memorability.csv
        │
        ▼  merged with semantic-network features (computed separately)
consolidated_data/{eng_all_data.pkl, hindi_all_data.pkl, translations.csv}
        │
        ▼  src/*.ipynb
```

The semantic-network features in `consolidated_data/*_all_data.pkl` (degree, PageRank, average path length, local clustering, predicted memorability, word frequency) were computed separately from the notebooks here: English on a GloVe-Wikipedia network (cosine threshold 0.5, 26,149 lemmas), Hindi on a FastText-Common-Crawl network (threshold 0.47, 26,696 lemmas). The pickle files are the inputs used by all analysis notebooks.

## Where each result comes from

| Paper result | Notebook |
|---|---|
| H1 cross-language correlation, translation-handling scenarios (Table S7), loanword subsets | `src/main.ipynb` (Scenarios 1–6) |
| Mean / SD of memorability, paired *t*-test, ceiling check | `src/main.ipynb` |
| Within-language Spearman correlations (Table 2, Tables S2–S3) | `src/main.ipynb` (rendered as table figures) |
| VIFs and frequency correlations (Tables S8–S9), partial correlations (Table 3, Table S10) | `src/main.ipynb` |
| Cross-language feature correlations (Table 4) | `src/main.ipynb` (Scenario 1 feature table) |
| Correlation matrices (Figure S1) | `src/main.ipynb` (last two cells) |
| Loanword size-matched comparison (Table 5) | `src/loanword_subsample_analysis.ipynb` |
| Wilcoxon signed-rank and Fligner–Killeen tests | `src/variance_compression_test.ipynb` |
| USF / SWOW correlations (Tables S5–S6) | `src/free_association_spearman.ipynb` |
| Network model comparison (Table 6, Vuong, Steiger, incremental F-tests) | `src/model_comparison.ipynb` |
| Hindi sample size and demographics | `process_raw_data/main.ipynb` |

## How to reproduce

Requirements: Python 3.9+ with `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `networkx`, `matplotlib`, `fuzzywuzzy` (optionally `python-Levenshtein` for speed) and `itables` (used only for interactive table display; the cell can be removed).

Run the notebooks from inside their own folders, since paths are relative:

```
cd process_raw_data
jupyter execute main.ipynb
jupyter execute memorability_calculation.ipynb

cd ../src
jupyter execute main.ipynb
# then any of the other notebooks in src/, in any order
```

## Data privacy

Participant identifiers are not included: columns of `processed_data/words_df.csv` are numbered `participant_1` … `participant_763`, and `raw_data/raw_data.csv` contains only session IDs, task responses, age, gender and proficiency ratings.
