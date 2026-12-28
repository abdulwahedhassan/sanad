# Sanad · سند

Create invoices and price quotes in Arabic, English or both, and export them as clean PDFs. Sanad is a single HTML file: no account, no server, no build step.

أنشئ الفواتير وعروض الأسعار بالعربية أو الإنجليزية أو باللغتين معًا، وصدّرها بصيغة PDF. تعمل الأداة بالكامل داخل المتصفح، دون حساب أو خادم.

> **Demo version.** This repository and its [live site](https://abdulwahedhassan.github.io/sanad/) are a demo of Sanad. PDFs exported from it carry a small "Created with Sanad" line at the foot of each page.
>
> **نسخة تجريبية:** يظهر سطر صغير «صُنعت بواسطة سند» أسفل كل صفحة من ملفات PDF المصدّرة.

## Features

**Documents**
- Invoice (فاتورة) and price quote (عرض سعر), each with its own numbering, dates and wording
- Turn a quote into an invoice in one click
- Every document is kept in a searchable list, with paid and unpaid status and the total awaiting payment
- The document language is separate from the interface language, so you can work in Arabic and invoice in English

**Calculation**
- Subtotal, discount (percentage or fixed amount), VAT and total, updated as you type
- VAT is 15% by default. Change the rate or switch it off per document
- 14 currencies, with three decimals for KWD, BHD, OMR and JOD
- Accepts Arabic digits (١٢٣٫٥) as well as 123.5

**Design**
- Live A4 preview, three document styles, any accent color, your own logo
- Full right-to-left and left-to-right layouts, light and dark mode, desktop and mobile

**Output**
- PDF export with selectable text, repeated table headers and proper margins on long documents
- Ready-written WhatsApp message with the number, total and due date

## Use it

Open `index.html` in a browser. It works offline: the styles and the font are built into the file. `guide.html` is a quick start guide in Arabic and English.

To export, press **Export PDF** and choose **Save as PDF** as the printer. The file is named after the document number and client.

## Your data

Business details, clients, documents and the logo are saved in your browser's `localStorage`. Sanad does not send them anywhere. The WhatsApp button is the exception: it opens WhatsApp with the client's name, number and total in the message, for you to review and send.

Clearing browser data deletes everything, and data does not follow you to another browser or device. Use **Documents → Download backup** regularly, and **Restore backup** to move to a new device.

## Before you rely on it

Sanad is not a certified e-invoicing system. It does not produce the XML, QR code or cryptographic stamp required by ZATCA (Fatoora) in Saudi Arabia, or by similar programs elsewhere. If you are VAT-registered, check what your tax authority requires.

## Deploy to GitHub Pages

1. Push the files in this folder to the `main` branch of a GitHub repository.
2. Open **Settings → Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**.
3. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/`.

Any static host works as well, including Netlify, Vercel and Cloudflare Pages.

## Customize

Everything is in `index.html`:

| To change | Look for |
| --- | --- |
| Interface text | `const T` |
| Labels printed on documents | `const P` |
| Currencies | `const CUR` |
| Accent color choices | `const COLORS` |
| App colors, light and dark | `:root` and `.dark` |
| Document layout | the `.paper` styles |

## Built with

HTML, vanilla JavaScript, [Tailwind CSS](https://tailwindcss.com) 4.1 and [IBM Plex Sans Arabic](https://fonts.google.com/specimen/IBM+Plex+Sans+Arabic), both included in the file. Their licenses are in `THIRD-PARTY-LICENSES.txt`. Tested in Chrome. It needs an up-to-date browser, because Tailwind CSS 4 does not support old ones.
