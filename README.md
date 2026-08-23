# Material Supply Intelligence Dashboard

A Tableau-style interactive web dashboard for construction materials procurement, delivery, supplier, quality, invoice and programme performance. Built with Next.js, TypeScript and Recharts and deployed on Vercel.

> **Data disclosure:** The underlying dataset is fully synthetic and models construction-material operations in Kent, United Kingdom. No supplier, project, site or financial result is a real company record.

## Management views

- Executive overview: procurement, OTIF, delivery, loss, invoice and programme KPIs
- Supplier and commercial: classifications, PO-line OTIF, exception exposure and action register
- Delivery operations: required-date lateness separated from appointment/gate performance, with explicit timestamp coverage
- Materials and programme: material loss, fixed-basket price trend, supplier exposure and cumulative task-level impact

## Validated scope

- 18 source tables and 135,976 raw rows
- 15,652 purchase-order lines and £171,665,837.53 procurement spend
- 6,719 deliveries; 4,538 appointment-analysis eligible events
- 35 suppliers classified, including insufficient-volume exclusions
- 23 analytical tests passed

## Run locally

```bash
npm install
npm run dev
```

Production validation:

```bash
npm run lint
npm run build
```

The dashboard consumes a static, processed analytical data asset in `public/dashboard-data.json`; raw CSV files are not included or modified.
