# Shruthi Stock — update channel

This public repository holds only the app update packages (`v*.zip`) and
`manifest.json` for the Shruthi Stock desktop app. No shop data, tokens or
personal information are ever stored here.

Installed copies of the app check `manifest.json` on the `main` branch, verify
each package by size and SHA-256, install it beside their data and apply it on
the next start. The stock database is never modified by an update.

App feed URL: `https://api.github.com/repos/dakshadev/shruthi-stock-updates/contents/manifest.json?ref=main`
