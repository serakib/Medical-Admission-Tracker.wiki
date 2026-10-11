# Overview

## What is Medical Admission Tracker?

Medical Admission Tracker is a browser-based study and practice platform for students preparing for medical admission examinations in Bangladesh. The repository describes the experience using the names **Medical Admission Pro with Rakib** and **Medical Admission Tester** as well as the repository title **Medical Admission Tracker**.

The website combines question-based revision with practice and examination-style sessions. The repository's README documents material for Biology, Chemistry, Physics, English, and General Knowledge (GK).

## Problem the project aims to address

Admission preparation involves practising multiple-choice questions, revisiting previous examination material, managing time, and understanding strengths and weaknesses. The platform aims to bring question practice, timed tests, score review, and progress-related views into one browser-based place.

This describes the stated project goal; it is not a claim that the site replaces official study materials or guarantees an admission result.

## Intended audience

- HSC Class XI and XII students.
- Candidates preparing for medical admission in Bangladesh.
- Learners who want to practise MCQs, review answers, and inspect results.
- Developers or maintainers who want to understand, maintain, or document the website.

## Objectives

Based on the repository README and visible source, the project's objectives include:

1. Provide access to question-bank study and practice sessions.
2. Offer random, model-test, and previous-year-question workflows where data is available.
3. Support timed examination practice and explain results after submission.
4. Present subject-related performance and question coverage information.
5. Offer profile and leaderboard views, with Firebase-related setup documented in the repository.

## Scope

The repository contains a static web front end (HTML, CSS, and JavaScript), question-data JSON files, and Firebase Web SDK references. The visible `index.html` imports Tailwind CSS from a CDN, Firebase App/Auth/Firestore compatibility SDKs, a project Firebase configuration script, Font Awesome, Google Fonts, and `style.css`.

The repository also contains guidance files such as `FIREBASE_SETUP.md`, `QUESTION_BANK_GUIDE.md`, and `CONTRIBUTING.md`.

## Limitations and cautions

- **Not an official admission authority:** Admission rules, dates, eligibility, syllabus, and scoring policy must be verified from the applicable official circular.
- **Content accuracy needs independent checking:** Repository descriptions refer to previous-year questions as verified, but this Wiki preparation did not independently validate every question, answer, explanation, or source.
- **Availability is not guaranteed:** CDN assets, internet access, Firebase configuration, Firestore rules, and hosting settings may affect some features.
- **Live testing incomplete:** The live website could not be opened through the available inspection tool. Source code was inspected, but interactive end-to-end testing was not performed.
- **Privacy details are incomplete:** Firebase and browser-cache use are documented, but not every cookie, log, network request, or retention/deletion behavior could be established. See [Privacy and Data](Privacy-and-Data).
- **Browser compatibility has not been formally certified:** Use a current browser and report reproducible display or interaction issues.

## Understanding displayed information

The repository README documents a displayed examination format of 100 MCQs, 60 minutes, and a passing score of 40, with subject marks shown as Biology 30, Chemistry 25, Physics 20, English 15, and GK 10. Its documented scoring scheme is +1 for a correct answer, −0.25 for an incorrect answer, and 0 for an unanswered question.

Treat these as **the format currently described by the repository**, not as a guarantee of the rules for the next admission cycle. Official admission rules can change and always take precedence.

## Project links

- [Live website](https://serakib.github.io/Medical-Admission-Tracker/)
- [GitHub repository](https://github.com/serakib/Medical-Admission-Tracker)
- [Repository README](https://github.com/serakib/Medical-Admission-Tracker/blob/main/README.md)
- [Firebase setup notes](https://github.com/serakib/Medical-Admission-Tracker/blob/main/FIREBASE_SETUP.md)
- [Question-bank guide](https://github.com/serakib/Medical-Admission-Tracker/blob/main/QUESTION_BANK_GUIDE.md)
