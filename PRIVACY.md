# NOVA POS (formerly Shop POS): Privacy Policy

_Last updated: 21 December 2026_

Shop POS is an offline billing and stock program for small shops, made by Khayyam (khyamakbar44@gmail.com).

## What data the software keeps
All shop data (articles, bills, expenses, cash book, settings, logo) is stored **only on the shop's own computer**,
in the folder `Documents\NOVA POS Data` (older installs: `Documents\Shop POS Data`). Nothing leaves the computer unless the shop
owner turns on one of the two optional features below.

## Google Drive backup (optional)
If the shop owner presses **Connect Google Drive**, the software asks Google for permission to:

- see the email address of the Google account (to show which account is connected), and
- create and read **only the files it creates itself** (Google scope `drive.file`) — a folder named
  "Shop POS Backup" with backup files of the shop's data.

The software **cannot see any other file** in the user's Google Drive. Backups go directly from the shop's computer to
the shop owner's own Google Drive; the developer never receives them. The Google sign-in token is stored encrypted on
the shop's computer only.

The use of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Mobile app (optional)
If the shop owner presses **Connect my phone** on the Mobile App page, the shop's computer sends a copy of the numbers (sale,
profit, bills of the last 62 days with customer names, stock, cash, expenses, credit sales with phone numbers) to an online
database (Supabase). The copy is **encrypted on the shop's computer first**. The key is only on that computer, on the
connected phones and inside the code / link, so the developer cannot read the numbers. **Disconnect all phones** deletes the
online copy at once. No data from Google is part of it.

## Removing access
Press **Disconnect** in Settings → Google Drive backup, or remove "Shop POS" at
https://myaccount.google.com/permissions. Backup files can be deleted from Google Drive at any time.

## Software updates
To check for updates the software downloads a small public file from GitHub. No shop data is sent.

## Contact
khyamakbar44@gmail.com
