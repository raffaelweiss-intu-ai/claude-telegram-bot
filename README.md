# claude-telegram-bot

Persistenter [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)-Agent auf einem eigenen VPS, der per Telegram-Bot ferngesteuert wird. Du schreibst von unterwegs eine Nachricht — Claude antwortet wie im Browser.

```
Smartphone (Telegram-App)
        │
        ▼
   Telegram-Bot-API
        │
        ▼
Claude-Plugin "telegram"  ─►  MCP-Server
        ▲
        │   PTY-Wrapper (script -qefc)
        │
systemd-Service: claude-telegram.service
   User: claude
```

## Vollständige Anleitung

Die ausführliche Schritt-für-Schritt-Anleitung (für Linux-Anfänger, mit Screenshots und Hostinger-Bestellung) ist Teil meiner Skool-Community **intu.Business Academy**:

👉 **https://www.skool.com/intu-business-academy-iba-4966/about**

In der Community findest du außerdem Updates, Hilfe bei Problemen und weitere Anleitungen rund um Claude Code, Bots und Automatisierung.

## Express-Pfad: Du nutzt Claude Code lokal?

Falls du Claude Code (CLI) auf deinem Computer hast: Du musst die Anleitung gar nicht lesen. Logge dich auf deinem VPS via SSH ein, starte Claude lokal und sag:

> Setze auf diesem VPS den Telegram-Bot aus diesem Repo auf:
> https://github.com/raffaelweiss-intu-ai/claude-telegram-bot

Claude installiert alles selbst und fragt dich nur nach dem Bot-Token (von [@BotFather](https://t.me/BotFather)) und deiner Telegram-User-ID (von [@userinfobot](https://t.me/userinfobot)).

## Was ist hier im Repo?

| Datei | Zweck |
|-------|-------|
| `systemd/claude-telegram.service` | systemd-Unit, startet den Bot dauerhaft |
| `home-claude/.claude/settings.json` | Claude-Settings für den Bot-User (nur Telegram-Plugin aktiviert) |
| `home-claude/.claude/channels/telegram/.env.example` | Template für deinen Bot-Token |
| `home-claude/.claude/channels/telegram/access.json.example` | Template für die Allowlist (wer darf dem Bot schreiben) |
| `home-claude/.claude/settings.local.json.example` | Template für lokale Bash-Berechtigungen |
| `docs/architecture.md` | Wie das Setup intern funktioniert |
| `docs/debug-runbook.md` | Was tun wenn der Bot nicht antwortet |
| `optional/` | Komfort-Features für Erfahrene (mit Sicherheits-Tradeoffs) |

## Voraussetzungen

- VPS mit Ubuntu 22.04+ oder Debian 12+, mind. 2 GB RAM
- Root-SSH-Zugang
- Anthropic-Account (claude.ai) mit aktivem Plan
- Telegram-Account

## Lizenz

MIT — nutz es, fork es, ändere es. Wenn dir das Setup hilft, [komm in die Community](https://www.skool.com/intu-business-academy-iba-4966/about).
