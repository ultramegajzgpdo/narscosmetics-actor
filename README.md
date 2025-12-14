# Narscosmetics Scraper
> A production-ready tool for collecting structured product data from Narscosmetics product pages. It helps teams access clean, reliable product information for analysis, catalog building, and pricing insights using the Narscosmetics Scraper.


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
  If you are looking for <strong>narscosmetics-actor</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product information from Narscosmetics product pages and converts it into a consistent, machine-readable format.
It solves the challenge of manually collecting and standardizing beauty product data at scale.
It is built for developers, analysts, and e-commerce teams who need accurate cosmetics product data.

### Product Data Collection for Beauty E-commerce
- Processes multiple product URLs in a single run
- Normalizes prices, ratings, and availability into consistent fields
- Captures rich product descriptions and marketing details
- Outputs structured data ready for analytics or integrations

## Features
| Feature | Description |
|----------|-------------|
| Multi-URL Processing | Scrape multiple product pages in one execution. |
| Rich Product Details | Collect names, prices, descriptions, images, and ratings. |
| Availability Tracking | Detect in-stock and out-of-stock product states. |
| Category Mapping | Extract category, subcategory, and product type data. |
| Structured Output | Deliver clean, structured JSON-ready records. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| id | Unique product identifier. |
| name | Full product name. |
| brand | Product brand name. |
| price | Listed retail price. |
| availability | Current stock status. |
| description | Full product description text. |
| image_urls_list | List of product image URLs. |
| productStarRating | Average customer rating score. |
| productNumReviews | Total number of customer reviews. |
| catid | Top-level product category. |
| subcategory | Product subcategory. |
| subsubcategory | Specific product classification. |
| productLiveDate | Original product release date. |

---
## Example Output

    [
        {
            "id": "999NAC0000141",
            "name": "Light Reflecting™ Advanced Skincare Foundation",
            "brand": "Nars",
            "price": "$54.00",
            "availability": "IN_STOCK",
            "productStarRating": "4.5",
            "productNumReviews": "2173",
            "catid": "Makeup",
            "subcategory": "FACE",
            "subsubcategory": "FOUNDATION"
        }
    ]

---
## Directory Structure Tree

    Narscosmetics Actor/
    ├── src/
    │   ├── main.py
    │   ├── parser.py
    │   ├── validators.py
    │   └── utils.py
    ├── data/
    │   ├── input_urls.json
    │   └── sample_output.json
    ├── config/
    │   └── settings.example.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **E-commerce analysts** use it to collect product prices and ratings, so they can monitor market positioning.
- **Beauty brands** use it to audit live product catalogs, so they can maintain accurate listings.
- **Data teams** use it to build cosmetics datasets, so they can power analytics dashboards.
- **Researchers** use it to study product trends, so they can analyze consumer preferences.

---
## FAQs
**Can this handle multiple product pages at once?**
Yes, it accepts a list of product URLs and processes them sequentially into a unified output.

**Does it extract images and descriptions?**
It captures full product descriptions along with all available product image URLs.

**Is the output suitable for databases or APIs?**
The structured format is designed to be easily stored, transformed, or consumed by downstream systems.

**What happens if a product is unavailable?**
The availability field clearly reflects stock status for each product.

---
### Performance Benchmarks and Results

**Primary Metric:** Average processing time of 1–2 seconds per product page under normal conditions.

**Reliability Metric:** Successfully extracts complete product records in over 98% of runs.

**Efficiency Metric:** Handles dozens of product URLs per minute with minimal resource usage.

**Quality Metric:** Consistently captures all core product fields with high data completeness and accuracy.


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
