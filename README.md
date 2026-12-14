# Nexora HR — Nexora Technologies Workforce & Attendance Portal

A Progressive Web App (PWA) for managing employee attendance, GPS geofenced punch-in/out, leave requests, Indian public holidays, and INR payroll calculations, backed by Firebase Authentication and Cloud Firestore.

**Live Application:** [https://nexora-hr-8d16e.firebaseapp.com/](https://nexora-hr-8d16e.firebaseapp.com/)

---

## Author

- **Name:** Debolina Sorkhel
- **Role:** Data Analyst
- **GitHub:** [debolina696/nexora-hr](https://github.com/debolina696/nexora-hr)

---

## Key Features

- **Role-Based Access (Director & Employees):**
  - Director dashboard (`debolina696@gmail.com`) for managing employees, approving access requests, correcting employee name spellings, setting office geofence coordinates, and managing payroll.
  - Employee portal for daily selfie + GPS punch-in/out, leave applications, attendance logs, and salary slips.
- **Mumbai Office Geofencing:**
  - Configured for Bandra Kurla Complex (BKC), Mumbai (`19.0657, 72.8687`, `150 m` default radius), with adjustable coordinates and radius in Director settings.
- **Indian Currency & Holidays:**
  - All salary tables, daily rates, bonuses, deductions, and Excel exports formatted in Indian Rupees (`₹` INR, `en-IN`).
  - Preloaded with Indian national and gazetted holidays through **2036**, plus a Director-only Regional Holiday Manager.
- **Multi-Year Reporting (2024–2036):**
  - Year and month filters supporting historical and future schedules through **2036**.
- **Offline-Ready PWA & Excel Exports:**
  - Installable on Android, iOS, and Desktop via Service Worker (`sw.js`) and `manifest.json`, with 4-sheet Master Excel backup exports.

---

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS, Vanilla ES JavaScript, FontAwesome
- **Backend & Hosting:** Firebase Authentication, Cloud Firestore, Firebase Hosting
- **PWA:** Service Worker offline caching & Web App Manifest

---

## Project Structure

```text
nexora-hr/
├── index.html                  # Main application UI
├── app.css                     # Stylesheet
├── app.bundle.min.js           # Core HR, attendance, leave & payroll logic
├── firebase.bundle.min.js      # Firebase Auth & Cloud Firestore integration
├── sai-enhancements.min.js     # India localization, INR formatting, holidays & Director tools
├── pwa.bundle.min.js           # PWA install & update prompts
├── sw.js                       # Service Worker for offline caching
├── manifest.json               # Web App Manifest
├── offline.html                # Offline fallback page
├── logo.png / icon-*.png       # Nexora Technologies branding & PWA icons
└── vendor/                     # Bundled Firebase SDK, FontAwesome & fonts
