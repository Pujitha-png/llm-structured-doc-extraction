# Invoice JSON Schema (Binding Spec)

All invoice outputs must be a single JSON object with all keys always present.

## Required Keys

1. `vendor` (string)
- Contains the supplier/vendor legal or trading name exactly as found in the document.
- Format must be plain string text; trim leading/trailing whitespace.
- If absent or unreadable, use empty string `""`.

2. `invoice_number` (string)
- Contains the invoice identifier (e.g., INV-2024-0012).
- Format must be plain string text; preserve alphanumeric punctuation.
- If absent or unreadable, use empty string `""`.

3. `date` (string, `YYYY-MM-DD`)
- Contains the invoice issue date.
- Must be normalized to ISO date format `YYYY-MM-DD`.
- If absent or unresolvable, use empty string `""`.

4. `due_date` (string `YYYY-MM-DD` or `null`)
- Contains the invoice payment due date.
- Must be ISO `YYYY-MM-DD` when available.
- If absent, explicitly use `null`.

5. `currency` (string, 3-letter ISO code)
- Contains invoice currency code (e.g., USD, EUR, GBP, INR, JPY).
- Must be uppercase 3-letter ISO-style code.
- If absent, use empty string `""`.

6. `subtotal` (number/float)
- Contains pre-tax monetary amount.
- Must be JSON numeric type (not quoted).
- If absent and derivable from line items, compute and return numeric value; otherwise use `0.0`.

7. `tax` (number/float or `null`)
- Contains tax amount charged on invoice.
- Must be JSON numeric type when present.
- If absent or not applicable, use `null`.

8. `total` (number/float)
- Contains final payable amount.
- Must be JSON numeric type (not quoted).
- If absent and derivable, compute; otherwise use `0.0`.

9. `line_items` (array of objects)
- Contains extracted billed items.
- Must be an array (use empty array `[]` if no items are present).
- Each object must include the required keys below.

## `line_items[]` Object Keys

1. `description` (string)
- Item/service description text.
- Plain string; retain meaningful invoice wording.
- If absent, use empty string `""`.

2. `quantity` (number/float)
- Quantity billed for the line.
- Must be numeric JSON value.
- If absent, use `0.0`.

3. `unit_price` (number/float)
- Unit price for one quantity.
- Must be numeric JSON value.
- If absent, use `0.0`.

## Consistency Rules

- Never omit keys.
- Never wrap JSON in markdown/code fences.
- Never add explanatory prose.
- Output must be a single valid JSON object.
