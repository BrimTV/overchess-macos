# OVERCHESS Demo — Неофициальная сборка для macOS (Apple Silicon)

> [!IMPORTANT]
> **Поддержите оригинального автора (`ktotakops` / Ктотакопс):**
> - **Steam (полная игра — добавляйте в вишлист!):** https://store.steampowered.com/app/4615580/OVERCHESS/
> - **Steam (бесплатная демка):** https://store.steampowered.com/app/5606670/OVERCHESS_Demo/
> - **YouTube-канал автора (`ktotakops`):** https://www.youtube.com/@ktotakops
> - **Telegram-канал игры:** https://t.me/overches
> - **Android-порт, из которого взяты файлы (`tapkoff`):** https://github.com/tapkoff/overchess_mobile

Это бесплатная, некоммерческая фанатская пересборка демоверсии **OVERCHESS v6.8.0** нативно под **Apple Silicon (M1 / M2 / M3 / M4)**, чтобы игроки на Mac могли поиграть без эмуляторов.

- **Только Apple Silicon:** нативно проверено на **Apple M1**. Запуск на **Intel Mac** не тестировался и не гарантируется.
- **Никакой монетизации:** собрано из Android-порта `tapkoff` версии `v6.8.0`. Мы не аффилированы с `ktotakops` или `tapkoff`.
- Автор уже анонсировал официальную версию под macOS — как только она выйдет (или по первому запросу `ktotakops`), этот репозиторий / релиз будет закрыт.

---

## Как скачать и запустить

1. Скачайте архив **`OVERCHESS-6.8.0-demo-macos.zip`** из раздела **[Releases](../../releases/latest)** и распакуйте (появится `OVERCHESS.app`).
2. Перетащите `OVERCHESS.app` в папку **Программы (`/Applications`)**.
3. **Первый запуск:** просто подождите **~20–30 секунд** — macOS при первом открытии проверяет крупный бандл, окно появится не мгновенно.

### Особенности запуска на macOS (Gatekeeper)
Сборка подписана локальной **ad-hoc подписью** (без платного сертификата Apple Developer), поэтому при первом запуске система может предупредить о неизвестном разработчике:
1. Нажмите правой кнопкой мыши по `OVERCHESS.app` → **Открыть** (или *Системные настройки → Конфиденциальность и безопасность → Всё равно открыть*).
2. Если macOS всё равно блокирует запуск или пишет ошибку, снимите карантин одной командой в **Терминале**:
   ```bash
   xattr -cr /Applications/OVERCHESS.app
   ```
   *(Если запускаете прямо из «Загрузок», укажите `xattr -cr ~/Downloads/OVERCHESS.app`.)*

---

## Что внутри сборки
- Нативная сборка под **Godot 4.7.2 (Apple Silicon)** с переимпортом текстур под десктоп (`S3TC/BPTC`) и управлением мышью/клавиатурой (включая ретину / HiDPI).
- Исключён один черновой файл с длинным кириллическим именем (длиннее лимита APFS в `255` байт UTF-8), из-за которого стандартная распаковка на macOS падала с ошибкой.

---

## English (Short)
Unofficial, non-commercial **Apple Silicon (M1/M2/M3/M4)** macOS build of the free **OVERCHESS Demo v6.8.0** repacked from `tapkoff`'s Android port (not affiliated with `ktotakops` or `tapkoff`). Tested on **Apple M1**; **Intel Macs are not tested or guaranteed**.

Please support the creator **ktotakops**:
- **Steam Wishlist (Full Game):** https://store.steampowered.com/app/4615580/OVERCHESS/
- **Steam Demo:** https://store.steampowered.com/app/5606670/OVERCHESS_Demo/
- **YouTube:** https://www.youtube.com/@ktotakops

### Install & Launch
1. Download `OVERCHESS-6.8.0-demo-macos.zip` from **[Releases](../../releases/latest)**, unzip, and move `OVERCHESS.app` to `/Applications`.
2. Right-click `OVERCHESS.app` → **Open** (first launch takes **~20–30 seconds** while macOS scans the bundle).
3. If macOS Gatekeeper still blocks it, run:
   ```bash
   xattr -cr /Applications/OVERCHESS.app
   ```
