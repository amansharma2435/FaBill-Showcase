# FaBill

**Offline billing and inventory software for Indian shops, built as a Windows desktop app.**

FaBill (formerly JBL Billing) handles billing, stock, customer credit and GST reports in one app. Data is stored locally on the shop's own computer.

> Source code is private as this is a commercial product. A demo is available on request.

**Website:** https://fabill-biiling.netlify.app

## Features

- **POS billing:** counter billing for day-to-day sales
- **Inventory:** product and stock management
- **Udhar Khata:** track customer credit
- **Suppliers:** manage supplier records
- **Reports:** daily, product-wise and bill-wise sales with CGST/SGST, plus CSV export
- **Automatic backup:** the database is backed up when the app starts
- **Role-based access:** separate Owner, Manager and Cashier roles
- **Secure login:** PIN pad login and offline two-factor authentication (works with Google and Microsoft Authenticator)
- **First-run setup wizard:** set up the shop type and business details without touching code

## Tech Stack

| Area | Technology |
|---|---|
| Language | Python |
| User interface | CustomTkinter |
| Database | SQLite |
| Two-factor login | TOTP (RFC 6238) |
| Licensing | RSA-2048 signed, machine-locked licences |
| Packaging | PyInstaller and Inno Setup |

## Engineering Highlights

- **Faster navigation:** replaced stacked windows with a single-window shell. Pages are cached and warmed up in the background, and a dirty flag refreshes them only when data changes.
- **Offline licensing:** built a licence generation, verification and activation flow tied to the customer's machine.
- **Configurable for any shop:** moved all hardcoded shop details into settings, so the same build works for different businesses.
- **Installer-ready:** moved the database to the Windows AppData folder so the packaged app can store data reliably.

## Author

**Aman Sharma**
B.Tech in Computer Science and Engineering, Amity University Punjab (2024-2028)
GitHub: [@amansharma2435](https://github.com/amansharma2435)
