# QuickPickup — Working Rough Prototype

A lightweight, single-file HTML/CSS/JavaScript web app built to solve the shared **P2 (Optical shop) + P3 (Pavani Digitals)** order-lookup and advance-payment problem.

## Why This Architecture?
- **Zero setup / works offline:** Just double-click `index.html` on a laptop or open it in a phone browser — no server, database, or login needed.
- **No unnecessary AI:** Exact search and deterministic subtraction (`Total − Advance`) are faster and safer than AI for payment amounts.
- **Privacy-safe:** Uses **100% dummy sample data** stored only in browser `localStorage`.

## How to Run
1. Open `prototype/index.html` in Chrome, Edge, or any mobile browser.
2. Try searching `ORD-101`, `Optical`, or `WhatsApp`.
3. Click **`+ New Order`** to test input validation and auto-calculated balance due.
4. Click **`Mark Ready`**, **`Collect ₹...`**, or **`Mark Delivered`** to test the pickup workflow.
5. Refresh the page — changes stay saved in `localStorage`. Click **`Reset Demo`** anytime to restore sample data.

## Validation & Error Handling
- Rejects blank customer label, blank item, missing pickup date, total `<= 0`, negative advance, or advance `> total`.
- Escapes all user text before rendering (`escapeHtml`) to prevent HTML injection.
- Prompts confirmation before marking an unpaid order as delivered, deleting an order, or resetting demo data.

## Testing Status
- JavaScript syntax & logic checks run locally before handoff (no runtime syntax errors).
- **Participant usability testing:** **Not yet tested with P2 or P3 — currently unvalidated.** *(Open `index.html` on your phone/laptop and show it to P3 or P2 for 2 minutes to collect genuine feedback before submitting!)*

## Known Limitations (v1)
- Data is stored per browser in `localStorage` (clearing browser storage erases added orders).
- No multi-device sync, authentication, CSV export, or UPI/WhatsApp integration in v1. (A v2 version could use Java Spring Boot + MySQL or Python FastAPI — matching Pavani's full-stack skills.)
