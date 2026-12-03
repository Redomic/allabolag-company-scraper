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

## Sample output
Real rows from a recent run: [`sample.json`](sample.json) · [`sample.csv`](sample.csv)

```json
{
  "orgNumber": "5560360793",
  "name": "SAAB Aktiebolag",
  "legalName": "SAAB Aktiebolag",
  "legalForm": "Publikt aktiebolag",
  "companyFormCode": "Publikt aktiebolag",
  "status": "ACTIVE",
  "paymentRemarks": false,
  "announcements": [
    {
      "id": "07e716945b414b7e1d475637ffa194d841d3e389",
      "date": "12.10.2026",
      "text": "Firmatecknare",
      "type": "SIGNATORY"
    },
    {
      "id": "3e83c61e87127479bdb783ce0b6c5ab6e6a911fe",
      "date": "14.09.2026",
      "text": "Bransch",
      "type": "INDUSTRY"
    },
    {
      "id": "0373d18d6616e16040adfa9e615c753990fc1bb9",
      "date": "23.06.2026",
      "text": "Årsredovisning",
      "type": "REGISTERED_ANNUAL_REPORT"
    },
    {
      "id": "6674dfa131fd65ab239cfd3de1d1887b9a118bb1",
      "date": "01.12.2025",
      "text": "Bransch",
      "type": "INDUSTRY"
    },
    {
      "id": "12f9e59c7d7d153c9ddac296c30ea6b969180294",
      "date": "18.11.2025",
      "text": "Bransch",
      "type": "INDUSTRY"
    },
    {
      "id": "9676e077cb0508ef520ad465d867f8ede064e8f7",
      "date": "07.10.2025",
      "text": "Bransch",
      "type": "INDUSTRY"
    },
    {
      "id": "265971f375d9ec3c37fca53f9ffa67d1ed8c5f71",
      "date": "24.09.2025",
      "text": "Firmatecknare",
      "type": "SIGNATORY"
    },
    {
      "id": "11058efc588a392c52d13ef3f4cfed010b3bd02b",
      "date": "29.07.2025",
      "text": "Årsredovisning",
      "type": "REGISTERED_ANNUAL_REPORT"
    },
    {
      "id": "b197b7b53c07f5c00938aecda65ad1528ddc54d3",
      "date": "16.04.2025",
      "text": "Firmatecknare",
      "type": "SIGNATORY"
    },
    {
      "id": "2133e3e4ece5bf26a0b5ee17c73de608ad85b7f2",
      "date": "06.09.2024",
      "text": "Firmatecknare",
      "type": "SIGNATORY"
    }
  ],
  "signatories": [
    "Firman tecknas av styrelsen",
    "Firman tecknas två i förening av",
    "Bäremo, Inga Annika",
    "Carp, Anders Rasool",
    "Eliasson, Lena Kristina",
    "Johansson, Bengt Mikael",
    "Wallenberg, Marcus",
    "Wijkander, Anna Karin",
    "Firman tecknas av en av",
    "Bäremo, Inga Annika",
    "Carp, Anders Rasool",
    "Eliasson, Lena Kristina",
    "Johansson, Bengt Mikael",
    "Wallenberg, Marcus",
    "Wijkander, Anna Karin",
    "i",
    "förening med en av",
    "Bergholm, Carl-Johan Otto",
    "Karlsson, Eva Anna Sofia",
    "Wandt, Hans Marcus",
    "Wicksell, Mats Fredrik",
    "Dessutom har verkställande direktören rätt att teckna firman",
    "beträffande löpande förvaltningsåtgärder"
  ],
  "marketingProtection": false,
  "registeredDate": "1937-04-26",
  "foundationYear": 1937,
  "address": "Bröderna Ugglas Gata",
  "postalCode": "581 88",
  "postPlace": "Linköping",
  "municipality": "Linköping",
  "county": "Östergötland",
  "industry": "30320 Tillverkning av militära luftfartyg, rymdfarkoster o.d.",
  "industries": [
    "30320 Tillverkning av militära luftfartyg, rymdfarkoster o.d.",
    "26510 Tillverkning av instrument och apparater för mätning, provning och navigering",
    "26200 Tillverkning av datorer och kringutrustning",
    "26300 Tillverkning av kommunikationsutrustning",
    "26700 Tillverkning av optiska instrument, magnetiska och optiska medier samt fotoutrustning",
    "25300 Tillverkning av vapen och ammunition",
    "26400 Tillverkning av hemelektronik",
    "71123 Teknisk konsultverksamhet inom elteknik",
    "72109 Annan naturvetenskaplig och teknisk forskning och utveckling",
    "70100 Verksamheter som utövas av huvudkontor",
    "46141 Provisionshandel med maskiner, industriell utrustning, fartyg och luftfartyg utom kontorsutrustning och datorer",
    "62201 Datakonsultverksamhet",
    "33180 Reparation och underhåll av militära stridsfordon, skepp, båtar, luftfartyg och rymdfarkoster",
    "43210 Elinstallationer",
    "52230 Stödverksamhet avseende lufttransport",
    "62100 Dataprogrammering",
    "51211 Reguljär lufttransport av gods",
    "25530 Metallegoarbeten",
    "46649 Partihandel med diverse andra maskiner och diverse annan utrustning",
    "71122 Teknisk konsultverksamhet inom industriteknik"
  ],
  "sniCode": "30320",
  "sniName": "Tillverkning av militära luftfartyg, rymdfarkoster o.d.",
  "latitude": 58.40146999952135,
  "longitude": 15.65943900000008,
  "companyDescription": "Föremålet för bolagets verksamhet är att direkt eller indirekt utveckla, tillverka, försälja och underhålla produkter inom flyg-, verkstads- och elektronik- industrin samt tillhandahålla tekniska tjänster och bedriva konsultverksamhet inom elektronik-, tele- och dataområdena. Verksamheten är främst inriktad på försvarsmateriel. Bolaget skall vidare äga och förvalta fast och lös egendom, köpa och sälja rättigheter och utöva finansieringsverksamhet samt driva annan därmed förenlig verksamhet.",
  "estimatedTurnover": "> 10000000",
  "turnoverYear": 2025,
  "gazelle": false,
  "mortgages": false,
  "employees": 13092,
  "revenueKSEK": 43101000,
  "profitKSEK": 2632000,
  "equityRatio": 30.2,
  "revenueGrowthPct": 18.44,
  "profitGrowthPct": 2.61,
  "fiscalYear": "2025",
  "currency": "SEK",
  "accountsScope": "legal_entity",
  "accounts": [
    {
      "fiscalYear": "2025",
      "revenueKSEK": 43101000,
      "profitKSEK": 2632000,
      "equityRatio": 30.2,
      "employees": 13092,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2024",
      "revenueKSEK": 36390000,
      "profitKSEK": 2565000,
      "equityRatio": 34,
      "employees": 11631,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2023",
      "revenueKSEK": 29234000,
      "profitKSEK": 2107000,
      "equityRatio": 34.4,
      "employees": 10448,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2022",
      "revenueKSEK": 24133000,
      "profitKSEK": 1336000,
      "equityRatio": 35,
      "employees": 9744,
      "accountsScope": "legal_entity"
    },
    {
      "fiscalYear": "2021",
      "revenueKSEK": 23496000,
      "profitKSEK": 1116000,
      "equityRatio": 34.2,
      "employees": 9782,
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
          "amount": 135000
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 135000
        },
        {
          "code": "AK",
          "amount": 2174000
        },
        {
          "code": "ANT",
          "amount": 13092
        },
        {
          "code": "avk_eget_kapital",
          "amount": 16.7
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 5.6
        },
        {
          "code": "RPE",
          "amount": 3292
        },
        {
          "code": "CPE",
          "amount": 1881
        },
        {
          "code": "DR",
          "amount": 2632000
        },
        {
          "code": "EKA",
          "amount": 30.2
        },
        {
          "code": "FI",
          "amount": 2775000
        },
        {
          "code": "FK",
          "amount": -441000
        },
        {
          "code": "GG",
          "amount": 2.31
        },
        {
          "code": "KBP",
          "amount": 2045000
        },
        {
          "code": "LG",
          "amount": 6159000
        },
        {
          "code": "loner_ovriga",
          "amount": 18537000
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 143000
        },
        {
          "code": "ORS",
          "amount": 3117000
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 1868000
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": 4202000
        },
        {
          "code": "RG",
          "amount": 83
        },
        {
          "code": "SAP",
          "amount": 2116000
        },
        {
          "code": "SDI",
          "amount": 43101000
        },
        {
          "code": "SED",
          "amount": 83600000
        },
        {
          "code": "SI",
          "amount": 42966000
        },
        {
          "code": "SEK",
          "amount": 20601000
        },
        {
          "code": "SF",
          "amount": 6288000
        },
        {
          "code": "SFA",
          "amount": 23360000
        },
        {
          "code": "SGE",
          "amount": 83600000
        },
        {
          "code": "SIA",
          "amount": 1158000
        },
        {
          "code": "SIK",
          "amount": 17259000
        },
        {
          "code": "SKG",
          "amount": 55048000
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -485000
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 60240000
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 13609000
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -41233000
        },
        {
          "code": "SV",
          "amount": 14536000
        },
        {
          "code": "SVD",
          "amount": 8593000
        },
        {
          "code": "UTR",
          "amount": 5835000
        },
        {
          "code": "FSD",
          "amount": -1085000
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 10.8
        },
        {
          "code": "EBITDA",
          "amount": 1868000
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
          "amount": 99000
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 99000
        },
        {
          "code": "AK",
          "amount": 2174000
        },
        {
          "code": "ANT",
          "amount": 11631
        },
        {
          "code": "avk_eget_kapital",
          "amount": 18.2
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 6.8
        },
        {
          "code": "RPE",
          "amount": 3129
        },
        {
          "code": "CPE",
          "amount": 985
        },
        {
          "code": "DR",
          "amount": 2565000
        },
        {
          "code": "EKA",
          "amount": 34
        },
        {
          "code": "FI",
          "amount": 2864000
        },
        {
          "code": "FK",
          "amount": -421000
        },
        {
          "code": "GG",
          "amount": 1.94
        },
        {
          "code": "KBP",
          "amount": 903000
        },
        {
          "code": "LG",
          "amount": 5509000
        },
        {
          "code": "loner_ovriga",
          "amount": 7702000
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 41000
        },
        {
          "code": "ORS",
          "amount": 3268000
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 1649000
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": 4092000
        },
        {
          "code": "RG",
          "amount": 86.2
        },
        {
          "code": "SAP",
          "amount": 1984000
        },
        {
          "code": "SDI",
          "amount": 36390000
        },
        {
          "code": "SED",
          "amount": 66249000
        },
        {
          "code": "SI",
          "amount": 36291000
        },
        {
          "code": "SEK",
          "amount": 18738000
        },
        {
          "code": "SF",
          "amount": 3788000
        },
        {
          "code": "SFA",
          "amount": 18589000
        },
        {
          "code": "SGE",
          "amount": 66249000
        },
        {
          "code": "SIA",
          "amount": 1234000
        },
        {
          "code": "SIK",
          "amount": 15390000
        },
        {
          "code": "SKG",
          "amount": 40777000
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -703000
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 47660000
        },
        {
          "code": "SUB",
          "amount": 1072936
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 10945000
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -34741000
        },
        {
          "code": "SV",
          "amount": 12530000
        },
        {
          "code": "SVD",
          "amount": 6410000
        },
        {
          "code": "UTR",
          "amount": 4750000
        },
        {
          "code": "FSD",
          "amount": -824000
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 12.4
        },
        {
          "code": "EBITDA",
          "amount": 1649000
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
          "amount": 30000
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 30000
        },
        {
          "code": "AK",
          "amount": 2174000
        },
        {
          "code": "ANT",
          "amount": 10448
        },
        {
          "code": "avk_eget_kapital",
          "amount": 16.5
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 6.8
        },
        {
          "code": "RPE",
          "amount": 2798
        },
        {
          "code": "CPE",
          "amount": 935
        },
        {
          "code": "DR",
          "amount": 2107000
        },
        {
          "code": "EKA",
          "amount": 34.4
        },
        {
          "code": "FI",
          "amount": 2673000
        },
        {
          "code": "FK",
          "amount": -635000
        },
        {
          "code": "GG",
          "amount": 1.91
        },
        {
          "code": "KBP",
          "amount": 753000
        },
        {
          "code": "LG",
          "amount": 3893000
        },
        {
          "code": "loner_ovriga",
          "amount": 6571000
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 38000
        },
        {
          "code": "ORS",
          "amount": 2723000
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 1302000
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": 3340000
        },
        {
          "code": "RG",
          "amount": 94.2
        },
        {
          "code": "SAP",
          "amount": 2677000
        },
        {
          "code": "SDI",
          "amount": 29234000
        },
        {
          "code": "SED",
          "amount": 58818000
        },
        {
          "code": "SI",
          "amount": 29204000
        },
        {
          "code": "SEK",
          "amount": 17110000
        },
        {
          "code": "SF",
          "amount": 3300000
        },
        {
          "code": "SFA",
          "amount": 15105000
        },
        {
          "code": "SGE",
          "amount": 58818000
        },
        {
          "code": "SIA",
          "amount": 1174000
        },
        {
          "code": "SIK",
          "amount": 13756000
        },
        {
          "code": "SKG",
          "amount": 35105000
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -616000
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 43713000
        },
        {
          "code": "SUB",
          "amount": 600000
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 8555000
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -27932000
        },
        {
          "code": "SV",
          "amount": 10651000
        },
        {
          "code": "SVD",
          "amount": 5376000
        },
        {
          "code": "UTR",
          "amount": 3926000
        },
        {
          "code": "FSD",
          "amount": -617000
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 13.6
        },
        {
          "code": "EBITDA",
          "amount": 1302000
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
          "amount": 58000
        },
        {
          "code": "ADK",
          "amount": -43000
        },
        {
          "code": "ADR",
          "amount": 58000
        },
        {
          "code": "AK",
          "amount": 2174000
        },
        {
          "code": "ANT",
          "amount": 9744
        },
        {
          "code": "avk_eget_kapital",
          "amount": 12
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 5
        },
        {
          "code": "RPE",
          "amount": 2477
        },
        {
          "code": "CPE",
          "amount": 914
        },
        {
          "code": "DR",
          "amount": 1336000
        },
        {
          "code": "EKA",
          "amount": 35
        },
        {
          "code": "FI",
          "amount": 2158000
        },
        {
          "code": "FK",
          "amount": -415000
        },
        {
          "code": "GG",
          "amount": 1.86
        },
        {
          "code": "KBP",
          "amount": 1603000
        },
        {
          "code": "LG",
          "amount": 3175000
        },
        {
          "code": "loner_ovriga",
          "amount": 5968000
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 37000
        },
        {
          "code": "ORS",
          "amount": 1542000
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 422000
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": 2165000
        },
        {
          "code": "RG",
          "amount": 265.2
        },
        {
          "code": "SAP",
          "amount": 2704000
        },
        {
          "code": "SDI",
          "amount": 24133000
        },
        {
          "code": "SED",
          "amount": 51769000
        },
        {
          "code": "SI",
          "amount": 24075000
        },
        {
          "code": "SEK",
          "amount": 15492000
        },
        {
          "code": "SF",
          "amount": 2291000
        },
        {
          "code": "SFA",
          "amount": 14016000
        },
        {
          "code": "SGE",
          "amount": 51769000
        },
        {
          "code": "SIA",
          "amount": 918000
        },
        {
          "code": "SIK",
          "amount": 12131000
        },
        {
          "code": "SKG",
          "amount": 10953000
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -206000
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 37753000
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 8296000
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 19311000
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -23711000
        },
        {
          "code": "SV",
          "amount": 8704000
        },
        {
          "code": "SVD",
          "amount": 4802000
        },
        {
          "code": "UTR",
          "amount": 3309000
        },
        {
          "code": "FSD",
          "amount": -623000
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 10.7
        },
        {
          "code": "EBITDA",
          "amount": 422000
        }
      ]
    },
    {
      "fiscalYear": "2021",
      "periodStart": "2021-01-01",
      "periodEnd": "2021-12-31",
      "currency": "SEK",
      "items": [
        {
          "code": "ADI",
          "amount": 66000
        },
        {
          "code": "ADK",
          "amount": 0
        },
        {
          "code": "ADR",
          "amount": 66000
        },
        {
          "code": "AK",
          "amount": 2174000
        },
        {
          "code": "ANT",
          "amount": 9782
        },
        {
          "code": "avk_eget_kapital",
          "amount": 11.3
        },
        {
          "code": "avk_totalt_kapital",
          "amount": 4
        },
        {
          "code": "RPE",
          "amount": 2402
        },
        {
          "code": "CPE",
          "amount": 885
        },
        {
          "code": "DR",
          "amount": 1116000
        },
        {
          "code": "EKA",
          "amount": 34.2
        },
        {
          "code": "FI",
          "amount": 1318000
        },
        {
          "code": "FK",
          "amount": -70000
        },
        {
          "code": "GG",
          "amount": 1.92
        },
        {
          "code": "KBP",
          "amount": 805000
        },
        {
          "code": "LG",
          "amount": 2126000
        },
        {
          "code": "loner_ovriga",
          "amount": 5748000
        },
        {
          "code": "loner_styrelse_vd",
          "amount": 36000
        },
        {
          "code": "ORS",
          "amount": 1400000
        },
        {
          "code": "resultat_e_avskrivningar",
          "amount": 639000
        },
        {
          "code": "resultat_e_finansnetto",
          "amount": 1887000
        },
        {
          "code": "RG",
          "amount": 96.7
        },
        {
          "code": "SAP",
          "amount": 2765000
        },
        {
          "code": "SDI",
          "amount": 23496000
        },
        {
          "code": "SED",
          "amount": 48872000
        },
        {
          "code": "SI",
          "amount": 23430000
        },
        {
          "code": "SEK",
          "amount": 14601000
        },
        {
          "code": "SF",
          "amount": 2526000
        },
        {
          "code": "SFA",
          "amount": 13316000
        },
        {
          "code": "SGE",
          "amount": 48872000
        },
        {
          "code": "SIA",
          "amount": 920000
        },
        {
          "code": "SIK",
          "amount": 11234000
        },
        {
          "code": "SKG",
          "amount": 28820000
        },
        {
          "code": "SKGKI",
          "amount": 0
        },
        {
          "code": "SKO",
          "amount": -284000
        },
        {
          "code": "SLG",
          "amount": 0
        },
        {
          "code": "SOM",
          "amount": 35556000
        },
        {
          "code": "SUB",
          "amount": 0
        },
        {
          "code": "summa_finansiella_anltillg",
          "amount": 7969000
        },
        {
          "code": "summa_langfristiga_skulder",
          "amount": 0
        },
        {
          "code": "summa_rorelsekostnader",
          "amount": -22857000
        },
        {
          "code": "SV",
          "amount": 7696000
        },
        {
          "code": "SVD",
          "amount": 4427000
        },
        {
          "code": "UTR",
          "amount": 2686000
        },
        {
          "code": "FSD",
          "amount": -487000
        },
        {
          "code": "KB",
          "amount": 0
        },
        {
          "code": "IAC",
          "amount": 0
        },
        {
          "code": "TR",
          "amount": 8.3
        },
        {
          "code": "EBITDA",
          "amount": 639000
        }
      ]
    }
  ],
  "fetchedAt": "2026-12-03T00:15:29.334587Z",
  "ceo": "Verkställande direktör",
  "ceoTitle": "Verkställande direktör",
  "ceoName": "Anders Rasool Carp",
  "boardTitles": [
    "Ordförande",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Ledamot",
    "Suppleant",
    "Suppleant",
    "Suppleant"
  ],
  "boardMembers": [
    {
      "name": "Anders Rasool Carp",
      "role": "Extern vice verkställande direktör"
    },
    {
      "name": "Göran Urban Lennart Andersson",
      "role": "Ledamot"
    },
    {
      "name": "Lena Ann Margret Erixon",
      "role": "Ledamot"
    },
    {
      "name": "Nils Gunnar Magnus Gustafsson",
      "role": "Ledamot"
    },
    {
      "name": "Olof Henrik Gudmund Henriksson",
      "role": "Ledamot"
    },
    {
      "name": "Danica Kragic Jensfelt",
      "role": "Ledamot"
    },
    {
      "name": "Johan Olof Menckel",
      "role": "Ledamot"
    },
    {
      "name": "Tina Mikkelsen",
      "role": "Ledamot"
    },
    {
      "name": "Bert Åke Stefan Nordberg",
      "role": "Ledamot"
    },
    {
      "name": "Erika Johanna Söderberg Johnsson",
      "role": "Ledamot"
    },
    {
      "name": "Claes Vilhelm Sebastian Tham",
      "role": "Ledamot"
    },
    {
      "name": "Bo Anders Ynnerman",
      "role": "Ledamot"
    },
    {
      "name": "David Joakim Davidsson Truuberg",
      "role": "Suppleant"
    },
    {
      "name": "Nils Robert Mikael Hellgren",
      "role": "Suppleant"
    },
    {
      "name": "Per Lars Mauritz Svensson",
      "role": "Suppleant"
    }
  ],
  "fTaxRegistered": true,
  "fTaxDescription": "Ja, registrerad för F-skatt",
  "vatRegistered": true,
  "payrollTaxRegistered": true,
  "shareCapitalKSEK": 2173534,
  "numberOfSubsidiaries": 34,
  "numberOfCompaniesInGroup": 70,
  "url": "https://www.allabolag.se/5560360793",
  "firstSeen": "2026-11-19",
  "lastSeen": "2026-12-03",
  "daysTracked": 14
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
