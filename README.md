# GIRAFFE: Generated Image Repository of Aging Faces with Facial Expressions

GIRAFFE is a database of 1,302 images of AI-generated faces of the same 62 individuals at three ages (young, middle-aged and older adulthood), each showing six emotional expressions (happiness, surprise, anger, sadness, fear, disgust) and a neutral expression. Every image has validation norms from 983 U.S. adults aged 18–85.

Because each identity appears at all three ages with identical expression parameters, the database can be used to study how face age relates to emotion perception without comparing different people.

GIRAFFE extends the Generated Image Repository of Aging Faces (GIRAF; Pot & Carstensen, 2025). The expressions were transferred onto the GIRAF faces with LivePortrait (Guo et al., 2024). The generation and the validation study are described in the accompanying article (see [How to cite](#how-to-cite)).

## Contents

The database is stored in two places:

- **[Zenodo](https://doi.org/10.5281/zenodo.25669252)**: the images, as `images.zip` and `curated_sets.zip`
- **[GitHub](https://github.com/apot-gh/GIRAFFE)**: the norms, trial-level data, analysis code, image generation steps and driving videos

To obtain the structure below, download the GitHub repository and unzip the two zip files from Zenodo in its main folder. The analysis code runs without the images.

| Folder or file | Stored on | What it contains |
|---|---|---|
| `images/young/`, `images/middle/`, `images/older/` | Zenodo | 434 images per face age (62 identities × 7 expressions), PNG, 512 × 512 px |
| `curated_sets/[expression]/` | Zenodo | Copies of the images in the curated set for each expression (see [Choosing images](#choosing-images)) |
| `norms/image_norms.csv` | GitHub | One row per image: identity and gender, forced-choice accuracy with 95% CI, most frequent response, free-label agreement, and whether the image is in a curated set |
| `norms/curated_sets_summary.csv` | GitHub | Inclusion threshold and size of each curated set |
| `norms/codebook.md` | GitHub | Description of every column |
| `data/trials.csv` | GitHub | De-identified trial-level data of the validation study (see `data/codebook.md`) |
| `code/analysis.Rmd` | GitHub | R code of the analyses reported in the article, in the order of the article |
| `generation/pipeline_steps.md` | GitHub | Steps and commands used to transfer the expressions onto the GIRAF faces with LivePortrait and FFmpeg |
| `generation/driving_video_open_mouth.mp4`, `generation/driving_video_closed_mouth.mp4` | GitHub | Driving videos with the expression templates, in a version with an open-mouth smile (teeth visible) and a version with a closed-mouth smile |

**File names** follow the pattern `[identity]_[face age]_[expression].png`, for example `af_f1_older_sadness.png`. The identity codes are the same as in GIRAF, so each identity can be linked to the original GIRAF images and their validation data.

## Choosing images

Recognition differed considerably between images of the same expression, because the same expression settings looked clearer on some faces than on others. We therefore recommend:

1. **Use the curated sets** (folder `curated_sets/`), or apply your own accuracy criterion using `norms/image_norms.csv`. A curated set contains the identities whose image was recognized at or above the expression's mean accuracy minus 1 SD at **all three ages**. Each identity is thus included or excluded at all three ages together, so face-age comparisons within a set remain identity-matched. The sets contain 36 (neutral) to 55 (happiness) identities.
2. **Do not assume that older neutral faces are seen as neutral.** Neutral and sad expressions were recognized less often on older faces, and older neutral and sad faces were more often read as angry.
3. **Interpret per-image norms with their confidence intervals.** Each image was rated by 21–25 participants per task.

## Validation in brief

Each participant labeled 31 faces in their own words (free labeling) and then 31 different faces by choosing one of seven labels (forced choice). Each participant saw every identity once. Free labels were coded into the seven expression families with a keyword dictionary, which was checked against two human coders. Full methods and results are in the article and its online resources.

The norms are aggregated per image. The trial-level data in `data/` contain the forced-choice responses and, for free labeling, the expression family each response was coded into. The participants' individual free-text responses are not shared.

| Expression | Forced-choice accuracy | Free-label agreement |
|---|---|---|
| Happiness | 98% | 91% |
| Surprise | 96% | 92% |
| Anger | 68% | 62% |
| Sadness | 60% | 55% |
| Neutral | 71% | 35% |
| Fear | 53% | 38% |
| Disgust | 47% | 34% |

*Model-based estimates across all 1,302 images; the curated sets are recognized better.*

## How to cite

If you use these images, please cite:

> Pot, A., & Carstensen, L. L. (in preparation). Disentangling age and perceived emotions using AI-generated faces. [Journal and DOI added later]

> Pot, A., & Carstensen, L. L. (2025). A generated image repository of aging faces. *Scientific Data, 12*, 1610. https://doi.org/10.1038/s41597-025-05909-6

To cite the dataset itself:

> Pot, A., & Carstensen, L. L. (2026). *GIRAFFE: Generated Image Repository of Aging Faces with Facial Expressions* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25669252

## Licence and responsible use

The images and norms are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt them for any purpose, provided you give appropriate credit.

The faces are synthetic and do not depict real people. Please do not present them as photographs of real individuals, and do not use them for deception, impersonation or harassment.

## Contact

Anna Pot: annapot@stanford.edu
