SAM ZEROX - Android Studio Project

Yeh Android APK banane ke liye project source hai. Yeh compiled APK nahi hai.

APK banane ke steps:
1. Computer/laptop par Android Studio install karein.
2. Is ZIP ko Extract karein.
3. Android Studio kholkar "Open" par click karein.
4. Extract kiya hua SAM_ZEROX_Android_Studio_Project folder select karein.
5. Gradle sync complete hone dein. Android SDK 35 aur JDK 17 install karne ko kahe to allow karein.
6. Menu: Build > Build Bundle(s) / APK(s) > Build APK(s).
7. Build complete hone par "locate" par click karein.
8. APK aam taur par app/build/outputs/apk/debug/app-debug.apk mein milega.
9. APK phone mein bhejkar install karein. Phone pooche to is source se install allow karein.

App details:
- App name: SAM ZEROX
- Package: com.samzerox.app
- Website UI app ke andar local assets se khulti hai.
- File chooser ka basic support included hai.
- UPI intent link phone ke installed UPI app mein kholne ki koshish karega.

IMPORTANT LIMITATIONS:
Yeh Android wrapper hai, live multi-customer ordering backend nahi.
Purane prototype ki tarah local browser/app storage par data rahega; dusre phone par orders automatically sync nahi honge.
Real SMS OTP, verified UPI payment gateway, cloud file upload, owner/customer live sync, server security aur Maps-based distance calculation abhi configured nahi hain.
APK ko public customers ke liye launch karne se pehle secure backend aur payment verification zaroori hai.
