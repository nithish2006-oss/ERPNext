# Repair Manager

A custom **Frappe / ERPNext** app for service centers (mobiles, laptops, appliances).
A customer drops off a device, a technician diagnoses and repairs it, the customer approves the
quote, and ERPNext issues the parts and raises the invoice automatically.

Built as a portfolio project covering: custom DocTypes, child tables, a role-based workflow,
controller hooks, client scripts, a script report with chart, a Jinja print format, a scheduler
event, a whitelisted REST API, and ERPNext integration (Sales Invoice, Stock Entry, Custom Field).

> Targets **Frappe / ERPNext v15**. ERPNext must be installed on the site first.

## How a job flows

```
Received → Diagnosing → Awaiting Customer Approval → In Repair → Ready for Pickup → Delivered
                                   │                                  (submitted)
                                   └──→ Rejected
```

| State | Doc status | Who moves it forward |
|---|---|---|
| Received | Draft | Front Desk logs the device |
| Diagnosing | Draft | Technician |
| Awaiting Customer Approval | Draft | Technician sends the quote; Front Desk records the answer |
| In Repair | Draft | Technician |
| Ready for Pickup | **Submitted** | Technician ("Mark Ready") |
| Delivered | Submitted | Front Desk |

Repair Manager can perform every action. Marking a job **Ready for Pickup** submits the document, which
fires `on_submit`: a draft **Stock Entry** (Material Issue) for the parts and a draft **Sales Invoice**
(diagnostic fee + labour + parts) are created.

## What is in the box

| Requirement | Where |
|---|---|
| DocTypes: `Repair Job Card` (submittable), `Job Card Part` (child table), `Device Type` (master) | `repair_manager/repair_manager/doctype/` |
| Workflow, roles, Custom Field on Sales Invoice, service Items | `repair_manager/setup/install.py` |
| Controller: `validate`, `before_submit`, `on_submit`, `on_update_after_submit`, `on_cancel` | `.../repair_job_card/repair_job_card.py` |
| Client script: auto-fill fee, "Create Invoice" button, technician filter, live totals | `.../repair_job_card/repair_job_card.js` |
| Script Report with chart and summary: **Technician Workload** | `.../report/technician_workload/` |
| Jinja print format with customer + shop copy and QR code: **Repair Job Receipt** | `.../print_format/repair_job_receipt/` |
| Daily scheduler email for jobs ready for pickup > 7 days | `repair_manager/tasks.py` + `hooks.py` |
| Whitelisted API `get_job_status` (guest, rate limited) | `repair_manager/api.py` |
| Technician link-field search query | `repair_manager/api.py` (`get_technicians`) |
| Unit tests | `.../repair_job_card/test_repair_job_card.py` |

## Install

```bash
# inside an existing bench that already has ERPNext on a site
bench get-app https://github.com/<your-username>/repair_manager.git
bench --site your.site install-app repair_manager
bench --site your.site migrate
bench build --app repair_manager     # only needed if you edit JS/CSS
```

`install-app` creates the roles (**Front Desk**, **Technician**, **Repair Manager**), the active
workflow, the `Repair Job Card` link field on Sales Invoice, and two service Items
(*Repair Diagnostic Fee*, *Repair Labour Charge*). The same setup re-runs after every `bench migrate`,
so it is safe to repeat and repairs itself if ERPNext's setup wizard was finished later.

Working from a local folder instead of GitHub:

```bash
bench get-app /path/to/repair_manager
```

## Try it in 5 minutes

1. Create users and give them roles: one **Front Desk**, one **Technician**, one **Repair Manager**.
2. Add a **Device Type** (e.g. *Laptop*, diagnostic fee 300).
3. As Front Desk, create a **Repair Job Card**: pick a customer and device type. The fee fills itself.
4. Set the **Parts Warehouse**, assign the technician, then use **Actions → Start Diagnosis**.
5. As Technician add a part row (the rate fills from the Item), then **Send for Approval**.
6. As Front Desk, **Approve Estimate**. The quote is now frozen.
7. As Technician, **Mark Ready**. The card is submitted and the Stock Entry and Sales Invoice drafts appear under *View*.
8. Print using **Repair Job Receipt**. Open **Technician Workload** from the workspace.

## Customer status API

```bash
curl "https://your.site/api/method/repair_manager.api.get_job_status?job_card_id=RJC-26-00001&phone=9876543210"
```

```json
{"message": {"job_card": "RJC-26-00001", "status": "In Repair", "device": "Dell Inspiron",
             "estimated_cost": 1450.0, "ready_for_pickup": false}}
```

The phone number must match the one on the card (last 10 digits), a wrong id or phone returns the same
error, and the endpoint is rate limited to 10 calls per minute per IP.

## Run the tests

```bash
bench --site your.site set-config allow_tests true
bench --site your.site run-tests --app repair_manager
```

## Design decisions (good interview material)

- **Child table for parts.** Parts belong to exactly one job card and have no life of their own, so
  they are rows in a child table rather than a separate linked DocType.
- **`validate` vs `on_submit`.** `validate` runs on every save and only touches the document itself
  (totals, checks). `on_submit` has side effects on *other* documents (Stock Entry, Sales Invoice), so it
  runs once, at the moment of submission, and rolls back with the submit if anything fails.
- **Workflow states map to `docstatus`.** States up to *In Repair* are draft (0); *Ready for Pickup* and
  *Delivered* are submitted (1); *Cancelled* is 2. A technician therefore needs the *submit* permission on
  the DocType, because the "Mark Ready" action submits the document.
- **Estimate vs total.** `estimated_cost` follows `total_cost` until the customer approves, then freezes,
  so the final bill can be compared to what was quoted.
- **Stock Entry is left as a draft.** The store keeper reviews and submits it, so a stock shortage never
  blocks closing a repair.
- **Money fields use `non_negative` plus server-side checks.** The UI hint can be bypassed, the
  server check cannot.

## Known limits / ideas to extend

- Written against Frappe v15 APIs and checked here for syntax and logic only; run it on a real bench and
  fix anything your exact version flags (v16 may need small changes, e.g. the test base class).
- Technicians can see every job card. Add a permission query condition in `hooks.py` to limit them to their own.
- Add SMS/WhatsApp notification on *Ready for Pickup*.
- Add a warranty-tracking DocType and a "repeat repair" report keyed on serial number.
- Add a Frappe Web Form so customers can book a repair online.
