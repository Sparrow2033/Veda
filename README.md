# Veda

Android-приложение для учебных заметок, графа знаний, домашних заданий и расписания.

[Скачать Veda v1.0 для Android](https://github.com/Sparrow2033/Veda/releases/tag/v1.0) · [Демо-видео](docs/assets/veda-demo-video.mp4) · [Презентация](docs/assets/veda-samsung-presentation.pptx)

## Состояние

MVP завершён, APK опубликован в GitHub Releases. Для установки требуется Android 7.0 или новее. Контрольные сценарии и технический долг собраны в [плане доработок](docs/process/post-mvp-improvements.md).

## Сборка

Нужны Android Studio, JDK 17 и Android SDK 36.1. Используйте Gradle Wrapper 9.3.1 и Android Gradle Plugin 9.1.0 из репозитория.

```bash
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug :app:checkstyle
```

В Windows используется `gradlew.bat`. Для запуска из Android Studio выберите конфигурацию `app` и установите Gradle JDK 17. Команда `./gradlew :app:assembleRelease` собирает release-вариант; конфигурация production-подписи хранится за пределами проекта.

## Устройство

- `app/src/main/java/com/veda/app/ui/` — главная, заметки, ДЗ, расписание, граф и настройки.
- `app/src/main/java/com/veda/app/data/` — Room, сущности, DAO, миграции и `VedaRepository`.
- `app/src/main/assets/` — веб-компоненты графа и демоматериалы, поставляемые с приложением.
- `app/src/test/` и `app/src/androidTest/` — модульные и инструментальные проверки.

Стек: Java, ViewBinding, Room, LiveData и ViewModel. Activity отвечает за отображение и навигацию, ViewModel преобразует состояние, а запись и синхронное чтение проходят через репозиторий и `DbExecutors`. Связи заметок хранятся отдельно и используют ссылки вида `veda://note/<id>`.

## Проверки

Workflow [merge-gate](.github/workflows/merge-gate.yml) выполняет сборку, тесты, lint и Checkstyle на PR. Применение обязательной проверки зависит от настройки защиты ветки. [Ручная проверка пользовательских сценариев](.github/workflows/smoke-instrumentation.yml) запускается отдельно. Для графа и списков есть [ручной сценарий проверки производительности](docs/manual-list-benchmark.md).
