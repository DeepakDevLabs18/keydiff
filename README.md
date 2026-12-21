# Keydiff

**Compare JSON by ID, even when an API returns records in a different order.**

**[Try the live demo](https://deepakdevlabs18.github.io/keydiff/)** · [Download the offline app](https://github.com/DeepakDevLabs18/keydiff/raw/refs/heads/main/index.html) · [Report a bug](https://github.com/DeepakDevLabs18/keydiff/issues/new)

Two orders swap places. One payment changes. Which order actually changed?

| Match by | What the built-in example reports |
| --- | --- |
| Position | 3 changes across two records |
| `id` | **1 change** — order `101` went from `pending` to `paid` |

## Try it in 20 seconds

1. [Open Keydiff](https://deepakdevlabs18.github.io/keydiff/). The example runs automatically.
2. Clear **Match arrays by** and click **Compare** to see the three differences by position.
3. Click **Example** to restore ID matching. Try your own API responses with a field like `sku` or `userId`.

Everything runs in your browser. To work offline, save `index.html` and open it locally. No account, build step or dependencies. **Export JSON** saves a change report. Check it for sensitive values before sharing.

If Keydiff helped you debug a response, star the repository to find it again.

## Matching rules

- Each array uses the same field name. Keys must be unique strings or numbers within each side. The number 7 and string "7" are different.
- Duplicate or missing keys and primitive arrays trigger positional comparison for that array. The export lists those paths under `fallback`.
- Missing properties differ from null. Added or removed records appear as one change each.
- Paths are display labels. The export is a report, not an executable JSON Patch.
- Standard JavaScript number precision applies. Encode large numeric IDs as strings. Use moderate inputs since parsing runs on the UI thread. Only the first 300 changes appear on screen.

## Contribute

Run `node test.mjs` with Node.js 20 or newer. For a bug report, include two small invented JSON examples, the key, and the expected output. Please keep the browser app self-contained.

Useful first contributions include per-array key settings and filtering by change type.
