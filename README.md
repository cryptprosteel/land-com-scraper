# Land.com Scraper
> Land.com Scraper helps you collect structured property listing data from Land.com at scale. It solves the problem of manually browsing listings by turning raw pages into clean, usable datasets. Ideal for analysts, investors, and developers who need reliable land and property data fast.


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
  If you are looking for <strong>land-com-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed property listings from Land.com based on configurable inputs like zip codes and listing type.
It removes the friction of manual data collection and delivers consistent, structured output.
Built for developers, real estate professionals, and data teams who need dependable property intelligence.

### How it fits into your workflow
- Targets listings by zip code for precise geographic coverage
- Supports multiple listing states such as for sale, for rent, and sold
- Collects both pricing and descriptive property metadata
- Designed to scale without manual pagination handling

## Features
| Feature | Description |
|----------|-------------|
| Zip-based scraping | Collect listings by one or multiple zip codes. |
| Multiple listing types | Supports for sale, for rent, and sold properties. |
| Rich property details | Extracts titles, prices, acreage, images, and descriptions. |
| Broker information | Captures broker names, companies, and profile URLs. |
| Pagination handling | Automatically retrieves all available listings. |
| Resilient requests | Retries failed requests to ensure stable data collection. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| title | Title of the property listing. |
| price | Listed price of the property. |
| pricePerAcre | Cost per acre when available. |
| acres | Total land size in acres. |
| address | Street address of the property. |
| city | City where the property is located. |
| state | State where the property is located. |
| zip | ZIP code of the listing. |
| description | Full textual description of the property. |
| brokerName | Name of the listing broker or agent. |
| brokerCompany | Broker or agency representing the listing. |
| canonicalUrl | Direct URL to the property listing. |
| image | Primary image URL for the property. |
| latitude | Geographic latitude of the property. |
| longitude | Geographic longitude of the property. |

---
## Example Output

    [
        {
            "title": "Secluded Estate With Two Custom Homes, Pasture, Timber, Wildlife",
            "price": 1499900,
            "pricePerAcre": 17085.09,
            "acres": 87.79,
            "address": "5827 & 5837 Pridmore Rd, Lot#WP001",
            "city": "Jacksonville",
            "state": "Arkansas",
            "zip": "72076",
            "brokerCompany": "Whitetail Properties Real Estate",
            "brokerName": "Jeff Hodge",
            "canonicalUrl": "https://www.land.com/property/...",
            "image": "https://assets.land.com/resizedimages/600/0/h/80/w/1-5494834051"
        }
    ]

---
## Directory Structure Tree

    Land.com Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── listings_scraper.py
    │   │   └── pagination.py
    │   ├── parsers/
    │   │   └── property_parser.py
    │   ├── utils/
    │   │   ├── request_handler.py
    │   │   └── retry.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Real estate investors** use it to analyze land prices, so they can identify undervalued properties faster.
- **Data analysts** use it to build regional market datasets, so they can track pricing trends over time.
- **Developers** use it to feed property data into apps, so they can power search and comparison features.
- **Agencies** use it to monitor competitor listings, so they can adjust pricing strategies confidently.

---
## FAQs
**What inputs are required to run the scraper?**
You only need a list of zip codes. Optional parameters allow you to filter by listing type and customize request behavior.

**Which listing types are supported?**
The scraper supports properties that are for sale, for rent, and sold, giving you flexibility across use cases.

**Does it handle large result sets?**
Yes, pagination is handled automatically, allowing full extraction of all available listings for the selected area.

**Is proxy support available?**
The scraper is designed to work with rotating proxies to improve reliability and reduce request failures.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes hundreds of listings per zip code with consistent response times.

**Reliability Metric:** Maintains a high success rate through automatic retries on transient failures.

**Efficiency Metric:** Optimized request flow minimizes redundant calls and reduces overall runtime.

**Quality Metric:** Extracted datasets consistently include complete pricing, location, and broker details.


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
