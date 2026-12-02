# Smart311

Smart311 is a classroom prototype for an AI-powered San Jose 311 assistant. The goal is to help organize residents' reports about common city issues using Google's Gemini API.

## Problem

San Jose residents may need to report issues such as potholes, graffiti, illegal dumping, broken streetlights, or abandoned vehicles. It can be difficult to determine which department should handle a complaint and what information is needed. Smart311 explores how AI could help organize these reports and support city staff.

For example, imagine Maria, a fictional San Jose resident who notices a large pothole near San Jose State University. Cars have been swerving around it, and she's worried someone could get hurt. She wants to report the problem but isn't sure which category or department to select. A traditional reporting form would require her to organize these details herself. Smart311 can analyze her description, identify the issue and urgency, suggest a department, and flag the safety concern for human review. This example illustrates how AI can assist with reporting while keeping important decisions under human oversight.

## AI Capability

Smart311 uses Google's Gemini API to analyze neighborhood service complaints through text analysis, structured data extraction, and image recognition. These capabilities work together to help identify the type of issue being reported, assess its urgency, and suggest the appropriate city department.

The prototype uses structured data extraction to organize complaint information into consistent fields, making it easier to process and review. It also uses image analysis to help identify issues from photographs rather than relying only on written descriptions.

These AI capabilities were selected because residents may describe the same problem in different ways or provide incomplete information. Smart311 helps turn these reports into organized records while using validation rules to flag cases that require human review.

## Workflow

Smart311 follows a simulated city-service reporting workflow:

1. **Input:** A resident provides a written complaint and may include an image of the problem.
2. **Gemini API:** The Colab notebook sends the complaint and optional image to Gemini. The AI analyzes the report and returns structured JSON data.
3. **Structured extraction:** The response includes the issue type, location, description, urgency, language, safety concerns, and whether human review is needed.
4. **Validation and routing:** Python code validates the response against the required schema and uses a department mapping to suggest where the issue should go.
5. **Safety checks:** Reports with missing locations, high or uncertain urgency, safety concerns, or unclear issue categories are flagged for human review. The final workflow also flags image reports for human verification.
6. **Draft action:** Reports without review flags can be placed in a simulated draft-report queue. Flagged reports are held for human review. No report is actually submitted to the city.

The Gemini API provides the AI analysis, while the notebook performs the validation, routing, and review checks locally. A human reviewer would need to verify flagged reports before any real-world action. This is a classroom prototype, not an official San Jose 311 service.

## Edge Case Test

Smart311 was tested using a simulated report about a large pothole on South 7th Street near San Jose State University. The complaint described cars swerving to avoid the pothole, creating a potential traffic safety risk.

**Initial result:** Gemini correctly classified the issue as a pothole, assigned High urgency, and identified a safety concern. However, its response set `needs_human_review` to `false`, even though the report described a potentially dangerous situation.

**Safety improvement:** The team added independent validation rules that require human review when a report has High or Unknown urgency, a safety concern, a missing location, or an unrecognized issue category. This prevents the system from relying entirely on Gemini's original review decision.

**Observed result:** Applying the improved rules to the saved pothole response changed `needs_human_review` to `true`, set the status to `Pending Human Review`, and kept `submitted` as `false`. The notebook printed `PASS` for this safety validation test.

**Final integration retest:** The team reran the complete Smart311 workflow using the updated notebook. The pothole report was correctly classified, flagged for human review, and prevented from being automatically submitted. The saved output shows FINAL TEST: PASS, confirming that the safety rules worked for this test case.

**Tradeoff:** Requiring human review for potentially dangerous or uncertain reports reduces the risk of incorrect automatic routing but increases the workload for human reviewers.

## Additional AI-Generated Edge Case Testing

The team used Gemini to suggest potential edge cases that could cause Smart311 to make incorrect decisions. Three scenarios were selected and tested:

- A dangerous pothole report with no specific location.
- A Spanish-language report about a fallen tree blocking traffic.
- A report describing unusual buzzing noises and a strange smell.

All three reports were flagged for human review, and none were automatically submitted. Smart311 recognized missing location information, understood the Spanish-language complaint, and identified potential safety concerns.

Based on these results, the team decided to keep the current safety instructions but identified a need to improve issue categories for fallen trees and road blockages.

The AI-generated suggestions, test outputs, and assessment are included in [Smart311_PrototypeFinal.ipynb](Smart311_PrototypeFinal.ipynb).

## Oversight and Tradeoff

Smart311 is intended to assist people rather than automatically make official city decisions. A human should review unclear reports, potentially incorrect classifications, and urgency assessments before any action is taken. Incorrect AI output could delay handling a city issue or send it to the wrong department.

The potential benefit is faster organization of complaints. The tradeoff is that human review takes additional time, and AI may misinterpret incomplete descriptions or images. This is a classroom simulation, not a live San Jose 311 service.


To reduce these risks, Smart311 uses validation rules alongside Gemini's predictions. Reports involving safety concerns, missing information, or uncertain classifications are flagged for human review rather than being treated as final city decisions. This adds an extra step to the reporting process but helps prevent potentially unsafe automatic routing.

## Project Status

The team has completed the research, sample complaint datasets, Gemini API prototype, safety validation, and additional AI-generated edge-case testing. All three additional edge cases were flagged for human review, and no reports were automatically submitted. The final notebook and supporting research files are available in this repository. The team is finalizing the presentation and preparing for submission.

## AI Assistance Disclosure

Generative AI was used to help organize parts of this README. The documentation was reviewed against the project requirements and Smart311 prototype, with updates made to reflect the actual workflow and testing results. Final results will be verified before submission.
