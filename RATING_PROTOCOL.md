# EyeGAN blinded image rating protocol

**Status:** Proposed protocol. No rating study has been carried out and no ratings have been collected.

## Aim
To assess whether translated fundus images look real and plausible, and whether they show features of the target disease.

## Rater
An ophthalmologist or other qualified fundus grader who was not involved in developing the model.

## Materials
- 100 images in total: 10 real test-set images and 10 EyeGAN translations per domain (5 domains).
- All images are 64 × 64, drawn at random within each domain (Healthy, Diabetic Retinopathy, Glaucoma, Macular Scar, Myopia).
- Blank recording sheet: `rating_sheet_template.csv`.
- All images shown at the same size, in random order, with anonymised file names.
- A key linking each file name to its origin, kept away from the rater until scoring is complete.

## Procedure (single-blind)
**Stage 1, real or generated.** The rater sees one image at a time, without any label, and answers *real* or *generated*.

**Stage 2, plausibility and features.** After Stage 1 is complete, the rater sees each image with its domain label (the source label for real images, the target label for translations) and scores:

| Score | Plausibility as a fundus image | Features of the labelled condition |
|---|---|---|
| 1 | Clearly implausible | Absent |
| 2 | Mostly implausible | Doubtful |
| 3 | Uncertain | Uncertain |
| 4 | Mostly plausible | Probably present |
| 5 | Fully plausible | Clearly present |

For the Healthy label, the second score rates the absence of disease features.

## Recording sheet
`image_id, stage1_answer, plausibility_1to5, feature_score_1to5, comments`

## Planned reporting
- Ratings will be reported descriptively; a single rater cannot give inter-rater agreement.
- Proportion of generated images judged real, compared with the proportion of real images judged real.
- Median and interquartile range of both scores, for each domain, for real and generated images separately.
