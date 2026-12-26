# Codebook: trial-level data

Data from the validation study (983 participants). Each participant labeled 31 faces in their own words (free labeling) and then 31 different faces by choosing one of seven labels (forced choice).

Participant IDs from the recruitment platform have been replaced by new codes. The file contains only the variables used in the analyses reported in the article. The participants' free-text responses and demographic information are not shared.

## trials.csv

One row per trial (60,946 rows: 30,473 per task).

| Column | Description |
|---|---|
| `pid` | Participant code (P001–P983) |
| `method` | Task: `MC` = forced choice, `OE` = free labeling |
| `face_id` | Identity code, the same as in GIRAF |
| `identity_gender` | Gender of the identity |
| `face_age` | Face age: `young`, `middle`, `old` (image folders: `young`, `middle`, `older`) |
| `emotion` | Intended expression |
| `image_id` | Image code used in the analysis scripts (`[identity]_[face age]_[expression]`; the image file is `images/[folder]/[identity]_[folder]_[expression].png`, with the expression in lower case) |
| `choice` | Forced choice: the label chosen. Free labeling: the expression family the response was coded into, or `Other` |
| `correct` | 1 if `choice` matches the intended expression, otherwise 0 |
| `rater_age` | Participant age group: `young` (18–35), `middle` (36–64), `old` (65+) |
