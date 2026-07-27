# Ridgeline ERP — Bajaj Dealership

A single-page ERP dashboard for a Bajaj bike dealership. No backend required —
everything runs client-side.

## Modules
- Dashboard — KPIs, sales-by-state, buyer age-group and top-model charts
- Inventory — add/remove Bajaj models, stock levels
- Sales & Orders — create orders, auto-deducts stock
- Customers — buyer records (state, age)
- Finance — auto-generated invoices from orders

## Run it
Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Notes
Data is in-memory only (JS arrays) — refreshing the page resets it.
For persistence, pair this frontend with a Flask/FastAPI + SQLite/Postgres backend.
