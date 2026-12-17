
# Forecasting PGA Tour Top 10 Finishes with Strokes Gained

**Author:** Kingston Hua  
**Institution:** College of San Mateo  
**Course:** IDST 105 – Honors Research  
**Semester:** Fall 2026

## Research Overview

This research examines the effectiveness of historical strokes-gained statistics in predicting top-10 finishes in PGA Tour tournaments through statistical analysis and Monte Carlo simulations.

The study evaluates two tournaments:

- 2026 World Wide Technology Championship
- 2026 The RSM Classic

## Research Question

How accurately can a simulation based on recent strokes-gained performance estimate the probability of a top-10 finish in PGA Tour tournaments compared with an equal-chance baseline?

## Methodology

- Collected historical PGA Tour performance data.
- Calculated average strokes gained across each golfer's 20 most recent eligible rounds.
- Incorporated four strokes-gained categories:
  - Off the Tee (OTT)
  - Approach the Green (APP)
  - Around the Green (ARG)
  - Putting (PUTT)
- Conducted 5,000 Monte Carlo simulations for each tournament.
- Compared predicted top-10 probabilities with actual tournament results.
- Evaluated predictive performance using the Brier Score and Brier Skill Score.

## Research Findings

| Tournament | Brier Score | Brier Skill Score | Correct Top-10 Picks |
|---|---:|---:|---:|
| WWT Championship | 0.07675 | +12.85% | 3/10 |
| RSM Classic | 0.09638 | -10.18% | 0/10 |

The findings suggest that historical strokes-gained statistics provide some predictive value, although the effectiveness of the model varied between tournaments.

## Repository Contents

- Research paper
- Historical PGA Tour datasets
- Data preprocessing and statistical analysis
- Monte Carlo simulation notebooks
- Predicted probabilities and actual tournament results
- Data visualizations

## Technologies and Libraries

- Python
- R
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- golfastr

## Purpose of Repository

This repository serves as supplementary material to my honors research paper, providing transparency into my methodology, computational processes, and findings while supporting the reproducibility of my research.

## Acknowledgments

College of San Mateo Honors Program

## Disclaimer

This project was conducted for academic research purposes and is not intended for sports betting or gambling recommendations.
