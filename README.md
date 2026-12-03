---
title: RugvedJobHunt
emoji: 🎯
colorFrom: yellow
colorTo: yellow
sdk: streamlit
sdk_version: 1.30.0
app_file: app.py
pinned: false
---

# HelpJuniors: Entry-Level Software Job Finder for India

<!-- overview -->
**A Python job-discovery pipeline for freshers** that reads official career portals and ATS boards (Greenhouse, Lever, Ashby, Workday), rejects roles needing experience, ranks the rest, and sends Telegram updates. See also [FresherPilot](https://github.com/Rugvedrc/fresherpilot).

## Pipeline

1. Discover jobs from multiple sources
2. Remove duplicates
3. Apply hard eligibility rules (education, experience, location, role)
4. Rank and store in SQLite
5. Show in Streamlit and Telegram

## Run locally

```bash
git clone https://github.com/Rugvedrc/HelpJuniors.git
cd HelpJuniors
pip install -r requirements.txt
streamlit run app.py
```

Set `TELEGRAM_BOT_TOKEN` to enable the bot. Never commit the token.

<!-- /overview -->

High-precision, multi-source job discovery engine for 2026 graduates (B.Tech IT, Entry Level, India, Product Tech Companies).

## System Architecture & Features
- **Multi-Source Ingestion**: Direct Official Career Portals (Amazon, Adobe, Nvidia, Salesforce, Target, Autodesk, Workday) + ATS Boards (Greenhouse, Lever, Ashby).
- **Sequential Hard Eligibility Gate**: Rejects non-tech, senior/staff/principal, foreign locations, mandatory PhD/Master's, and hard 1+ or 2+ YOE required minimums.
- **Telegram Bot (@RugvedJobBot)**: Instant updates, inline keyboard buttons, and Mark-As-Read tracking.

## FAQ

### Who is it for?

Graduates looking for entry-level software jobs in India.

### How are unsuitable jobs removed?

Sequential rules check role, experience, education and location.

## Author

Built by **[Rugved Rajesh Chandekar](https://rugved.me/)** ([@Rugvedrc](https://github.com/Rugvedrc)), AI/ML and backend engineer in Bengaluru, India.

[Website](https://rugved.me/) · [LinkedIn](https://linkedin.com/in/rugvedchandekar) · [Google Scholar](https://scholar.google.co.in/citations?user=ujRXbHoAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0009-4584-0541)
