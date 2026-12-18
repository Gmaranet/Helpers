# MaxWebApk — сборка и аудит

APK собран из исходников [Hinderchik/MaxWebApk](https://github.com/Hinderchik/MaxWebApk) (MIT) на этом хосте 18.12.2026 и проверен по факту, а не по README апстрима.

- Файл: `MaxWebApk-1.0-release.apk` (4 725 352 байт)
- SHA-256: `7b9e7eca6e8ea8bf7e5e9abc7d52150ffd61bfc6087919ab40b40d297635c4a1`
- Пакет: `com.maxweb.xunkal1`, versionName `1.0`, versionCode `1`
- minSdk 24, targetSdk 34, compileSdk 36
- Подпись: Android Debug (`CN=Android Debug,O=Android,C=US`), SHA-256 сертификата `f4674211566180c9033f032f604d59db01d473134a21d06da0a8ec07239e9e5c`, схемы v2 + v3. Так же (debug-ключом) подписывает свои релизы CI апстрима; для обновлений поверх этой сборки понадобится тот же ключ.

## Источник и сборка

- Коммит: `d5445cbac73bbebf60ec5d5a6f3d363882e6a0ef` (master, 19.10.2026, «Fix: simplified gradlew script (POSIX compatible)»)
- Хост: Orange Pi 5 Plus, Debian 13, aarch64 (без Android Studio)
- JDK 21 (Temurin не ставился, openjdk-21-openjdk-arm64), Gradle 8.6, AGP 8.4.0, Kotlin 1.9.20
- `compileSdk 36` (android.jar из `platform-36_r02.zip`), `buildToolsVersion 35.0.0`
- Т.к. официальный Android SDK не содержит ARM64-бинарников build-tools:
  - `aapt2` 2.19-11948202 — официальный x86_64 из `build-tools_r35_linux.zip`, запущен через `qemu-user-static` (override `android.aapt2FromMavenOverride`);
  - `aapt`, `aidl`, `zipalign`, `dexdump` — ARM64-сборки Debian (`aapt`, `aidl`, `android-sdk-build-tools`, `dexdump`);
  - `core-lambda-stubs.jar`, `d8.jar`, `apksigner.jar` — из `build-tools_r35_linux.zip`.
- Команды: `gradle assembleDebug`, `gradle assembleRelease`; release-APK выровнен `zipalign -p 4` и подписан `apksigner` (v2/v3).
- На устройстве/эмуляторе APK не запускался (эмулятора на ARM64-хосте нет): проверка статическая — сборка, подпись, манифест, DEX.

## Разрешения по факту (`aapt dump permissions`)

```
android.permission.INTERNET
android.permission.RECORD_AUDIO
android.permission.CAMERA
android.permission.MODIFY_AUDIO_SETTINGS
com.maxweb.xunkal1.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION   (signature-level, автогенерируется androidx.core; не рантайм-разрешение)
```

Нет: `READ_CONTACTS`, `READ/WRITE_EXTERNAL_STORAGE`, `READ_MEDIA_*`, геолокации, `VpnService`/`BIND_VPN_SERVICE`, `ACCESS_NETWORK_STATE`, `QUERY_ALL_PACKAGES`, `POST_NOTIFICATIONS`.

## Что ещё внутри APK

- Компоненты: одна `activity` (`MainActivity`, exported, только launcher intent); один `provider` `androidx.startup.InitializationProvider` (exported=false, инициализаторы emoji2 и lifecycle); сервисов и ресиверов нет.
- Нативных библиотек (`.so`) нет. DEX один (`classes.dex`, 8.6 МБ).
- Классы приложения: только `MainActivity`, `TrustManagerFactoryHelper`, `prefs.AppPrefs` и `R`; остальное — Kotlin/AndroidX/Material (`com.google.android.material`, `androidx.*`).
- Строки в DEX: домены только `web.max.ru`, `max.ru`, `oneme.ru` и стандартный `appassets.androidplatform.net` (AndroidX WebView asset loader). Токенов `apptracer`, `vk-analytics`, `google-analytics`, `firebase`, `crashlytics`, `rustore`, `appsflyer` — 0 вхождений (совпадения `MyTracker`/`yandex`/`adjust` — ложные: класс `androidx.constraintlayout...$MyTracker`, regex public-suffix в AndroidX, методы `adjust*` в Material).
- `android:usesCleartextTraffic="false"`, `allowBackup="true"` (правила backup пустые; WebView-cookies теоретически могут попасть в системный бэкап).

## Расхождения README апстрима с кодом (важно)

1. **SSL:** README обещает `proceed()` только для `*.max.ru` / `*.oneme.ru`. В коде `onReceivedSslError` вызывает `handler.proceed()` **безусловно для любого хоста** — то есть WebView принимает и невалидные сертификаты (потенциальный MITM для любого сайта, открытого внутри обёртки).
2. **Сертификат Минцифры:** `TrustManagerFactoryHelper` с `RUSSIAN_TRUSTED_ROOT_CA_PEM` в репозитории есть, но ниоткуда не вызывается — в работе не участвует.
3. **Runtime permissions:** README пишет, что CAMERA/RECORD_AUDIO «запрашиваются при старте». Кода запроса (`requestPermissions`) нет: разрешения придётся выдать вручную в «Настройки → Приложения → Max → Разрешения», иначе камера/микрофон (звонки) работать не будут.
4. Проверка origin в `onPermissionRequest` — через `origin.contains("max.ru")` / `contains("oneme.ru")`, т.е. подстрока, а не точный хост.
5. `AppPrefs` (тема, desktop-режим, JS/DOM/db) объявлен, но не используется.

## Установка

```bash
adb install -r MaxWebApk-1.0-release.apk
```
или скопировать на телефон и открыть (разрешить установку из неизвестных источников).

## Итог

Список разрешений подтверждён по факту: приложение не запрашивает контакты, файлы, медиа, геолокацию и не использует VPN/сетевой стек; трекерных SDK в DEX нет. Ограничения — п. «Расхождения» выше (главное: безусловный обход SSL-ошибок).
