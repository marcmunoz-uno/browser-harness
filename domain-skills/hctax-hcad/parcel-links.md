# Harris County parcel pages: hctax.net and HCAD

Field-tested 2026-12-08. This is about which per-parcel URLs actually resolve when used as links.

## hctax.net saledetail (works with plain HTTP)
`https://www.hctax.net/property/listings/saledetail?account=<13-digit HCAD account>`

- It renders a statement **only when the account has a delinquent year**: owner, mailing address, situs, legal description, per-year tax / P&I / collection penalty, `Total Due >>>` and "Jurisdictions Billed on This Statement" (`<td class="align-left">Harris County</td>` ...).
- Current (paid) accounts and uncertified accounts both get a 200 page saying "There was a problem retrieving the statement for this account".
- **Trap:** that error page still contains `id="top"`, so checking for `id="top"` does not prove the page is usable. Check for `Total Due >>>` and the absence of "There was a problem retrieving".
- Total Due regex: `Total Due >>></b>\s*(?:<[^>]+>\s*)*\$([\d,]+\.\d\d)`.
- It takes about 2-3 s per request; 4 concurrent requests were fine.

## HCAD
- `search.hcad.org`: Cloudflare "Just a moment..." challenge. Plain HTTP gets 403. A real Chrome tab clears it on its own after a few seconds. After an account search, the details URL is `/SearchResults/<base64 "timestamp*token*30">`, a session token rather than a stable per-parcel link.
- `public.hcad.org/records/details.asp?...acct=` returns 500 (retired). `hcad.org/property-search/` returns 404.
- `arcweb.hcad.org/parcel-viewer-v2.0/` is an obfuscated ArcGIS app with no documented account parameter.
- Bulk data: `https://download.hcad.org/data/CAMA/<year>/Real_acct_owner.zip` etc. (HEAD for Last-Modified).
