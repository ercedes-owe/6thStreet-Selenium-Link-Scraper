# 6thStreet Selenium Link Scraper
>The 6thStreet Selenium Link Scraper automates the discovery of product listing URLs from 6thstreet.com using a headless browser. It handles dynamically rendered pages and pagination to reliably collect all product links for further scraping or catalog building.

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
  If you are looking for <strong>6thStreet Selenium Link Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>

## Introduction
This actor uses Selenium (or a headless browser) to load category, search result, or collection pages on 6thstreet.com — including pages that rely on JavaScript for rendering. It extracts all individual product page URLs and outputs them as a structured JSON array. This makes it a useful first-step tool for larger scraping workflows, where you first gather URLs, then feed them into a detailed product scraper.

### How It Works
- Accepts start URLs (category pages or search pages) as input  
- Uses headless browser automation to load page content and ensure JS is executed  
- Handles pagination when there are multiple result pages  
- Extracts all product listing URLs from each page  
- Returns structured output with a list of product URLs  

---
## Features
| Feature | Description |
|---------|-------------|
| Selenium-Based Rendering | Uses a headless browser to handle JS-heavy site behavior. |
| Link Extraction | Captures all product URLs from listing pages. |
| Pagination Support | Automatically iterates through paginated result pages. |
| Proxy & Delay Handling | Supports proxy configuration and delays for lower detection risk. |
| Structured Output | Returns a clean JSON list of URLs for further scraping workflows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | A product listing URL found on 6thstreet.com. |

---
## Example Output
    
    [
      {
        "url": "https://www.6thstreet.com/product/womens-shoes/12345678"
      },
      {
        "url": "https://www.6thstreet.com/product/mens-jacket/87654321"
      }
    ]

---
## Directory Structure Tree
    
    6thstreet-selenium-link-scraper/
    ├── src/
    │   ├── main.js  (or main.py depending on implementation)  
    │   ├── scraper/  
    │   │   ├── browser_launcher.js  
    │   │   ├── link_extractor.js  
    │   │   └── pagination_handler.js  
    │   └── config/  
    │       └── input_schema.json  
    ├── package.json (or requirements.txt)  
    └── README.md

---
## Use Cases
- **Catalog creators** collect all product links from 6thstreet for feed generation or bulk analysis.  
- **Market researchers** gather product lists to monitor pricing, availability, and assortment changes.  
- **E-commerce developers** use link output as input for detailed product scraping pipelines.  
- **Data engineers** build datasets containing all product URLs for downstream ETL or data enrichment tasks.  

---
## FAQs

**Does this Scraper fetch product details?**  
No — this actor only collects product page URLs. Use a separate scraper to fetch detailed product data like price, images, or descriptions.

**Will it work on pages that load content dynamically (e.g., infinite scroll, JS render)?**  
Yes — since it uses headless browser automation, it handles JavaScript rendering and dynamic content loading.

**Does it support pagination?**  
Yes — the scraper iterates through subsequent pages automatically when pagination exists.

**What format does the output come in?**  
A JSON array where each element contains a `url` field with a product page link.




---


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
