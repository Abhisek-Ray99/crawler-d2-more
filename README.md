
---

# 🕷️ Review Scraper for G2 & Capterra

This Node.js project scrapes reviews from **G2** and **Capterra**, filters them by date, and exports the results to a structured JSON file. It uses [Crawlbase](https://crawlbase.com/dashboard/api) (formerly ScraperAPI) to avoid IP blocks and handle dynamic content.

---

## 📦 Features

- Scrape product reviews from **G2** or **Capterra**.
- Filter reviews based on a given **date range**.
- for example: All the G2 reviews will be saved in `G2_output.json` file
- Saves results to timestamped `.json` files in the `output` folder.
- Retry logic to handle transient failures.
- Minimal setup – run from the command line.

---

## 🛠️ Installation

1. **Clone this repository**  
   ```bash
   git clone https://github.com/Abhisek-Ray99/crawler-d2-more
   cd scraper
   ```

2. **Install dependencies**  
   ```bash
   npm install
   ```

3. **Create environment variables**  
   Create a `.env` file in the root directory:
   ```
   TOKEN=your_crawlbase_api_token
   ```

   Get your token from [Crawlbase Dashboard](https://crawlbase.com/dashboard/api).

4. **Create an `input.json` file**

   Example `input.json`:
   ```json
   {
     "url": "https://www.g2.com/products/example-product/reviews",
     "start_date": "2023-01-01",
     "end_date": "2023-12-31"
   }
   ```

   🔹 Supported sites:
   - `g2.com`
   - `capterra.com`

---
## 🚀 Running the Scraper

Once you've set everything up:

```bash
node scrapper.js
```

📂 Your scraped review file will be saved in the `output/` directory, named after the product and timestamped.

---

## 📌 Notes

- Make sure the input URL is correct and publicly accessible.
- The scraper respects a delay between requests to avoid bans.
- G2 reviews are paginated and collected across multiple pages.
- Capterra pulls all visible reviews from the main page only.

---


## 📄 G2 Example Output
```json
{
  "productInfo": {
    "productName": "Slack",
    "stars": "4.5 out of 5 stars",
    "totalReviews": "35,790 Slack Reviews"
  },
  "pages": {
    "1": [
      {
        "reviewerName": "Uriska M.",
        "reviewerJobTitle": "Support Engineer Executive",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Slack keep everyone connected and updated\"",
        "stars": "5.0",
        "reviewDate": "2025-09-04",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11637529"
      },
      {
        "reviewerName": "Femia B.",
        "reviewerJobTitle": "Sales Reps",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Slack is the standard for team communication\"",
        "stars": "5.0",
        "reviewDate": "2025-09-03",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11636252"
      },
      {
        "reviewerName": "Adinda S.",
        "reviewerJobTitle": "Sales &amp; Marketing executive",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Simplest way to keep team communication alive\"",
        "stars": "5.0",
        "reviewDate": "2025-09-03",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11635966"
      },
      {
        "reviewerName": "​ Bhargav P.",
        "reviewerJobTitle": "SENIOR SOFTWARE ENGINEER",
        "reviewerCompanySize": "Information Technology and Services",
        "reviewText": "\"GREAT TOOL FOR DAILY TEAM COMMUNICATION\"",
        "stars": "4.5",
        "reviewDate": "2025-09-02",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11626056"
      },
      {
        "reviewerName": "Daria N.",
        "reviewerJobTitle": "UX/UI Designer",
        "reviewerCompanySize": "Design",
        "reviewText": "\"My everyday workspace for communication 🤝\"",
        "stars": "5.0",
        "reviewDate": "2025-09-01",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11601489"
      },
      {
        "reviewerName": "Rahul T.",
        "reviewerJobTitle": "Software Developer",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Easy to Use\"",
        "stars": "4.5",
        "reviewDate": "2025-08-31",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11589901"
      },
      {
        "reviewerName": "Pamela H.",
        "reviewerJobTitle": "System Engineer",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Communicate easily, collaborate in one click\"",
        "stars": "5.0",
        "reviewDate": "2025-09-03",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11631014"
      },
      {
        "reviewerName": "Rishav R.",
        "reviewerJobTitle": "Technical Program Manager",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Best App for collaborating with Team - Slack\"",
        "stars": "4.5",
        "reviewDate": "2025-08-25",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11590537"
      },
      {
        "reviewerName": "Adam E.",
        "reviewerJobTitle": "Software Engineer",
        "reviewerCompanySize": "Enterprise (> 1000 emp.)",
        "reviewText": "\"A modern, feature-rick workplace communication application\"",
        "stars": "4.5",
        "reviewDate": "2025-08-07",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11487147"
      },
      {
        "reviewerName": "Cadence T.",
        "reviewerJobTitle": "Software Developer",
        "reviewerCompanySize": "Mid-Market (51-1000 emp.)",
        "reviewText": "\"Excellent for fast, relaxed communication\"",
        "stars": "4.5",
        "reviewDate": "2025-08-21",
        "reviewLink": "https://www.g2.com/products/slack/reviews/slack-review-11580255"
      },
      {
        "reviewerName": "",
        "reviewerJobTitle": "",
        "reviewerCompanySize": "",
        "reviewText": "",
        "reviewDate": ""
      }
    ]
  },
  "totalScrapedReviews": 11
}
```