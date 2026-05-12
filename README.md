# Invoice Review

A lightweight, single-page invoice review UI that lets approvers view, edit, and approve or reject invoices via a shared link. Designed to work as a Make.com webhook endpoint — no backend required.

## Live Demo

- **GitHub:** [tanidutta/make-testing](https://github.com/tanidutta/make-testing)
- **Vercel:** [make-testing](https://vercel.com/taniduttas-projects/make-testing/8Ka6XRKf1GL5i7BcNNTEq8vsDKE1)

## How It Works

1. Make.com generates a review link with invoice data encoded as URL query params.
2. The approver opens the link, reviews the invoice details, optionally edits fields or adds comments, then clicks **Approve** or **Reject**.
3. The decision is posted back to the Make.com webhook, which can update a Google Sheet, send a notification, or trigger any downstream automation.

## URL Parameters

| Parameter       | Description                          |
|----------------|--------------------------------------|
| `id`           | Invoice ID                           |
| `invoiceName`  | Name / description of the invoice    |
| `amount`       | Invoice amount (numeric)             |
| `vendorName`   | Vendor / supplier name               |
| `invoiceNumber`| Vendor's invoice number              |
| `invoiceDate`  | Invoice date (YYYY-MM-DD)            |
| `dueDate`      | Payment due date (YYYY-MM-DD)        |
| `category`     | Expense category                     |
| `submittedBy`  | Name of the person who submitted     |
| `status`       | Initial status (default: `PENDING`)  |
| `webhookUrl`   | Make.com webhook URL to POST results |

If no parameters are present, the page loads with demo data so you can preview the UI without a live workflow.

## Webhook Payload

When an approver submits, a `POST` request is sent to `webhookUrl` with:

```json
{
  "id": "INV-2026-001",
  "status": "Approved",
  "invoiceName": "Software Subscription — Q2",
  "amount": "12500.00",
  "vendorName": "Acme Solutions Pvt. Ltd.",
  "invoiceNumber": "ACM-9921",
  "invoiceDate": "2026-05-01",
  "dueDate": "2026-05-31",
  "category": "Software & Licenses",
  "comments": "Looks good, approved for payment.",
  "processedAt": "2026-05-12T10:30:00.000Z"
}
```

## Deployment

The project is a single `index.html` file with no dependencies or build step. Deploy it anywhere that serves static files:

- **Vercel:** drag and drop the folder or connect the GitHub repo
- **GitHub Pages:** enable Pages in repository settings, set source to main branch
- **Netlify / any static host:** same as above

## Tech Stack

- Vanilla HTML, CSS, JavaScript — no frameworks
- Google Fonts: DM Sans + DM Mono
- Make.com for workflow automation
