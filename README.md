# Allabolag Scraper: Swedish Company Data & Financials

Get Swedish companies from allabolag.se as a spreadsheet: organisation number, industry (SNI code), address, employees, revenue, profit, equity ratio, growth, CEO and board roles, and the tax and VAT registration status. Search by name or keyword, list every company in an industry and region, or follow the companies registered in Sweden this week.

**Run it in the cloud, no setup:** [https://apify.com/redomic/allabolag-company-scraper](https://apify.com/redomic/allabolag-company-scraper). Works on Apify's free plan; about $0.40 per 1,000 results
(less on paid plans). Schedules, API, webhooks and CSV/Excel/JSON export are built in.

## What you get
Every company registered under SNI 62.10 (software development), sorted by revenue, on 15 November 2026:

| Company | Org number | City | Employees | Revenue (MSEK) | Profit (MSEK) | Equity ratio |
|---|---|---|---|---|---|---|
| Ericsson AB | 5560566258 | Stockholm | 13,052 | 134,244 | 19,602 | 49.6% |
| IFS World Operations AB | 5560406042 | Linköping | 553 | 7,448 | 1,022 | 45.5% |
| Tata Consultancy Services Sverige AB | 5565594008 | Stockholm | 211 | 5,567 | 405 | 60.5% |
| Embark Studios AB | 5591723019 | Stockholm | 318 | 3,821 | 364 | 17.9% |
| SAP Svenska AB | 5563229680 | Stockholm | 215 | 3,699 | 108 | 29.9% |
| Nasdaq Technology AB | 5563148138 | Stockholm | 993 | 2,656 | 365 | 77.1% |
| Consid AB | 5565994307 | Jönköping | 1,114 | 2,595 | 41 | 23.6% |

The first run keeps this table clean. Save it as a scheduled task and every later run adds `firstSeen`, `lastSeen` and `daysTracked` in a separate History view, keeping the original `firstSeen`, moving `lastSeen` to the new date and growing `daysTracked`, so a list tells you how long you have been following each prospect. That history is ours, collected run by run in a named key-value store; it is not a field allabolag publishes and cannot be backfilled from a single scrape. Sole traders are left out, so no personal identity number is stored.

Each row also carries the legal form, registration date, foundation year, status, full address, county, SNI code and name, a company description, estimated turnover, turnover year, gazelle and mortgage flags, revenue and profit growth, share capital, F-tax, VAT and payroll registration, payment remarks, parent company, the CEO and chair, and the last few years of accounts. The figures come in kSEK, as allabolag shows them. Company rows also carry `currency`, the reporting currency allabolag publishes with those figures (`SEK` in the Swedish register), including rows straight from a search before any detail fetch. That way a revenue or profit column never leaves a buyer guessing what it is denominated in, in the dataset and in the downloaded files.

Rows also carry `industries`: every SNI industry branch the company is registered under, not just the main one in `sniCode`, so you can screen by a secondary activity. It is left off rows where the source publishes no branch data; for Ericsson AB (org 5560566258) a detail run returns:

```json
"industries": [
  "62100 Dataprogrammering",
  "70100 Verksamheter som utövas av huvudkontor",
  "72109 Annan naturvetenskaplig och teknisk forskning och utveckling",
  "26300 Tillverkning av kommunikationsutrustning",
  "58290 Utgivning av annan programvara"
]
```

Buyers who need a named contact on the board get `boardMembers`: the publicly registered members and managing director with their role titles, rather than titles alone. For Ericsson AB (org 5560566258) a detail run returns:

```json
"boardMembers": [
  { "name": "Magnus Gustav Nordéus", "role": "Ordförande" },
  { "name": "Bethlehem Andersson", "role": "Ledamot" },
  { "name": "Hanna Kristina Bäckgren", "role": "Ledamot" }
]
```

Protected names are left out, and no personal identity numbers, birth dates or private contact details are stored. The field comes from the company page, so rows without a fetched page or a published board leave it out. A scheduled monitor run reports a changed board as a change to that company.

Buyers checking who they are dealing with get `certificates`: the UC Sigill and UC Growth Certificate marks allabolag publishes, with each mark's type, sub-type and start date. The marks come on the search card as well as the company page, so a lead list shows them before any enrichment; companies with no published mark leave the field out. For Bygg Dialog AB (org 5567056097), a "bygg" search returns:

```json
"certificates": [
  { "type": "UC_SIGILL", "subType": "5", "startDate": "2026-11-21" },
  { "type": "UC_GROWTH_CERTIFICATE", "startDate": "2024-12-01" }
]
```

A scheduled monitor run also reports a newly granted or renewed mark as a change to that company.

Buyers screening for counterparty risk get `statusRemarkDetails`: the dated status remarks allabolag publishes, such as a bankruptcy or liquidation, with the date it was recorded. Companies with no published remark leave the field out. For Aveny Sb AB (org 5590948013):

```json
"statusRemarkDetails": [
  { "desc": "Konkurs inledd", "date": "2026-04-29" }
]
```

Buyers building a visual lead list get `logo`: the direct image URL allabolag publishes for the company, ready to drop into a CRM or a spreadsheet that displays pictures. It comes on the search card as well as the company page, so a lead list shows it before any enrichment, and companies with no published logo leave the field out. For Bygg Dialog AB (org 5567056097), a "bygg" search returns:

```json
"logo": "https://www.allabolag.se/images/7020475"
```

Buyers reaching out to a company get `phone2` (a secondary switchboard number) plus `socialMediaLinks` (the LinkedIn, Facebook and other profile URLs allabolag publishes), `openingHours` (the company's published weekly schedule), `keywords` (the company's own tags) and `externalLinks` (other links such as Instagram or a booking page). Each is left off rows where the source publishes nothing, and a sole trader's row drops them with the other personal fields.

## Sample output
Real rows from a recent run: [`sample.json`](sample.json) · [`sample.csv`](sample.csv)

```json
{
  "orgNumber": "5560743089",
  "name": "Volvo Personvagnar Aktiebolag",
  "legalName": "Volvo Personvagnar Aktiebolag",
  "marketingProtection": false,
  "address": "Karossvägen 2",
  "postalCode": "405 31",
  "postPlace": "Göteborg",
  "municipality": "Göteborg",
  "county": "Västra Götaland",
  "industry": "10001228 Bilar",
  "sniCode": "10001228",
  "sniName": "Bilar",
  "latitude": 57.72335174,
  "longitude": 11.84670026,
  "employees": 20190,
  "revenueKSEK": 244217000,
  "profitKSEK": -7276000,
  "currency": "SEK",
  "accountsScope": "legal_entity",
  "url": "https://www.allabolag.se/5560743089",
  "firstSeen": "2026-11-18",
  "lastSeen": "2026-12-04",
  "daysTracked": 16
}
```

## Run it from code
Python ([apify-client](https://pypi.org/project/apify-client/)):

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("redomic/allabolag-company-scraper").call(run_input={"sniCodes": ["62.10"], "sort": "revenueDesc"})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

curl (waits for the run and returns the rows):

```bash
curl -X POST "https://api.apify.com/v2/acts/redomic~allabolag-company-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"sniCodes": ["62.10"], "sort": "revenueDesc"}'
```

## All inputs, modes and pricing
See the full documentation on the Apify page: [https://apify.com/redomic/allabolag-company-scraper](https://apify.com/redomic/allabolag-company-scraper)
