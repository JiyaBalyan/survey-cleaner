# Survey Cleaner

**Clean your survey effortlessly, even with 10,000s of responses.** Less time, less effort, and data that is ready to use.

| | |
|---|---|
| **Website** | [surveycleaner.web.app](https://surveycleaner.web.app) |
| **Android app** | [Download Survey-Cleaner.apk](https://github.com/JiyaBalyan/survey-cleaner/raw/main/Survey-Cleaner.apk) · [how to install it](#android-app) |
| **Computer** | Open the website in Chrome or Edge and press the install button in the address bar |

![A short look at the app](pictures/demo.gif)

[Watch the full video](survey-cleaner-demo.mp4) · [How to use it](how-to-use.md) · [One-page summary (PDF)](survey-cleaner-summary.pdf)

The survey in the video is made up.

## The problem

Everyone plans for the survey. Nobody plans for what comes after it. The responses arrive and the sheet is a mess: the same person twice, test entries, and "Delhi", "delhi" and "Dellhi" counted as three places. So you correct it by hand, row after row, and by the third evening you are no longer sure what you have already fixed. With 50 responses that is tiring. With 10,000 it is not realistic.

Survey tools such as Google Forms collect answers. They do not check whether the answers can be trusted. People answer twice, fail attention checks or pick the same answer all the way down, and some questions are worded the opposite way. Cleaning this by hand takes hours, and it is easy to do it differently each time or to forget what was removed.

## What it does

1. **Upload** an Excel, CSV or Google Forms file.
2. **Review** a few yes or no questions. Each has an answer already chosen.
3. **Download** clean data for Excel, SPSS, R and other programs, with a report.

![Reviewing](pictures/review.png)

It finds repeated and test responses, turns opposite questions around, works out scores and their reliability (Cronbach's alpha), and compares groups with a suitable test. It always shows who was left out and why.

![The result](pictures/download.png)

## Tested

By people, on real surveys, with tens of thousands of responses.

## Android app

Needs Android 10 or newer, Chrome and the internet.

1. On the phone, open this page and press [Download](https://github.com/JiyaBalyan/survey-cleaner/raw/main/Survey-Cleaner.apk).
2. Open the downloaded file.
3. If the phone asks, allow installing from this source, then press **Install**. Android asks this for every app that does not come from the Play Store.

The app opens the same website, so it always has the newest version.

## Decisions behind it

- **People are kept unless there is a clear reason.** Most warnings only point someone out. The researcher decides.
- **Names and emails stay out of the clean data** unless the researcher keeps them.
- **The survey never leaves the device.** All the cleaning runs inside the browser.
- **Every rule has a written reason**, with the research behind it: [how it decides](how-it-decides.md).

## How it is made

A website that also installs as an app. The cleaning is written in Python and runs in the browser with Pyodide, pandas and NumPy. About 350 automatic tests check the rules, the statistics and the accounts.

The code is private. If you are an employer or a teacher, write to jiyabalyan.jb@gmail.com to see it.

## Rights

Copyright 2026 Jiya Balyan. All rights reserved.
