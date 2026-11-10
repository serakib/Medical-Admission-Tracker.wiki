# ❓ FAQ & Troubleshooting

## Website update হয়েছে, কিন্তু backend behaviour বদলায়নি কেন?
Frontend GitHub Pages থেকে publish হয়। Apps Script backend আলাদাভাবে deploy করতে হয়। GitHub commit করলেই existing Apps Script Web App নতুন source চালায় না। [Deployment Guide](Deployment-and-Operations) দেখো।

## Leaderboard পুরোনো data দেখাচ্ছে কেন?
Network বা API response delay হলে cached leaderboard দেখা যেতে পারে। Refresh করে আবার চেষ্টা করো। Exam submit করার পর reward না দেখালে একই exam পুনরায় submit কোরো না; আগে profile ও exam history যাচাই করো।

## Friends notification অন্য device-এ sync হচ্ছে না কেন?
Registered account-এর notification state Firestore-এ sync হতে পারে। প্রয়োজনীয় Firestore rule merge ও deploy না থাকলে local fallback ব্যবহার হতে পারে। [Friends & Notifications](Friends-and-Notifications) দেখো।

## Guest account অন্য browser-এ দেখাচ্ছে না কেন?
Guest identity browser storage-এ রাখা token-এর সঙ্গে যুক্ত। অন্য browser/device-এ আলাদা Guest session হতে পারে। দীর্ঘমেয়াদি continuity-এর জন্য registered account ব্যবহার করো।

## “There aren't any published security advisories” কেন দেখায়?
কারণ repository-এর জন্য বর্তমানে কোনো public security advisory প্রকাশিত নেই। এটা কোনো security scan report নয় এবং site নিরাপদ—এমন certification-ও নয়। Vulnerability report করা ও advisory publish করা আলাদা বিষয়। বিস্তারিত [Security & Privacy](Security-and-Privacy)।

## Website-এ admission marks বা duration কি official?
Website-এ প্রদর্শিত guideline পরিবর্তিত হতে পারে। সংশ্লিষ্ট শিক্ষাবর্ষের official admission circular-ই authoritative।

## Question Bank-এ নতুন প্রশ্ন কীভাবে যোগ হয়?
Question collection repository-র questions.json file-এ রাখা হয়। Source, year ও answer যাচাই ছাড়া প্রশ্ন যোগ করা উচিত নয়। [Question Bank](Question-Bank) দেখো।

## Bug report কোথায় করব?
[Bug Report form](https://github.com/serakib/Medical-Admission-Tracker/issues/new?template=bug_report.yml) ব্যবহার করো। Password, token বা private student data attach কোরো না।

## আরও সাহায্য
আগে [Getting Started](Getting-Started) ও সংশ্লিষ্ট technical guide দেখো। না মিললে নতুন Issue তৈরি করো।



# Frequently Asked Questions

## What is Medical Admission Tracker?

It is a browser-based practice and revision platform for students preparing for medical admission examinations in Bangladesh. The repository also uses the names Medical Admission Pro with Rakib and Medical Admission Tester.

## Who can use it?

It is intended for HSC Class XI/XII students, medical admission candidates, and learners who want to practise MCQs and review test results.

## Is it an official admission website?

No official-admission-authority status is documented. Treat the website as a study tool and verify deadlines, eligibility, application requirements, fees, syllabus, and exam rules with the relevant official authority.

## Which features are available?

The repository documents a question bank, practice area, random tests, model tests, previous-year-question flows, timed examinations, result analysis, profile options, coverage tracking, a leaderboard, and syllabus/rules content. Not every feature was tested on the live site during preparation of this Wiki. See [Features](Features) for status and caveats.

## Does the website save user information?

The repository documents Firebase Authentication/Firestore use for account-related and student/leaderboard data. Its setup notes also describe a LocalStorage cache for leaderboard display. Exact fields, retention, cookies, and deletion behavior need verification. See [Privacy and Data](Privacy-and-Data).

## Can I use it on a phone?

The source includes viewport metadata and a mobile navigation menu. Responsive behavior has not been certified on every device, so use a current browser and report any clipped controls or layout problems.

## What if the website stops working?

Check your internet connection, verify the URL, reload once, and try a current browser. If the issue continues, report the time, affected feature, browser/device, and steps to reproduce. Do not include passwords or private information.

## How do I report a bug?

Use the [repository Issues page](https://github.com/serakib/Medical-Admission-Tracker/issues) if issues are enabled. Search for a similar report first, then provide a clear title, reproduction steps, expected and actual behavior, and non-sensitive diagnostic details.

## How can I suggest a feature?

Open an issue describing the problem the idea would solve, who would benefit, and an example of the desired behavior. Check existing issues first and follow the repository's contribution guidance. The project's visible license is proprietary, so do not assume you have permission to redistribute or modify project code.

## Where should I verify admission deadlines and eligibility?

Use the official admission circular and official website of the relevant authority for the current admission year. Check the issue date and the year to ensure that it applies to your cycle.

## What if information appears outdated?

Check it against an official current source, then report the specific page/item and link or citation to the official notice. Avoid reposting personal information from applications or accounts.

## Is the score shown by the website an official score?

No. Scores are practice feedback from the website. The repository README documents a particular marks distribution and negative-marking scheme, but the actual official rules can change. Follow the official circular for your exam year.

## Does the app work without Firebase?

The repository's `FIREBASE_SETUP.md` says guest mode remains available if Firebase is unavailable. Account/profile/leaderboard behavior may be limited when Firebase is not configured or reachable. The current live behavior still needs verification.

## Can I clear or delete my data?

You can clear the browser's site data through browser settings, but this may only remove local caches and sessions; it does not necessarily delete records in Firestore. A complete user-facing account/cloud-data deletion process was not verified. Consult the maintainer through an appropriate private channel.
