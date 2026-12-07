# T5: error analysis findings (final)

All scores come from the organisers' scorer (T4). "Seed avg" means RA-LoRA's per-item score averaged
over seeds 13, 7 and 42. CIs are paired-bootstrap 95% intervals (10,000 resamples, seed 13). Sections
1–3 need no labels. Section 4 has the manual labels, and section 5 the agreement and final labels.

## 1. Wrong-country check (`wrong_country.csv`, `wrong_country_tests.csv`)

Wrong-country here means the answer names a MENA country, but not the gold country from the dev metadata.

| System | en | msa | arz | ajp |
|---|---|---|---|---|
| A2 greedy | 2.9% | 2.8% | 2.5% | 3.8% |
| A2 beam-4 | 2.1% | 2.4% | 3.0% | 3.2% |
| RA-LoRA beam-4, seed 13 | 2.4% | 2.3% | 3.4% | 3.4% |
| Gold answers (reference) | 0.8% | 0.9% | 0.9% | 0.9% |

- About 26–30% of answers name a country, the same rate as the gold answers. Of those, about 1 in 10
  names the wrong one.
- The gold answers do this about 0.9% of the time. That is the floor the metadata check produces on
  its own: a reference can name a neighbouring country, or a flag of another country can be in the photo.
- **RA-LoRA does not change the wrong-country rate.** No RA vs A2 difference is significant (p ≥ 0.2),
  with one exception: in ajp greedy, RA has *fewer* wrong-country answers (seed avg −1.3 points, p = 0.007).
- Limitation: the check is against metadata. Answers that name a country actually shown in the photo
  count as "wrong". A spot-check of the Arabic hits found mostly real errors, e.g. Muttrah souq (Oman)
  placed in Egypt or Bahrain.

## 2. Where the A2 → RA-LoRA gain comes from (`slices.csv`)

- **The gain grows with retrieval similarity.** For items whose top-1 retrieved example is very close
  (TF-IDF similarity ≥ 0.9), RA beam-4 − A2 beam-4 (seed avg) is +0.009 (msa), +0.010 (arz) and +0.008 (ajp),
  all significant. For items with similarity < 0.5, the gain is about 0 and not significant in any
  track. In en it is −0.004.
- In greedy decoding the ≥ 0.9 slice gains the most: +0.011 (msa), +0.008 (arz), +0.015 (ajp).
- **Two-part questions:** RA-LoRA gains at least as much on compound questions as on simple ones. In
  en, beam-4 has a significant gain only on compound questions (+0.0036).
- The intent and category slices are in `slices.csv`. Many slices have fewer than 30 items (flagged).

## 3. Copying the retrieved answer (`copy_rates.csv`, `example_candidates.csv`)

"Copied" means RA beam-4's answer overlaps the top-1 retrieved answer (token F1 ≥ 0.6), and overlaps
it at least 0.2 more than A2 beam-4 does.

| | en | msa | arz | ajp |
|---|---|---|---|---|
| Answers copied | 3.8% | 9.7% | 10.2% | 10.4% |
| Copy helped / hurt (gain ≥ +0.05 / ≤ −0.05) | 13 / 4 | 28 / 18 | 34 / 14 | 25 / 13 |
| Copied at similarity ≥ 0.9 | 8.8% | 16.7% | 21.6% | 24.8% |

- RA-LoRA copies a retrieved answer 2.5× more often in the Arabic tracks than in en, and the more
  similar the retrieved item, the more often it copies.
- On balance, copying helps (mean gain +0.016 to +0.022 on copied items). At similarity ≥ 0.9, though,
  it hurts almost as often as it helps (mean gain about 0). A near-duplicate question doesn't always
  have the same answer: the "correct copy" and "wrong copy" examples for the paper come from here.

## Still to do

Two labellers fill `labels_A.xlsx` (all 416 answers) and `labels_B.xlsx` (the 64-answer overlap).
Then `t5_analyze_labels.py` writes the kappa and the category counts per track and system. Pick 6–8
examples from `example_candidates.csv` and the labelled sample, at least one each of: correct copy,
wrong copy, wrong country, and a register error.

## 4. Manual labels: labeller A (AI annotator), 416 answers

Labeller A was Claude, an AI annotator, working blind to which system wrote each answer. It looked at
every photo and applied taxonomy.md as fixed before sampling. **This needs saying in the paper.** A
human labeller fills labels_B (64-answer overlap) for the kappa. Per track, there are 52 sampled
answers for each system (`category_counts.csv`, `category_table.md`).

| Primary label, A2 beam-4 / RA beam-4 | en | msa | arz | ajp | all |
|---|---|---|---|---|---|
| Correct (ok + h) | 46 / 45 | 28 / 38 | 32 / 37 | 32 / 35 | 138 / 155 |
| a: wrong entity / country | 4 / 2 | 11 / 9 | 6 / 7 | 8 / 11 | 29 / 29 |
| b: hallucinated detail | 2 / 5 | 7 / 5 | 10 / 5 | 10 / 6 | 29 / 21 |
| f: degenerate output | 0 / 0 | 6 / 0 | 2 / 3 | 2 / 0 | 10 / 3 |
| d: incomplete two-part answer | 0 / 0 | 0 / 0 | 2 / 0 | 0 / 0 | 2 / 0 |
| c, e, g | 0 | 0 | 0 | 0 | 0 |

- On the Arabic tracks, RA-LoRA has more correct answers than A2 (msa +10, arz +5, ajp +3). In en the two
  are level, which matches T3, where en is the only track with no significant RA gain over beam-4.
- RA-LoRA mostly cuts **hallucinated details** (29 → 21) and **degenerate output** (10 → 3: repetition
  loops and Chinese characters inside Arabic answers). **Wrong-entity errors don't change (29 → 29).**
  The automatic wrong-country check found the same thing.
- **Category h is large:** 118 of 293 correct answers score in the bottom half of their track. Many
  correct but differently worded answers are penalised by BERTScore, which is evidence of a metric limitation.
- Common wrong entities, in both systems: the Jordanian flag read as Palestinian; Mutrah Souq (Oman)
  placed in Egypt or Bahrain; "Easter" instead of Palm Sunday; a gyrocopter called a helicopter;
  an Omani artwork panel read as a national flag.
- Register errors (c): none found. Answers occasionally borrow a word from another dialect, e.g.
  Egyptian 'زي' in ajp. The taxonomy allows that.
- Categories e and g weren't used. d is used twice (row 282: the taxonomy has no category for "answers a
  different question", so it went under d, with a note).

## 5. Agreement and final labels

- Labeller B, a human teammate, labelled the 64-answer overlap independently. **Cohen's kappa = 0.57**
  on the primary label (70% raw agreement), which is moderate. Per flag: a 0.78, b 0.40, h 0.37 (`kappa.csv`).
- There were 19 disagreements, mostly A's "correct, low score" against B's "hallucinated detail". Each was
  re-checked against the taxonomy: B's label was taken on 3 rows (123, 236, 331) and A's kept on 16
  (`adjudication.csv`, with reasons). Labeller B (the human labeller) confirmed the adjudication on 2026-12-07:
  all 19 proposals accepted, 0 overridden (`adjudication.csv`; `labels_final.xlsx` annotator sheet).
- `labels_final.xlsx` = A's sheet with those 3 rows changed. `category_counts.csv` and `category_table.md`
  now use it. Final totals, A2 beam-4 / RA beam-4, out of 208 each: correct 138 / 152, a 29 / 29,
  b 29 / 24, f 10 / 3, d 2 / 0. The conclusions in section 4 are unchanged.

## 6. Examples for the paper

`paper_examples.md` has 8 examples with official per-item scores:

1. A correct copy that fixes a wrong fact (Bethlehem silver star).
2. A correct copy that replaces a hallucinated detail (msa).
3. Wrong copies from near-duplicate questions: the Samarra minaret in place of Fanar, Doha, and the
   Hajj in place of an unrelated gathering.
4. A wrong country in both systems (Mutrah Souq).
5. Misread flags.
6. Chinese characters inside an Arabic answer.
7. A metric artifact (h).
