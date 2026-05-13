# B2B Sales Tool Directory

A comprehensive, structured directory of **1,751 B2B and SaaS sales tools**, sourced and cleaned from a public sales software review site. All brand references from the original source have been removed. The dataset is provided in multiple formats for easy consumption.

---

## Files

| File | Format | Description |
|---|---|---|
| `tools.csv` | CSV | Flat table — one row per tool, 12 columns. Best for spreadsheets, pandas, SQL imports. |
| `tools.json` | JSON | Array of objects with the same fields. Best for APIs, scripts, and programmatic access. |

---

## Data Schema

Each tool record contains the following fields:

| Field | Type | Description |
|---|---|---|
| `tool_name` | string | Display name of the tool |
| `slug` | string | URL-safe identifier (e.g. `hubspot`, `apollo`) |
| `category` | string | Primary functional category (see categories below) |
| `description` | string | Short one-line description of the tool |
| `what_is` | string | Longer paragraph explaining what the tool does and who it is for |
| `pricing_model` | string | `Freemium`, `Free Trial`, `Paid`, or `Unknown` |
| `starting_price_usd_mo` | number | Lowest advertised monthly price in USD (blank if not listed) |
| `ai_powered` | string | `Yes` or `No` — whether the tool has AI-powered features |
| `g2_rating` | number | G2 crowd rating (blank if not available) |
| `capterra_rating` | number | Capterra rating (blank if not available) |
| `target_segments` | string | Comma-separated target customer segments |
| `url` | string | Relative path to the original tool page (e.g. `/tools/hubspot`) |

---

## Categories

| Category | Tool Count |
|---|---|
| CRM | 767 |
| Data Enrichment & Sales Intelligence | 215 |
| Lead Generation | 189 |
| Email Outreach & Sequencing | 158 |
| Email Verification & Deliverability | 115 |
| Other Sales Tools | 124 |
| Web Scraping & Data Extraction | 62 |
| LinkedIn Automation | 61 |
| Integration & Workflow Automation | 21 |
| Chat & Conversational | 14 |
| Sales Enablement & Content | 6 |
| Communication & Meetings | 5 |
| Website & Landing Page | 4 |
| AI Sales Assistant | 3 |
| Sales Automation | 2 |
| Training & Coaching | 2 |
| Proposal & Document | 1 |
| Video & Personalization | 1 |
| Product Analytics | 1 |

---

## Key Stats

- **Total tools:** 1,751
- **AI-powered tools:** 872 (49.8%)
- **Tools with free plan / freemium:** 197 (11.3%)
- **Tools with free trial:** 192 (11.0%)
- **Tools with paid-only pricing:** 1,239 (70.8%)

---

## Quick Usage

### Python (pandas)

```python
import pandas as pd

df = pd.read_csv('tools.csv')

# Filter by category
crm_tools = df[df['category'] == 'CRM']

# Filter AI-powered tools only
ai_tools = df[df['ai_powered'] == 'Yes']

# Filter freemium tools
free_tools = df[df['pricing_model'] == 'Freemium']

print(df[['tool_name', 'category', 'pricing_model']].head(10))
```

### Python (JSON)

```python
import json

with open('tools.json') as f:
    tools = json.load(f)

# Get all lead generation tools
lead_gen = [t for t in tools if t['category'] == 'Lead Generation']
print(f"Lead gen tools: {len(lead_gen)}")
```

### Command Line (CSV)

```bash
# Count tools per category
cut -d',' -f3 tools.csv | sort | uniq -c | sort -rn

# Find all freemium tools
grep ',Freemium,' tools.csv
```

---

## Pricing Distribution

| Pricing Model | Count | Share |
|---|---|---|
| Paid (pricing listed) | 1,239 | 70.8% |
| Freemium | 197 | 11.3% |
| Free Trial | 192 | 11.0% |
| Unknown / Not Listed | 123 | 7.0% |

---

## Target Segments

Most tools target multiple segments simultaneously. The most common targets across the dataset:

- **Startup** — mentioned in 59.9% of tools
- **Enterprise** — mentioned in 55.4% of tools
- **Mid-Market** — mentioned in 52.3% of tools
- **SMB** — mentioned in 6.2% of tools
- **Individual / Freelancer** — mentioned in 3.0% of tools

---

## Notable Tools Included

| Category | Examples |
|---|---|
| CRM | HubSpot, Salesforce, Pipedrive, Attio, Folk, Zoho |
| Lead Generation | ZoomInfo, Lusha, Kaspr, LinkedIn Sales Navigator |
| Email Outreach | Instantly, Smartlead, lemlist, Reply.io, Outreach |
| Sales Automation | Clay, PhantomBuster, n8n, Make, Bardeen |
| Analytics | Gong, Clari, People.ai, Attention, Chorus |

---

## License

This dataset is provided for research and informational purposes. Tool names and descriptions are the property of their respective owners.
