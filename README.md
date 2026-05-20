# SGS Vendor PO Intake Pipeline
### Automated Purchase Order Intake & Routing Workflow | Simulated for Saudi Ground Services (SGS)

---

## Overview

This project is a **workflow automation proof-of-concept** built with **n8n**, simulating a real-world Purchase Order intake and routing pipeline for **Saudi Ground Services (SGS)** — the largest ground handling company in Saudi Arabia, operating across all major KSA airports.

The workflow automates the end-to-end intake, validation, financial calculation, classification, logging, and alerting of vendor PO submissions — replacing a manual procurement review process with an intelligent, event-driven automation pipeline.

> **Note:** This is a personal portfolio simulation. All vendor names, PO references, and financial figures are synthetically generated for demonstration purposes. No real SGS data is used.

---

## Business Problem

SGS procurement and finance teams receive Purchase Order requests from hundreds of airport vendors across categories including ground equipment, IT infrastructure, catering, security, logistics, and facilities. Each submission must be:

- Manually reviewed for completeness and validity
- Financially validated (subtotal, VAT, total calculations)
- Classified by value and priority for appropriate review routing
- Logged in a central tracking system
- Escalated to the relevant approver for high-value or flagged orders
- Rejected with clear feedback when submissions are incomplete

This manual process is:
- **Error-prone** — missing fields slip through without detection
- **Slow** — high-value orders sit unreviewed in shared inboxes
- **Unscalable** — procurement volume spikes during airport expansion phases
- **Opaque** — no real-time visibility into PO status across departments

---

## Solution

An n8n automation workflow that:

1. Exposes a **webhook endpoint** that receives PO submissions via HTTP POST
2. **Validates** all required fields and flags missing data automatically
3. **Calculates** subtotal, 15% VAT, and total in real time
4. **Classifies** each PO into one of four priority tiers
5. **Logs** every submission to a live Google Sheets tracker
6. **Routes** alerts via Gmail based on classification
7. **Rejects** incomplete submissions with a detailed feedback email listing missing fields

---

## Workflow Architecture
``` bash
Webhook (POST /sgs-po-intake)
↓
Code Node — Validate & Enrich
• Check 8 required fields
• Calculate subtotal, VAT (15%), total
• Assign priority flag
• Generate timestamps
↓
IF Node — Route by Priority
├── Non-STANDARD → Append row in sheet
│         ↓
│     IF1 Node — Detect REJECTED
│       ├── REJECTED → Rejection Email (missing fields listed in red)
│       └── PRIORITY/HIGH-VALUE → Alert Email (full PO details)
│
└── STANDARD → Append row in sheet (no email)
```
---

## Priority Classification

| Flag | Condition | Action |
|---|---|---|
| **STANDARD** | Total < SAR 10,000 | Log to Sheets only |
| **PRIORITY** | SAR 10,000 ≤ Total < SAR 50,000 | Log + Alert email |
| **HIGH-VALUE** | Total ≥ SAR 50,000 | Log + Alert email |
| **REJECTED** | Any required field missing/invalid | Log + Rejection email with missing fields |

---

## Target Departments

| Department | Use Case |
|---|---|
| **Procurement** | Automated PO intake, validation, and routing |
| **Finance** | Real-time VAT calculation and spend tracking |
| **Operations** | Priority flagging for time-sensitive airport equipment orders |
| **IT / Automation CoE** | Template for scaling webhook-based intake across departments |

---

## Demo

▶️ [Watch the workflow in action](https://youtu.be/4LGzhs45WvY)

![Workflow Design](./Screenshots/design.png)

**Demo covers 4 scenarios:**
- STANDARD PO → logged to Sheets silently
- PRIORITY PO → logged + alert email triggered
- HIGH-VALUE PO → logged + high-value alert email
- REJECTED PO → logged + rejection email with missing fields highlighted in red

### Alert Email
![Alert Email](./Screenshots/accepted.png)

### Rejection Email
![Rejection Email](./Screenshots/rejected.png)

---

## Extracted & Computed Fields

| Field | Source | Example |
|---|---|---|
| PO Reference | Webhook payload | PO-SGS-2025-1002 |
| Vendor Name | Webhook payload | Gulf Tech Aviation Systems |
| Vendor ID | Webhook payload | SGS-VND-0445 |
| Item Category | Webhook payload | IT Equipment |
| Item Description | Webhook payload | Network Infrastructure Setup |
| Quantity | Webhook payload | 1 |
| Unit Price (SAR) | Webhook payload | 38,500.00 |
| Subtotal (SAR) | Calculated | 38,500.00 |
| VAT 15% (SAR) | Calculated | 5,775.00 |
| Total (SAR) | Calculated | 44,275.00 |
| Priority Flag | Logic | PRIORITY |
| Status | Validation | RECEIVED / REJECTED |
| Submitted At | Auto-generated | 2026-05-20T02:43:08Z |
| Processed At | Auto-generated | 2026-05-20T02:43:08Z |

---

## Project Structure
``` bash
n8n-sgs-workflow/
├── SGS Vendor PO Intake Pipeline.json   ← n8n workflow export (import directly)
├── demo.mp4                             ← Screen recording of all 4 scenarios
├── README.md
├── Screenshots/
│   ├── design.png                       ← Workflow canvas
│   ├── accepted.png                     ← PRIORITY alert email
│   └── rejected.png                     ← Rejection email with missing fields
├── Docs/
└── Scripts/
```
---

## How to Run

### Prerequisites
- n8n installed (`npm install -g n8n`)
- Google account with Sheets and Gmail APIs enabled
- Google OAuth2 credentials configured in n8n

### 1. Start n8n
```bash
n8n start
```

### 2. Import the workflow
- Open `http://localhost:5678`
- Go to **Overview** → **Import** → select `SGS Vendor PO Intake Pipeline.json`

### 3. Configure credentials
- Add **Google Sheets OAuth2** credential
- Add **Gmail OAuth2** credential
- Update the Gmail "To" field with your email

### 4. Activate the webhook
- Click **Listen for test event** on the Webhook node
- Or publish the workflow for the production URL

### 5. Send a test PO
```powershell
$body = @{
    po_reference = "PO-SGS-2025-1001"
    vendor_name = "Al Rawabi Office Supplies"
    vendor_id = "SGS-VND-0112"
    item_category = "Office Supplies"
    item_description = "Whiteboard Markers Set (12 Colors)"
    quantity = 20
    unit_price = 28.00
    submitted_by = "your@email.com"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:5678/webhook-test/sgs-po-intake" `
  -Method POST -Body $body -ContentType "application/json" -UseBasicParsing
```

---

## Technical Stack

| Component | Technology |
|---|---|
| Workflow Platform | n8n (self-hosted) |
| Trigger | Webhook (HTTP POST) |
| Data Processing | JavaScript (n8n Code node) |
| Conditional Routing | n8n IF node |
| Data Storage | Google Sheets API |
| Notifications | Gmail API |
| Error Handling | n8n Error Workflow + node-level error outputs |

---

## Results

| Metric | Value |
|---|---|
| PO scenarios handled | 4 (STANDARD, PRIORITY, HIGH-VALUE, REJECTED) |
| Fields validated per submission | 8 |
| Fields computed automatically | 6 (subtotal, VAT, total, priority, status, timestamps) |
| Systems integrated | 3 (Webhook, Google Sheets, Gmail) |
| Manual review eliminated for STANDARD POs | 100% |
| Average processing time | < 2 seconds per submission |

---

## Resume Bullet

> *"Built an n8n automation workflow simulating a vendor Purchase Order intake pipeline for Saudi Ground Services — processing webhook-triggered PO submissions, validating 8 required fields, computing VAT financials, classifying orders into 4 priority tiers, logging to Google Sheets, and routing Gmail alerts — replacing manual procurement intake with a fully automated, event-driven pipeline."*

---

## Author

**Mohammed Al-Ateegi** — AI & Automation Graduate

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohammed%20Al--Ateegi-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/mohammed-alateegi-2853b3248/)
[![GitHub](https://img.shields.io/badge/GitHub-M--AlAteegi-181717?style=flat&logo=github)](https://github.com/M-AlAteegi)
[![Email](https://img.shields.io/badge/Email-m7mdateegi%40gmail.com-D14836?style=flat&logo=gmail)](mailto:m7mdateegi@gmail.com)