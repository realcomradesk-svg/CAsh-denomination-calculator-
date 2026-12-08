# INR Cash Denominator

A free, open-source cash denomination slip for Indian rupees (INR), styled like a printed bill.
Install it on your phone as an app. It works offline.

## Features
- Notes: ₹500, ₹200, ₹100, ₹50, ₹20, ₹10 (plus ₹2000, withdrawn in 2023 but still legal tender)
- Coins: ₹20, ₹10, ₹5, ₹2, ₹1
- Bill-style slip with business name, slip number, date and time
- Total in Indian number format (₹1,23,456) and in words (lakh / crore)
- Notes and coins subtotals with piece counts
- Expected amount check with a TALLIED / SHORT / EXCESS stamp
- Counted by / Verified by lines
- Share the slip to WhatsApp, email and more (or copy it)
- Saves your current slip on the phone; nothing is sent to any server
- Installable on phone (Progressive Web App), works offline, light and dark mode

## Host it free on GitHub Pages
1. Create a public repository on GitHub and upload every file and the `icons` folder.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute or two the app is live at `https://<your-username>.github.io/<repo-name>/`.

## Install on your phone
- **Android (Chrome):** open the link, tap the ⋮ menu → **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** open the link, tap **Share** → **Add to Home Screen**.

The app then opens full screen from its own icon and works without internet.

## Files
- `index.html` — the app
- `manifest.json` — app name, icon and colours for installing
- `sw.js` — service worker for offline use
- `icons/` — app icons

## License
[MIT](LICENSE)
