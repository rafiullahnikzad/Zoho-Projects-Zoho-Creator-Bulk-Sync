# 🔄 Zoho Projects → Zoho Creator Bulk Sync

A production-ready Deluge script that bulk-syncs **8,500+ projects** from **Zoho Projects** into a native **Zoho Creator** form — replacing unreliable datasource integrations with a stable, paginated, upsert-based sync.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Use Case](#use-case)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Field Mapping](#field-mapping)
- [How to Run](#how-to-run)
- [Lookup Logic](#lookup-logic)
- [Output / Logging](#output--logging)
- [Known Limitations](#known-limitations)
- [Changelog](#changelog)
- [Author](#author)

---

## Overview

This script is a **Zoho Creator Custom Function** (automation trigger) that:

1. Fetches 100 projects per page from the **Zoho Projects REST API**
2. Extracts both standard fields and custom fields (`cfMap`)
3. Resolves linked records: **Client**, **Engine**, and **Location** via multi-attempt fuzzy lookup
4. **Creates** new records in `Schedule_A_Project_Release` or **Updates** existing records in `Projects_for_Admins` — determined by matching on `Project_Id`
5. Auto-creates missing **Client** contacts; skips missing Engines/Locations (managed by Books workflow)

---

## Use Case

| Scenario | Detail |
|---|---|
| **Portal** | `bairquality` (Zoho Creator app) |
| **Zoho Projects Portal ID** | `783442526` |
| **Total Projects** | ~8,500+ |
| **Pages Required** | 86 pages × 100 records |
| **Trigger** | Manually executed page-by-page as a Custom Function |
| **Creator App** | `project-management` |

---

## Features

- ✅ **Paginated sync** — 100 records per run, controlled by `page_num`
- ✅ **Upsert logic** — updates existing records, creates new ones
- ✅ **3-attempt fuzzy client lookup** — exact → contains → startsWith
- ✅ **Auto-create missing clients** in `Add_Contact` form
- ✅ **Safe `subString()` call** — length-guarded to prevent index-out-of-bounds errors
- ✅ **Custom field extraction** from `cfMap` (Projects custom fields API)
- ✅ **HTML stripping** on `Test Type` field
- ✅ **Date format conversion** — `MM-dd-yyyy` → `dd-MMM-yyyy`
- ✅ **Detailed logging** with emoji indicators for easy log scanning
- ✅ **Per-page summary** — totals for success, updates, creates, skips, errors

---

## Prerequisites

| Requirement | Details |
|---|---|
| Zoho Creator App | `bairquality / project-management` |
| OAuth Connection (Projects) | Named `project_connection` |
| OAuth Connection (Creator) | Named `zoho_oauth_connection` |
| Creator Reports | `Contacts_for_Admins`, `All_Engines`, `All_Locations`, `Projects_for_Admins` |
| Creator Forms | `Add_Contact`, `Schedule_A_Project_Release` |

---

## Configuration

Only **one line** needs to change per run:

```deluge
// ← CHANGE each run: 1 to 86
page_num = 1;
```

Set `page_num` to the page you want to process (1–86), then click **Execute**.

---

## Field Mapping

### Standard Fields (from Zoho Projects API)

| Creator Field | Projects API Key |
|---|---|
| `Project_Name` | `name` |
| `Project_Id` | `id_string` |
| `Status` | `custom_status_name` |
| `Start_Date` | `start_date` (converted) |
| `End_Date` | `end_date` (converted) |
| `Owner` | `owner_name` |
| `Owner_Email` | `owner_email` |

### Custom Fields (from `cfMap`)

| Creator Field | Projects Custom Field Key |
|---|---|
| `Test_Type` | `Test Type` (HTML stripped) |
| `Invoice_Status1` | `Invoice Status` |
| `Total_Invoice_amount` | `Sale Order Total` |
| `Invoiced_date` | `Invoiced Date` (converted) |
| `Client` (lookup) | `Customer` |
| `Engine` (lookup) | `Engine Name` |
| `Location` (lookup) | `Location Name` |

---

## How to Run

1. Open **Zoho Creator** → `bairquality` → `project-management`
2. Navigate to **Functions** → `automation.bulk_sync_projects_to_creator`
3. Set `page_num` to your target page (start from `1`)
4. Click **Execute**
5. Review the log output
6. Increment `page_num` and repeat until page 86

> ⚠️ **Rate Limit Note:** Zoho Projects API allows ~100 requests per 2 minutes. If you hit limits, wait 2 minutes before running the next page.

---

## Lookup Logic

### Client Lookup (3 attempts)

```
1. Exact match:      Name == "customer_name"
2. Contains:         Name contains "customer_name"
3. StartsWith:       Name starts with first N chars (safe length guard)
   → If still not found: AUTO-CREATE in Add_Contact form
```

### Engine Lookup (2 attempts, no auto-create)

```
1. Exact match:      Engines_Name == "engine_name"
2. Contains:         Engines_Name contains "engine_name"
   → If not found: log warning and skip (managed by Books workflow)
```

### Location Lookup (2 attempts, no auto-create)

```
1. Exact match:      Location_Name == "location_name"
2. Contains:         Location_Name contains "location_name"
   → If not found: log warning and skip
```

---

## Output / Logging

Each run produces structured log output:

```
=== PAGE 7 (index=601) STARTED === Projects fetched: 100
✅ UPDATED [1983498000010680712] 017791 ... | Client: Pioneer Natural Resources | Engine: ... | Location: ...
🆕 CREATED [1983498000010682503] 017790 ... | Client: Pioneer Natural Resources | ...
⚠️ Engine not found (skipping): XBC Giddings 1000 HW TB : C-604 (K-2067) - SN# N6W01422
⚠️ Location not found (skipping): Banay Treating Facility
🆕 CLIENT CREATED: New Customer Name
❌ CREATE ERROR [id] Project Name | {error response}
=== PAGE 7 (index=601) COMPLETE ===
Processed: 100
Success: 98 (Updates: 45 | Creates: 53)
Skipped: 0
Errors: 2
```

| Emoji | Meaning |
|---|---|
| ✅ | Record successfully updated |
| 🆕 | Record or client successfully created |
| ⚠️ | Lookup warning (engine/location not found) |
| ❌ | API error on create or update |
| ℹ️ | Fuzzy match fallback used |

---

## Known Limitations

- Script must be run **manually page by page** (Zoho custom function timeout limits prevent full bulk execution in one run)
- Engine and Location records are **not auto-created** — they must exist via the Books workflow
- Zoho Projects API rate limit: **100 requests per 2 minutes** — monitor for `429` errors on heavy pages
- `subString(0, 10)` on `customer_name` is **length-guarded** — fixed in v1.1.0 to prevent index-out-of-bounds on short names

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md)

---

## Author

**Rafiullah Nikzad**
Senior Zoho Developer — CloudZ Technologies (Zoho Authorized Partner)

- 🌐 Portfolio: [rafiullahnikzad.netlify.app](https://rafiullahnikzad.netlify.app)
- 💻 GitHub: [github.com/rafiullahnikzad](https://github.com/rafiullahnikzad)
- 💼 LinkedIn: [Zoho Afghanistan Community](https://www.linkedin.com/in/rafiullahnikzad)

---

## License

MIT License — free to use, modify, and distribute with attribution.
