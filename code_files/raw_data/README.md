# raw_data/

Unprocessed data from the Hindi cued-recall memorability experiment.

## Files

| File | Rows | Description |
|---|---|---|
| `raw_data.csv` | 1,679 | One row per submitted participant session, with targets, typed responses, demographics and proficiency ratings |
| `words.csv` | 221 | Hindi vocabulary used as targets |

## `raw_data.csv` — schema

| Column | Type | Description |
|---|---|---|
| `_id` | string | Session ID (MongoDB ObjectId), unique per session |
| `target_words` | string | The 12 Hindi target words presented in that session, stored as `"['w1,w2,...,w12']"` (a one-element list whose element is a comma-joined string). Recover with `ast.literal_eval(s)[0].split(',')` or `s[2:-2].split(',')`. |
| `responses` | string | Typed responses in the same format. `responses[0]` is the word typed on a practice screen; `responses[i+1]` is the response for `target_words[i]`. An empty string means the box was left blank. |
| `age` | float | Self-reported age (missing for some sessions). |
| `gender` | string | Self-reported. Raw values are inconsistent (`Male`, `male`, `Mele `, `Mail`, etc.) and are normalized in `process_raw_data/main.ipynb` to `male` / `female` / `other`. |
| `readingSkills`, `writingSkills`, `listeningSkills`, `speakingSkills` | float | Self-rated Hindi proficiency on a 5-point scale (1 = none, 5 = fluent). |
| `average_rating` | float | Mean of the four skill ratings. |

### Recruitment

Participants were recruited through two channels:
- the **GMO Research** online panel (India) — most participants;
- **IIIT Hyderabad mailing lists** — 275 participants.

Data were collected between 10 October 2024 and 16 December 2024.

### Filters applied in `process_raw_data/main.ipynb`

```
1,679 sessions (raw submissions)
   ↓  average_rating ≥ 4
1,102 sessions
   ↓  at least 2 correct recalls out of 12
  763 sessions  → final sample
```

## `words.csv` — schema

| Column | Description |
|---|---|
| `word` | One Hindi word per row; 221 rows. Note that two entries carry a trailing space (`गड्ढा `, `ज़मीन `), matching how they appear in `target_words`. |

This is the vocabulary used by `process_raw_data/main.ipynb` to build the per-trial recall matrix.
