# Русификатор Rage in Peace (v1.1)

![Rage in Peace - Русификатор](docs/screenshots/01_main_menu.png)

Полный русский перевод текста, шрифтов и ключевых элементов интерфейса для **Rage in Peace** (Steam / GOG, Windows и Steam Deck, без `.exe`).

- **Объём перевода:** 2 052 строки (`100%` интерфейса, меню, настроек, заметок Жнеца, воспоминаний, «Смертенаха», достижений, всех катсцен и роликов).
- **Шрифты:** 4 кириллических SDF-атласа (`Balsamiq Sans` + `Montserrat`, полная поддержка `ё`, кавычек-ёлочек и спецсимволов).
- **Графика:** перерисованы штамп `ПОГИБ` и досье на экране смерти (`UIScreenDead`), а также логотип `Т.Р.А.Г.И.К.` (`UI_tragic_logo`).
- **Как работает:** русский язык добавляется отдельным пунктом `Русский` в настройках игры и включается автоматически при первом запуске; оригинальные файлы игры не перезаписываются.

## Скачать

Актуальный архив `RageInPeace-RU-v1.1.zip` доступен в разделе [Releases](https://github.com/neoru-droid/rage-in-peace-ru/releases/latest).

- **VirusTotal (`RageInPeace-RU-v1.1.zip`):** [0/67](https://www.virustotal.com/gui/file/33aa28e66dd8137db8d25b1fd9d8c3bf6ca33223cf5f3d69b1610a641bff7745) (`SHA-256: 33aa28e66dd8137db8d25b1fd9d8c3bf6ca33223cf5f3d69b1610a641bff7745`)

## Скриншоты

| Диалоги в лифте со Жнецом | Настройки (`Язык: Русский`) |
|---|---|
| ![Катсцена в лифте со Жнецом](docs/screenshots/02_elevator_grim.png) | ![Настройки: Русский язык](docs/screenshots/04_options_ru.png) |

| Досье `Т.Р.А.Г.И.К.` | Пауза и нижний HUD |
|---|---|
| ![Досье Тимми Малину и логотип Т.Р.А.Г.И.К.](docs/screenshots/05_dossier_tragic.png) | ![Экран паузы ЧЁ НА ПАУЗЕ? и HUD](docs/screenshots/08_pause_hud.png) |

![Перерисовка ключевых элементов интерфейса: Было EN -> Стало RU](docs/screenshots/v10_before_after.png)

## Установка (Windows, 0 .exe)

1. Распакуйте архив `RageInPeace-RU-v1.1.zip` целиком в любую временную папку.
2. Запустите `RageInPeace-RU-Install.bat`, проверьте папку с игрой в окне установщика и нажмите **«Установить русификатор»**.
3. Для удаления нажмите **«Вернуть оригинал»** в том же установщике (или вручную удалите файлы из `payload/files/`).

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

Перевод сделан с помощью нейросети и проверен в игре. Найдёте опечатку или косяк - пишите в [Issues](https://github.com/neoru-droid/rage-in-peace-ru/issues), поправлю.

- [Обсуждение перевода в Steam](https://steamcommunity.com/app/658690/discussions/0/562549124100069359/)
