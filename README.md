1. Что скачать и установить
1.1. Android Studio
Скачайте Android Studio с официального сайта: https://developer.android.com/studio

Установите на домашний ПК.

При первом запуске мастер Setup Wizard предложит скачать базовые компоненты — соглашайтесь и не прерывайте загрузку.

1.2. SDK (любая версия 33–37)
В Android Studio откройте: Tools → SDK Manager.

На вкладке SDK Platforms отметьте, например, Android 14.0 (API 34) (или 33, 35, 36, 37).

На вкладке SDK Tools убедитесь, что установлены:

Android SDK Build-Tools

Android SDK Platform-Tools

Android Emulator (необязательно, если тестируете на телефоне)

Нажмите Apply → OK.

Убедитесь, что напротив выбранной версии в SDK Manager стоит статус Installed.

1.3. Подготовка телефона Android
Настройки → О телефоне → 7 раз нажмите на Номер сборки, чтобы включить режим разработчика.

Настройки → Для разработчиков → включите Отладка по USB (USB Debugging).

Подключите телефон к ПК по USB, на телефоне подтвердите запрос «Разрешить отладку по USB».

Проверьте подключение в терминале:

bash
adb devices
В списке должно появиться устройство со статусом device.

2. Рабочее приложение: «Счётчик нажатий + список задач»
Это простое, но полноценное нативное приложение на Kotlin + Jetpack Compose. Оно компилируется в современной Android Studio, запускается на реальном телефоне и даёт красивый экран для скриншота.

Функционал:

кнопка увеличения счётчика;

кнопка сброса;

добавление задач в список;

отметка задач выполненными.

2.1. Создание проекта
В Android Studio: New Project → Empty Activity.

Name: FirstApp

Package name: com.example.firstapp

Language: Kotlin

Minimum SDK: API 24

Build configuration language: Kotlin DSL (build.gradle.kts)

Нажмите Finish и дождитесь синхронизации Gradle.
