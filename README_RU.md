# RASHIT SEARCH — мультиплатформенная сборка

В проект добавлена основа для упаковки текущей веб-версии в Android (APK/AAB), iOS и настольные приложения Windows/macOS/Linux.

## Что уже подготовлено
- Исходная веб-версия в `index.html` и PWA-файлы.
- Capacitor-конфигурация с идентификатором `com.rashit.search`.
- Android workflow в GitHub Actions: сборка debug APK и release AAB.
- Electron-оболочка и workflow для Windows, macOS и Linux.

## Важно
Этот архив — исходный проект для сборки, а не готовые APK/IPA/EXE. В текущей среде нет Android SDK/Gradle и нет Xcode, а загрузка зависимостей из npm недоступна. Поэтому готовые бинарные установщики здесь не собраны.

Приложение пока использует OpenAlex API через интернет. Оно не содержит заранее скачанный полный корпус статей. Внутренний просмотр PDF возможен для открытых файлов, если источник разрешает их встраивание. Закрытые тексты нельзя копировать без лицензии.

## Как получить APK без Mac
1. Создать бесплатный аккаунт GitHub.
2. Создать репозиторий `rashit-search` и загрузить в него все файлы архива.
3. Открыть вкладку **Actions** и запустить workflow **Build Android APK and AAB** (или отправить commit в ветку `main`).
4. После завершения открыть запуск workflow и скачать artifact `rashit-search-android`.
5. Внутри будет debug APK для установки на Android. Для Google Play нужен подписанный release AAB; текущий workflow собирает AAB, но подпись ключом релиза и Play App Signing нужно настроить отдельно.

## Настольные приложения
Workflow **Build desktop apps** создаёт установщики под Windows, macOS и Linux. Их можно скачать в Artifacts соответствующего запуска GitHub Actions.

## iPhone / App Store без собственного Mac
iOS-проект можно собрать на облачном macOS runner (например, GitHub Actions или Codemagic), но для установки на реальные устройства и публикации в App Store нужна учётная запись Apple Developer, Bundle ID, сертификат/профиль подписи и App Store Connect. Одного APK для iPhone не существует. Эти секреты нельзя размещать в открытом репозитории.

## Локальная разработка
Требуются Node.js 22+, Android Studio + Android SDK для Android, Xcode на macOS для iOS.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Для настольной версии:

```bash
npm install
npm run desktop
npm run desktop:dist
```

## Перед публикацией
- Проверить политику конфиденциальности и обработку пользовательских данных.
- Добавить корректные иконки и скриншоты магазинов.
- Настроить контакт поддержки и страницу приложения.
- Настроить ключ подписи Android и хранить его вне Git.
- Проверить, что внешние PDF и API корректно работают в WebView на Android/iOS.
- Проверить правила App Store/Google Play и заполнить карточки приложения.
