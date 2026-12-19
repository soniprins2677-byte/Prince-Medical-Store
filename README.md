# Prince Medical Store — starter website

A responsive pharmacy storefront starter with product search/categories, cart, WhatsApp checkout and a local demo catalogue admin screen.

## Run locally
Open `index.html` in a browser, or use VS Code Live Server.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `prince-medical-store`).
2. Upload `index.html`, `style.css`, `app.js`, and this README to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. GitHub will show the published website URL after deployment.

## Demo admin login
- Username: `admin`
- Password: `Prince@123`

**Important:** This is a front-end starter only. Admin changes are stored in the current browser's localStorage and are not shared across devices. The demo password is visible in `app.js`; it is not secure. Do not use it for real store operations or store customer/patient information. Before going live with a real admin panel, connect a backend such as Supabase or Firebase with server-side authentication, database rules, backups and role-based access.

## Pharmacy compliance
The sample products are non-prescription/general catalogue placeholders. Replace them with verified store inventory. Prescription medicines should not be offered for sale without a valid prescription and compliance with applicable Indian laws and pharmacy requirements. Confirm stock, price, prescription and delivery eligibility directly with the pharmacist before accepting an order.
