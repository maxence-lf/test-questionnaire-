# Online Questionnaire – CBI Work-Related Burnout Scale

> **Course assignment.** This repository was created for a class exercise in **Applied Statistics** at National Sun Yat-sen University (NSYSU), Taiwan, Fall 2026. It is not a production tool and is not used for any real assessment.

**Live page:** https://maxence-lf.github.io/test-questionnaire-/

## Purpose

The assignment was to take a psychological measure used in our group's final report and deploy it as a small web questionnaire, with the help of an AI agent (Claude), so that anyone can answer it on a phone or a computer. The measure chosen is the 7-item **Work-Related Burnout** scale of the Copenhagen Burnout Inventory.

## How it works

- **`index.html`**: a single static page hosted on GitHub Pages: instructions and consent, one item per screen, then a thank-you page.
- **Google Apps Script** (not stored here): a web app bound to a Google Sheet receives the answers and saves one row per respondent: time, a random anonymous ID, the 7 raw answers (1–5) and the score.
- **Scoring**: options are worth 100, 75, 50, 25 and 0; item 7 is reverse-scored; the score is the mean of the 7 items (0–100). It is computed server-side.
- **`test.html`**: a small page used to check that invalid submissions (out-of-range answer, text starting with `=`, extra field) are rejected.

## Privacy and security

- No name, student ID, email or phone number is collected.
- The script accepts only an array of 7 whole numbers from 1 to 5, rejects anything else, and never returns sheet data.
- The script is limited to its own spreadsheet (`@OnlyCurrentDoc`). No password, token or API key is stored in this repository.

## Source

Kristensen, T. S., Borritz, M., Villadsen, E., & Christensen, K. B. (2005). The Copenhagen Burnout Inventory: A new tool for the assessment of burnout. *Work & Stress, 19*(3), 192–207. https://doi.org/10.1080/02678370500297720

Item wording is the official English version, unchanged.
