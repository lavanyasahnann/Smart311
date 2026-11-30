# Smart311

Smart311 is a classroom prototype for an AI-powered San Jose 311 assistant. The goal is to help organize residents' reports about common city issues using Google's Gemini API.

## Problem

San Jose residents may need to report issues such as potholes, graffiti, illegal dumping, broken streetlights, or abandoned vehicles. It can be difficult to determine which department should handle a complaint and what information is needed. Smart311 explores how AI could help organize these reports and support city staff.

Our intended user is a fictional San Jose resident reporting a neighborhood problem. Compared with a traditional form, Smart311 aims to interpret a written description or image and prepare a structured draft for review.

## AI Capability

Smart311 is designed to use Gemini API capabilities explored in class, including structured information extraction and potentially image analysis. The proposed system identifies the issue category, relevant details, urgency, and suggested department. These classifications are AI-generated suggestions, not verified city decisions.

## Workflow

Proposed workflow:
1. A resident submits a sample complaint or image.
2. The notebook sends the relevant input to the Gemini API.
3. Gemini returns an analysis or structured record.
4. Local code validates the response and identifies incomplete or uncertain information.
5. The system prepares a simulated record or draft for human review.

The final notebook, screenshots, and actual outputs will be added after integration and testing.

## Edge Case Test

Testing is in progress. This section will document a specific difficult input, the expected behavior, the actual output, any changes made, and the retest result. We will not report a successful test until the prototype has been run.

## Oversight and Tradeoff

Smart311 is intended to assist people rather than automatically make official city decisions. A human should review unclear reports, potentially incorrect classifications, and urgency assessments before any action is taken. Incorrect AI output could delay handling a city issue or send it to the wrong department.

The potential benefit is faster organization of complaints. The tradeoff is that human review takes additional time, and AI may misinterpret incomplete descriptions or images. This is a classroom simulation, not a live San Jose 311 service.

## Project Status

Repository setup and documentation are underway. Research and sample complaint data have been prepared by the team. Prototype execution evidence, edge-case results, and presentation materials will be incorporated as they become available.

## AI Assistance Disclosure

Generative AI was used to help draft and organize this README. The team will review the text against its project materials and actual prototype outputs, revise inaccuracies, and document significant changes before final submission.
