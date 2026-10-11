# Medical Admission Tracker Wiki

Welcome to the documentation for **Medical Admission Tracker**, a browser-based study and practice platform for students preparing for medical admission examinations in Bangladesh. The repository's README also refers to the site as **Medical Admission Pro with Rakib** and **Medical Admission Tester**.

> **Important:** This is a preparation tool, not an official admission authority. Interface labels, question content, scoring, eligibility rules, and admission schedules can change. Always verify current requirements through the relevant official admission circular and authority.

## Project links

- **Live website:** https://serakib.github.io/Medical-Admission-Tracker/
- **Source repository:** https://github.com/serakib/Medical-Admission-Tracker

## Wiki navigation

- [Overview](Overview) — purpose, audience, scope, and limitations.
- [Features](Features) — capabilities documented in the repository and their verification status.
- [User Guide](User-Guide) — how to navigate and use the study tools.
- [Privacy and Data](Privacy-and-Data) — what the source indicates about browser storage, Firebase, and external services.
- [Developer Guide](Developer-Guide) — project structure, local setup, testing, and deployment guidance.
- [FAQ](FAQ) — common questions and troubleshooting.
- [Changelog](Changelog) — documentation of changes without invented release history.
- [Contributing](Contributing) — how to report issues and propose improvements.

## Main capabilities documented in the repository

The repository README and visible page markup describe these study tools:

- A home/dashboard view with entry points to study and test modes.
- A question bank with search/filter options and answer reveal/hide controls.
- A practice area intended for learning without earning leaderboard points.
- Random mixed tests, model tests, and previous-year-question flows.
- Timed examinations, question navigation, review marking, submission, and result analysis.
- A student profile interface with guest access and login/sign-up options.
- Question-bank coverage information, a leaderboard, and syllabus/examination-guideline content.
- Five preparation subjects: Biology, Chemistry, Physics, English, and General Knowledge (GK).

**Verification note:** These capabilities are documented in the repository, and relevant labels/scripts are visible in source files. The live website could not be independently opened during preparation of this package, so the current live behavior, account flows, data correctness, and cross-device rendering have not been end-to-end tested. See [Features](Features) for status details.

## Important usage notes

1. Use the site for practice and revision; do not treat its displayed marks distribution, passing score, time limit, question answers, or previous-year materials as an official notice.
2. Confirm the applicable examination year's syllabus, eligibility, application dates, fee, and rules with official sources.
3. Do not enter passwords or sensitive personal details into bug reports or public discussions.
4. If sign-in, profile, or leaderboard features are unavailable, some Firebase-backed functions may not be configured or reachable. Guest access is described in the repository's Firebase setup notes.
5. Report outdated content or bugs with the page/feature name, steps to reproduce, browser/device, and a redacted error message.

## Source-of-truth policy

This Wiki should describe the implementation that is actually in the repository and the live site—not planned features or assumptions. Items that could not be confirmed are marked **Needs Verification**. Review the documentation after changes to `index.html`, scripts, question data, Firebase configuration, or deployment settings.


