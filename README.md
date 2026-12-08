# WebSec Academy

Free, responsive, practical web application security and bug bounty learning roadmap. Self-paced, with no deadlines or account required to use the website.

## Curriculum

The original 37 lessons and six tracks remain at their original IDs for progress continuity. This upgrade adds 42 new topic-specific lessons, bringing the total to **79 lessons across seven tracks**:

1. Fundamentals: DNS, web architecture, browser security, storage and backend boundaries.
2. CWES-aligned: CSRF, command injection, redirects, information disclosure, subdomain takeover indicators, parameter pollution and JavaScript analysis.
3. BSCP-aligned: CORS, clickjacking, DOM, WebSockets, web cache deception, Burp Community/Pro differences and unseen lab practice.
4. API Security: inventory/versioning and unsafe consumption of third-party APIs.
5. CWEE-aligned: advanced XSS, second-order injection, server-side prototype pollution and request parsing.
6. OSWE-aligned (optional): dedicated PHP, Python, Java, Node.js and ASP.NET code audit studies plus patch analysis.
7. Bug Bounty Operations (parallel from the CWES phase): 12 practical lessons in policy, recon, mapping, hunting, severity, reporting, triage and disclosure.

## Features

- Original progress key `websec-academy-v1` and original 37 lesson IDs maintained.
- Seven searchable tracks, responsive dark/light UI, bookmarks through browser notes and JSON progress export/import.
- Original direct embedded videos retained; new topics default to official documentation and authorized labs rather than unverified YouTube IDs.
- Topic-specific practical exercises with evidence deliverables for all added lessons.
- Dedicated tool library with 15 official setup/documentation links and controlled hands-on tasks.
- 12-question scenario assessment with instant scored feedback and explanations, resettable and without a timer.
- Vulnerability report builder (Markdown) and local notes.
- All resources are free to access for learning, although certain third-party accounts, paid software tiers, or official certification exams may cost money.

## Learning approach

Suggested activity allocation: **25% videos/theory, 50% labs, 15% authorized hunting, 10% reporting and review**. This is guidance, not a forced schedule. Burp Suite Professional is **not** free and is not required for the website's labs; its differences are explained in the curriculum.

## Content transparency and limitations

This expansion improves breadth and practical tasks; it does not guarantee certification exam readiness. Some existing videos are reused or supplementary. Added topic-specific videos and advanced mock lab infrastructure are future curation needs. Written exercises require honest self-attestation, while the assessment grades selected-response understanding only. It does not validate a submitted exploit, code patch or report automatically. All tests must stay within written authorization; keep low request rates and never store secrets in local notes.

## GitHub Pages

Deploy branch **main**, directory **/(root)** under Settings → Pages. The single-file `index.html` bundles current script contents to prevent stale JS cache mismatch; `curriculum.js` and `app.js` remain readable source mirrors.

https://root-prince06.github.io/WebSecAcademy/

The original BugBountyAcademy repository remains untouched.
