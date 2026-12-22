# DotERP Website

Accounting, GST billing, inventory, payroll aur Excel-to-Tally import ke liye DotERP ERP software ki static website. Plain HTML, CSS aur JavaScript.

> Note: "DotERP" placeholder brand naam hai — apna asal company naam saari files me ek saath replace karke badlein. Download buttons me installer links `#` placeholder hain — apni `.exe` file ke links lagayein. Support email `support@doterp.com` bhi placeholder hai.

## Pages

- `index.html` – Home page (white theme, forced light)
- `apps.html` – ERP Modules lineup (17 modules)
- `studio.html` – DotERP Suite overview
- `pricing.html` – Pricing plans (₹, yearly)
- `download.html` – Download page (Windows installer + ExcelToTally tool)
- `support.html` – Support and FAQ
- `desktop.html` – Redirect to download page
- `apps/*.html` – Har ERP module ka detail page (filenames template ke hi rakhe hain taaki links na tootein)

## Tech

- Static HTML/CSS/JS (`index.html` ka inline CSS, baaki pages `styles.css`)
- Google Fonts (Inter, Archivo, Instrument Serif, JetBrains Mono)
- White/light theme — dark mode hata diya gaya hai, system dark ho tab bhi site white hi dikhegi
- Responsive layout with mobile navigation

## Run locally

```powershell
python -m http.server 8000
```

Phir browser me `http://localhost:8000` kholein.
