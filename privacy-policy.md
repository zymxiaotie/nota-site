# Nota privacy policy

Last updated: 30 November 2026

Nota is a phone app for writing Singapore invoices and showing a PayNow QR. This policy describes the app that you install from the App Store or Google Play. It is written to match what the app actually does.

Contact: zymxiaotie@gmail.com

## What Nota does not do

- Nota does not create an account for you.
- Nota does not run a server for your invoices, and it does not sync data to a cloud.
- Nota does not use analytics, advertising, or crash-reporting SDKs.
- Nota does not hold money, move money, or send payment instructions to a bank. The QR is a PayNow request. Your customer pays you in their own bank app.

The app's source has no network calls that upload your business, client, or invoice data.

## What is stored, and where

The data you type is stored only on the device, in a local SQLite database (`expo-sqlite`). That includes:

- Your business profile: name, address, email, PayNow UEN or Singapore mobile number, and GST details if you turn GST on.
- Clients: name, email, and address.
- Invoices: numbers, dates, line items, notes, totals, and whether you marked an invoice paid.

On a phone, that database stays in the app's private storage. On the optional web demo, the same database stays in that browser. Neither copy is sent to the developer.

Uninstalling the app, or clearing the browser's site data, deletes this data. There is no separate copy the developer can delete, because the developer never receives it.

## When data leaves the device

Only if you choose it:

- **Share or export a PDF.** The PDF is created on the device. If you share it, it goes to the app you pick (for example Mail or Files). Nota does not upload it.
- **Copy payment message.** The text is placed on the clipboard. Whatever you paste it into is outside Nota.
- **PayNow QR.** The QR is a picture of a payment request. When someone scans it, their bank app reads it and can pay you through PayNow. That payment is between the payer, their bank, and the PayNow registration. Nota is not part of that transfer.

## Singapore PDPA

The Personal Data Protection Act 2012 (PDPA) applies to organisations that collect, use, or disclose personal data in Singapore. Nota is built so that the developer does not collect that data: it stays on your device unless you export or share it yourself.

If you put a client's name, email, or address into an invoice, you are responsible for having a proper reason to hold that information and for what you do when you share the PDF.

## Children

Nota is a business invoicing tool. It is not directed at children.

## Changes

If this policy changes, the date at the top will change and the updated text will be published at the privacy page.

## Contact

Email zymxiaotie@gmail.com for privacy questions.
