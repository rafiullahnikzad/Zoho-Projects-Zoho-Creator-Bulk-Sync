# Changelog

All notable changes to this project are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.1.0] — 2026-03-12

### Fixed
- **Critical bug fix:** `subString(0, 10)` on `customer_name` crashed with  
  _"Index value must range between 0 and the length of the text"_  
  when `customer_name` was shorter than 10 characters.
- Added a **length guard** before calling `subString()` in the Client startsWith lookup (Attempt 3):
  ```deluge
  prefix_len = 10;
  if(customer_name.length() < 10)
  {
      prefix_len = customer_name.length();
  }
  name_prefix = customer_name.subString(0, prefix_len);
  ```
- This fix affects execution at line 117 and prevents runtime errors on short client names (e.g., short abbreviations, single-word names, etc.)

### Changed
- `page_num` reset to `1` in the published version (was `7` during live debugging)

---

## [1.0.0] — 2026-02-01

### Added
- Initial production version of `automation.bulk_sync_projects_to_creator`
- Paginated fetch of Zoho Projects via REST API (`index` + `range=100`)
- Full `cfMap` extraction loop for Projects custom fields
- Date format conversion: `MM-dd-yyyy` → `dd-MMM-yyyy` for `Start_Date`, `End_Date`, `Invoiced_date`
- HTML tag stripping on `Test_Type` field (`<div>`, `</div>`, `<br>`, `<br/>`)
- **Client lookup** with 3-attempt fuzzy matching (exact → contains → startsWith)
- **Auto-create client** in `Add_Contact` form when no match found
- **Engine lookup** with 2-attempt matching (exact → contains); no auto-create
- **Location lookup** with 2-attempt matching (exact → contains); no auto-create
- **Upsert logic**: checks `Projects_for_Admins` by `Project_Id`
  - Existing record → `updateRecord` on `Projects_for_Admins`
  - New record → `createRecord` on `Schedule_A_Project_Release`
- Per-page counters: `success_count`, `update_count`, `create_count`, `skip_count`, `error_count`
- Emoji log indicators: ✅ 🆕 ⚠️ ❌ ℹ️
- Page summary block at end of each execution

---

## Roadmap / Planned Improvements

- [ ] Add scheduled automation to auto-increment `page_num` using a Creator field as state tracker
- [ ] Add retry logic on `error_count > 0` pages
- [ ] Export execution summary to a Creator log form for audit trail
- [ ] Add `Invoice_Number` field sync when available from Zoho Books webhook
