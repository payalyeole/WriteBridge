# WriteBridge – Android app banane ke steps

## Ek baar ka setup (computer par)
1. Node.js (18 ya naya) install karo: https://nodejs.org
2. Android Studio install karo: https://developer.android.com/studio
   (JDK Android Studio ke saath aa jata hai)

## APK banana
Is folder me terminal kholo aur ye chalao:

    npm install
    npx cap add android
    npx cap sync
    npx cap open android

Android Studio khulega. Gradle sync poora hone do (pehli baar kuch minute lagte hain). Phir:

    Build  >  Build Bundle(s) / APK(s)  >  Build APK(s)

APK yahan milegi:

    android/app/build/outputs/apk/debug/app-debug.apk

## Phone me install karna
1. APK file phone me bhejo (WhatsApp, Drive ya USB).
2. File kholo. Android "unknown apps" ki permission maangega, allow karo.
3. Install dabao.

## App me badlav karna
`www/index.html` edit karo, phir `npx cap sync` chalao aur dubara APK banao.

## Play Store ke liye
Debug APK sirf test ke liye hai. Play Store par daalne ke liye signed release bundle (AAB) aur Google Play developer account chahiye. Account banane aur payments ke liye kisi bade (adult) ya professional ki madad lo.

## Dhyan rakho
- Website ka form abhi demo hai, data save ya send nahi karta. Real requests ke liye backend jodna padega.
- Fonts internet se aate hain. Offline me phone ke default fonts dikhenge.
