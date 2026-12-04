ASMOD — package-keyed SINGLE FILE update system
===============================================

Ek hi file (version.txt) = sab apps ek jagah manage.
App apna package name padke apni line dhundhta hai.

========================================
version.txt FORMAT
========================================
https://raw.githubusercontent.com/officialsycronix/ASMOD/main/version.txt

  # comment allowed
  com.example.app=238   # Example App v2.3.8
  com.some.otherapp=12   # MovieBox

Rule:
  app ka versionCode < line value  -> FORCED UPDATE DIALOG
  app ka versionCode >= line value -> normal (kuch nahi)
  line missing / value 0 ya -1      -> us app ke liye OFF
  fetch fail / offline              -> normal (block nahi)

========================================
PEHLI BAAR — naya app inject
========================================
1. APK inject karo (classes9.dex + logo + hook line)
   — DEX SAB APPS ME SAME, per-app rebuild NAHI
2. version.txt me line ADD karo:
   <naya.package.name>=<uska abhi ka versionCode>
   git push
3. Bas. Us app me dialog OFF (barabar hai).

Package name nikalne ka:
  aapt2 dump badging app.apk | grep package

========================================
UPDATE DENI HAI (release ke time)
========================================
1. Naya APK banao — manifest versionCode BADHAO (238 -> 239)
2. version.txt me SIRF USKI LINE badlo:
   com.example.app=239
   git push
3. Purane users: 238 < 239 -> DIALOG
   Baaki sab apps UNTOUCHED -> unme kuch nahi

CDN cache ~5 min — turant nahi, thodi der me live.

========================================
FILES
========================================
  classes9.dex              -> inject (sab apps me same)
  modkit_logo.jpg           -> assets/ (skip agar pehle se hai)
  src/.../Asmod.java        -> source (VERSION_URL config)
  version.txt               <- THE single control file
  hook.txt                  -> smali attach lines

INJECT (smali):
  Lcom/asmod/update/Asmod;->attach(Landroid/content/Context;)V
