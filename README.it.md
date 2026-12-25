# ⚡ ClaudeMeter

> [English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Italiano** · [Українська](README.uk.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md)

**Monitor in tempo reale dell'utilizzo di Claude AI per Windows e macOS.** Tieni d'occhio i limiti del tuo abbonamento direttamente dall'area di notifica o dalla barra dei menu.

ClaudeMeter è un'applicazione Rust ultraleggera. Mostra la sessione di 5 ore, i limiti settimanali e le quote di Sonnet e Opus, senza bisogno di aprire il browser.

[Sito del progetto](https://klivak.github.io/claude-meter/) · [Download](https://github.com/klivak/claudemeter/releases/latest) · [Codice sorgente](https://github.com/klivak/claudemeter)

![Pannello di ClaudeMeter con tema chiaro](screenshots/dashboard-light-v5.1.png)

## Avvio rapido

1. Installa [Claude Code](https://claude.ai/download) ed esegui una volta l'accesso con `claude`.
2. Scarica ClaudeMeter dalla [pagina delle release](https://github.com/klivak/claudemeter/releases/latest).
3. Su Windows avvia `claudemeter.exe`; su macOS estrai `ClaudeMeter-macos-arm64.app.zip` e sposta l'app in `/Applications`.
4. Cerca l'icona nell'area di notifica di Windows o nella barra dei menu di macOS.

Non serve alcuna configurazione: il piano viene rilevato automaticamente e il monitoraggio parte subito.

## Funzionalità

- Limiti di Claude per la sessione di 5 ore, la settimana, Sonnet, Opus e per i valori che verranno aggiunti in futuro.
- Sezione Codex opzionale, che legge i log locali da `~/.codex`.
- Icona dinamica nell'area di notifica: percentuale, anello, barra o grafico a torta, con colori che cambiano in base all'utilizzo.
- Layout del pannello minimale, standard e dettagliato, con cronologia di 24 ore, 7 giorni e 30 giorni.
- Temi Auto, Chiaro, Scuro, Mezzanotte e Tramonto.
- Notifiche configurabili, avvio automatico, esportazione in CSV/JSON e mini widget fluttuante.
- Interfaccia disponibile in 40 lingue.

## Privacy e accesso

ClaudeMeter non chiede né password né chiavi API. Usa il token OAuth che Claude Code ha già salvato in locale e si collega soltanto ad `api.anthropic.com` per recuperare i tuoi dati di utilizzo. Nessuna telemetria.

Il token viene cercato in `~/.claude/.credentials.json`, in Gestione credenziali di Windows o nel Portachiavi di macOS. Queste credenziali non vengono mai modificate.

## Piattaforme

| Piattaforma | Distribuzione consigliata |
|---|---|
| Windows 10/11 | `claudemeter.exe` portatile |
| macOS 12+ (Apple Silicon) | `ClaudeMeter-macos-arm64.app.zip` |

L'app è nativa e non include Electron, .NET, Java, Python o Node.js. L'uso tipico di memoria è di 3–8 MB.

## Verificare i download

I binari Rust non firmati possono causare falsi positivi euristici negli antivirus. Scarica solo da [GitHub Releases](https://github.com/klivak/claudemeter/releases/latest) e confronta il valore SHA-256 con il file `.sha256` pubblicato accanto al binario:

```powershell
Get-FileHash .\claudemeter.exe -Algorithm SHA256
Get-Content .\claudemeter.exe.sha256
```

## Compilare dal codice sorgente

```bash
git clone https://github.com/klivak/claudemeter.git
cd claudemeter
cargo build --release
```

Su macOS, `sh scripts/build-macos-app.sh` crea il pacchetto dell'app. La documentazione tecnica completa, la configurazione e le FAQ si trovano nel [README in inglese](README.md).

## Licenza

[MIT](LICENSE) – libera per uso personale e commerciale.

Claude è un marchio di Anthropic. ChatGPT è un marchio di OpenAI. ClaudeMeter è un progetto open source indipendente, senza alcuna affiliazione ufficiale.
