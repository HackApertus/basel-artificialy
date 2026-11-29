# 1. Challenge Overview

## Challenge Title

Apertus Identity Check - Can A Robot Verify Its Guest?

## Sector / Domain

Hospitality / (Robotics) / Digital Identity 

## Summary (2-sentences)

#FIX

## Context and Background

Imagine returning to your hotel after dinner and finding that your room key no longer works.
It is late, and no night concierge is available.

A digital concierge, however, is available around the clock.

An intelligent service robot, such as Helbling’s AI-based concierge robot, could assist guests in situations like this. 
For example, by reactivating a room key. Before granting access, however, it must first verify that the person requesting entry is the registered guest.

In this hackathon, the robot serves only as the application context. 
Participants will develop a standalone prototype for secure guest identity verification; integration with or development of the robot itself is out of scope.

## Problem Description

Concierge robots can already communicate naturally with guests and provide information, but services requiring trusted identity verification remain limited.

Tasks such as reactivating room keys, checking in guests or accessing personalised services require reliable verification that a person is who they claim to be. 
Without this, such services still depend on human staff or external processes.

The challenge is to explore a privacy-first identity verification approach for a robotic concierge scenario, balancing usability, reliability and data privacy while assessing where AI models such as Apertus can contribute and where additional technologies are needed.

## Main Objective

Participants should develop a privacy-first identity verification concept that makes effective use of Apertus’ current capabilities. 
The solution should demonstrate how Apertus can contribute to the identity check, identify where the model reaches its limits, 
and define which complementary technical approaches are needed to achieve a robust end-to-end solution.

# 2. Resources, Tools & Support

## Datasets (type, format, access)

No fixed dataset is required. Teams are free to choose the data, formats and preprocessing best suited to their identity verification approach.
Inputs may include synthetic identity documents, camera or selfie images, extracted text, structured document data or other derived information.
For development and testing, participants can use a web application to generate synthetic IDs with fictitious data, avoiding the need for real personal information.

## Available APIs & Services

Participants will receive access to:
Apertus 1.5 or an appropriate Apertus inference endpoint
Participants will have access to a synthetic identity document generation service, which can be used to create realistic but entirely fictional identity documents for testing and development purposes. No real personal data or genuine identity documents are involved.

## Supporting Materials

Participants will be provided with the relevant challenge documentation, including a description of the use case, available data and interfaces, and technical requirements.

# 3. Technical Preferences

## Preferred Programming Languages / Frameworks

NA

## Recommended Platforms

Both cloud platforms and local development environments may be used. The final setup should comply with the challenge’s data security, privacy, and deployment requirements.

## Specific AI Models

Apertus 1.5 8B or 70B

## Model Sources

Apertus v1.5 (8B or 70B) from Hugging Face (huggingface.co/swiss-ai), accessed via the CSCS / Keera Gateway.

Check the specific model requirements here:
https://hackapertus.notion.site/zurich-challenges-model-requirements

# 4. Outputs & Evaluation

## Expected Outputs

- A working Identity Check prototype.
- Source code, test results including the tested artefacts in a public Git repository based on template: https://github.com/HackApertus/zurich-ti8m
- Technical report (max. 6 pages, pdf): architecture and data flow showing that no data leaves the on-premises environment, the guardrail and context-restriction patterns used, and a list of every model used (development and runtime) with version and role incl. description of limitations
- Short demo video (max. 2 min)
- Pitch deck (max. 10 slides, pdf)

## Success Criteria

- Reliable identity verification: The solution reliably distinguishes valid identity matches from invalid or mismatched cases and performs consistently under varying conditions, with a low rate of false positives and false negatives.
- Privacy-first design: The solution minimizes the collection, storage and transmission of personal data and avoids unnecessary exposure of sensitive information.
Minimum Requirements for Evaluation

To be considered a viable solution, the prototype must:
- demonstrate reliable and robust identity verification; and
- comply with the defined privacy requirements.

## Evaluation Criteria

- Innovation: Originality of the proposed approach and how creatively the team addresses identity verification
- Use of Apertus: How meaningfully Apertus is integrated into the identity verification workflow and how clearly its strengths and limitations are demonstrated.

# 5. Ethics & Compliance

## Ethical Guidelines

Participants are expected to design their solutions according to responsible AI principles, with particular attention to privacy, transparency and appropriate use.

## Legal & Compliance Requirements

Participants that use identity documenst must use synthetic identity documents created exclusively for testing purposes. 
Test documents must contain fictitious data, be clearly marked as non-valid, and must not be designed or used to impersonate genuine government-issued identity documents.
