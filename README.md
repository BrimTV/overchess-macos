# OVERCHESS Demo — Неофициальная сборка для macOS (Apple Silicon / Universal)

> [!IMPORTANT]
> **Поддержите оригинального автора (`ktotakops` / Ктотакопс):**
> - **Добавить полную игру в список желаемого (Steam Wishlist):** https://store.steampowered.com/app/4615580/OVERCHESS/
> - **Страница бесплатной демки в Steam:** https://store.steampowered.com/app/5606670/OVERCHESS_Demo/
> - **Android-порт, из которого взяты файлы (автор порта tapkoff):** https://github.com/tapkoff/overchess_mobile

Это бесплатный, некоммерческий фанатский порт демоверсии **OVERCHESS v6.8.0** для пользователей macOS (Apple Silicon M1/M2/M3/M4 и Intel), чтобы можно было спокойно поиграть на Mac без эмуляторов и танцев с бубном.

- Никакой монетизации — собрано из Android-порта tapkoff версии `v6.8.0`. Мы не связаны ни с ktotakops, ни с tapkoff.
- Если выйдет официальная версия под macOS (или по первому запросу автора `ktotakops`), этот репозиторий / релиз будет закрыт или обновлён со ссылкой на официальный билд.

---

## Как скачать и запустить (в 2 шага)

1. Скачайте архив **`OVERCHESS-6.8.0-demo-macos.zip`** из раздела **[Releases](../../releases/latest)** и распакуйте его (появится `OVERCHESS.app`).
2. Перетащите `OVERCHESS.app` в папку **Программы (Applications)** и откройте.

### Если macOS пишет «Не удаётся проверить разработчика» или «Файл повреждён»
Это стандартная блокировка Gatekeeper для приложений без платной подписи Apple Developer. Снимите карантин одной командой в **Терминале**:
```bash
xattr -cr /Applications/OVERCHESS.app
```
*(Если оставили приложение в «Загрузках», укажите `xattr -cr ~/Downloads/OVERCHESS.app`.)*

---

## Что сделано в этой сборке
- Проект переимпортирован и переупакован под **Godot 4.7.2 (macOS Universal)** с поддержкой десктопного формата текстур `S3TC/BPTC` и управлением мышью/клавиатурой.
- Исключён один черновой файл с именем длиннее лимита APFS (`255` байт UTF-8), из-за которого стандартная распаковка на macOS падала с ошибкой.

---

## English (Short)
Unofficial, non-commercial macOS (Universal: Apple Silicon & Intel) repack of the free **OVERCHESS Demo v6.8.0** built from tapkoff's Android port (not affiliated with ktotakops or tapkoff) so Mac users can play without emulators.
Please support the creator **ktotakops** by wishlisting the full game on Steam: https://store.steampowered.com/app/4615580/OVERCHESS/

Download `OVERCHESS-6.8.0-demo-macos.zip` from **[Releases](../../releases/latest)**, unzip, move `OVERCHESS.app` to `/Applications`, and if macOS Gatekeeper blocks launch, run:
```bash
xattr -cr /Applications/OVERCHESS.app
```
