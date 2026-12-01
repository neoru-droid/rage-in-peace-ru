# Русификатор Rage in Peace (v1.0)

![Rage in Peace - Русификатор](docs/screenshots/01_main_menu.png)

Полный русский перевод текста, шрифтов и ключевых элементов интерфейса для **Rage in Peace** (Steam / GOG, Windows и Steam Deck).

- **Объём перевода:** 2 052 строки (`100%` интерфейса, меню, настроек, заметок Жнеца, воспоминаний, «Смертенаха», достижений, всех катсцен и роликов).
- **Шрифты:** 4 кириллических SDF-атласа (`Balsamiq Sans` + `Montserrat`, полная поддержка `ё`, кавычек-ёлочек и спецсимволов).
- **Графика:** перерисованы штамп `ПОГИБ` и досье на экране смерти (`UIScreenDead`), а также логотип `Т.Р.А.Г.И.К.` (`UI_tragic_logo`).
- **Как работает:** русский язык добавляется отдельным пунктом `Русский` в настройках игры и включается автоматически при первом запуске; оригинальные файлы игры не перезаписываются.

## Скачать

Актуальный архив `RageInPeace-RU-v1.0.zip` доступен в разделе [Releases](https://github.com/neoru-droid/rage-in-peace-ru/releases/latest).

- **VirusTotal (`RageInPeace-RU-v1.0.zip`):** [2/67](https://www.virustotal.com/gui/file/5a8bd46bd28b01934a171cba26c7a2b00e0e7d7ae1d8eb9ab37a0d1165a77e81) (`SHA-256: 5a8bd46bd28b01934a171cba26c7a2b00e0e7d7ae1d8eb9ab37a0d1165a77e81`)

## Скриншоты

| Диалоги в лифте со Жнецом | Настройки (`Язык: Русский`) |
|---|---|
| ![Катсцена в лифте со Жнецом](docs/screenshots/02_elevator_grim.png) | ![Настройки: Русский язык](docs/screenshots/04_options_ru.png) |

| Досье `Т.Р.А.Г.И.К.` | Пауза и нижний HUD |
|---|---|
| ![Досье Тимми Малину и логотип Т.Р.А.Г.И.К.](docs/screenshots/05_dossier_tragic.png) | ![Экран паузы ЧЁ НА ПАУЗЕ? и HUD](docs/screenshots/08_pause_hud.png) |

![Перерисовка ключевых элементов интерфейса: Было EN -> Стало RU](docs/screenshots/v10_before_after.png)

## Установка (Windows)

1. Распакуйте архив `RageInPeace-RU-v1.0.zip` в любую временную папку.
2. Запустите `RageInPeace-RU-Setup.exe`, проверьте папку с игрой и нажмите **«Установить русификатор»**.
3. Для удаления нажмите **«Вернуть оригинал»** в том же установщике.

Без запуска `.exe`: используйте текстовый `install-manual.bat` (или скопируйте содержимое `payload/files/` в папку с `RageInPeace.exe`).

## Установка (Steam Deck / Linux)

1. Распакуйте архив и запустите в терминале:
   ```bash
   chmod +x install-steamdeck.sh && ./install-steamdeck.sh
   ```
2. В свойствах игры в Steam добавьте параметр запуска:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

## Правки перевода

Словари перевода открыты в папке [`translations/`](translations/) под лицензией MIT - можно предложить правку через [форму Issue](.github/ISSUE_TEMPLATE/translation_fix.md) или PR прямо в браузере.

Перевод сделан с помощью нейросети и проверен в игре.

- [Страница перевода](https://neoru-droid.github.io/games/rage-in-peace/)
- [Обсуждение перевода в Steam](https://steamcommunity.com/app/658690/discussions/0/562549124100069359/)
