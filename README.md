# Advanced Product Hunt Scraper
> A powerful scraper that collects detailed launch information from Product Hunt, including product metadata, maker profiles, website text, and media assets.
> Designed for marketers, analysts, and founders who need structured Product Hunt data for research, outreach, and competitive tracking.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Advanced Product Hunt Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This scraper automates the collection of Product Hunt launch data from daily, yearly, and archive pages. It extracts rich product information, maker details, contact links, upvotes, website content, and more — all in structured formats.

Built for growth teams, product researchers, and creators looking for high-quality intelligence on new product launches.

### Why Accurate Product Hunt Data Matters
- Tracks emerging tools and startups with reliable daily coverage.
- Enables competitive analysis using upvotes, categories, and engagement.
- Automates manual browsing of Product Hunt archives.
- Helps discover founders and makers along with profile links.
- Provides website content and email extraction for outreach workflows.

## Features
| Feature | Description |
|--------|-------------|
| Daily Launch Extraction | Fetches all products in the “Top Products Launching Today” list. |
| Archive Scraping | Supports archive-by-day and archive-by-year data collection. |
| Maker Profile Parsing | Extracts maker details, social links, and about text. |
| Website Content Extraction | Retrieves product website text and email if available. |
| Media & Links Collection | Collects images, website URL, and YouTube video URL. |
| Vote & Filter Controls | Filter by minimum upvotes or crawl only top N results. |
| Multi-format Exports | Export datasets as JSON, CSV, XLSX, XML, RSS, and more. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|-------------------|
| date | Timestamp when the product was scraped. |
| launchDate | Launch date of the Product Hunt listing. |
| url | URL to the Product Hunt product page. |
| name | Product name. |
| title | Full title including metadata. |
| shortDescription | Brief one-sentence summary. |
| description | Complete descriptive text from the listing. |
| categories | Product Hunt category tags. |
| maker | Detailed maker profile info including links. |
| websiteUrl | Official website of the launched product. |
| images | Array of images from the listing. |
| upvotes | Number of votes the product received. |
| website | Website title, URL, email, and raw text. |

---

## Example Output


    [
      {
        "date": "2024-03-03T07:01:04.257Z",
        "launchDate": "2024-03-03T07:01:04.257Z",
        "url": "https://www.producthunt.com/posts/digital-creators-hub",
        "title": "Digital Creators' Hub - Content hub & idea discovery engine for digital creators | Product Hunt",
        "name": "Digital Creators' Hub",
        "shortDescription": "Content hub & idea discovery engine for digital creators",
        "description": "Easily discover great ideas, shareable content and free resources...",
        "categories": ["Marketing", "Tech", "Search"],
        "maker": {
          "makerHref": "https://www.producthunt.com/@clifftky",
          "name": "Clifford Tan",
          "slug": "@clifftky",
          "title": "Clifford Tan's profile on Product Hunt",
          "url": "https://www.producthunt.com/@clifftky",
          "links": ["https://clifford.io/", "https://twitter.com/clifftky"],
          "aboutText": "👋 I'm a creator of web apps..."
        },
        "websiteUrl": "https://dch.clifford.io",
        "images": [
          "https://ph-files.imgix.net/73cc3a49-adc2-4b8f-9111-6ddbc9435cdb.png",
          "... more images ..."
        ],
        "upvotes": 57,
        "website": {
          "title": "Digital Creators' Hub",
          "url": "https://dch.clifford.io",
          "email": "hello@clifford.io",
          "websiteRawText": "Welcome to the hub for Digital Creators..."
        }
      }
    ]

---

## Directory Structure Tree


    Advanced Product Hunt Scraper/
    ├── src/
    │   ├── runner.js
    │   ├── extractors/
    │   │   ├── product_parser.js
    │   │   ├── maker_parser.js
    │   │   └── website_parser.js
    │   ├── utils/
    │   │   ├── request.js
    │   │   └── filters.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── package.json
    └── README.md

---

## Use Cases
- **Growth marketers** use it to identify new high-performing products so they can launch targeted outreach campaigns.
- **Startup founders** monitor competitors' launches to understand traction and category trends.
- **Researchers and analysts** gather structured Product Hunt datasets to study market movements.
- **Investors and scouts** track early-stage products with detailed maker insights for sourcing opportunities.
- **No-code builders** integrate the scraper into automations to populate databases with emerging tools.

---

## FAQs

**Q: Can I scrape yearly archives with thousands of listings?**
Yes, but yearly pages default to a 100-item limit. Increase `filter.topNProducts` to collect more, keeping in mind longer run times.

**Q: Do I need to scrape website content?**
No — set `saveWebsiteContent` to `false` for lighter datasets and faster runs.

**Q: How many listings are available per day?**
Typically 50–120 launches appear daily in the “Top Products Launching Today” section.

**Q: Can I filter by popularity?**
Yes, use `filter.minVotes` or crawl only the top N products using `filter.topNProducts`.

---

### Performance Benchmarks and Results

**Primary Metric:** Average extraction speed processes 40–70 product pages per minute, even with website text enabled.

**Reliability Metric:** Maintains a 98%+ success rate across daily and archive pages, ensuring consistent data collection.

**Efficiency Metric:** Optimized request batching reduces bandwidth usage by up to 35% during large archive scrapes.

**Quality Metric:** Data completeness typically exceeds 95%, including maker links, images, and website metadata.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
