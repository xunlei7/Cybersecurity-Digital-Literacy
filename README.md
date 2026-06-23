# Cybersecurity Digital Literacy

Adaptive Test System Based on IRT and Shiny

## Project Information

Team members: Yuxi Shen, Xun Lei  
Professor: Qiwei (Britt) He  
Group 06 - Sky Limit

Full report: [docs/final-project-report.pdf](docs/final-project-report.pdf)

## Overview

This project develops a Computerized Adaptive Testing (CAT) system for measuring cybersecurity digital literacy. The assessment uses Item Response Theory (IRT), specifically the Three-Parameter Logistic (3PL) model, to estimate a user's cybersecurity knowledge while dynamically selecting the most informative next question.

The test focuses on practical cybersecurity topics such as internet safety, password security, phishing awareness, digital footprints, public Wi-Fi risk, and online fraud detection. All questions are binary True/False items, which allows the system to model response accuracy while accounting for the possibility of guessing.

The target users are adults who regularly use online resources and portable devices. Because this group frequently faces cybersecurity risks in daily life and work, the system is designed to provide an efficient, transparent, and interactive assessment experience.

## Key Features

- 3PL IRT-based item calibration
- Computerized adaptive testing workflow
- Real-time ability estimation using theta
- Standard error tracking after each response
- Maximum Fisher Information item selection
- True/False cybersecurity question bank
- Shiny-based interactive testing interface
- Visual feedback through ICC, IIC, theta trajectory, and standard error plots
- Stopping rules designed to balance precision and test length

## Repository Structure

```text
.
├── README.md
├── data/
│   ├── calibrated_item_pool_3PL.csv
│   ├── cybersecurity_quiz_questions.csv
│   └── simulated_responses_from_uploaded.csv
├── docs/
│   └── final-project-report.pdf
└── notebooks/
    └── 6550.ipynb
```

## Data

The item pool contains 40 cybersecurity knowledge questions generated with a structured prompt adapted from automated item generation research. The questions cover multiple difficulty levels and focus on common cybersecurity behaviors and risks.

To support model calibration, the project uses simulated response data from 500 synthetic respondents. Responses are binary-coded as:

- `1`: Correct
- `0`: Incorrect

The simulated responses were designed to reflect realistic testing behavior: easier items have higher correct-response rates, while harder items have lower correct-response rates. This structure supports more meaningful item parameter estimation.

## IRT Calibration

The item pool was calibrated using the 3PL model with the `mirt` package in R. The 3PL model estimates three item parameters:

- Discrimination (`a`): how well an item separates respondents with different ability levels
- Difficulty (`b`): the ability level where the probability of a correct response is about 50%, adjusted for guessing
- Guessing (`c`): the lower asymptote, representing the chance of a correct response through guessing

The 3PL model was selected because the test uses True/False items, where guessing can meaningfully affect measurement accuracy.

## Adaptive Testing Logic

The CAT system begins with an item near the median difficulty level. After each response, the system updates the user's ability estimate and selects the next item with the highest Fisher Information at the current theta estimate.

The test stops when one of the following conditions is met:

- Standard error falls below `0.1`
- The change in standard error between consecutive items is less than or equal to `0.01`
- The user reaches the maximum test length of 25 items

These rules prevent unnecessary over-testing while maintaining a precise ability estimate.

## Shiny Application

The adaptive test was implemented in Shiny. The interface presents one True/False question at a time and updates the test state after each response.

The app provides visual feedback including:

- Current theta estimate
- Current standard error
- Item Characteristic Curve (ICC)
- Item Information Curve (IIC)
- Theta trajectory over the test
- Standard error trajectory over the test

These visuals make the adaptive process more transparent by showing how each response affects ability estimation and item selection.

## Simulation Results

The project tested the CAT logic with three simulated respondent profiles:

- High-ability respondent: answered all items correctly
- Moderate-ability respondent: alternated between correct and incorrect responses
- Low-ability respondent: answered all items incorrectly

The system behaved as expected across all three cases. High-ability respondents were routed toward more difficult items, low-ability respondents were routed toward easier items, and moderate-ability respondents received items that adjusted dynamically as their theta estimate fluctuated.

The theta and standard error trajectories confirmed that the adaptive system updated ability estimates in real time and improved measurement precision as more items were answered.

## Challenges

Several technical issues were addressed during development:

- Ensuring theta and standard error updated after every response
- Setting stable theta bounds between `-2` and `2`
- Preventing repeated item administration
- Improving item topic diversity during AI-assisted question generation
- Balancing measurement precision with test length

## Limitations and Future Work

The current item bank focuses on four cybersecurity domains: password safety, phishing awareness, digital footprint, and public Wi-Fi risk. Future versions could expand into more advanced topics, including incident response, malware and ransomware protection, data privacy, social engineering defense, and organizational security frameworks.

Another limitation is that some items rely on common-sense cybersecurity behavior. Future iterations should include more scenario-based questions that require deeper reasoning and better distinguish cybersecurity literacy levels.

## Running the Project

Open the notebook in Jupyter:

```bash
jupyter notebook notebooks/6550.ipynb
```

The data files are located in the `data/` directory. If the notebook contains local absolute paths from the original machine, update them to use the relative paths in this repository.

## Technologies

- R
- Shiny
- `mirt`
- Item Response Theory
- 3PL model
- Computerized Adaptive Testing
- Cybersecurity literacy assessment

## References

Sayin, A., & Gierl, M. (2024). Using OpenAI GPT to generate reading comprehension items. Gazi University; University of Alberta.

Gierl, M. J., & Lai, H. (2013). Evaluating the quality of medical multiple-choice items created with automated generation processes. *Medical Education, 47*(7), 726-733. https://doi.org/10.1111/medu.12202
