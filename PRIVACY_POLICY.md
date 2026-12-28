# AutoSnap Editor Browser Extension Privacy Policy

Last updated: December 28, 2026

## Who we are

AutoSnap Editor is a browser extension sold by its independent developer. It is not an official product of Google, Microsoft, Mozilla, or Brave.

## What the extension does

AutoSnap Editor resizes, compresses, converts, and watermarks photos that you choose from your own computer. All photo processing happens inside the extension's own page in your browser.

## Photos

- Your photos are processed only on your computer.
- Photos are never uploaded, and the extension does not send photo content, file names, or image metadata to any server.
- When a photo is saved, it is re-encoded in the browser. This removes camera EXIF data, including GPS location, from the output. The page shows "EXIF Stripped Locally".
- The extension does not read the websites you visit. It asks for no website access, no browsing history, no cookies, and no clipboard access, and it does not connect to crypto wallets.

## Pro license key

- The free version processes up to 50 photos per batch. Pro, unlocked with a one-time license key bought on Gumroad, processes up to 500 photos per batch.
- If you choose to enter a Pro license key and click "Activate Pro" or "Re-check license", the extension sends a request to `https://api.gumroad.com/v2/licenses/verify` over HTTPS, only to check that the key is valid. The request contains exactly three fields:
  - `product_id`: the public identifier of the AutoSnap Editor product on Gumroad.
  - `license_key`: the Pro license key you entered.
  - `increment_uses_count`: `true` on the first activation, so Gumroad counts the use of the key, and `false` when you re-check the license.
- No other information is sent with this request.
- This happens only when you click one of those buttons. The extension does not contact Gumroad at any other time, and photo editing works offline.
- Gumroad's response can include purchase details such as the buyer's email address. The extension does not read, store, or forward the email address or other purchase details. It only checks whether the license is valid and whether the purchase was refunded, disputed, or charged back.
- Gumroad handles that request under its own privacy policy: https://gumroad.com/privacy

## What is stored on your computer

The extension stores a small amount of data in your browser's local extension storage (`chrome.storage.local`):

- Your last size preset, output format, quality, and fit mode.
- After a successful Pro activation: the license tier, the time of verification, and `licenseHash`, an unsalted one-way SHA-256 hash of the license key (no salt or secret is added). `licenseHash` is used only on your computer to recognize that Pro is activated. The license key itself is not stored, and the buyer's email address is never stored.

This data stays in your browser. You can remove the license from the Pro dialog ("Remove license"), or remove all of it by uninstalling the extension.

## What we do not do

- No analytics, advertising, tracking, or fingerprinting.
- No sale or sharing of personal data.
- No remotely hosted code. All code is included in the extension package.

## Permissions

- `storage`: remembers the settings and license status listed above.
- Access to `https://api.gumroad.com`: used only to verify a Pro license key when you ask for it.

## Changes

If this policy changes, the updated version will be posted with a new date.

## Contact

Support Contact: Available via our Gumroad product support page: https://3286365506960.gumroad.com/l/mtemdv
