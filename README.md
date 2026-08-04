# PSP RMC — Rate Calculator

A single-file, fully offline rate calculator and on-the-spot quotation generator for a ready-mix concrete plant. It computes the cost per cubic metre (CMT) from material, plant, transit-mixer and lead-based diesel inputs, applies margin and rounding, and produces a professional quotation image that can be shared on WhatsApp immediately.

## Live app

Open **[the calculator](https://siddharthpsp.github.io/psp-rmc-rate-calculator/)** on your phone, then use *Add to Home Screen* so it launches like a native app and keeps working without any internet connection.

## How it works

| Section | Purpose |
|---|---|
| Client & Grade | Client name, site, date (defaults to today) and concrete grade from M10 to M40 |
| Material Cost per CMT | Cement, 10 mm and 20 mm aggregate, sand and optional admixture, each as Qty × Rate = Amount |
| Plant & TM | RMC mixing charge and transit-mixer charge, both in rupees per CMT |
| Diesel as per Lead | Lead km, mileage, diesel rate, CMT per trip and round-trip toggle, with the full arithmetic shown step by step |
| Margin & Total | Margin percentage, extra rupees per CMT, round-up to Rs 1 / 10 / 50 and the final client rate |

The diesel calculation follows the standard plant method:

> lead × 2 ÷ mileage = litres, litres × diesel rate = cost per trip, cost per trip ÷ CMT per trip = diesel rupees per CMT

## Quotation image

Tapping **Quotation Image** draws a high-resolution JPG entirely with the HTML5 canvas API, so it works on iOS Safari as well as Android Chrome. The quotation carries a dark header band with a safety-yellow accent strip, a quotation number and date, a client and site meta grid, an optional internal cost break-up table, the final rate in a bold bordered box, standard terms (GST extra, pumping extra, valid 7 days) and both signature lines. The preview offers native share, download and close, and the file is named `PSPRMC_ClientName_Grade.jpg`.

The **Show cost breakup on quotation** tick box controls visibility of internal costing. Left unticked, the client sees only the final rate.

## Privacy and data

There is no server, no account and no cloud storage of any kind. All rate settings are written to the browser's own `localStorage` on the device, wrapped in `try/catch` so the app silently continues where storage is unavailable, such as private browsing. Nothing is transmitted anywhere.

## Technical notes

The entire application is one HTML file with inline CSS and vanilla JavaScript and no external libraries or fonts. Amounts use the `en-IN` locale for Indian rupee grouping, numeric fields declare `inputmode="decimal"` to open the numeric keypad, and every figure recalculates on each keystroke.

## Usage offline

Download `PSP_RMC_Rate_Calculator.html` from this repository and open it directly from the phone's file manager. Because everything is self-contained, the calculator and the quotation generator both work with no network connection.
