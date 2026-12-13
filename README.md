# Concurrent and Lagged Synchrony in Parents’ and Adolescents’ Daily Positive and Negative Affect: Distinct Predictors Across Synchrony Types

This repository contains materials corresponding to the manuscript "Concurrent and Lagged Synchrony in Parents’ and Adolescents’ Daily Positive and Negative Affect: Distinct Predictors Across Synchrony Types" by Hannah E. Marshall, Haran Sened, Kelley E. Gunther, Jutta Joormann, and Reuma Gadassi-Polack. The manuscript has been accepted by and is in press at Development and Psychopathology.

## Synopsis

This study uses data from the Parent–Adolescent Interpersonal Emotion Regulation Study (PAIRS; Gadassi-Polack et al., 2025) to assess whether parents’ and adolescents’ perceptions of their relationship, depressive symptoms, and social anxiety symptoms predict synchrony in positive affect or synchrony in negative affect. Our pre-registered analyses examine concurrent synchrony, and our exploratory analyses examine lagged synchrony.

## Citations

If you use any materials in this repository, including adaptations of our code, in your research, please cite the paper:

Marshall, H. E., Sened, H., Gunther, K. E., Joormann, J., & Gadassi-Polack, R. (2026). _Concurrent and Lagged Synchrony in Parents’ and Adolescents’ Daily Positive and Negative Affect: Distinct Predictors Across Synchrony Types_ [Preprint]. Open Science Framework. https://osf.io/preprints/psyarxiv/zhk27_v3

If you use the data contained in this repository, please cite the original paper associated with the Parent-Adolescent Interpersonal Emotion Regulation Study (PAIRS):

Gadassi-Polack, R., Questel, M., Sened, H., Marshall, H. E., Chen, G. J., Geiger, E. J., Bar Yosef, T., & Joormann, J. (2025). Interpersonal emotion regulation and depressive symptoms in parent–adolescent dyads: A daily-diary investigation. _Emotion, 25(2)_, 473–487. https://doi.org/10.1037/emo0001418

## Publicly Available Data

As stated, the present study uses data from PAIRS (Gadassi-Polack et al., 2025), a large-scale investigation of emotional processes in parent–adolescent dyads. Only data relevant to the current study are saved in this repository. The full PAIRS dataset is publicly available at https://osf.io/cmuv2. 

## Pre-registration

Our sample, hypotheses, and analytic plan were pre-registered on Open Science Framework (OSF) prior to analysis: https://osf.io/mbdnz/. Deviations from the pre-registration are noted in Appendix S1 in Supplementary Material.

## Repository Structure

```bash
/ctads_sleep_anhedonia
├── README.md
├── code
│   ├── 1_data_preparation.Rmd              # Code cleaning data and computing descriptive statistics
│   ├── 2_computing_synchrony.Rmd           # Code computing synchrony
│   ├── 3_predicting_concurrent.Rmd         # Code testing predictors of concurrent synchrony
│   ├── 4_predicting_parent_lagged.Rmd      # Code testing predictors of parent-lagged synchrony
│   └── 5_predicting_adolescent_lagged.Rmd  # Code testing predictors of adolescent-lagged synchrony
├── data
│   ├── pairs_baseline_data.csv             # Deidentified baseline data
│   └── pairs_daily_data.csv                # Deidentified daily-diary data
├── figures
│   ├── figure_1.jpg                        # Figure 1
│   ├── figure_2.jpg                        # Figure 2
│   ├── figure_3.jpg                        # Figure 3
│   └── figure_4.jpg                        # Figure 4
├── manuscript
│   └── preprint_in_press.pdf               # Preprint
└── supplementary_material
    └── supplementary_material.pdf          # Supplementary material
```

## Instructions for Running Code

Run _1_data_preparation.Rmd_ first, followed by _2_computing_synchrony.Rmd_, _3_predicting_concurrent.Rmd_, _4_predicting_parent_lagged.Rmd_, and _5_predicting_adolescent_lagged.Rmd_.

## Contact

Please direct any questions to Hannah E. Marshall (hannah.e.marshall@usc.edu) and Reuma Gadassi-Polack (reuma.gadassi@biu.ac.il).

