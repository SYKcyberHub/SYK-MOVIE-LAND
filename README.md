# SYK Movie Land

Android-first, mobile-responsive movie discovery PWA.

## Included in this release
- External CSS and JavaScript with a restrictive Content Security Policy (CSP) to reduce inline-script injection risk.
- Responsive catalogue cards, search and genre/type filters.
- Movie detail sheets and local star ratings/reviews.
- Watchlist, recently viewed history and light/dark theme.
- Feedback form and privacy notice.
- Installable PWA manifest, app icon and offline shell caching.

## Production boundary
This release is a **front-end prototype** with sample catalogue entries. It does not include a movie streaming backend, licensed movie files, live TV feeds, payment processing, ad network, account system, or a connected feedback service. Watchlist/reviews/feedback are stored only in the visitor's browser and are not synchronized.

Before public production:
1. Replace demo entries with metadata and artwork you are authorized to use.
2. Connect only licensed, public-domain, or otherwise rights-cleared playback/trailer providers.
3. Add a secure backend and database with row-level access policies; never expose service-role secrets in browser code.
4. Add owner/admin authentication, moderation, content takedown, privacy policy and terms.
5. Test playback, subtitles, accessibility, performance, security headers and offline behavior on Android.

## Deployment
Enable GitHub Pages for the repository's `main` branch (root). PWA service workers require HTTPS, which GitHub Pages provides.


GitHub Pages deployment is configured to enable Pages on first deployment.
