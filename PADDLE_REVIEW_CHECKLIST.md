# Edit Studio — Paddle-Ready Website Package (Review Before Publish)

## What Was Updated
1. **`index.html`**
   - Added Paddle.js v2 (`https://cdn.paddle.com/paddle/v2/paddle.js`).
   - Wired Monthly ($12/mo, 7-day trial) and Annual ($120/yr, 7-day trial) buttons to Paddle Live Price IDs:
     - Product ID: `pro_01maje0bjnbd19j86t0chxb3vr`
     - Monthly Price ID: `pri_01maje1qzvtp6w34wxxfmh6wqk`
     - Annual Price ID: `pri_01maje2q1md11ypczsyp8mkv9q`
   - Added clear **7-day free trial** badges, **2 devices** & **16 Free / 38 Pro** tool details, and **30-day refund guarantee** notes on Pricing & FAQ (AR + EN).
   - Removed all mentions of `Polar` and `Gumroad` (Paddle only as Merchant of Record).
   - Added footer links to `legal.html#terms`, `legal.html#privacy`, and `legal.html#refund`.
   - Replaced "Support opens at launch" modal with `[SUPPORT_EMAIL_PLACEHOLDER]`.
2. **`legal.html`**
   - New bilingual (AR/EN, Dark/Light) legal page with **Terms of Service**, **Privacy Policy**, and **30-Day Refund Policy**, explicitly naming **Paddle** as Merchant of Record.
3. **`_headers`**
   - Updated `Content-Security-Policy` and `Permissions-Policy` to allow `cdn.paddle.com`, `*.paddle.com`, and `payment` for Paddle Checkout.
4. **`sitemap.xml`**
   - Added `https://es-650.pages.dev/legal.html`.

## Placeholders to Replace Before Publishing to `japvis/es` (`main`)
- `[SUPPORT_EMAIL_PLACEHOLDER]` in `index.html` and `legal.html` → your real support email.
- `PADDLE_CLIENT_SIDE_TOKEN_PLACEHOLDER` in `index.html` (`SITE_CONFIG.paddle.clientToken`) → Paddle Live Client-side Token (`Paddle > Developer tools > Authentication`).
- Optional: `MAC_INSTALLER_URL_PLACEHOLDER` in `index.html` (`SITE_CONFIG.macDownloadUrl`) → your `.pkg` download URL.
