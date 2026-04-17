# Prompt Iterations

## Prompt V1
Extract all relevant fields for the document type and output ONLY one valid JSON object matching schema. No markdown. No extra text.

## Prompt V2
You are an extraction engine. Return exactly one JSON object.
Invoice keys: vendor, invoice_number, date, due_date, currency, subtotal, tax, total, line_items.
PO keys: buyer, supplier, po_number, date, delivery_date, currency, total, items.
Use null for missing due_date/delivery_date/tax. Numeric values must be JSON numbers.

## Prompt V3
Return ONLY minified valid JSON and nothing else.
Do not use markdown code fences.
If optional field is missing, return null.
Include all required keys always.
