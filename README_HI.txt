DPBOOS ADMIN - PHONE SE APK BUILD GUIDE
=======================================

Is project mein aapka existing Admin Panel HTML Android WebView app ke andar chalta hai.
Supabase URL/key aur existing login/data logic HTML se hi use hota hai. Koi database migration nahi.

PHONE SE APK BANANE KA TARIKA (GitHub Actions)
----------------------------------------------
1. ZIP ko phone mein download karke extract karein.
2. Chrome mein https://github.com kholein aur sign in karein.
3. New repository banayein: dpboos-admin-app (Public ya Private).
4. Repository ke andar Add file > Upload files chunein.
5. Extract kiye hue project folder ke ANDAR ki saari files/folders upload karein.
   Dhyan rahe .github folder bhi upload ho aur repository root mein build.gradle,
   settings.gradle, app/ aur .github/ dikhne chahiye.
6. Commit changes karein. GitHub Actions tab kholein.
7. 'Build DPBOOS Admin APK' workflow select karein; zarurat ho to Run workflow dabayein.
8. Build complete hone par run kholein, neeche Artifacts mein
   DPBOOS-Admin-debug-APK download karein.
9. ZIP artifact extract karein. app-debug.apk par tap karke install karein.
   Android pooche to Chrome/Files ke liye Install unknown apps allow karein.

BUILD DETAILS
-------------
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9
- Java: 17
- Compile SDK: 35
- Minimum Android: 6.0 (API 23)

IMPORTANT
---------
- App ko Supabase ke liye internet chahiye.
- Existing Supabase Auth admin login hi use hoga.
- Publishable/anon key client app mein ho sakti hai; service-role/secret key kabhi add na karein.
- Pehle test install karke login, result save, week manager aur website sync verify karein.
- APK debug-signed hogi. Public distribution ke liye release signing alag se configure karein.
