# Rozee.pk Scraper: export to CSV or JSON with Python, Node.js or curl

Rozee.pk jobs scraper for listings by keyword and optional city. Returns job title, company, location, type, experience required, skills, description, posted date, and application deadline.

This repository has ready scripts for the [Rozee.pk Scraper: Pakistan Jobs with Salary and Skills](https://apify.com/v0iddo/rozeepk-jobs-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/rozeepk-jobs-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keywords": [
    "developer"
  ],
  "city": "",
  "maxPages": 1,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keywords` | array | One or more job search keywords, e.g. |
| `city` | string | Optional city slug to filter results, e.g. |
| `maxPages` | integer | How many result pages (up to 20 jobs each) to read per keyword. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "jobId": "2026320",
  "title": "Flutter Developer (Mobile), 5+ Years Experience",
  "company": "KIEF",
  "city": "Islamabad",
  "country": "Pakistan",
  "jobType": "First Shift (Day)",
  "experience": "5 Years",
  "salaryMin": 70000,
  "salaryMax": 70000,
  "currency": "PKR",
  "skills": null,
  "description": "Full-time, on-site role in Islamabad for a mobile developer with 5+ years of experience, including 3+ years building production apps in Flut..",
  "postedDate": "2026-12-22",
  "applyBy": "2026-12-27",
  "sponsored": false,
  "url": "https://www.rozee.pk/job/joblink/flutter-developer-mobile-5-years-experience-islamabad-jobs-2026320"
}
```

Fields: `jobId`, `title`, `company`, `city`, `country`, `jobType`, `experience`, `salaryMin`, `salaryMax`, `currency`, `skills`, `description`, `postedDate`, `applyBy`, `sponsored`, `url`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/rozeepk-jobs-scraper').call({"keywords": ["developer"], "city": "", "maxPages": 1, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~rozeepk-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["developer"], "city": "", "maxPages": 1, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$1.00 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
