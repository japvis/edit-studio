# Edit Studio — Paddle-Ready Website Package (v2 Verified)

## Summary of Changes
1. **`index.html`**
   - Wired Paddle.js v2 (`https://cdn.paddle.com/paddle/v2/paddle.js`) with Paddle Live Product & Price IDs:
     - Product ID: `pro_01maje0bjnbd19j86t0chxb3vr`
     - Monthly Price ID ($12/mo + 7-day free trial): `pri_01maje1qzvtp6w34wxxfmh6wqk`
     - Annual Price ID ($120/yr + 7-day free trial): `pri_01maje2q1md11ypczsyp8mkv9q`
   - Updated Hero, Pricing, FAQ, and Download sections for full **macOS (.pkg)** and **Windows (.exe)** availability side by side.
   - Updated all refund text to **14-day money-back guarantee** (AR & EN) and Paddle only as Merchant of Record.
   - Linked `legal.html#terms`, `legal.html#privacy`, and `legal.html#refund` in the footer and pricing bar.
2. **`legal.html`**
   - Complete bilingual (AR/EN, Dark/Light) Terms of Service, Privacy Policy, and 14-Day Refund Policy naming Paddle as Merchant of Record.
3. **`_headers`**
   - Updated CSP and Permissions-Policy to allow Paddle.js and Paddle Checkout.
4. **`sitemap.xml`**
   - Added `https://es-650.pages.dev/legal.html`.

## Placeholders to Fill Before Final Launch
- `[SUPPORT_EMAIL_PLACEHOLDER]` in `index.html` and `legal.html`
- `PADDLE_CLIENT_SIDE_TOKEN_PLACEHOLDER` in `index.html` (`SITE_CONFIG.paddle.clientToken`)
- `MAC_INSTALLER_URL_PLACEHOLDER` & `WINDOWS_INSTALLER_URL_PLACEHOLDER` in `index.html`
