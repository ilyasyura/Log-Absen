# Absensi Harian

One file HTML attendance application that runs offline in the browser.

## Description

A simple web application to record daily attendance. Features include:
- Form to input date, task, start/end time, and remark (WFO/WFH/Weekend).
- Table display with weekend highlighting.
- Export data to clipboard (copy format compatible with Word) or download as CSV.
- Filter data by month.
- Data stored in `localStorage` (per device).
- Responsive design: table on desktop, card layout on mobile (<640px).

> **Note:** Data is stored locally in the browser. To sync data between devices, use the **Export Backup** and **Import Backup** features.

## Features

- Single file HTML + CSS + JS (no install required).
- Auto-fill date, start time (09:00), and end time (18:00).
- Weekend rows highlight in red.
- Edit and delete per row.
- Copy to clipboard format: `DATE|Task/Activity/Project Name/Ticket No|START TIME|END TIME|REMARK`.
- Download CSV bulanan.
- Filter bulan (ini/lalu/semua).
- Dropdown remark (WFO, WFH, Weekend).
- Responsive: card mode otomatis di layar <640px.

## How to Use

1. Buka `index.html` di browser (Chrome/Edge/Firefox).
2. Isi form, klik **Simpan**.
3. Lihat tabel, gunakan filter, edit/hapus baris jika perlu.
4. Klik **Copy ke Clipboard** lalu paste ke Word — bakal muncul tabel pas.
5. Klik **Download CSV Bulanan** untuk arsip.

Untuk update: cukup `git add .` → `git commit` → `git push`. Update akan muncul di link di atas dalam 1–2 menit.

## Lisensi

Bebas digunakan untuk kebutuhan pribadi.

In essence, this app is a simple way to help my beloved wife manage her attendance log. <3