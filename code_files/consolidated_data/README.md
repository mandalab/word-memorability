# consolidated_data/

Merged tables that combine memorability scores with semantic-network features and English↔Hindi translation links, plus the two English free-association graphs. These are the inputs to the notebooks in `src/`.

## Files

| File | Shape | Description |
|---|---|---|
| `translations.csv` | 300 rows | English → Hindi word mapping for all 300 stimuli in the Xie et al. (2020) stimulus pool |
| `eng_all_data.pkl` | 300 rows | English words with observed memorability + semantic-network features |
| `hindi_all_data.pkl` | 221 rows | Hindi words with observed memorability + semantic-network features |
| `eng_free_association.pkl` | 5,000 nodes, 62,652 edges | USF Free Association Norms (Nelson et al., 2004) as a directed `networkx.DiGraph`; edge A → B means B was produced as an associate of cue A. Edge attributes are the USF norm fields (e.g. `fsg`, forward strength) |
| `eng_free_association_swow.pkl` | 18,137 nodes, 149,134 edges | Small World of Words English norms (De Deyne et al., 2019) as a directed `networkx.DiGraph`; edge attributes `count` (total responses) and `r1_count`, `r2_count`, `r3_count` |

All `.pkl` files are Python pickles; load them with `pd.read_pickle`. The free-association graphs are used by `src/free_association_spearman.ipynb` and `src/model_comparison.ipynb`.

## `translations.csv` — schema

| Column | Description |
|---|---|
| `english` | English word (uppercase, e.g. `APE`) |
| `hindi_list` | Hindi translations as a `; `-separated string. `NaN` if no qualifying Hindi translation exists (these English words were excluded from the Hindi study). |
| `num_translations` | 0, 1, or 2 — number of Hindi translations retained for this English word |

Composition of the 300 rows:

| `num_translations` | Count | Meaning |
|---|---|---|
| 0 | 86 | English word excluded (no everyday Hindi equivalent — e.g. *boot, blush, cape, cube*) |
| 1 | 205 | One-to-one English ↔ Hindi mapping |
| 2 | 9 | English word with two qualifying Hindi translations (e.g. `BAG` → `थैला`, `बैग`) |

Additionally, 2 of the 205 one-to-one English words map to the same Hindi word (the paper's "shared translations" category, e.g. `BLOOM` and `SPRING` → `बहार`). The net Hindi vocabulary size is therefore `205 − 2 + 9 × 2 = 221`, matching [`../raw_data/words.csv`](../raw_data/words.csv).

## `eng_all_data.pkl` — schema

| Column | Description |
|---|---|
| `word` | English word |
| `AMT_memobserved` | Observed memorability from the Xie et al. (2020) AMT sample. Mean 0.583, SD 0.112 across 300 words. |
| `Model_all_cue` | Xie et al.'s *Predicted Memorability (All)* original value |
| `Model_actual_cue` | Xie et al.'s *Predicted Memorability (Actual)* — uses only the cues with which a target was actually paired during the experiment |
| `memorability_ours` | *Predicted Memorability (Random)* — global-matching prediction using 500 cues randomly sampled from the broader semantic network (~26,000 lemmas) |
| `memorability_all_cues` | *Predicted Memorability (All)* — global-matching prediction using all other words in the stimulus pool as cues |
| `degree` | Node degree in the English semantic network (number of neighbours with cosine similarity above the 0.5 cutoff) |
| `pagerank` | PageRank centrality |
| `avg_path_length` | Mean shortest-path distance to all other nodes in the network |
| `local_clustering` | Local clustering coefficient |
| `frequency` | Word frequency from the Google Web Trillion Word Corpus |

Network features are computed on a network of 26,149 English lemmas built from **GloVe-Wikipedia** embeddings (cosine-similarity slicing cutoff = 0.5). The 300 stimulus words form the analysis subset of that larger network.

## `hindi_all_data.pkl` — schema

| Column | Description |
|---|---|
| `word` | Hindi word |
| `mem_score` | Observed Hindi memorability (== the `memorability` column of [`../processed_data/hindi_memorability.csv`](../processed_data/hindi_memorability.csv)). Mean 0.789, SD 0.098, N = 221. |
| `memorability_all_cues` | *Predicted Memorability (All)* for Hindi (uses all other Hindi stimulus words as cues) |
| `memorability_ours` | *Predicted Memorability (Random)* for Hindi (uses 500 random cues from the broader Hindi semantic network) |
| `degree` | Node degree in the Hindi semantic network |
| `pagerank` | PageRank centrality |
| `avg_path_length` | Mean shortest-path distance to all other nodes |
| `local_clustering` | Local clustering coefficient |
| `frequency` | Word frequency from Verma et al. (2021); `NaN` for words not in that corpus (most affects loanwords) |

Network features are computed on a network of 26,696 Hindi lemmas built from **FastText Common Crawl** embeddings, with a slightly lower slicing cutoff of **0.47** (down from 0.5 used for English). 
