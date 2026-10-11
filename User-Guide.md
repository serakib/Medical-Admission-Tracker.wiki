# User Guide

This guide covers the controls and workflows documented in the repository. Exact labels can differ by screen or update. The current live website was not independently tested while this guide was prepared.

## 1. Open the website

Open the [Medical Admission Tracker website](https://serakib.github.io/Medical-Admission-Tracker/) in a current browser. An internet connection is required for the hosted site and its CDN-loaded assets. Some profile or leaderboard functions may also require a reachable and correctly configured Firebase project.

## 2. Navigate the interface

The repository source includes desktop navigation and a mobile menu. Visible destinations include:

- **হোম (Home):** the main dashboard.
- **প্রশ্ন ব্যাংক (Question Bank):** browse questions and use available search/filter and answer-display controls.
- **প্র্যাকটিস (Practice):** practise questions outside the leaderboard-scoring flow.
- **মডেল টেস্ট (Model Test):** configure and begin a supported model-test session.
- **বিগত বছরের প্রশ্ন (Previous Year Questions):** choose a year when options are available.
- **Leaderboard:** view the ranking interface.
- **Profile:** open the student profile interface.
- **মান বণ্টন ও নিয়মাবলী (Syllabus / rules):** review displayed distribution and examination guidance.
- **Contact:** navigate to the contact section.

On a phone, use the mobile menu if the desktop navigation is collapsed. If an item does not respond, reload the page once and report which item failed.

## 3. Use the Question Bank

1. Open **Question Bank**.
2. Browse the displayed questions or enter a keyword and choose any available subject/year/source filters.
3. Review the question and its choices.
4. Use the available answer control to reveal or hide the answer.
5. Continue studying without starting an examination if that option is available.

**Input:** search text, filters, and answer-display actions. **Output:** matching question material. Exact filter options depend on the current data and implementation.

## 4. Use Practice Lab

1. Open **Practice**.
2. Follow the on-screen instructions to start or continue a practice session.
3. Select an answer and use the available navigation controls to move between questions.
4. Review feedback or the practice score displayed by the page.

The repository describes Practice Lab as a learning mode that does not award leaderboard points. Verify that the displayed behavior matches this description before relying on it.

## 5. Start a random test or model test

1. Choose the random mixed-test or model-test flow from the home/navigation area.
2. Select a subject and any question-count or time-limit option offered by the interface.
3. Read the on-screen instructions before starting.
4. Answer each question. Use question navigation/palette controls where shown.
5. Mark questions for review if the control is available; clear a selected answer only where supported.
6. Submit the test using the interface's submission control.
7. Review the score summary and detailed answer review.

The repository README documents +1 for correct, −0.25 for incorrect, and 0 for unanswered. It also describes a 100-MCQ, 60-minute format and a passing score of 40. **These are not a guarantee of the current official examination rules.** Check the relevant official circular before preparing around a particular format.

## 6. Use Previous Year Questions

1. Open **Previous Year Questions**.
2. Choose an available examination year.
3. Read the question material, or start a quiz if the interface offers that option.
4. Compare your responses with the provided answers/explanations.

This documentation has not audited every question's source or answer. Cross-check uncertain material against reliable official or educational references.

## 7. Profile, login, and guest use

The repository documents guest mode and a login/sign-up interface. The Firebase setup notes state that guest mode remains available even if Firebase is unavailable.

1. Open **Profile** or choose the login/sign-up option if you want to use account-based features.
2. Follow the page's actual prompts. Do not share your password with anyone.
3. If sign-in fails, use guest mode when available and check whether the service is temporarily unavailable.
4. Do not create accounts using someone else's email or personal information.

Profile metrics described by the repository include questions practised, examination attempts, best score, average accuracy, progress/performance statistics, and recent examination history. Availability and persistence need live verification.

## 8. Leaderboard

Open **Leaderboard** from the navigation. The repository says the leaderboard uses eligible Challenge Quiz points and that Firestore is the source of truth while LocalStorage is used as a quick UI cache. Refreshing or revisiting the page may prompt a data refresh. If rankings appear stale or unavailable, do not assume the result is final; report the issue without posting account credentials or private data.

## 9. Mobile and desktop use

The page includes viewport metadata and a mobile navigation drawer. For a better experience:

- Use an up-to-date browser and a stable internet connection.
- On a phone, use the mobile menu and scroll vertically where necessary.
- On desktop, use the main navigation to move between views.
- Zoom in for readability if needed, but report clipped controls or horizontal overflow.
- If styles or icons are missing, check whether content-blocking settings or the network are blocking CDN resources.

Responsive behavior has not been formally tested across every device. Report the browser version, device class, and approximate viewport width when describing a layout issue.

## 10. Troubleshooting

| Problem | What to try |
|---|---|
| Page does not open | Check the URL and internet connection; reload; try a current browser. If it remains unavailable, report the time and error. |
| Page is unstyled or icons are missing | Check network access to required CDN resources; reload without aggressive content blocking; inspect the browser console if comfortable. |
| A menu item does nothing | Reload once, try the same action in another current browser, and report the exact label and steps. |
| Search returns no questions | Clear filters and try a shorter keyword; the dataset may not contain a match. |
| Test timer/results seem wrong | Record the test mode and steps; do not treat the score as official. Report the issue with sensitive data removed. |
| Login or profile does not work | Try guest mode if available. Firebase project setup, authentication settings, network access, or Firestore rules may be responsible. Never send your password in a report. |
| Leaderboard does not update | Refresh the view and retry later. A browser cache may show an earlier snapshot while the remote data is unavailable. |
| Questions or admission rules appear outdated | Compare with the latest official admission circular; report the exact item and a reliable reference. |

## 11. Report a bug or suggest an improvement

Use the repository's [Issues page](https://github.com/serakib/Medical-Admission-Tracker/issues) if issues are enabled. Before submitting:

1. Search existing issues to avoid duplicates.
2. Provide a short title, the affected page/feature, steps to reproduce, expected behavior, actual behavior, and browser/device details.
3. Include a screenshot only after removing names, email addresses, account IDs, or other private information.
4. Never include passwords, private keys, access tokens, or full private account data.
5. For an outdated question or admission rule, cite the official source and its publication date.

## 12. Admission-related precautions

Medical admission dates, eligibility, exam structure, fees, and official marks rules may change between admission years. Verify all consequential details with the responsible official authority. Use the website for practice and revision; do not rely on it as the sole source for application or eligibility decisions.
