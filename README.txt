WRYTOLE REPORT SYSTEM — PROFESSIONAL UPDATE

PACKAGE CONTENTS
- index.html: existing report application with side menu, school profile, terms gate, cookie notice and report colour controls.
- about.html, subscription.html, directions.html, privacy.html, cookies.html, terms.html, contact.html: linked information pages.
- manifest.webmanifest and service-worker.js: PWA installation/offline cache/update-check support on HTTPS hosting.

DEPLOYMENT
Upload ALL files and service-worker.js to the same directory on the HTTPS host. Keep filenames unchanged and ensure the host serves service-worker.js from the same directory as index.html. Open the site online once so the browser can install the service worker and cache the app. Updates are detected when the browser checks the service worker; users may see a reload prompt.

IMPORTANT TECHNICAL LIMITS
1. This is a web/PWA package, not a compiled or signed Android APK. An APK requires a separate Android wrapper/build, signing, device testing and release process.
2. A browser cannot read all phone files, monitor other apps or inspect device activity. File selection and downloads must be user-initiated.
3. A website cannot guarantee a two-account cap across all browsers on a phone, across browser profiles, or across devices. The current offline local database is browser-profile/device-specific. A reliable global account limit requires a server-side account service.
4. Offline data does not automatically sync across browsers/devices. Use backup and restore.
5. Subscription duration is signed and retained in the existing activation record. The profile displays an estimated payment allocation only when the amount entered in the activation request on this browser is later associated with the activation. The current signed activation code format confirms duration but does not itself include the payment amount; the displayed amount is a local request estimate, not independent payment verification. Wrytole Management payment records remain authoritative. If the request was made on a different browser, the amount cannot be reconstructed from the local activation code.
6. The application has no access to server-side price management or a separate admin generator in this package. Price changes still need to be reflected in the app and admin activation workflow.

DATA SAFETY
The original report application code and IndexedDB database name are retained. Back up school records before deployment and test the update on a copy first. Do not clear browser data during deployment.
