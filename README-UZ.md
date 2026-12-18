# SKLAD — iOS loyihasi

Bu papka siz yuborgan `index.html` dasturini Capacitor orqali iOS ilova qobig‘iga joylaydi. Asl ombor, IMEI, sotuv va hisob-kitob funksiyalari saqlangan.

## Muhim
- iOS ilovasini yig‘ish uchun **Mac kompyuter va Xcode** kerak. Windows'da Apple vositalarisiz `.ipa` faylini yig‘ib/imzolab bo‘lmaydi.
- Bu tayyor imzolangan `.ipa` emas, iOS uchun manba loyiha.
- Firebase hozircha to‘liq sozlanmagan: `www/index.html` ichidagi `apiKey`, `messagingSenderId`, `appId` qiymatlarini Firebase loyihangiz ma’lumotlari bilan almashtiring.
- Firestore uchun ochiq `allow read, write: if true` qoidasini ishlatmang.

## Mac'da ishga tushirish
Node.js LTS va Xcode o‘rnating. Terminalda shu papkaga kirib bajaring:

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

Xcode ochilgach:
1. `App` → `Signing & Capabilities` bo‘limida Apple Developer Team tanlang.
2. `ios/App/App/Info.plist` fayliga kamera ruxsatini qo‘shing:
   - Key: `Privacy - Camera Usage Description`
   - Value: `Kamera telefon IMEI raqamini skanerlash uchun ishlatiladi.`
3. Haqiqiy iPhone'ga ulang va Run bosing.
4. App Store uchun `Product → Archive` orqali arxivlang.

## Eslatma
- IMEI skaneri kamera ruxsatini talab qiladi.
- Internet bo‘lmasa Firebase va CDN orqali yuklanadigan kutubxonalar ishlamasligi mumkin.
- Mahalliy ma’lumotlar qurilmaning localStorage xotirasida saqlanadi; qurilmalararo sinxronlash uchun Firebase sozlanishi kerak.
