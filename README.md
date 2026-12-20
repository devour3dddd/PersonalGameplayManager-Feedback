# Personal Gameplay Manager

### 2.5.7 — Titan & Combat Update · Beta

![Version](https://img.shields.io/badge/version-2.5.7-3679b5)
![Eclipse](https://img.shields.io/badge/Eclipse-1.2.5-3679b5)
![Status](https://img.shields.io/badge/status-Beta-64748b)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20RU-3679b5)
![GitHub downloads](https://img.shields.io/github/downloads/devour3dddd/PersonalGameplayManager-Feedback/total?label=GitHub%20downloads&color=3679b5)

**PGM** is an optional offline gameplay toolkit for Project Eclipse / Shadow Fight 2.

[Releases](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/issues/new?template=bug_report.yml) · [Discord](https://discord.gg/HvujzhYUbR) · [Русский](#русский)

## Download and installation

**Choose only ONE edition — do not install both.**

- **[Download DE128 edition (ZIP)](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases/download/2.5.7/PersonalGameplayManager-2.5.7-DE128.zip)** — requires DE128 0.90.x.
- **[Download Core edition (ZIP)](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases/download/2.5.7/PersonalGameplayManager-2.5.7-Core.zip)** — for players without DE128.

[Release page](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases/tag/2.5.7)

Also available in the official Project Eclipse Discord forum, **mod-releases**.

1. Download the mod ZIP (do not extract it).
2. In Eclipse, open **Mods → Install ZIP** and select the archive.
3. Replace the existing PGM installation if prompted, then Apply & Restart.
4. Enable PGM if needed and open it using the in-game launcher or Dojo entry.

Back up your campaign before updating. Keep the existing mod ID `local.generous_economy`. Thunderstore distribution and automatic updates through that service are discontinued for Project Eclipse.

## Latest update — Titan & Combat Update

- Fixed Titan's Mind Throw unlock and recovery on older saves, including free recovery for eligible full-set owners after defeating Hermit.
- Fixed harpoon mechanics and Titan set permit redemption; repeated redemption does not consume another permit or grant duplicate magic.
- Added **Hide PGM buttons** in Eclipse mod settings; buttons can be restored without restarting.
- Fixed stale redemption messages in Titan and Underworld Arsenal menus.
- Optimized UI code and fixed Lua errors.
- Updated compatibility with Eclipse 1.2.5.

The requested ×30 enemy health multiplier was investigated but is not reliably supported by the current Eclipse API for existing campaign enemies.

## Previous update — Economy Fix

- Fixed upgrading enchanted equipment.
- Separate purchase and upgrade discounts with adjustable prices (1%, 50%, or 100% of the original cost).
- Original payment currencies, existing settings and profiles are preserved.
- Reopen the shop after changing discount settings.

## Winter Modern

- Redesigned seasonal interface, glass panels, snowfall and winter landscapes.
- Optional winter theme: open Eclipse Mod settings, toggle **PGM · Winter theme**, then reopen PGM. Disable it for Classic.
- Lossless resource optimization and on-demand loading of localized text images.
- Fixed Titan Set icons, native harpoon mechanics and four-second cooldown.
- Mind Throw is granted to eligible Titan Set owners after defeating Hermit, without requiring DE128.

[Read the changelog](CHANGELOG.md).

## Main features

| Feature | Description |
| --- | --- |
| Combat relics | 19 relics, four rarities, free reroll and optional effects |
| Synergies | 17 pair and five triple combinations, catalog and previews |
| Training arena | Three relic slots, saved builds, opponent settings and live statistics |
| Combat Journal | Fight history, mode analytics and relic effectiveness |
| Equipment | Titan Set and Underworld Arsenal |
| Gameplay | Optional combat and economy modifiers, profiles and Vanilla Mode |
| Interface | Winter Modern and Classic; Russian and English |

## Support & compatibility

Tested on Eclipse 1.2.5 on PC. Other versions and all mod combinations are not guaranteed. A later independent DE128 reward may still duplicate the equivalent spell. Eclipse may restrict modded economy and item grants on the designated Main Save. PGM does not modify XP or player level.

Use the existing issue forms:

- [Bug report](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/issues/new?template=bug_report.yml)
- [Feature request](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/issues/new?template=feature_request.yml)
- [General feedback](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/issues/new?template=general_feedback.yml)

Include your PGM and Eclipse versions, relevant settings, steps to reproduce, expected and actual behavior, and relevant screenshots or log excerpts. Search existing reports first. Remove personal information from logs; do not share credentials or full save files publicly.

## Русский

**PGM 2.5.7 — Titan & Combat Update** — дополнительный набор игровых механик и настроек для Project Eclipse. Включает 19 реликвий, 22 синергии, тренировочный полигон, боевой журнал, комплект Титана, Арсенал Подземного мира и настраиваемые преимущества.

В версии 2.5.7 исправлены получение и восстановление магии Титана на старых сохранениях, гарпун, обмен разрешений и сообщения интерфейса. Владельцы полного комплекта могут бесплатно восстановить отсутствующую магию после победы над Отшельником. Добавлено скрытие и восстановление кнопок PGM без перезапуска, исправлены ошибки Lua и обновлена совместимость с Eclipse 1.2.5. Множитель здоровья противников ×30 не реализован из-за ограничений текущего API Eclipse.

В версии 2.5.6 исправлено улучшение зачарованной экипировки, разделены скидки на покупки и улучшения, добавлен выбор стоимости 1%, 50% или 100%. После изменения скидок откройте магазин заново.

В Winter Modern переработан интерфейс, добавлено зимнее оформление, оптимизированы ресурсы и исправлена механика гарпуна Титана. Mind Throw автоматически выдаётся владельцам комплекта после победы над Отшельником.

Зимнюю тему можно отключить и включить в настройках модов Eclipse; после переключения откройте PGM заново.

**Установка — выберите только одну сборку, не устанавливайте обе:**

- [DE128 (ZIP)](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases/download/2.5.7/PersonalGameplayManager-2.5.7-DE128.zip) — для игроков с DE128 0.90.x.
- [Core (ZIP)](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases/download/2.5.7/PersonalGameplayManager-2.5.7-Core.zip) — для игроков без DE128.

Выберите **Моды → Install ZIP**, подтвердите замену существующего PGM при необходимости и примените изменения с перезапуском. Перед обновлением сделайте резервную копию сохранений. Все версии доступны в [Releases](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/releases).

[Список изменений](CHANGELOG.md) · [Сообщить об ошибке](https://github.com/devour3dddd/PersonalGameplayManager-Feedback/issues/new/choose) · [Discord PGM](https://discord.gg/HvujzhYUbR)

---

Author and maintainer: **devoured** · Former Thunderstore team: **devteam**.

This repository hosts public project information and feedback. The private development repository is not published here.
