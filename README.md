# Predicting Website Trust, Aesthetics, and Usability from Visual Design Features

## Overview
Website design can shape users' trust and credibility before they read a site's content. Prior research has largely examined visual complexity and prototypicality, the degree to which a design appears typical of its category, separately; this study evaluates their combined and interactive effects on trust, aesthetics, and usability. The analysis used 2,564 website screenshots from banks, universities, and ecommerce sites. We extracted 10 computational visual-design features, including layout structure, contrast, brightness, and edge density, and combined them with human-rated prototypicality scores. Random forest and linear regression models were used to predict user ratings. Models combining visual features and prototypicality predicted trust better than either feature group alone, explaining up to 44% of the variance in trust ratings. Prototypicality was the strongest overall predictor of trust, while the most important visual feature varied by outcome. Controlling for website domain, number of regions significantly interacted with prototypicality when predicting trust and aesthetics, but not usability. These findings suggest that no single design rule applies equally to all outcomes. A visual feature may influence trust or aesthetic judgments differently depending on how typical a website appears, while having little effect on usability. The results demonstrate how measurable visual properties can complement design intuition when evaluating website designs and predicting user perceptions. 

Research conducted at the CalCyAIVR Institute, Cal Poly Pomona. Accepted for presentation at SCCUR.

## Research question
Can computed visual features of a homepage screenshot, together with human-rated prototypicality, predict how people rate a website's trust, aesthetics, and usability?

## Data
Web Design Prototypicality Dataset (Miniukovich & Figl, 2023), Harvard Dataverse, doi:10.7910/DVN/9FKSQI. It has screenshots of bank, university, and e-commerce websites with participant ratings. The data is not included in this repository. Download it from the link above.

## Method
- Extracted 12 visual features from each screenshot with OpenCV and NumPy: whitespace, contrast, brightness, saturation, edge density, symmetry, grayscale intensity entropy, color diversity, vertical balance, spatial dispersion, active cells, and number of regions.
- Trained random forest models (300 trees) on four feature sets: baseline (average only), visual features only, prototypicality only, and both.
- Evaluated with an 80/20 split and repeated 5-fold cross-validation.
- Ranked feature importance with permutation importance.
- Tested complexity × prototypicality interactions with regression, corrected for multiple tests.

## Results
Test R² for each model:

| Rating | Visual only | Prototypicality only | Both | Baseline |
|---|---|---|---|---|
| Trust | .212 | .292 | .407 | 0.00 |
| Aesthetics | .249 | .198 | .377 | 0.00 |
| Usability | .109 | .153 | .278 | 0.00 |

- Prototypicality was the strongest single predictor for all three ratings.
- Combining visual features with prototypicality predicted better than either alone.
- These are correlations, not causes.

![Feature importance](fig6_permutation_importance.png)

## Poster and presentation
- [Research poster](research-poster.png)
- [Research presenation](research-presentation.png)

## Author
Mikayla Chia
