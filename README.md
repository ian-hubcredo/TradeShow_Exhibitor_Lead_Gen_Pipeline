# Agentify Updated Flow

## Overview

This automation is a **full end-to-end trade show lead generation pipeline**. You provide an exhibitor listing URL, and the system scrapes all exhibitors, uses AI to find their company domains, enriches them through Apollo, applies ICP (Ideal Customer Profile) filters, finds decision-maker contacts, verifies their emails, logs everything to Google Sheets, and pushes qualified leads to Clay for outreach. It turns a single URL into a ready-to-contact prospect list.

## How It Works

```
Form Input -> Apify Scrape Exhibitors -> Clean Domains -> AI Domain Lookup -> Apollo Org Enrich -> ICP Filter -> Apollo People Search -> Email Verify -> Google Sheets -> Clay
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Input\nExhibitor URL"] --> B["Apify\nScrape exhibitor list"]
    B --> C["Clean Domains\nExtract company websites"]
    C --> D{"Has Website?"}
    D -- "Yes" --> E["Merge with enriched data"]
    D -- "No" --> F["AI Agent - GPT-4o\nFind company domain"]
    F --> E
    E --> G["Apollo\nOrganization Enrich"]
    G --> H["ICP Filter\nB2B tech, 50+ employees, USA"]
    H --> I["Apollo\nScrape people data"]
    I --> J["Clean Contact Data"]
    J --> K["Google Sheets\nLog all contacts"]
    K --> L["Reoon\nEmail Verification"]
    L --> M["Update Sheet\nWith email status"]
    M --> N["Clay\nPush qualified leads"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style F fill:#3D5A80,color:#fff
    style G fill:#2C5F7C,color:#fff
    style H fill:#4A6D7C,color:#fff
    style I fill:#2C5F7C,color:#fff
    style K fill:#1B3A4B,color:#fff
    style L fill:#3D5A80,color:#fff
    style N fill:#274C36,color:#fff
```

### Workflow Steps

1. **Form Trigger** - User submits a trade show exhibitor listing URL.
2. **Apify Scrape** - Uses the Map Your Show scraper to extract all exhibitor names, booth numbers, descriptions, and websites.
3. **Domain Cleaning** - Strips protocols, www prefixes, and paths to get clean domain names.
4. **AI Agent (GPT-4o)** - For exhibitors without a website, uses OpenAI to search and verify the correct company domain.
5. **Apollo Organization Enrich** - Enriches each company with employee count, industry, location, revenue, and keywords.
6. **ICP Filtering** - Filters companies to keep only B2B tech companies with 50+ employees in the USA, excluding marketing/adtech agencies.
7. **Apollo People Search** - Finds VP, Director, and Manager-level contacts in sales and marketing at qualified companies.
8. **Data Cleaning** - Extracts name, email, company, LinkedIn URL, location, and title for each contact.
9. **Google Sheets** - Creates a new dated spreadsheet and logs all contact data.
10. **Email Verification (Reoon)** - Verifies each email address and updates the sheet with validation status.
11. **Clay Export** - Pushes verified leads with all enrichment data to Clay for further outreach.

## Nodes

| Node | Type |
|------|------|
| On form submission | Form Trigger |
| Apify-map-you-show | HTTP Request (Apify) |
| Code2 | JavaScript (domain cleaning) |
| AI Agent | LangChain Agent (GPT-4o) |
| Organization Enrich | HTTP Request (Apollo) |
| ICP Filtering | JavaScript Code |
| Scrapping Data from Apollo | HTTP Request (Apify/Apollo scraper) |
| Cleaning the Data | JavaScript Code |
| Create spreadsheet | Google Sheets |
| Append or update row in sheet1 | Google Sheets |
| Email Verification | HTTP Request (Reoon) |
| updating email status | Google Sheets |
| HTTP Request | HTTP Request (Clay webhook) |

## Integrations

- **Apify** - Scrapes exhibitor listings from trade show websites
- **OpenAI (GPT-4o)** - AI-powered company domain discovery
- **Apollo.io** - Organization enrichment and people search
- **Reoon** - Email verification
- **Google Sheets** - Data logging and tracking
- **Clay** - Lead export for outreach campaigns

## Setup

1. Import `Agentify_updated_flow.json` into your n8n instance.
2. Update credentials for Apify, OpenAI, Apollo, Reoon, Google Sheets, and Clay.
3. Adjust ICP filter criteria in the ICP Filtering code node if needed.
4. Activate the workflow and submit a trade show URL through the form.
