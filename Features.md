# ✨ Features Overview

Medical Admission Pro-তে পড়াশোনা, practice এবং progress tracking-এর বিভিন্ন অংশ একসঙ্গে রাখা হয়েছে।

## 📊 Dashboard
নিজের preparation statistics ও available practice section-এ দ্রুত যাওয়া যায়।

## 📚 Question Bank
- Subject, year, source ও keyword অনুযায়ী প্রশ্ন খোঁজা।
- Available প্রশ্নের answer show/hide করে পড়া।
- Exam না দিয়েও প্রশ্ন অনুশীলন।
- Previous-year প্রশ্ন ও practice প্রশ্ন আলাদা করে চেনা।

## 🧠 Practice Lab
- আলাদা practice environment-এ প্রশ্ন solve।
- Wrong ও review করা প্রশ্ন পুনরায় দেখা।
- Available correct answer ও বাংলা explanation review।
- প্রয়োজন হলে saved practice history clear করা।

## 🧪 Examination
- Random mixed test।
- Full Model Test।
- Previous Year Questions।
- Custom Practice Exam।
- Countdown timer, question palette, mark for review এবং submit flow।

## 📈 Results
- Total score ও percentage।
- Correct, wrong ও unanswered count।
- Negative marking-এর হিসাব।
- Exam time ও available subject-wise performance।
- নিজের উত্তর এবং সঠিক উত্তর review।

## 👤 Profile
- Guest ও registered account options।
- Profile information।
- Exam history, best score ও average accuracy।
- XP, Level, Rank, RP এবং streak progress।

## 🏆 Leaderboards & Friends
- Weekly, Monthly ও All-time progress view (যে period live interface-এ available)।
- Friends leaderboard।
- Student search এবং friend request flow।

## 🔔 In-site Notifications
Website-এর bell/notification center-এ activity ও trophy-related update দেখা যায়। এটি browser/app-এর ভিতরের notification feed; OS বা browser push notification নয়।

Feature availability ও exact behaviour release-এর সঙ্গে পরিবর্তিত হতে পারে। Technical behaviour-এর জন্য [API documentation](https://github.com/serakib/Medical-Admission-Tracker/blob/main/GLOBAL_LEADERBOARD_API.md) এবং live website দেখো।




This page distinguishes features documented in the repository from features that have been tested live. The README, `index.html`, and `FIREBASE_SETUP.md` were available for inspection, but the live website could not be opened during this documentation pass. As a result, source-documented features are **not** represented as end-to-end tested.

## Feature checklist

| Feature | Purpose and use | Inputs / outputs | Status and limitations |
|---|---|---|---|
| Home / dashboard | Entry point to study modes, subject options, and performance-related areas. Open the home view, then choose an available section. | User selection; a dashboard and navigation options are displayed. | **Documented in README and source markup.** Live interaction needs verification. |
| Question Bank | Browse questions and, where the available controls support it, search by keyword, subject, year, or source; filter results; reveal or hide answers; study without starting an exam. | Search terms, filters, and answer-display choices; matching questions and answers. | **Documented in README.** Exact filter choices and question-data coverage may change; test current data. |
| Practice Lab | Practise questions in a dedicated learning view and move between questions without earning leaderboard points. | Answer choices and navigation; practice feedback/score elements are shown by the page. | **Documented in README and page markup.** The exact scoring/reset behavior needs live testing. |
| Random Mixed Test | Start a randomized question session across subjects or a selected subject, where options are available. | Subject/mode and supported test settings; questions and results. | **Documented in README.** Randomization and available question counts need live testing. |
| Full Model Test | Practise in an examination-style session, using supported question counts and time limits. | Test settings and answer selections; submitted results. | **Documented in README.** Do not assume settings match the current official exam. |
| Previous Year Questions | Select an available examination year to review question material or start a quiz. | Selected available year and answers; question view or quiz results. | **Documented in README.** Question provenance and every answer were not independently audited in this Wiki task. |
| Timed examination | Use a countdown timer, move between questions, inspect the question palette, mark questions for review, clear an answer where supported, and submit. | Answers, navigation/review choices, and time; final result. | **Documented in README.** Live timer accuracy, submission handling, and edge cases need testing. |
| Negative marking | Apply the scoring scheme described in the repository README. | Correct/incorrect/unanswered responses; calculated score. | README states +1.00 / −0.25 / 0.00. Confirm rules against the official circular for the relevant year. |
| Results and analysis | Review final score, percentage, correct/incorrect/unanswered counts, negative marks, time spent, subject analysis, and answer explanations. | Submitted exam answers; summary and answer-review output. | **Documented in README.** Calculation correctness and explanation coverage need tests. |
| Student Profile | Begin as a guest or use the login/sign-up interface; inspect practice/test metrics and recent history when available. | Account or guest state and activity; profile metrics/history. | **Documented in README/source.** Account persistence and privacy behavior depend on Firebase configuration and rules. |
| Question coverage tracking | See coverage/attempt information and focus practice on unseen questions where supported. | Prior attempts and question bank; coverage and history summaries. | **Documented in README.** Exact counting rules and persistence need verification. |
| Leaderboard | View rankings and aggregate quiz participation/performance information. | Saved eligible challenge points/statistics; leaderboard entries. | **Documented in README and Firebase setup notes.** Firestore is described as the source of truth, with a browser cache. Security of client-submitted points must be reviewed before high-stakes use. |
| Syllabus and examination guidelines | Read subject-wise marks distribution and exam guidance shown by the site. | No required input; guidance is displayed. | **Documented in README/source.** Always cross-check with the latest official circular. |
| Mobile navigation | Source markup includes a mobile drawer with navigation to home, question bank, practice, model test, previous-year questions, leaderboard, profile, syllabus/rules, and contact. | Tap a menu item; corresponding view should open. | **Visible in source markup.** Real-device layout and menu behavior need verification. |
| Contact section | Reach the site's contact section using the navigation control. | Navigation action; contact content is displayed if the section loads. | **Visible in source markup.** The available contact channels and delivery behavior need live verification. |

## Documented examination setup

The repository README lists this subject-wise distribution:

| Subject | Marks shown in repository README |
|---|---:|
| Biology | 30 |
| Chemistry | 25 |
| Physics | 20 |
| English | 15 |
| General Knowledge (GK) | 10 |
| **Total** | **100** |

The README also describes 100 MCQs, 60 minutes, a passing score of 40, and this score calculation:

| Response | Marks shown in repository README |
|---|---:|
| Correct | +1.00 |
| Incorrect | −0.25 |
| Unanswered | 0.00 |

These are implementation/documentation details, not a substitute for current admission rules.

## Needs Verification

The following items could not be independently established through a live session:

- Whether each listed feature is fully available and working on the live site today.
- Whether all search/filter combinations work across the full question dataset.
- Whether result calculations are correct for edge cases, interrupted sessions, or unanswered questions.
- Whether all profile metrics/history persist as expected across browsers and devices.
- Whether current leaderboard rules fully prevent duplicate, forged, or unauthorized score submissions.
- Whether a visible setting lets users switch theme; dark-mode classes/styles exist, but the available inspection did not verify the toggle behavior.
- Exact data export, offline, synchronization, account-deletion, or password-recovery capabilities; do not assume these exist.
- Mobile and desktop accessibility, performance, and browser compatibility.

## Testing checklist for maintainers

- [ ] Load the home page and open each navigation destination.
- [ ] Search and filter the question bank using valid, empty, and unmatched terms.
- [ ] Reveal/hide answers and check that displayed question data is consistent.
- [ ] Start Practice Lab and confirm that practice does not award leaderboard points.
- [ ] Run a test with correct, incorrect, and unanswered questions; verify result calculations.
- [ ] Check countdown behavior, navigation, review flags, answer clearing, and submission.
- [ ] Compare result summaries with subject-level counts and detailed answer review.
- [ ] Check guest mode and sign-in/sign-up only against a properly configured test Firebase project.
- [ ] Verify that profile/leaderboard reads and writes obey Firestore rules.
- [ ] Test narrow phone screens, keyboard navigation, and a current desktop browser.
