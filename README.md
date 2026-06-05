# book-aurora-redirect

HTTPS → `saldo://` bridge for the [Saldo](https://github.com/jozefdrabik/book-aurora) Slovak personal-budget app.

## Why this exists

The Enable Banking AIS API requires every registered Allowed Redirect URL to use the `https://` scheme — custom URL schemes like `saldo://` are rejected with `unsupported scheme`. Mobile apps that want OS-level deep-linking from the bank consent flow therefore need an HTTPS bridge:

1. EB → browser navigates to `https://jozefdrabik.github.io/book-aurora-redirect/?code=…&state=…`
2. This page's inline script reassigns `window.location` to `saldo://eb-callback?code=…&state=…`
3. iOS / Android intercept the custom scheme and hand the URI to Saldo via [app_links](https://pub.dev/packages/app_links)
4. Saldo's `bank_setup_page` consumes the URI and calls `finishLink` automatically

Total round-trip is one page load on a static site — no backend, no analytics, no cookies.

## Hosting

GitHub Pages from `main` branch root. URL: <https://jozefdrabik.github.io/book-aurora-redirect/>.
