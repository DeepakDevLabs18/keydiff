# Keydiff

**Compare JSON by ID, even when an API returns records in a different order.**

Download [index.html](index.html) using the raw download button and open it in a browser. The entire app lives in that file. No build, dependencies, account or server.

## Try it in 20 seconds

The built-in sample reverses two orders and updates one payment. Compare with the default key and you get one result.

| Path | Before | After |
| --- | --- | --- |
| `$["id"=101].status` | pending | paid |

Clear the key and compare again to see what matching by position does. Then paste your own responses, enter a field such as `sku`, and click **Compare**. Export JSON to attach the changes to a bug report. Review the export for sensitive values before sharing.

## Matching rules

- Each array uses the same field name. Keys must be unique strings or numbers within each side. The number 7 and string "7" are different.
- Duplicate or missing keys and primitive arrays trigger positional comparison for that array. The export lists those paths under `fallback`.
- Missing properties differ from null. Added or removed records appear as one change each.
- Paths are display labels. The export is a report, not an executable JSON Patch.
- Standard JavaScript number precision applies. Encode large numeric IDs as strings. Use moderate inputs since parsing runs on the UI thread. Only the first 300 changes appear on screen.

## Contribute

Run `node test.mjs` with Node.js 20 or newer. For a bug report, include two small invented JSON examples, the key, and the expected output. Please keep the browser app self-contained.

Useful first contributions include per-array key settings and filtering by change type.
