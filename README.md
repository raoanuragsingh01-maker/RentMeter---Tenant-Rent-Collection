[README.md](https://github.com/user-attachments/files/35767720/README.md)
# MeterRent — Landlord Rent & Electricity Billing App

A minimal, mobile-first web app (PWA) built for residential landlords to snap electricity meter photos, auto-calculate monthly rent + electricity bills with pending/advance carry-forwards, send A4 invoices & payment slips on WhatsApp, and back up securely to the cloud.

---

## Real-Life Use Case & Problem Solved

Many small building landlords still manage monthly billing manually:
1. Walking to the meter board and taking photos of each flat's sub-meter.
2. Looking up last month's reading in a notebook or spreadsheet and subtracting manually.
3. Opening a separate online invoice generator website every month to type rent, electricity units, fixed charges (water/maintenance), and pending/advance balances.
4. Sending messages on WhatsApp and tracking cash/UPI payments in a diary.

**MeterRent replaces that entire multi-step routine with one phone-friendly workflow:**
- Enter each tenant's details **once**.
- Every month, **click a picture of the meter** → the app reads the flat sticker & kWh reading, subtracts the previous reading, calculates rent + electricity + custom fixed charges + previous pending/advance, and saves the bill.
- **1-tap WhatsApp** sends the invoice (as a PNG image or text), payment reminders, and payment receiving slips directly to the tenant's registered mobile number.

---

## Main Features

### 1. Photo-First Meter Scanning & Dual OCR
- **Camera-first home screen (`Scan`)** with rear-camera capture, gallery upload, and **Manual Entry** mode.
- **Image tools:** Rotate 90°, High-Contrast filter, and Drag-to-Crop to isolate meter digits and flat stickers.
- **Dual OCR Engine:**
  - **Built-in Local OCR (Tesseract.js):** Free, no API key required, with clickable detected-number chips.
  - **Optional AI Vision (Gemini Flash):** Bring your own free Google AI Studio API key in **Settings** for tough 7-segment LCD screens and handwritten stickers.

### 2. One-Time Tenant Profiles & Smart Billing
- Store **Flat No**, **Name**, **Mobile No**, **Aadhaar No** (masked on cards), **Permanent Address** (kept private, omitted from bills), **Monthly Rent**, **Previous Reading**, and **Custom ₹/unit rate**.
- **Renameable Fixed / Extra Charges:** Add custom monthly charges per tenant (e.g., *Water Charge*, *Maintenance*, *Parking*). Any charge left empty or `0` is automatically ignored in bills.
- **Rent Escalation Reminder:** Optional `11 Months` / `12 Months` cycle with `%` increment alerts and 1-tap rent update when due.

### 3. Month-Separated Bills, Missing Readings Checklist & Payments
- **Pending Readings Checklist:** A pill on the **Bills** tab (e.g., `Pending Readings (2/5 Flats left)`) shows which flats haven't been billed for the month with 1-tap `Scan` or `Manual` shortcuts.
- **Month-by-Month Grouping:** Bills and individual tenant payment histories are cleanly separated by **Month & Year**.
- **Simple Payment Recording:** Quick amount chips (`Full`, `Half`, `Round`, `Custom`), 1-tap payment mode pills (`Cash` default, `UPI`, `Bank`, `Cheque`), and automatic carry-forward of **Pending** balances or **Advance** credits.
- **Accidental-Delete Protection:** Delete actions are tucked inside collapsible *More options / Danger Zone* panels and require typing **`DELETE`** to confirm.

### 4. Clean A4 Invoices & WhatsApp Integration
- **A4 Print / PDF Invoice:** Minimalist invoice layout (`INVOICE #...`) formatted for A4 printouts and PDF saving, excluding private KYC addresses.
- **WhatsApp Actions (distinctly styled with WhatsApp logo):**
  - **Send Invoice** as a crisp **PNG image** or **formatted WhatsApp text**.
  - **1-Tap Payment Slip:** Automatically sends a friendly payment receipt to the tenant when you mark a payment (with amount paid, date, mode, month, and updated pending/advance balance).
  - **1-Tap Remind:** Polite overdue payment reminder with pending balance and UPI ID for bills past your configured due day.

### 5. Offline-First Storage + Encrypted Cloud Auto-Sync
- **On-device storage:** `localStorage` for records + `IndexedDB` for compressed meter photo thumbnails.
- **Auto Cloud Sync** (triggers automatically on every bill, payment, or tenant update with a fading `✓ Synced just now` corner indicator):
  - **GitHub Private Gist** with optional **client-side AES-256-GCM passphrase encryption** (`PBKDF2` SHA-256) and **Exclude Aadhaar & Permanent Address** privacy toggle (enabled by default).
  - **Google Sheets + Google Drive** via a ready-to-copy Google Apps Script template.
  - **Mobile Share / Save to Drive** & manual JSON export/import backups.

---

## How to Use (Step-by-Step Manual)

### Step 1: Host & Install on Your Phone
1. Upload `index.html`, `manifest.json`, `sw.js`, and `icon.svg` to a GitHub repository and enable **Settings → Pages** (`main` / `root`). *(Or drag the folder onto Netlify Drop for an instant HTTPS link.)*
2. Open the HTTPS URL in **Chrome (Android)** or **Safari (iPhone)** and tap **Install app / Add to Home Screen**.

### Step 2: Configure Building Settings (One-Time)
1. Open the **Settings** tab.
2. Enter your **Building Name**, **Landlord Name**, **Default Rate (₹/unit)**, **Rent Due Day (1–28)**, and **UPI ID**, then tap **Save Settings**.
3. *(Optional)* Under **Cloud Backup & Auto-Sync**, select **GitHub Private Gist**, paste a `gist`-only Personal Access Token, set an **Encryption Passphrase**, keep **Exclude Aadhaar & Permanent Address** checked, tap **Save Sync Settings**, and tap **Sync Now**.

### Step 3: Add Your Tenants (One-Time)
1. Open the **Tenants** tab and tap **+ Add Flat**.
2. Fill in **Flat No** (match the sticker on the meter, e.g., `101`), **Name**, **Mobile No**, **Aadhaar**, **Monthly Rent**, and **Previous Reading**.
3. Optionally add **Fixed / Extra Charges** (like *Water*) or a **Rent Escalation Reminder**, then tap **Save Tenant**.

### Step 4: Monthly Meter Reading & Billing
1. On the **Scan** tab, tap **Take Meter Photo** and snap the meter screen + flat label.
2. Wait a moment for OCR to match the flat and fill **Current Reading** (use **Rotate**, **Crop**, or tap a detected number chip if needed; or choose **Manual Entry** to type directly).
3. Verify the calculation and tap **Save Bill**.
4. In the **Invoice** screen, tap **Share Image** or **WhatsApp Text** to send it to the tenant, or **Print / PDF** for an A4 copy.

### Step 5: Record Payments & Send Receipts
1. Open the **Bills** tab (use the **Pending Readings** pill at the top to ensure no flat was missed).
2. Tap **Mark Payment** on any unpaid bill.
3. Choose **Full** / **Half** / **Custom** amount, tap the payment mode (**Cash**, **UPI**, **Bank**, **Cheque**), and tap **Save Payment** — WhatsApp opens automatically with the tenant's payment receiving slip ready to send.
4. For overdue bills, tap **Remind** to send a polite pending-balance reminder on WhatsApp.

---

## Files in This Project
- `index.html` — Complete self-contained mobile web application (HTML, CSS, JS).
- `manifest.json` — Web App Manifest for mobile Home Screen / PWA installation.
- `sw.js` — Service Worker for offline caching of the app shell.
- `icon.svg` — App icon.
