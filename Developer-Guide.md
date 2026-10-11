# Developer Guide

This guide is based on the repository's visible file list, `index.html`, README, and Firebase setup notes. The deployed website was not independently run during this documentation pass; items that depend on repository settings or uninspected files are marked **Needs Verification**.

## Repository

- **Source:** https://github.com/serakib/Medical-Admission-Tracker
- **Live site:** https://serakib.github.io/Medical-Admission-Tracker/

## Project structure

The repository's visible root listing includes the following files and folders:

```text
Medical-Admission-Tracker/
├── .github/workflows/          # Workflow folder; exact deployment workflow needs verification
├── js/
│   └── firebase-config.js      # Imported by index.html
├── CODE-OF-CONDUCT.md
├── CONTRIBUTING.md
├── FIREBASE_SETUP.md
├── LICENSE
├── QUESTION_BANK_GUIDE.md
├── README.md
├── index.html                  # Main page and substantial inline application markup/scripts
├── question-bank-info.json     # Question-bank metadata/info
├── questions.json              # Question data
├── robot.txt                   # Present under this exact name; purpose/name should be checked
├── script.js                   # Present in repository; current-page loading status needs verification
├── sitemap.xml
└── style.css                   # Main stylesheet imported by index.html
```

This list is based on the file list visible during inspection. It may not include every nested file, and the `.github/workflows/` contents were not fully inspected. Do not assume that `script.js` is loaded by the current page without checking the current HTML references.

## Technologies and external dependencies

Visible `index.html` imports or configures:

- HTML5, CSS, and browser JavaScript.
- Tailwind CSS through `https://cdn.tailwindcss.com`.
- Firebase App, Firebase Authentication, and Cloud Firestore compatibility SDKs, version `10.14.1`, from `gstatic.com`.
- `js/firebase-config.js` for Firebase client configuration.
- Font Awesome `6.4.0` via cdnjs.
- Noto Sans Bengali and Noto Sans fonts from Google Fonts.
- `style.css` as the project stylesheet.

No Node.js package manifest was visible in the root listing. A Node/npm build step is therefore **not established** by the available evidence.

## Prerequisites

- Git, or a way to download the repository ZIP.
- A current browser.
- A local static web server for testing files and JSON requests over HTTP.
- If testing account/profile/leaderboard functions, an appropriately configured Firebase test project with Authentication and Firestore enabled.

You do not need to install Node.js merely to serve the static files unless a later revision adds a build tool.

## Clone or download

### Clone with Git

```bash
git clone https://github.com/serakib/Medical-Admission-Tracker.git
cd Medical-Admission-Tracker
```

### Download ZIP

Open the [repository](https://github.com/serakib/Medical-Admission-Tracker), select **Code**, choose **Download ZIP**, and extract it to a working directory.

## Run locally

From the extracted or cloned repository root, start a basic local HTTP server with Python 3:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` in the browser. Stop the server with `Ctrl+C` when finished.

A static server is preferable to opening `index.html` directly as a `file://` URL because browser security restrictions can affect relative data requests and other web features.

### Firebase-dependent testing

The current `index.html` imports `js/firebase-config.js`. The repository's `FIREBASE_SETUP.md` describes enabling Email/Password Authentication and creating a Firestore database for the documented application paths. Before testing those features:

1. Use a dedicated development/test Firebase project when possible.
2. Confirm that the client configuration points to the intended project.
3. Enable only the necessary Authentication methods.
4. Apply restrictive Firestore Security Rules; do not use permissive development rules for production.
5. Verify guest mode when Firebase is unavailable, as the setup notes say it should remain available.

Read the repository's [Firebase setup notes](https://github.com/serakib/Medical-Admission-Tracker/blob/main/FIREBASE_SETUP.md) before changing its Firebase behavior.

## Make changes safely

1. Create a feature branch rather than editing the deployment branch directly.
2. Keep changes focused and document why they are needed.
3. Do not edit the live website through unrelated or generated changes.
4. Preserve the expected JSON structure in `questions.json` and `question-bank-info.json`; consult `QUESTION_BANK_GUIDE.md` before changing question data.
5. If editing `index.html`, check all navigation handlers and imported scripts/styles.
6. Test both guest and configured Firebase flows if the change affects accounts or remote data.
7. Never commit passwords, Firebase Admin SDK credentials, service-account files, private keys, or access tokens.
8. Review `LICENSE` before reusing or redistributing project code; the visible license is proprietary rather than a general open-source license.

## Testing checklist

- [ ] Page loads with no uncaught browser-console errors.
- [ ] Main and mobile navigation open the correct views.
- [ ] Question data and metadata JSON files load correctly.
- [ ] Question-bank search/filter and answer controls behave as expected.
- [ ] Practice, random-test, model-test, and previous-year flows start correctly.
- [ ] Timer, review marking, answer clearing, and submission behave correctly.
- [ ] Score, percentages, correct/incorrect/unanswered totals, and subject summaries agree.
- [ ] Profile metrics and recent history are sensible.
- [ ] Guest mode works as expected.
- [ ] Authentication and Firestore rules are tested with non-production data.
- [ ] Leaderboard writes cannot be forged or duplicated through simple client manipulation.
- [ ] Phone and desktop layouts remain usable.
- [ ] External CDN failure produces understandable behavior where practical.

## Deployment through GitHub Pages

The repository's configured live URL is `https://serakib.github.io/Medical-Admission-Tracker/`. The source repository contains a `.github/workflows/` directory, but the exact deployed workflow and Pages settings were not confirmed during this inspection.

To verify or deploy a change:

1. Open the [repository](https://github.com/serakib/Medical-Admission-Tracker).
2. Open **Settings → Pages** and inspect the configured build/deployment source.
3. If Pages is configured to deploy from a branch, confirm the selected branch and folder (for example, `main` and `/root`) match the intended site files.
4. If Pages is configured through GitHub Actions, inspect the actual workflow file under `.github/workflows/` and follow its requirements.
5. Commit and push only after local checks pass.
6. Open the Actions/Pages deployment status and verify the site URL after deployment.
7. Test the deployed site separately from local files, especially Firebase sign-in, Firestore permissions, relative asset paths, and the question dataset.

Do not change the deployment source based on this guide alone. First confirm the current repository settings and workflow.

## Common issues

| Symptom | Checks |
|---|---|
| JSON files do not load locally | Serve the project over HTTP, check the network panel, verify relative paths and JSON syntax. |
| Styles/icons/fonts are missing | Confirm internet access to CDN providers and inspect failed requests. |
| Firebase calls fail | Verify the intended project config, enabled Auth provider, Firestore database, domain authorization, and Security Rules. Never solve this by making production rules public. |
| Sign-in works locally but not on Pages | Review Firebase authorized domains and the deployed site's actual host/path. |
| Leaderboard is stale | Check Firestore availability and the documented LocalStorage cache behavior; verify that reads/writes are allowed by rules. |
| GitHub Pages shows old content | Confirm the correct branch/workflow, inspect deployment status, then reload without a stale browser cache. |
| A file seems unused | Search current `index.html` and scripts for actual references before deleting or changing it. |

## Browser compatibility

A current Chromium-based browser, Firefox, Safari, or Edge is a sensible testing target, but formal compatibility certification was not found. Because the page relies on JavaScript and external assets, test both the normal online experience and failure cases where a CDN or Firebase service is unavailable.

## Credential and API-key safety

Firebase Web SDK configuration is intended to be present in client applications and is not equivalent to an Admin SDK private key. It still needs correctly configured security rules. Never commit service-account JSON files, private keys, Admin SDK credentials, passwords, or access tokens. Do not expose private configuration values in screenshots or public issue reports.
