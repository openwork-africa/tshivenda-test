# Tshivenḓa Test

300 sentences for testing English to Tshivenḓa translation. Use them to compare models.

![English to Tshivenḓa, full meaning kept](chart.png)

| Text | Vernac | VendaLM |
|---|---:|---:|
| Everyday English | 82.0% | 69.4% |
| Story Dialogue | 67.0% | 32.4% |
| Published Text | 62.5% | 30.0% |

## Files

| File | Contents |
|---|---|
| `everyday.txt` | 100 everyday English sentences |
| `story.txt` | 100 lines of story dialogue |
| `published.tsv` | 100 published sentences with a human Tshivenḓa translation |

## Scoring

A translation passes only if a Tshivenḓa reader would get the full meaning: who did what, objects, numbers, negation, place and time. One wrong or missing content word fails it. The score is the share that pass.

Vernac's translations were graded blind by two AI graders, and the table shows their average. To check the graders, 50 human translations and 15 translations with planted mistakes were mixed in. The graders failed all 15 planted mistakes, and passed 66% of the human translations.

## Limits

- VendaLM's scores are those [published by its author](https://x.com/ShudufhadzoRSA/status/2138130963049660832) on its own test sentences. Until both models are run on these sentences, this is a friendly comparison, not a ranking.
- The graders were AI, not native speakers.
- The everyday and story sentences were written by AI for this test.

## Add Your Model

Translate the three files, grade the translations the same way, and open a pull request with your scores. Grades from Tshivenḓa speakers are especially welcome.

## Credits

- **Published sentences:** South African government text from Gov-ZA, Vuk'uzenzele and Autshumato (CC BY 4.0), and Google's SMOL (CC BY 4.0).
- **Everyday and story sentences:** CC BY 4.0, from OpenWork.
