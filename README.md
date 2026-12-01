<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/icons/icon128-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/icons/icon128-light.png">
  <img alt="Autofill icon" src="assets/icons/icon128-light.png" width="96" height="96">
</picture>

# Autofill

Current published website for the Autofill Chrome and Edge extension.

[Chrome Web Store](https://chromewebstore.google.com/detail/autofill/blfejlinagkbnhlgaageoakekkgfhbng) · [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/autofill/cpgkjlkppciifcjcaklpbknkochblnpk) · [Website](https://cp529414.github.io/Autofill/) · [Practice](https://cp529414.github.io/Autofill/practice.html) · [User guide](https://cp529414.github.io/Autofill/guide.html) · [Privacy](https://cp529414.github.io/Autofill/privacy.html) · [Terms](https://cp529414.github.io/Autofill/terms.html)

Report issues at https://github.com/cp529414/Autofill/issues. Do not include private values or exported rules containing sensitive data.

This repository contains only the current publication snapshot.

## Website checks

Use Node.js 24 or later. Run `npm ci` and `npm test` to check published links,
page structure, sample backup targets, form behavior, and library initialization.
These tests cover the website demos; the extension source is maintained separately.
