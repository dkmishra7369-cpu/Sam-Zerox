SAM ZEROX Android-installable prototype (PWA)

Files:
- index.html: app interface
- manifest.webmanifest + icons: installable app metadata
- sw.js: basic offline cache

Install on Android:
1. Host this folder on an HTTPS website (PWA installation requires HTTPS or localhost).
2. Open the website in Chrome on Android.
3. Tap Chrome menu (three dots) > Install app / Add to Home screen.
4. The SAM ZEROX icon will appear on the phone.

Admin:
- Open Admin Dashboard tab.
- Demo PIN: 1234.
- Open Settings to edit service prices, UPI ID, WhatsApp number, address and delivery rules.
- Settings are saved only in that browser/device.

Important:
This is NOT a compiled APK and is not production-ready. It is an installable PWA prototype.
Orders, file uploads, settings and payment are not synced across different devices. Files are not uploaded to a server. Demo OTP is 123456. UPI handoff is not verified payment. Before public customer use, build a secure backend with cloud file storage, server-side admin, real SMS OTP, payment gateway/webhook verification, and Maps distance calculation. For a true APK, import/wrap this web app in an Android project and build/sign it using Android Studio.
