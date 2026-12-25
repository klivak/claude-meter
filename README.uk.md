# ⚡ ClaudeMeter

> [English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · **Українська** · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md)

**Монітор використання Claude AI у реальному часі для Windows і macOS.** Ліміти підписки завжди на виду: у системному треї або в рядку меню.

ClaudeMeter — надлегкий застосунок на Rust. Він показує 5-годинну сесію, тижневі ліміти та квоти Sonnet і Opus, і для цього не треба відкривати браузер.

[Сайт проєкту](https://klivak.github.io/claude-meter/) · [Завантажити](https://github.com/klivak/claudemeter/releases/latest) · [Вихідний код](https://github.com/klivak/claudemeter)

![Світла тема панелі ClaudeMeter](screenshots/dashboard-light-v5.1.png)

## Швидкий старт

1. Встановіть [Claude Code](https://claude.ai/download) і один раз увійдіть через `claude`.
2. Завантажте ClaudeMeter зі [сторінки релізів](https://github.com/klivak/claudemeter/releases/latest).
3. У Windows запустіть `claudemeter.exe`; у macOS розпакуйте `ClaudeMeter-macos-arm64.app.zip` і перенесіть застосунок у `/Applications`.
4. Знайдіть значок у системному треї Windows або в рядку меню macOS.

Налаштовувати нічого не потрібно: план визначається автоматично, і моніторинг починається одразу.

## Можливості

- Ліміти Claude: 5-годинна сесія, тиждень, Sonnet, Opus і нові показники, щойно вони з'являться в API.
- Необов'язкова секція Codex, яка читає локальні журнали з `~/.codex`.
- Динамічний значок у треї: число, кільце, смужка або секторна діаграма, колір залежить від завантаження.
- Мінімальний, стандартний і детальний макет панелі з історією за 24 години, 7 днів і 30 днів.
- Теми: Авто, Світла, Темна, Опівніч і Захід сонця.
- Налаштовувані сповіщення, автозапуск, експорт у CSV і JSON, плаваючий міні-віджет.
- Інтерфейс 40 мовами.

## Приватність і вхід

ClaudeMeter не питає пароль чи API-ключ. Він бере OAuth-токен, який Claude Code уже зберіг на вашому комп'ютері, і звертається тільки до `api.anthropic.com`, щоб отримати дані про використання. Телеметрії немає.

Токен шукається в `~/.claude/.credentials.json`, у диспетчері облікових даних Windows або у зв'язці ключів macOS. Ці облікові дані ClaudeMeter ніколи не змінює.

## Платформи

| Платформа | Рекомендований варіант |
|---|---|
| Windows 10/11 | Портативний `claudemeter.exe` |
| macOS 12+ (Apple Silicon) | `ClaudeMeter-macos-arm64.app.zip` |

Застосунок нативний: без Electron, .NET, Java, Python чи Node.js. Зазвичай він займає 3–8 МБ пам'яті.

## Перевірка завантаження

Непідписані бінарні файли на Rust іноді дають хибні спрацювання евристики антивірусу. Завантажуйте тільки з [GitHub Releases](https://github.com/klivak/claudemeter/releases/latest) і порівнюйте SHA-256 з файлом `.sha256`, опублікованим поруч із бінарним файлом:

```powershell
Get-FileHash .\claudemeter.exe -Algorithm SHA256
Get-Content .\claudemeter.exe.sha256
```

## Збірка з вихідного коду

```bash
git clone https://github.com/klivak/claudemeter.git
cd claudemeter
cargo build --release
```

У macOS пакет застосунку збирає `sh scripts/build-macos-app.sh`. Повна технічна документація, налаштування та FAQ — в [англійському README](README.md).

## Ліцензія

[MIT](LICENSE) — вільне використання в особистих і комерційних цілях.

Claude є торговельною маркою Anthropic. ChatGPT є торговельною маркою OpenAI. ClaudeMeter — незалежний проєкт із відкритим кодом, офіційно не пов'язаний із цими компаніями.
