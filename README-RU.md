# СКЛАД — iOS проект

Этот проект упаковывает ваш исходный сайт `index.html` в нативную оболочку iOS через Capacitor.
Функции исходного проекта сохранены.

## Важно
- Для сборки iOS-приложения нужен **Mac с Xcode**. На Windows нельзя собрать или подписать `.ipa` штатными средствами Apple.
- Это исходный iOS-проект, а не готовый подписанный `.ipa`.
- Перед использованием облачной синхронизации заполните Firebase `apiKey`, `messagingSenderId` и `appId` в `www/index.html`. Сейчас в исходном файле стоят заглушки.
- Проверьте Firebase Authentication, Firestore Rules и безопасность базы. Не используйте открытые правила `allow read, write: if true` в рабочем приложении.

## Сборка на Mac
Установите Node.js LTS и Xcode, затем в терминале из этой папки выполните:

```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```

В Xcode:
1. Откройте `App` target → `Signing & Capabilities`.
2. Выберите свою Team и задайте уникальный Bundle Identifier, если потребуется.
3. В `ios/App/App/Info.plist` добавьте:
   - `Privacy - Camera Usage Description` (`NSCameraUsageDescription`): `Камера используется для сканирования IMEI телефонов.`
4. Проверьте запуск на реальном iPhone (камера не работает в iOS Simulator как на устройстве).
5. Для установки на устройство нажмите Run; для публикации используйте Product → Archive.

## Особенности
- IMEI сканер использует `getUserMedia` и ZXing как резервный декодер. Разрешите доступ к камере при первом запуске.
- Данные localStorage хранятся локально на устройстве. Для синхронизации между устройствами нужна корректно настроенная Firebase.
- Внешние CDN-скрипты (ZXing и Firebase) требуют интернет-соединения.
- В исходном коде авторизация при выключенном/не настроенном Firebase использует локальный механизм; для реального использования настройте Firebase Authentication.
