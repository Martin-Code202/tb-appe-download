# Perch — download page

A one-page static site for colleagues to download and install the Perch
Android app.

```
perch-download/
├─ index.html            # the download page
├─ vercel.json           # serves the .apk as a download
├─ perch-v1.5.9.apk     # the app (Android release build)
└─ README.md
```

## Deploy to Vercel

From this folder, with the Vercel CLI (`npm i -g vercel`):

```bash
vercel            # first run: log in + link a new project (accept the defaults)
vercel --prod     # publish to the production URL
```

That's it — no build step, no framework. Vercel serves the files as-is.
The live link to share is:

    https://tb-perch-download.vercel.app

(`perch-download.vercel.app` is taken by an unrelated project on Vercel, hence
the `tb-` prefix. The older `tb-pearch-download.vercel.app` is still aliased to
the same deployment, so links handed out before the rename keep working.)

The page's QR code and download button both point at the APK on whatever
origin the page is served from, so any of these URLs work.

Prefer the dashboard? Drag this folder onto https://vercel.com/new, or push it
to a Git repo and import it — same result.

## Updating the app

1. Bump `version:` in the app repo's `pubspec.yaml`, then build a new release:
   `flutter build apk --release`.
2. Copy it in here, e.g. `perch-v1.6.0.apk`, and `git rm` the old one.
3. In `index.html`, update the three `perch-v1.5.9.apk` references (the button
   `href`, the QR `apkUrl`, and the size-check `fetch`) and the `Version 1.5.8`
   chip.
4. `vercel --prod` again.

## Notes

- **Android only.** iPhones can't install APKs (that needs TestFlight).
- The QR image is fetched from `api.qrserver.com` at view time. To make the
  page fully self-contained, swap it for a locally-generated QR later.
- The APK is ~80 MB. If a Vercel deploy ever rejects the size, host the APK on
  GitHub Releases (or Vercel Blob) and point the button/QR at that URL instead.
