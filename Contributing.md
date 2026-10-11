# Contributing

Thank you for helping improve the clarity, accuracy, and reliability of the Medical Admission Tracker project. Contributions should be respectful, reproducible, and consistent with the repository's current permissions and license.

> **License reminder:** The repository currently includes a proprietary software license. Do not assume that source code may be copied, modified, redistributed, or republished under an open-source license. Check `LICENSE` and obtain the project owner's written permission when required before submitting code changes or reusing protected materials.

## Ways to contribute

- Report a reproducible bug.
- Suggest a feature and describe the problem it would solve.
- Correct or improve documentation.
- Identify an outdated admission-related statement and link to the relevant official circular.
- Help test an existing feature and document the browser/device and steps used.

## Reporting a bug

Use the [repository Issues page](https://github.com/serakib/Medical-Admission-Tracker/issues) if issues are enabled. Search existing issues first.

Include:

1. A concise, descriptive title.
2. The page/feature and the steps needed to reproduce the problem.
3. Expected behavior and actual behavior.
4. Browser/version, operating system, device class, and approximate screen size when relevant.
5. A screenshot or redacted error message if it helps reproduce the issue.
6. Whether the issue happens every time or only intermittently.

Do not include passwords, authentication tokens, Firebase private credentials, full student records, or other sensitive information. Redact email addresses and personal data from screenshots.

## Suggesting a feature

Describe the current problem, intended users, proposed behavior, and any important constraints. Explain whether the request is about practice, accuracy, accessibility, privacy, performance, or developer maintenance. Search existing issues before opening a new request.

A suggestion is not a guarantee that a feature will be implemented.

## Documentation contributions

- Keep language clear and beginner-friendly.
- Link to authoritative admission notices when discussing dates, eligibility, scoring, or requirements.
- Separate verified implementation details from assumptions and future proposals.
- Use **Needs Verification** when source evidence is incomplete.
- Keep links current and use the same names for views and features throughout the Wiki.
- Do not claim that privacy, security, account deletion, or data recovery is guaranteed without evidence.

## Preparing a change or pull request

Before writing code or submitting a pull request:

1. Read the repository's existing `CONTRIBUTING.md`, `CODE-OF-CONDUCT.md`, and `LICENSE`.
2. Confirm that you have permission to make and submit the proposed source-code changes.
3. Keep the change focused; explain the reason for it.
4. Test locally and record the exact browser/device and test steps.
5. For question-data changes, follow `QUESTION_BANK_GUIDE.md` and check both data structure and answer accuracy.
6. For account, leaderboard, or database changes, review `FIREBASE_SETUP.md` and test with a non-production Firebase project where possible.
7. Review the diff to ensure that no credentials, personal data, generated files, or unrelated changes are included.
8. Submit a pull request only where repository permissions and project-owner policy permit it. Explain what changed, why, and how it was tested.

These steps are general contribution guidance, not a statement that every proposed code contribution is automatically licensed or accepted.

## Testing before submission

At minimum, test the affected workflow. When relevant, also check:

- Question data loads and filters correctly.
- Scores and result summaries agree with answer-level results.
- Timers, navigation, and submission behave properly.
- Guest and configured Firebase behavior are both considered.
- Firestore rules do not allow unauthorized profile or leaderboard writes.
- Mobile and desktop layouts remain usable.
- Documentation links are valid.

## Respectful collaboration

Be constructive and specific. Discuss issues in terms of reproducible behavior rather than individuals. Respect maintainer decisions and other contributors. Do not publish someone else's private information or credentials.

## Reusing project materials

Review the repository's current `LICENSE` before copying code, question-bank material, design assets, or documentation into another project. Ask the copyright owner for written permission where required. Third-party materials may have separate terms.
