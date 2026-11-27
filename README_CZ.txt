SHOPNAV – PROTOTYP 1.0
=====================

Co projekt obsahuje
- Android Studio projekt pro vytvoření instalačního APK.
- Českou mobilní aplikaci s nákupním seznamem.
- Vyhledávání ukázkových výrobků a hlasové zadání (pokud jej Android WebView podporuje).
- Ilustrační půdorys supermarketu a zakreslení plánované trasy.
- Připravenou PWA strukturu pro případné spuštění také v mobilním prohlížeči.

DŮLEŽITÉ – CO JE A CO NENÍ HOTOVÉ
Toto je první funkční DEMO prototyp, nikoliv hotová navigace uvnitř skutečného Tesca.
Mapa je ilustrační a polohy výrobků jsou ukázkové. Aplikace zatím nezná skutečný půdorys konkrétní pobočky ani živé rozmístění zboží. Telefon sám o sobě obvykle nedokáže určit přesnou polohu mezi regály pomocí GPS.

Pro skutečné nasazení v konkrétním obchodě bude potřeba:
1. Získat nebo ručně vytvořit přesný plán dané pobočky.
2. Zanést skutečné pozice oddělení a výrobků.
3. Zajistit vnitřní lokalizaci – například QR značky v uličkách nebo Bluetooth majáky.
4. Ověřit trasu fyzicky v prodejně.

JAK VYTVOŘIT APK
1. Nainstaluj Android Studio z https://developer.android.com/studio
2. Rozbal ZIP do počítače.
3. V Android Studiu zvol Open a vyber složku ShopNav.
4. Počkej na dokončení Gradle Sync a případně potvrď instalaci Android SDK 35.
5. Zvol Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Výsledné APK najdeš v app/build/outputs/apk/debug/app-debug.apk

Poznámka: V tomto pracovním prostředí není nainstalované Android SDK ani Gradle, proto zde nelze APK bezpečně zkompilovat. Přikládám kompletní zdrojový Android projekt, ze kterého APK vytvoří Android Studio.
