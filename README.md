# Berkshire Hathaway Corporate Portal Redesign (Frontend Battle '24 - Round 2)

Round 2 submission for the **All-India Frontend Battle '24** hosted at **IIT Bhubaneswar** (overall **3rd Place** finish across the competition). A multi-page web redesign modernizing Berkshire Hathaway's classic portal while preserving all shareholder resources, letters, subsidiary links, and corporate filings.

- **Live Deployment**: [https://itsdewendra.github.io/Front-End-Round-2/](https://itsdewendra.github.io/Front-End-Round-2/)
- **Repository**: [https://github.com/itsdewendra/Front-End-Round-2](https://github.com/itsdewendra/Front-End-Round-2)

## Table of Contents

- [Overview](#overview)
- [Features and Pages](#features-and-pages)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Competition Context](#competition-context)

## Overview

The Round 2 challenge reimagined Berkshire Hathaway's legacy HTML homepage into an editorial, scroll-driven corporate portal without removing its functional shareholder navigation. Every section links out to dedicated subpages covering subsidiary companies, annual letters, energy presentations, sustainability initiatives, and governance disclosures.

## Features and Pages

- **Smooth Scroll Editorial Layout**: Powered by Locomotive Scroll (`v3.5.4`) with layered hero imagery, structured content grids, and GSAP animations on linked subpages.
- **Dedicated Subpages (`views/`)**:
  - `views/sublinks.html` — Directory of Berkshire Hathaway subsidiary companies.
  - `views/letters.html`, `views/message.html`, `views/WEBCTMLtr.html`, `views/webdonat.html`, `views/WescoHome.html` — Shareholder letters and messages from Warren Buffett and Charlie Munger.
  - `views/2024news.html`, `views/sharehold.html` — Press releases and annual meeting information.
  - `views/reports.html`, `views/govern.html`, `views/brkshareholderinfo.html` — Financial reports, corporate governance, and common stock disclosures.
  - `views/bhenergypresentations.html`, `views/sustainabilityintro.html` — Energy investor presentations and sustainability overview.

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Markup | HTML5 (`index.html` and 13 multi-page views) |
| Styling | Modular CSS3 stylesheets (`public/CSS/*.css`) |
| Scripting and Motion | Vanilla JavaScript, Locomotive Scroll (`v3.5.4`), GSAP (`v3.12.5`) |
| Icons | Google Material Symbols Rounded |

## Project Structure

```text
Front-End-Round-2/
|-- index.html                  # Primary landing page
|-- views/                      # 13 linked corporate subpages
|   |-- 2024news.html
|   |-- WEBCTMLtr.html
|   |-- WescoHome.html
|   |-- bhenergypresentations.html
|   |-- brkshareholderinfo.html
|   |-- govern.html
|   |-- letters.html
|   |-- message.html
|   |-- reports.html
|   |-- sharehold.html
|   |-- sublinks.html
|   |-- sustainabilityintro.html
|   `-- webdonat.html
`-- public/
    |-- Assets/                 # Hero imagery and brand logo
    |-- CSS/                    # Page-specific stylesheets (nav, style, govern, letters, news, etc.)
    `-- JS/                     # Locomotive Scroll and subpage scripts
```

## Competition Context

- **Event**: All-India Frontend Battle '24, IIT Bhubaneswar
- **Stage**: Round 2 (Berkshire Hathaway Redesign)
- **Overall Result**: Ranked 3rd Place
