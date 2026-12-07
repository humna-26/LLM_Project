# T3 / T4 / T5: how to run (owner: Humna)

Order: **Kaggle notebook (T4 + T3) → T5 scripts on your machine → labelling → T5 analysis.**

## 1. Kaggle: official rescoring (T4) and seed summary (T3), about 1–1.5 h

1. Kaggle → Datasets → New Dataset → upload `mmcqa-a3-t3t4-inputs.zip`. Name it `mmcqa-a3-t3t4-inputs`
   and keep it private. Kaggle unzips it.
2. Kaggle → New Notebook → File → Import → `assignment3/notebooks/07_t3t4_official_rescoring.ipynb` (GPU version).
3. Settings: GPU T4 (×1 is enough), **Internet ON**. Add Input: `mmcqa-a3-t3t4-inputs` and `mmcqa-a2-inputs`.
4. Run All. Cell 3 must print `VALIDATION PASSED`. If it stops there instead, the scorer does not
   reproduce A2's official table: don't use any number from the run.
5. Download `a3_t3t4_outputs.zip` from the Output tab. Its per-item scores are committed under
   `assignment3/results/official/per_item/` (A2's folder stays as it was). It also fills:
   - `assignment3/results/official/official_scores.csv` + `official_main_table.md` (**T4 deliverable**)
   - `assignment3/results/seeds/seed_summary.csv` + `seed_table.md` (**T3 deliverable**)
   - `assignment3/results/error_analysis/inputs/`: dev text, retrieved examples and the 52 sample photos (T5 inputs)

   Don't commit `assignment2/results.csv` from the zip over the A2 one. The A3 rows are in `official_scores.csv`.
   Status 2026-12-06: done. All 52 rows scored on GPU, validation exact (diff 0 on all 20 A2 numbers),
   0 rows moved > 0.001 from the local scorer.

## 2. T5 (CPU, from the repo root)

`--pred-root` must contain the dev prediction files, in the layout of the Kaggle bundle (`mmcqa-a3-t3t4-inputs/repo`).
`OFF=assignment3/results/official/per_item/dev`

```
python assignment3/scripts/t5_wrong_country.py --pred-root <bundle>/repo          # step 1 (already run once; rerun to add the gold row)
python assignment3/scripts/t5_slices.py --official-dir $OFF                          # step 5
python assignment3/scripts/t5_examples.py --pred-root <bundle>/repo --official-dir $OFF   # step 6 candidates
python assignment3/scripts/t5_make_sheets.py --pred-root <bundle>/repo --official-dir $OFF  # labelling sheets
```

`taxonomy.md` and `sample_ids.csv` are fixed: the taxonomy was written before the sample was drawn.
Do not redraw the sample.

## 3. Labelling

- Labeller A fills `labels_A.xlsx`: all 416 answers (52 ids × 4 tracks × 2 systems). Labeller B fills
  `labels_B.xlsx`: the 64-answer overlap. They work independently and use `inputs/images/<id>.jpg`.
- Neither labeller opens `label_key.csv` until both are done.
- Then run `python assignment3/scripts/t5_analyze_labels.py`. It writes the kappa and the category counts.
- After resolving disagreements, save A's sheet as `labels_final.xlsx` and run the script again.
