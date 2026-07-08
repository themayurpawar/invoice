# REACH INVOICE

A local-first billing and business management app for REACH Design.

## Run locally

1. Install Node.js 20 or newer from https://nodejs.org/
2. Open a terminal in this folder.
3. Run:

```bash
npm install
npm run dev
```

Open the local address shown by Vite, usually `http://localhost:5173`.

For a production build:

```bash
npm run build
npm run preview
```

All business data is stored in the browser's `localStorage`. Use the Export page to download CSV files or a complete JSON backup.

## Core workflow

1. Add a client.
2. Add or edit a service.
3. Create a quotation with line items.
4. Convert the quotation to an invoice.
5. Record a payment against the invoice.
6. Export CSV data from the Export page.
7. Print or save the invoice as PDF from the invoice action buttons.
