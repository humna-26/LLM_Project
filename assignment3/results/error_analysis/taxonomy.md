# T5 error taxonomy (fixed before sampling)

Written on 2026-12-05, before any item was sampled or looked at for T5. The categories are the eight
in the A3 team handoff; this file adds the definitions and decision rules the labellers apply. These
rules do not change after sampling. If a rule turns out to be unclear, the problem goes in the notes
column and in the paper's discussion. The rule itself is not edited.

## What is labelled

- **Unit:** one (track, id, system) answer. Systems: A2 LoRA beam-4 and RA-LoRA beam-4 (seed 13, the
  final system). Both are beam-4, so any difference between them comes from the retrieved examples.
- **Shown to the labeller:** the image file name, the question, the gold answer, and the answer being
  labelled. For Arabic tracks, the English question and gold for the same id are also shown, so
  content can be judged without full fluency in the dialect. The system name and the BERTScore are
  hidden while labelling. The two answers for an item appear in random order as "answer 1" and
  "answer 2".
- **Labels:** each answer gets one **primary** category, the one that most hurts it. It also gets a
  yes/no flag for **every** category that applies. The label **ok** (no error) is allowed.

## Categories

| Code | Category | Applies when | Does not apply when |
|---|---|---|---|
| a | Wrong entity / country | The answer names a country, city, landmark, dish, person, event or other entity that is different from the gold one and is not a reasonable synonym. | The entity is the same under another name or spelling, or is more general but still true (e.g. "the Gulf" for Qatar). |
| b | Hallucinated detail | The answer adds a specific factual claim (date, number, name, origin, custom) that the gold does not support and that is false or can't be checked from the image and question. | The extra detail is generic and harmless ("often used in celebrations"). |
| c | Wrong register | In msa, arz or ajp the answer is mostly in a different variety from the one the track asks for (e.g. MSA in arz, Egyptian in ajp, English in any Arabic track). In en, the answer is not in English. | Only one or two words are borrowed, which is normal in dialect writing. |
| d | Incomplete two-part answer | The question asks two things (two clauses, or "what … and why …") and the answer leaves one out. | The question asks one thing. |
| e | Length mismatch | The answer is less than half or more than twice as long as the gold (in words), **and** the length visibly costs content: it drops the gold's key point, or pads with generic text. | The length differs but the content matches. |
| f | Degenerate output | Repetition loops, cut-off text, junk characters, an empty answer, or text in the wrong script. | — |
| g | Reference / annotation problem | The gold itself is wrong, ambiguous, mistranslated, or answers a different question, so the answer can't be judged fairly against it. | The gold is just phrased differently. |
| h | Acceptable paraphrase, low score | The answer is correct and complete against the gold, but its BERTScore is in the bottom half of the track. This is a metric artifact. | The answer has any of a–f. |
| ok | No error | Correct and complete, and not in category h. | — |

## Decision rules

1. **Primary category, when several apply:** f > g > a > b > d > c > e > h. Degenerate output and a
   bad reference make the rest hard to judge. A wrong entity is the most serious content error.
2. **Category h** is the only one that uses the score. The label sheet shows the score after the
   content columns, in a column the labeller fills in last. A correct answer with a score below the
   track median is h. At or above the median it is ok.
3. **Category a vs b:** if the claim concerns *which* thing is shown or meant, it is a. If it is an
   added property of the right thing, it is b.
4. **Category c in en:** this is only for non-English text (rare). Style differences don't count.
5. **When unsure,** label what you are sure of. Write the doubt in `notes`. Don't guess at a.

## Agreement

Two labellers each label the same subset independently: at least 50 answers, drawn as a stratified
subset of the sample. Cohen's kappa is reported on the primary category and per category on the
yes/no flags. Disagreements are then resolved by discussion into a final label. Both the raw labels
and the final labels are kept.

## Automatic companion check (no labelling)

`t5_wrong_country.py` measures, over all 1,000 dev items per track and per system, the share of
answers that name any of the 18 MENA countries in the dataset. It also measures the share that name
a country but **not** the gold country from the dev metadata. Matching uses English names and
demonyms from A1 `textutils.COUNTRIES`. For Arabic, it uses a fixed list of MSA and dialect spellings
with the A1 normalisation. Ambiguous Arabic forms (عمان = Oman or Amman) count as either country.
