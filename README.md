# TB Appe — download page

A one-page static site for colleagues to download and install the TB Appe
Android app.

```
tb-appe-download/
├─ index.html            # the download page
├─ vercel.json           # serves the .apk as a download
├─ tb-appe-v1.5.4.apk    # the app (Android release build)
└─ README.md
```

## Deploy to Vercel

From this folder, with the Vercel CLI (`npm i -g vercel`):

```bash
vercel            # first run: log in + link a new project (accept the defaults)
vercel --prod     # publish to the production URL
```

That's it — no build step, no framework. Vercel serves the files as-is and
hands out a URL like `https://tb-appe-download.vercel.app`. Share that link;
the page's QR code and download button both point at the APK on the same URL.

Prefer the dashboard? Drag this folder onto https://vercel.com/new, or push it
to a Git repo and import it — same result.

## Updating the app

1. Build a new release: `flutter build apk --release` in the app repo.
2. Copy it in here, e.g. `tb-appe-v1.6.0.apk`.
3. In `index.html`, update the two `tb-appe-v1.5.4.apk` references and the
   `Version 1.5.4` chip.
4. `vercel --prod` again.

## Notes

- **Android only.** iPhones can't install APKs (that needs TestFlight).
- The QR image is fetched from `api.qrserver.com` at view time. To make the
  page fully self-contained, swap it for a locally-generated QR later.
- The APK is ~80 MB. If a Vercel deploy ever rejects the size, host the APK on
  GitHub Releases (or Vercel Blob) and point the button/QR at that URL instead.
