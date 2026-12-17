# Black White QR Ordering & Odoo POS Integration (Open-Source Sample)

![Next.js](https://img.shields.io/badge/Next.js_16-TypeScript-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo_POS-Python_JSON--RPC-714B67?style=for-the-badge&logo=odoo&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS_v4-RTL-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

> End-to-end restaurant table QR self-ordering web application integrated directly with **Odoo Community POS** via a custom Python addon (`pos_qr_order`) and Next.js 16 BFF JSON-RPC API proxies.

## Integration Flow

```mermaid
flowchart LR
  DINER["Table QR Web App (Next.js 16 + TS)"] --> BFF["Next.js BFF Proxy (/api/odoo/*)<br/>Zero ERP Credential Exposure"]
  BFF -- "JSON-RPC" --> ODOO["Custom Odoo Python Addon (pos_qr_order)"]
  ODOO --> KITCHEN["Live Odoo POS Cashier & Kitchen Screens"]
```

## Highlights
- Next.js 16 + React 19 + TypeScript storefront with custom item modifiers and Saudi Riyal formatting.
- Custom Python Odoo addon (`pos_qr_order`) injecting QR diner orders directly into live POS sessions.
- Excel-to-Odoo menu catalog synchronization utilities.

---
**Author:** [Ziad Sadawy](https://s3dawy.vercel.app) · [LinkedIn](https://linkedin.com/in/s3dawy)
