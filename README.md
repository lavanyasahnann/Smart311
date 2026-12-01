# Smart311

Smart311 is a classroom prototype for an AI-powered San Jose 311 assistant. The goal is to help organize residents' reports about common city issues using Google's Gemini API.

## Problem

San Jose residents may need to report issues such as potholes, graffiti, illegal dumping, broken streetlights, or abandoned vehicles. It can be difficult to determine which department should handle a complaint and what information is needed. Smart311 explores how AI could help organize these reports and support city staff.

Our intended user is a fictional San Jose resident reporting a neighborhood problem. Compared with a traditional form, Smart311 aims to interpret a written description or image and prepare a structured draft for review.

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

**Final integration retest:** A later attempt to rerun the full Gemini workflow encountered a `ServerError`. The system safely held the report for human review, but the final test printed `FAIL` because the expected issue classification could not be verified. The team needs to rerun this test when the API is available and preserve the updated output.

**Tradeoff:** Requiring human review for potentially dangerous or uncertain reports reduces the risk of incorrect automatic routing but increases the workload for human reviewers.

## Oversight and Tradeoff

Smart311 is intended to assist people rather than automatically make official city decisions. A human should review unclear reports, potentially incorrect classifications, and urgency assessments before any action is taken. Incorrect AI output could delay handling a city issue or send it to the wrong department.

The potential benefit is faster organization of complaints. The tradeoff is that human review takes additional time, and AI may misinterpret incomplete descriptions or images. This is a classroom simulation, not a live San Jose 311 service.


To reduce these risks, Smart311 uses validation rules alongside Gemini's predictions. Reports involving safety concerns, missing information, or uncertain classifications are flagged for human review rather than being treated as final city decisions. This adds an extra step to the reporting process but helps prevent potentially unsafe automatic routing.

## Project Status

The team has completed the initial Smart311 research, prepared sample complaint datasets, and developed a Colab prototype using the Gemini API. The notebook includes text analysis, structured extraction, image analysis examples, department routing, and safety validation. An initial safety test passed, while the final integration retest is awaiting verification after an API error. Final testing evidence, notebook updates, and presentation materials will be added before submission.

## AI Assistance Disclosure

Generative AI was used to help organize parts of this README. The documentation was reviewed against the project requirements and Smart311 prototype, with updates made to reflect the actual workflow and testing results. Final results will be verified before submission.
