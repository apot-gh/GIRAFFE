# Codebook

All percentages are on a 0–100 scale and rounded to one decimal.

## image_norms.csv

One row per image (1,302 rows).

| Column | Description |
|---|---|
| `file` | Image file name; the image is in `images/[face_age]/` |
| `identity` | Identity code, the same as in GIRAF (Pot & Carstensen, 2025) |
| `gender` | Gender of the identity (`female`, `male`) |
| `face_age` | `young` (about 30 years), `middle` (about 50 years) or `older` (about 70 years) |
| `expression` | Intended expression: `anger`, `disgust`, `fear`, `happiness`, `neutral`, `sadness`, `surprise` |
| `fc_n` | Number of forced-choice ratings of the image |
| `fc_correct` | Number of those ratings that chose the intended expression |
| `fc_accuracy` | Forced-choice accuracy: `fc_correct` / `fc_n` × 100 |
| `fc_ci_lower`, `fc_ci_upper` | 95% Wilson confidence interval of `fc_accuracy` |
| `fc_modal_response` | Most frequent forced-choice response (ties resolved alphabetically) |
| `fl_n` | Number of free-label responses to the image |
| `fl_agreement` | Percentage of free labels coded into the intended expression's family |
| `fl_modal_family` | Most frequent coded free-label family; `other` = matching none of the seven families (ties resolved alphabetically) |
| `curated` | `TRUE` if the image belongs to the curated set for its expression; copies of these images are in `curated_sets/[expression]/` |

**Forced choice:** participants chose one of seven labels: happy, sad, angry, fear, disgust, surprise, neutral.

**Free labels:** participants answered "Which emotion does this face express?" in their own words. The responses were coded into the seven expression families with a keyword dictionary (described in the article's online resources).

## curated_sets_summary.csv

| Column | Description |
|---|---|
| `expression` | Expression |
| `threshold_accuracy` | Inclusion threshold: the expression's mean forced-choice accuracy across all its images minus 1 SD. An identity is included if its image meets the threshold at all three face ages |
| `identities` | Number of identities in the set |
| `women`, `men` | Number of female and male identities |
| `images` | Number of images (identities × 3 face ages) |
