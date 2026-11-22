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

Each row also carries the legal form, registration date, status, full address, county, SNI code and name, a company description, estimated turnover, turnover year, gazelle and mortgage flags, revenue and profit growth, share capital, F-tax, VAT and payroll registration, payment remarks, parent company, the CEO and chair, and the last few years of accounts. The figures come in kSEK, as allabolag shows them.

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

## Sample output
Real rows from a recent run: [`sample.json`](sample.json) · [`sample.csv`](sample.csv)

```json
{
  "orgNumber": "5562256643",
  "name": "Labkyl AB",
  "marketingProtection": false,
  "address": "Ostmästargränd 6",
  "postalCode": "120 40",
  "postPlace": "Årsta",
  "municipality": "Stockholm",
  "county": "Stockholm",
  "industry": "43223 Kyl- och frysinstallationsarbeten",
  "sniCode": "43223",
  "sniName": "Kyl- och frysinstallationsarbeten",
  "latitude": 59.2897689725813,
  "longitude": 18.0546041798937,
  "employees": 46,
  "revenueKSEK": 208309,
  "profitKSEK": 3564,
  "accountsScope": "legal_entity",
  "url": "https://www.allabolag.se/5562256643",
  "equityRatio": 27.8,
  "fTaxRegistered": true,
  "fTaxDescription": "Ja, registrerad för F-skatt",
  "vatRegistered": true,
  "payrollTaxRegistered": true,
  "shareCapitalKSEK": 102,
  "paymentRemarks": false,
  "announcements": [
    {
      "id": "995bd9c98851220b6366446140293da1068eb1c0",
      "date": "20.10.2026",
      "text": "Årsredovisning",
      "type": "REGISTERED_ANNUAL_REPORT"
    },
    {
      "id": "b30731e550609218614668d3d1d85869014b2651",
      "date": "16.03.2026",
      "text": "Adress",
      "type": "CONTACT_ADDRESS"
    },
    {
      "id": "17c7226707eb9799992b696e9c4f4cb183701c5f",
      "date": "11.03.2026",
      "text": "Adress",
      "type": "CONTACT_ADDRESS"
    },
    {
      "id": "126006205874970ef9b2b46f0f8487bbfa91f420",
      "date": "24.07.2025",
      "text": "Årsredovisning",
      "type": "REGISTERED_ANNUAL_REPORT"
    },
    {
      "id": "4d0e7777ea2764c867a09866519f046c4c887208",
      "date": "06.12.2024",
      "text": "Årsredovisning",
      "type": "REGISTERED_ANNUAL_REPORT"
    }
  ],
  "signatories": [
    "Firman tecknas av styrelsen",
    "Firman tecknas två i förening av",
    "ledamöterna",
    "Dessutom har verkställande direktören rätt att teckna firman",
    "beträffande löpande förvaltningsåtgärder"
  ],
  "legalForm": "Aktiebolag",
  "companyFormCode": "Aktiebolag",
  "industries": [
    "43223 Kyl- och frysinstallationsarbeten"
  ],
  "companyDescription": "Bolaget ska bedriva försäljning, installation, service och kon- sultation av kyl- och värmeanläggningar samt bedriva därmed förenlig verksamhet.",
  "estimatedTurnover": "100000 - 499999",
  "turnoverYear": 2025,
  "gazelle": false,
  "mortgages": false,
  "parentCompanyName": "Nordic Climate Group AB",
  "parentCompanyOrgNumber": "5592878176",
  "parentCompanyCountryCode": "SE",
  "numberOfSubsidiaries": 1,
  "numberOfCompaniesInGroup": 48,
  "status": "ACTIVE",
  "registeredDate": "1982-12-24",
  "ceo": "Verkställande direktör",
  "ceoTitle": "Verkställande direktör",
  "ceoName": "Karl Gustaf Mikael Pettersson",
  "chairmanName": "Leif Mikael Anjou",
  "boardTitles": [
    "Ordförande",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot"
  ],
  "boardMembers": [
    {
      "name": "Karl Gustaf Mikael Pettersson",
      "role": "Verkställande direktör"
    },
    {
      "name": "Leif Mikael Anjou",
      "role": "Ordförande"
    },
    {
      "name": "Leif Mikael Anjou",
      "role": "Ledamot"
    },
    {
      "name": "Patrik Jörgen Larsson",
      "role": "Ledamot"
    },
    {
      "name": "Jonas Christofer Gustaf Lundin",
      "role": "Ledamot"
    },
    {
      "name": "Karl Gustaf Mikael Pettersson",
      "role": "Ledamot"
    }
  ],
  "revenueGrowthPct": 31.27,
  "profitGrowthPct": 38.59,
  "fiscalYear": "2025",
  "accounts": [
    {
      "fiscalYear": "2025",
      "revenueKSEK": 208309,
      "profitKSEK": -8501,
      "equityRatio": 27.8,
      "employees": 46,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2024",
      "revenueKSEK": 158682,
      "profitKSEK": -13842,
      "equityRatio": 47.4,
      "employees": 47,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2023",
      "revenueKSEK": 182367,
      "profitKSEK": 120,
      "equityRatio": 28.5,
      "employees": 48,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2022",
      "revenueKSEK": 197572,
      "profitKSEK": 17,
      "equityRatio": 28.8,
      "employees": 47,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2021",
      "revenueKSEK": 62796,
      "profitKSEK": 3,
      "equityRatio": 36.5,
      "employees": 39,
      "accountsScope": "legal_entity"
    }
  ],
  "filedAccounts": [
    {
      "fiscalYear": "2025",
      "periodStart": "2025-01-01",
      "periodEnd": "2025-12-31",
      "currency": "SEK",
      "items": [
        {
          "code": "ADI",
          "amount": 875
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 875
        },
        {
          "code": "AK",
          "amount": 102
        },
        {
          "code": "ANT",
          "amount": 46
        },
        {
          "code": "avk_eget_kapital",
          "amount": 14.8
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 14
        },
        {
          "code": "RPE",
          "amount": 4528
        },
        {
          "code": "CPE",
          "amount": 952
        },
        {
          "code": "DR",
          "amount": -8501
        },
        {
          "code": "EK",
          "amount": -268
        },
        {
          "code": "EKA",
          "amount": 27.8
        },
        {
          "code": "FI",
          "amount": -8491
        },
        {
          "code": "FK",
          "amount": -10
        },
        {
          "code": "GG",
          "amount": 2.6
        },
        {
          "code": "KBP",
          "amount": 29541
        },
        {
          "code": "LG",
          "amount": 24304
        },
        {
          "code": "loner_ovriga",
          "amount": 26640
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 965
        },
        {
          "code": "ORS",
          "amount": -8437
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 12064
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": 3564
        },
        {
          "code": "RG",
          "amount": 130.8
        },
        {
          "code": "SAP",
          "amount": 0
        },
        {
          "code": "SDI",
          "amount": 208309
        },
        {
          "code": "SED",
          "amount": 86498
        },
        {
          "code": "SI",
          "amount": 207434
        },
        {
          "code": "SEK",
          "amount": 24010
        },
        {
          "code": "SF",
          "amount": 44113
        },
        {
          "code": "SFA",
          "amount": 2649
        },
        {
          "code": "SGE",
          "amount": 86498
        },
        {
          "code": "SIA",
          "amount": 0
        },
        {
          "code": "SIK",
          "amount": 23888
        },
        {
          "code": "SKG",
          "amount": 62488
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -64
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 83848
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 1321
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -196246
        },
        {
          "code": "SV",
          "amount": 2123
        },
        {
          "code": "SVD",
          "amount": 1328
        },
        {
          "code": "UTR",
          "amount": 0
        },
        {
          "code": "FSD",
          "amount": 0
        },
        {
          "code": "KB",
          "amount": -12000
        },
        {
          "code": "AWA",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "BE",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 5.8
        },
        {
          "code": "EBITDA",
          "amount": 12332
        }
      ]
    },
    {
      "fiscalYear": "2024",
      "periodStart": "2024-01-01",
      "periodEnd": "2024-12-31",
      "currency": "SEK",
      "items": [
        {
          "code": "ADI",
          "amount": 1288
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 1288
        },
        {
          "code": "AK",
          "amount": 102
        },
        {
          "code": "ANT",
          "amount": 47
        },
        {
          "code": "avk_eget_kapital",
          "amount": -24.7
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 9
        },
        {
          "code": "RPE",
          "amount": 3376
        },
        {
          "code": "CPE",
          "amount": 848
        },
        {
          "code": "DR",
          "amount": -13842
        },
        {
          "code": "EK",
          "amount": -240
        },
        {
          "code": "EKA",
          "amount": 47.4
        },
        {
          "code": "FI",
          "amount": -13923
        },
        {
          "code": "FK",
          "amount": -117
        },
        {
          "code": "GG",
          "amount": 1.11
        },
        {
          "code": "KBP",
          "amount": 4993
        },
        {
          "code": "LG",
          "amount": 14265
        },
        {
          "code": "loner_ovriga",
          "amount": 22725
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 953
        },
        {
          "code": "ORS",
          "amount": -13723
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 6117
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": -7923
        },
        {
          "code": "RG",
          "amount": 154.4
        },
        {
          "code": "SAP",
          "amount": 0
        },
        {
          "code": "SDI",
          "amount": 158682
        },
        {
          "code": "SED",
          "amount": 67717
        },
        {
          "code": "SI",
          "amount": 157394
        },
        {
          "code": "SEK",
          "amount": 32096
        },
        {
          "code": "SF",
          "amount": 19289
        },
        {
          "code": "SFA",
          "amount": 10635
        },
        {
          "code": "SGE",
          "amount": 67717
        },
        {
          "code": "SIA",
          "amount": 0
        },
        {
          "code": "SIK",
          "amount": 31974
        },
        {
          "code": "SKG",
          "amount": 35621
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -119
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 57082
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 9419
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -152565
        },
        {
          "code": "SV",
          "amount": 2077
        },
        {
          "code": "SVD",
          "amount": 1216
        },
        {
          "code": "UTR",
          "amount": 0
        },
        {
          "code": "FSD",
          "amount": 0
        },
        {
          "code": "KB",
          "amount": -5800
        },
        {
          "code": "AWA",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "BE",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 3.9
        },
        {
          "code": "EBITDA",
          "amount": 6357
        }
      ]
    },
    {
      "fiscalYear": "2023",
      "periodStart": "2023-01-01",
      "periodEnd": "2023-12-31",
      "currency": "SEK",
      "items": [
        {
          "code": "ADI",
          "amount": 199
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 199
        },
        {
          "code": "AK",
          "amount": 102
        },
        {
          "code": "ANT",
          "amount": 48
        },
        {
          "code": "avk_eget_kapital",
          "amount": -20.1
        },
        {
          "code": "avk_totalt_kapital",
          "amount": -5.2
        },
        {
          "code": "RPE",
          "amount": 3799
        },
        {
          "code": "CPE",
          "amount": 804
        },
        {
          "code": "DR",
          "amount": 120
        },
        {
          "code": "EK",
          "amount": -267
        },
        {
          "code": "EKA",
          "amount": 28.5
        },
        {
          "code": "FI",
          "amount": 172
        },
        {
          "code": "FK",
          "amount": -535
        },
        {
          "code": "GG",
          "amount": 2.51
        },
        {
          "code": "KBP",
          "amount": 0
        },
        {
          "code": "LG",
          "amount": 24713
        },
        {
          "code": "ORS",
          "amount": 418
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": -5920
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": -6283
        },
        {
          "code": "RG",
          "amount": 122.4
        },
        {
          "code": "SAP",
          "amount": 10000
        },
        {
          "code": "SDI",
          "amount": 182367
        },
        {
          "code": "SED",
          "amount": 109922
        },
        {
          "code": "SI",
          "amount": 182168
        },
        {
          "code": "SEK",
          "amount": 31307
        },
        {
          "code": "SF",
          "amount": 44780
        },
        {
          "code": "SFA",
          "amount": 23900
        },
        {
          "code": "SGE",
          "amount": 109922
        },
        {
          "code": "SIA",
          "amount": 0
        },
        {
          "code": "SIK",
          "amount": 31185
        },
        {
          "code": "SKG",
          "amount": 68615
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -298
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 86022
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 22469
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -188287
        },
        {
          "code": "SV",
          "amount": 2053
        },
        {
          "code": "SVD",
          "amount": 1431
        },
        {
          "code": "UTR",
          "amount": 0
        },
        {
          "code": "FSD",
          "amount": 3200
        },
        {
          "code": "KB",
          "amount": 3500
        },
        {
          "code": "AWA",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "BE",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": -3.2
        },
        {
          "code": "EBITDA",
          "amount": -5653
        }
      ]
    },
    {
      "fiscalYear": "2022",
      "periodStart": "2022-01-01",
      "periodEnd": "2022-12-31",
      "currency": "SEK",
      "items": [
        {
          "code": "ADI",
          "amount": 423
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 423
        },
        {
          "code": "AK",
          "amount": 102
        },
        {
          "code": "ANT",
          "amount": 47
        },
        {
          "code": "avk_eget_kapital",
          "amount": -0.6
        },
        {
          "code": "avk_totalt_kapital",
          "amount": -0.1
        },
        {
          "code": "RPE",
          "amount": 4204
        },
        {
          "code": "CPE",
          "amount": 734
        },
        {
          "code": "DR",
          "amount": 17
        },
        {
          "code": "EK",
          "amount": -101
        },
        {
          "code": "EKA",
          "amount": 28.8
        },
        {
          "code": "FI",
          "amount": 0
        },
        {
          "code": "FK",
          "amount": -60
        },
        {
          "code": "GG",
          "amount": 2.48
        },
        {
          "code": "KBP",
          "amount": 0
        },
        {
          "code": "LG",
          "amount": 18551
        },
        {
          "code": "ORS",
          "amount": 180
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": -110
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": -170
        },
        {
          "code": "RG",
          "amount": 138.8
        },
        {
          "code": "SAP",
          "amount": 10000
        },
        {
          "code": "SDI",
          "amount": 197572
        },
        {
          "code": "SED",
          "amount": 94333
        },
        {
          "code": "SI",
          "amount": 197149
        },
        {
          "code": "SEK",
          "amount": 24588
        },
        {
          "code": "SF",
          "amount": 33636
        },
        {
          "code": "SFA",
          "amount": 16683
        },
        {
          "code": "SGE",
          "amount": 94333
        },
        {
          "code": "SIA",
          "amount": 0
        },
        {
          "code": "SIK",
          "amount": 24466
        },
        {
          "code": "SKG",
          "amount": 54546
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -163
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 77650
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 15681
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 2000
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -197683
        },
        {
          "code": "SV",
          "amount": 1946
        },
        {
          "code": "SVD",
          "amount": 1003
        },
        {
          "code": "UTR",
          "amount": 3200
        },
        {
          "code": "FSD",
          "amount": 350
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "AWA",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "BE",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": -0.1
        },
        {
          "code": "EBITDA",
          "amount": -9
        }
      ]
    },
    {
      "fiscalYear": "2021",
      "periodStart": "2021-07-01",
      "periodEnd": "2021-12-31",
      "currency": "SEK",
      "items": [
        {
          "code": "ADI",
          "amount": 485
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 485
        },
        {
          "code": "AK",
          "amount": 102
        },
        {
          "code": "ANT",
          "amount": 39
        },
        {
          "code": "avk_eget_kapital",
          "amount": -26
        },
        {
          "code": "avk_totalt_kapital",
          "amount": -9.5
        },
        {
          "code": "RPE",
          "amount": 1610
        },
        {
          "code": "CPE",
          "amount": 379
        },
        {
          "code": "DR",
          "amount": 3
        },
        {
          "code": "EK",
          "amount": -72
        },
        {
          "code": "EKA",
          "amount": 36.5
        },
        {
          "code": "FI",
          "amount": 0
        },
        {
          "code": "FK",
          "amount": -5
        },
        {
          "code": "GG",
          "amount": 1.74
        },
        {
          "code": "KBP",
          "amount": 12533
        },
        {
          "code": "LG",
          "amount": 9071
        },
        {
          "code": "loner_ovriga",
          "amount": 9234
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 330
        },
        {
          "code": "ORS",
          "amount": 78
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": -3217
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": -3222
        },
        {
          "code": "RG",
          "amount": 161.4
        },
        {
          "code": "SAP",
          "amount": 0
        },
        {
          "code": "SDI",
          "amount": 62796
        },
        {
          "code": "SED",
          "amount": 33903
        },
        {
          "code": "SI",
          "amount": 62311
        },
        {
          "code": "SEK",
          "amount": 9571
        },
        {
          "code": "SF",
          "amount": 9923
        },
        {
          "code": "SFA",
          "amount": 370
        },
        {
          "code": "SGE",
          "amount": 33903
        },
        {
          "code": "SIA",
          "amount": 0
        },
        {
          "code": "SIK",
          "amount": 9449
        },
        {
          "code": "SKG",
          "amount": 20782
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -75
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 33533
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 50
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -66013
        },
        {
          "code": "SV",
          "amount": 0
        },
        {
          "code": "SVD",
          "amount": 320
        },
        {
          "code": "UTR",
          "amount": 3550
        },
        {
          "code": "FSD",
          "amount": 3300
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "AWA",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "BE",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": -5.1
        },
        {
          "code": "EBITDA",
          "amount": -3145
        }
      ]
    }
  ],
  "fetchedAt": "2026-11-21T19:23:19.468135Z",
  "firstSeen": "2026-11-19",
  "lastSeen": "2026-11-21",
  "daysTracked": 2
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
