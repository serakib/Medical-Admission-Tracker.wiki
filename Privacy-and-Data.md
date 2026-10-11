# Privacy and Data

This page records what could be established from the repository README, visible source, and `FIREBASE_SETUP.md`. It is **not a formal privacy audit**. The live site could not be independently exercised during preparation, and some behavior may be implemented in scripts or Firebase settings that were not fully inspectable.

## Summary

| Area | What the available evidence says | Status |
|---|---|---|
| Firebase SDK | `index.html` imports Firebase App, Authentication, and Cloud Firestore compatibility SDKs, version 10.14.1, plus `js/firebase-config.js`. | Source-confirmed. |
| Cloud database | `FIREBASE_SETUP.md` identifies `students/{uid}`, `leaderboard/{uid}`, and `quizAttempts/{uid_timestamp}` paths. | Documented by project setup notes; actual production rules/data were not audited. |
| Browser storage | Setup notes say the last saved leaderboard is loaded from LocalStorage as a quick display cache and is refreshed from Firestore. | Documented; exact keys/retention are not established here. |
| Account/authentication | README describes guest access and login/sign-up; Firebase Auth is imported. | Source/documentation evidence; deployed auth settings need verification. |
| Cookies and session persistence | No complete cookie inventory or authentication persistence audit was available. | **Needs Verification.** |
| Analytics and tracking | A Google site-verification meta tag is present in the source inspected. That tag alone does not establish use of Google Analytics. No complete analytics/network audit was performed. | **Needs Verification.** |
| Third-party assets | The page imports Tailwind CSS from a CDN, Firebase SDKs from `gstatic.com`, Font Awesome from `cdnjs.cloudflare.com`, and fonts from Google Fonts. | Source-confirmed imports; current requests should be rechecked. |
| Export/deletion | No verified user-facing export or complete account/cloud-data deletion workflow was established. | **Needs Verification.** |

## What information may be involved?

The repository documentation indicates that the application may process or store:

- Account-related information handled by Firebase Authentication when a user signs in or signs up.
- Student profile data under a Firebase Firestore path documented as `students/{uid}`.
- Aggregated quiz points/statistics under `leaderboard/{uid}`.
- Quiz-attempt information under a documented `quizAttempts/{uid_timestamp}` path, described as helping prevent duplicate submissions.
- Browser-side cached leaderboard data in LocalStorage.
- Answers, practice activity, and score/progress information needed to produce results or profile metrics.

The precise fields, retention periods, access permissions, logging, and whether every activity listed above is stored remotely are **Needs Verification**. Do not infer that the site collects no data or that every item is always saved.

## Browser storage versus server storage

The project setup notes state that the leaderboard displays the last saved snapshot from LocalStorage immediately and then refreshes from Firestore. The same notes identify Firestore as the leaderboard source of truth. This means at least one feature is documented as using both browser-side caching and a remote database.

The exact LocalStorage keys, cleanup schedule, other browser-storage usage, and persistence after sign-out were not established. Do not assume that all application data stays only on the user's device.

## Firebase and third-party services

The visible `index.html` imports Firebase App/Auth/Firestore SDKs and the project configuration file `js/firebase-config.js`. The repository's Firebase setup guide describes student/profile, leaderboard, and quiz-attempt records.

The page also loads frontend assets from external CDN/font services. When a browser requests these assets, those providers may receive ordinary connection metadata according to their own systems and applicable policies. This documentation does not make claims about each provider's retention or use of such information; consult their current policies separately.

The Firebase Web SDK configuration used in a browser is not the same as a Firebase Admin SDK private key. However, database security must be enforced by Firebase Authentication, Firestore Security Rules, and trusted server-side logic where needed. The repository's own setup notes warn that client-written quiz points should ideally be moved to a trusted server/Cloud Function before treating the leaderboard as a high-stakes competitive system.

## Cookies, analytics, and tracking

**Needs Verification.** The inspected material was not sufficient to enumerate all cookies, authentication/session persistence mechanisms, analytics tools, or network tracking behavior. Do not publish a statement such as “no tracking is used” without a full current-code and network review.

To verify this responsibly, a maintainer should:

1. Review every script loaded by `index.html`, including `js/firebase-config.js` and any other JavaScript files actually imported.
2. Check Firebase Authentication persistence settings and Firestore/network behavior.
3. Inspect browser developer tools for cookies, LocalStorage, SessionStorage, IndexedDB, and network requests during guest and signed-in flows.
4. Check Firebase Console configuration and any configured analytics, logging, or monitoring products.
5. Document the reviewed date, exact behavior, purpose, and retention/deletion procedure.

## Clearing browser data

A user may clear the browser's site data for the website through their browser settings. This can remove locally cached website data and may sign the user out, depending on the browser and authentication persistence configuration.

**Important:** Clearing browser data does not necessarily delete a profile, leaderboard record, or quiz-attempt document stored in Firestore. No complete account/cloud-data deletion workflow was verified in this review. Ask the project maintainer for the current deletion process through a suitable private contact channel; do not post passwords, access tokens, or sensitive personal details in public issues.

## Security and privacy limitations

- Firebase configuration, Authentication settings, and Firestore Security Rules must be checked in the deployed project; source files alone do not prove server-side access is correctly restricted.
- Browser-side validation is not sufficient to secure leaderboard points or other sensitive records.
- Shared-device users should sign out where appropriate and avoid saving passwords on public computers.
- Do not submit passwords, private credentials, or unnecessary personal information in issue reports.
- No security guarantee, backup promise, or data-recovery guarantee is made by this page.

## Items the maintainer should verify

- [ ] Current fields stored in student, leaderboard, and quiz-attempt records.
- [ ] Firestore Security Rules in the deployed Firebase project.
- [ ] Firebase Authentication providers and persistence settings.
- [ ] All LocalStorage, SessionStorage, IndexedDB, and cookie use across every loaded script.
- [ ] Whether analytics, monitoring, or additional external services are enabled.
- [ ] Retention and deletion behavior for remote and browser-cached data.
- [ ] User-facing privacy notice and contact process, if applicable.
- [ ] Current third-party asset list and provider policies.
