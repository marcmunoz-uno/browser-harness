# Harris County District Clerk (hcdistrictclerk.com) — public datasets

Field-tested 2026-12-08 with plain `requests` (no browser, no login).

## Quick summary

- **Bulk data is free and needs no login**: `https://www.hcdistrictclerk.com/Common/e-services/PublicDatasets.aspx`.
- **Case search needs a login.** "Search Our Records" (`/Edocs/Public/search.aspx`) and `Edocs/Public/CaseDetails.aspx?CaseNbr=<n>&CDI=<7|8>` require a free registered account (email + PIN + captcha). Without a session, CaseDetails returns 200 with `top.location.href = '/Common/Error.aspx'`, so there is **no public per-case URL**.

## Downloading a dataset (ASP.NET postback)

Each file's "Download" link is `onclick="DownloadDoc('Civil\\2026-12-07 CivilHistoricalDaily.txt')"`. To download it:
1. GET the page and keep the hidden inputs (`__VIEWSTATE`, `__EVENTVALIDATION`, ...).
2. POST them back with `hiddenDownloadFile=<path with ONE backslash>` plus the hidden submit `ctl00$ctl00$ctl00$ContentPlaceHolder1$ContentPlaceHolder2$ContentPlaceHolder2$buttonDownload=`.
3. A good answer has `Content-Disposition: attachment; filename=...`. A wrong path returns the page HTML with **200**, so check the header.

## Civil files (the `Civil\` folder)

| file | what |
|---|---|
| `YYYY-MM-DD CivilHistoricalDaily.txt` | That day's new civil filings (CDI 7). TSV, one row per party: `CaseNbr CDI CourtID FileDt CaseType CaseStatus PartyRole PartyName StreetNum Street City State Zip`. Blanks are the literal `NULL`. About 7 days stay posted. Some rows have extra tabs (DictReader puts them under a `None` key). |
| `Civil Case Index JWEB YYYYMMDD.txt` | Weekly (Saturday), fixed-width, ~20 MB. Covers civil **and family** cases: every case filed in a rolling ~6-week window (the header line ends with `<from> <to>` yyyymmdd) plus older cases with activity. Has only the first plaintiff and first defendant, each with an address and attorney. Offsets: case 0-13, court 13-17, status 17-21 (`A` active, `D` disposed final), file date 21-30, judgment date 30-39, case type 39-70, style plaintiff 70-111, style defendant 111-152, plaintiff name 152-203 (street number 203-210, street 210-246, zip 290-300), defendant name 479-530 (street number 530-537, street 537-573, zip 617-627). |
| `Civil Parties_daily JWEB YYYYMMDD.txt` | Fixed-width party records keyed `CDI(3)+case(9)` (`007` civil, `008` family); ~25 MB. |
| `*Mods_Daily/Monthly/Historical*`, `FIELD_CODES.xlsx`, `OVERVIEW.pdf` | Change feeds and the code tables. |

The daily file and the index use different case-type spellings: `TAX SUIT` vs `TAX DELINQUENCY`, `FORECLOSURE` / `Expedited Foreclosure Proceeding` vs `FORECLOSURE-OTHER` / `FORECLOSURE - HOME EQUITY-EXPE`. Family types (`DIVORCE NO CHILDREN`, `DIVORCE WITH CHILDREN`, ...) appear only in the weekly index.

## Volumes seen (6-week index window, Oct 26 – Dec 5 2026)
About 850 tax delinquency suits (City of Houston, Harris County, ISDs, MUDs), about 340 foreclosure cases (about 280 by HOAs / POAs / community associations), and about 830 divorces.
