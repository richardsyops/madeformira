# Made for Mirable

A browser-based birthday surprise microsite with a personalized greeting, media, language support and optional account/settings integrations.

Vietnamese is the default language; visitors can switch to English using the page language control.

## Local preview

Serve the repository root rather than opening the file directly:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Project structure

- `index.html` — page structure, greeting content and runtime script loading.
- `css/` — visual styling.
- `image/` and `music/` — local media assets.
- `lang.js` — language text and translations.
- `jscp/` — application, authentication, settings and interface scripts.

## Runtime integrations

The page loads the Firebase Authentication browser SDK and Socket.IO client from external CDNs. The local scripts under `jscp/` provide the app-specific behavior. A local static server is enough to preview the interface, but any account or realtime feature also depends on the matching Firebase project and service endpoint being configured and available.

Before publishing:
- Confirm the Firebase project's authorized domains and Authentication providers.
- Enforce access control in Firebase Security Rules and on the server; client-side checks are not a security boundary.
- Never put service-account credentials, private keys or privileged server secrets in browser code.
- Confirm that any remote service endpoint is intended for this deployment.

## Customize

Update the greeting and visible page content in `index.html`, translation strings in `lang.js`, and the corresponding local media in `image/` or `music/`. Preserve the document language, mobile viewport and accessible names on controls.

## Build and deployment

There is no package manager or bundler. Deploy the repository root to a static host. Firebase and realtime integrations must be configured separately; a static deployment alone does not provide those backend services.
