# PromptShield — AI Input Security Scanner

PromptShield is a responsive, browser-based educational prototype that checks text for common prompt-injection signals and potentially unsafe request patterns.

## Features
- Rule-based detection for instruction override attempts.
- Checks for requests to reveal hidden system prompts or confidential instructions.
- Flags selected policy-bypass, harmful-request, and sensitive-data patterns.
- Simple risk score and readable scan report.
- Responsive interface for desktop and mobile.
- Runs locally in the browser; no backend and no account required.

## Tech stack
- HTML5
- CSS3
- Vanilla JavaScript

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Paste text into the scanner and select **Analyze prompt**.
4. Or select **Try sample** to see a demonstration.

No package installation is required.

## Project structure
```text
PromptShield/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How it works
The JavaScript checks the input against a small set of transparent regular-expression patterns. Each matched pattern contributes points to a capped score from 0 to 100. The report explains which pattern groups matched.

## Important limitations
PromptShield is a learning/demo project, not a production security product. It can produce false positives and false negatives. A low score does not prove that a prompt is safe. Real AI applications should use server-side validation, access controls, least-privilege tool permissions, output validation, monitoring, and human review where appropriate. Never rely on keyword matching as the only security layer.

## Future improvements
- Add configurable detection rules.
- Add unit tests for scanner patterns.
- Add a backend API with server-side validation.
- Add multilingual detection and a review workflow.
- Add exportable scan reports.

## Author
Anand Kumar Bairwa

Built as a frontend project to practice JavaScript logic, responsive UI design, and responsible AI security concepts.
