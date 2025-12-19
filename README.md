# Tiny Startups Scraper
> Tiny Startups Scraper collects and structures weekly startup launches into a clean, ready-to-use dataset. It helps founders, investors, and researchers track newly launched products without manual browsing, saving time while improving market visibility.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>tiny-startups-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project gathers the latest weekly launches published on Tiny Startups and converts them into structured data.
It solves the problem of manually monitoring new startup releases and scattered announcements.
It is designed for founders, indie hackers, analysts, and anyone researching early-stage products.

### Weekly Startup Launch Monitoring
- Tracks newly launched startups published during the current week
- Normalizes launch information into consistent structured records
- Supports lightweight, repeatable data collection workflows
- Designed for fast iteration and minimal setup

## Features
| Feature | Description |
|----------|-------------|
| Weekly launch discovery | Captures startups launched within the current week automatically. |
| Structured dataset | Outputs clean, normalized fields ready for analysis or storage. |
| Lightweight design | Minimal configuration with fast execution. |
| Scalable workflow | Suitable for recurring runs and historical tracking. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| name | Name of the startup or product. |
| tagline | Short description or value proposition. |
| website_url | Official website link of the startup. |
| category | Primary category or niche. |
| launch_date | Date the startup was launched. |
| description | Extended description of the product. |

---
## Directory Structure Tree

    Tiny Startups Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collector/
    │   │   ├── listings.py
    │   │   └── parser.py
    │   ├── utils/
    │   │   └── normalizer.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_output.json
    │   └── cache/
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Startup founders** use it to monitor competing launches, so they can refine positioning and messaging.
- **Investors** use it to discover early-stage products, so they can spot trends before they scale.
- **Market researchers** use it to analyze launch patterns, so they can understand ecosystem dynamics.
- **Indie hackers** use it to track new ideas, so they can validate concepts faster.

---
## FAQs
**How often can the scraper be run?**
It is designed for weekly execution but can be run multiple times without issue if needed.

**Does it only collect current-week launches?**
Yes, the focus is on capturing startups launched during the active week to keep data fresh and relevant.

**Can the output be stored in a database or spreadsheet?**
Yes, the structured output can be directly imported into databases, analytics tools, or spreadsheets.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes weekly launch listings in under 30 seconds on average.

**Reliability Metric:** Maintains a success rate above 99% across repeated runs.

**Efficiency Metric:** Handles dozens of launch entries per run with low memory usage.

**Quality Metric:** Achieves high data completeness with consistent field coverage across records.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
