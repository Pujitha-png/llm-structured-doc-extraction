# Purchase Order JSON Schema (Binding Spec)

All purchase-order outputs must be a single JSON object with all keys always present.

## Required Keys

1. `buyer` (string)
- Contains purchasing organization name.
- Format must be plain string text.
- If absent or unreadable, use empty string `""`.

2. `supplier` (string)
- Contains supplier/vendor name receiving the PO.
- Format must be plain string text.
- If absent or unreadable, use empty string `""`.

3. `po_number` (string)
- Contains PO identifier (e.g., PO-4500192).
- Format must be plain string text.
- If absent, use empty string `""`.

4. `date` (string, `YYYY-MM-DD`)
- Contains PO issuance date.
- Must be normalized to ISO `YYYY-MM-DD`.
- If absent or unresolvable, use empty string `""`.

5. `delivery_date` (string `YYYY-MM-DD` or `null`)
- Contains requested delivery date.
- Must be ISO `YYYY-MM-DD` when available.
- If absent, use `null`.

6. `currency` (string)
- Contains currency code used for PO totals.
- Use uppercase 3-letter code where possible.
- If absent, use empty string `""`.

7. `total` (number/float)
- Contains total PO value.
- Must be numeric JSON value.
- If absent and derivable, compute; otherwise use `0.0`.

8. `items` (array of objects)
- Contains ordered items/services.
- Must be an array (empty `[]` if no items found).
- Each item object must include required keys below.

## `items[]` Object Keys

1. `item_name` (string)
- Ordered item/service name.
- Plain string text.
- If absent, use empty string `""`.

2. `quantity` (number/float)
- Ordered quantity.
- Must be numeric JSON value.
- If absent, use `0.0`.

3. `unit_price` (number/float)
- Unit cost.
- Must be numeric JSON value.
- If absent, use `0.0`.

## Consistency Rules

- Never omit keys.
- Never output markdown/code fences.
- Never prepend/append explanation text.
- Output must be one valid JSON object.
