# 1. Challenge Overview

## Challenge Title

To Pay, or Not to Pay, that is the question

## Sector / Domain

Document information extraction and validation in financial domain

## Summary (2-sentences)

#FIX

## Context and Background

A Swiss manufacturer company receives a huge number of invoices from vendors and wants to automate the process.
At the moment, for each invoice an employee must decide, whether to pay it or hold it for manual inspection. The company wants to automate this process.

Invoices arrive in German, French, Italian and English, scans or photos, and contain errors, 
e.g. broken totals, invalid bank details, duplicates, changed accounts, missing pages. 

The system must extract the fields as printed and return a single PAY / NOT_PAY decision. Data is sensitive and multilingual, so it runs on-prem on Apertus. Invoices are generated synthetically so the dataset is reproducible and shared.

## Problem Description

The problem: Every month the accounts-payable team receives a large volume of vendor invoices, in several languages and several formats. Some arrive as clean digital PDFs; others as scans or phone photos. Add to that the reality of invoice data: amounts that don't add up, reference numbers that are wrong, bank accounts that have changed since the vendor was created, duplicates of invoices already paid, pages that never arrived. Spotting these by eye is slow, and a single missed error can mean paying something that should have been blocked.

The goal: The company wants to automate the triage: read each incoming invoice, extract what it says, and decide whether it is safe to pay automatically or whether it must be held for a human. 

The constraint: Invoice data is sensitive and multilingual, so the solution must run on-premises. Apertus is the choice.

The challenge: For the purposes of the event, we generate the invoices synthetically. That lets us control the composition, reproduce the dataset exactly, and distribute the same input to every team, while still including the realistic errors and fraud signals that real accounts-payable work involves.

## Main Objective

Each participant should focus on:
- understanding data composition, good invoices and bad ones, understanding defects
- extract informations from each invoice, in the form of a Json schema
- validate the extracted information. E.g. is the IBAN valid? Is the vendor reliable? Was the invoice already payed? To take these decisions, participants need to interact with the company database. Additionally, some invoice could have math mistakes, therefore, they need to be validated with ad-hoc tools
- take a decision on what to do with the invoice.

The final output `submissions.json` must include the extracted schema + the decision `PAY` | `NOT PAY`

# 2. Resources, Tools & Support

## Datasets (type, format, access)

Type: synthetic invoices from a controlled fictional world; all fictional/non-payable.

Format: images (scan/photo derivative) + JSON ground truth. 
Additionally, a structured reference files, e.g. a dump of the company db.

Access: two downloadable splits:
- train (images + JSON ground truth). This data is used by individual teams for internal evaluations, few shot prompting or for post-training.
- val+test (images only). This data is used for public evaluation. The val test is used to populate the public leaderboard, visible during the challenge. 
The test one will be used at the end of the event for the final leaderboard. Kaggle-like. The two splits, val+test are provided in a merged state, and teams will not be able to distinguish which sample belongs to which partition.
The val accuracy is shown during the hackathon, the test one is disclosed at the end of the event.

## Available APIs & Services

Offline, Kaggle-style.
The only interface is the submission file + published schema. 
As about the submission, we expect the user to have access to a site where they can submit their solutions and see a live score for that.
We will provide the evaluation script that will check the private ground truth.

## Supporting Materials

Minimalistic: the clear definition of the expected schema, as well as the schema of the tables available in the db dump.

# 3. Technical Preferences

## Preferred Programming Languages / Frameworks

Python, open-source libraries

## Recommended Platforms

- Visual Studio Code
- uv package manager
- Python

## Specific AI Models

Apertus 1.5 8B or 70B

## Model Sources

Apertus v1.5 (8B or 70B) from Hugging Face (huggingface.co/swiss-ai), accessed via the CSCS / Keera Gateway.

Check the specific model requirements here:
https://hackapertus.notion.site/zurich-challenges-model-requirements

# 4. Outputs & Evaluation

## Expected Outputs

- submissions.json: json file including the extracted Json schema from the invoices, including the decision label
- Source code, test results including the tested artefacts in a public Git repository based on template: https://github.com/HackApertus/basel-artificialy
- URL Hugging Face hub in case models are produced (e.g. fine-tuned models)
- Technical report (max. 6 pages, pdf): architecture and data flow showing that no data leaves the on-premises environment, the guardrail and context-restriction patterns used, and a list of every model used (development and runtime) with version
- Short demo video (max. 2 min)
- Pitch deck (max. 10 slides, pdf)

## Success Criteria

We expect teams to implement solutions that:
- achieve high extraction accuracy across languages, layouts, and capture quality;
- correctly validates of the extracted fields and the payment decision.

The message we want to convey: LLMs do an impressive job on documents, but a real production AP system needs high reliability, to be enforced with deterministic and verifiable processes.

## Evaluation Criteria

The leaderboard evaluation has two main components:

1. Extraction accuracy:  per-field correctness of the extracted schema, judged against the ground truth. Fields contribute to a field-level score (how to aggregate the field level into the final one still to be defined, e.g. uniform contribution or identifying more relevant fields)
2. Decision correctness: whether the PAY or NOT_PAY decision is right.

The two metrics are correlated, since the extracted results need to provide the corrected values, after information verification. For example, in case an invoice reports a wrong total, the submitted solution is expected to provide the correct value after summing line items. In other words, understanding that there is a defect is required to trigger a resolution procedure. We would invest more time in deeply understand the implication on this correlation to appropriately tune the challenge complexity.

Teams are evaluated on the val+test split, which is delivered as invoice images-only (no ground truth). Teams submit a single JSON array of predictions covering the whole split. From this set the organizer selects two secret, balanced subsets:

- val:  scored live during the event (a feedback leaderboard);
- test:  scored at the end for the final leaderboard.

The membership of each subset is not disclosed, so teams cannot know which inputs are ranked live vs. final, nor tune to a specific subset.

Beyond the numbers, the leaderboard is not the whole story. We also weigh how the solution was built:

- Evaluation procedure: how the team measured progress: the experiments they ran, how they tracked them, and how they moved from a baseline to a more advanced solution. This is the process that makes a real system succeed and mitigates its risk, the most important metric.
- Project structure and code quality: the codebase is readable, maintainable, and engineered rather than hacked together (with exceptions due to time constraints). 
- Trade-offs and decision-making: the judgement shown in what to optimize, what to leave out, and how to reason about the choices made.

# 5. Ethics & Compliance

## Ethical Guidelines

No guidelines needed. The data provided is synthetically generated from a ficticious world, moreover, it will be open-sourced

## Legal & Compliance Requirements

No legal or compliance requirements necessary as the data is synthetically generated from a ficticious world, moreover, it will be open-sourced.
