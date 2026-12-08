# WebSec Academy

A free-resource, self-paced, video-first web application security learning website, styled after the existing Bug Bounty Academy. No timers, deadlines, registration requirements for the website, or locked lessons.

## Curriculum

37 modules across six independent phases:

1. Fundamentals (networking, Linux, HTTP, JavaScript, SQL, Python and Git)
2. CWES-aligned web exploitation and vulnerability assessment
3. BSCP-aligned Burp Suite and practical web security
4. API Security (REST, GraphQL, OAuth, JWT, authorization)
5. CWEE-aligned advanced exploitation
6. OSWE-aligned optional source code auditing

## Features

- Responsive security dashboard with dark and light themes
- Searchable pathway and individual lessons
- Links to video discovery, primary documentation and authorized labs
- Practice checkpoints and manually marked lesson completion
- Local browser-based progress and private notes
- JSON progress export and import
- Markdown vulnerability report builder
- GitHub Pages-compatible static site; no backend or paid dependencies

## Resource transparency

The long-term curricular design target is 60–70% video-based instruction (nominally 65%). **This first version supplies specific-topic video-search links rather than independently reviewed and rated individual watch URLs.** Accordingly it does not claim that every video has been selected by view count, ratings, freshness, or verified feedback. The main practical resources are PortSwigger Web Security Academy, OWASP crAPI/Juice Shop/WebGoat, OverTheWire and other free training materials. Some third-party providers require a free account, and some advanced features/labs may be paid; the academy itself does not require purchases.

Skill alignments are independent preparation, not official certification courses. Official certification exams are generally paid.

## Publishing on GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save. After GitHub completes the deployment, the expected public address is:

https://root-prince06.github.io/WebSecAcademy/

## Privacy and ethical use

All progress is stored in this browser's localStorage and can be lost when storage is cleared. Export JSON backups regularly. Do not enter passwords or sensitive third-party data in notes or reports. Test only targets you own or have explicit authorization to assess.

## Source

- index.html — static page shell
- styles.css — responsive dark/light layout
- curriculum.js — learning phases and curated resources
- app.js — lessons, state, tracking and export/import

The reference project https://github.com/root-prince06/BugBountyAcademy was not modified.
