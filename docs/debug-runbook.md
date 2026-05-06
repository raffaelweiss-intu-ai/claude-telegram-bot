# Debug-Runbook: Telegram-Bot stumm

## Symptom

systemd-Service `claude-telegram.service` ist `active (running)`, der Bot antwortet aber nicht auf Telegram-Nachrichten.

## Sofort-Fix

```bash
sudo systemctl restart claude-telegram.service
```

Bot verbindet sich neu und antwortet wieder.

## Root Cause: Stale-Poller-Bug

Das Telegram-Plugin (Bun-MCP-Server) gerät nach mehrtägigem Betrieb in einen Reconnect-Loop, gibt auf, schreibt keine MCP-Logs mehr.

Plugin-stderr zeigt vor dem Tod:
```
telegram channel: replacing stale poller pid=...
UNKNOWN connection closed cleanly
```
Danach Funkstille trotz `active`-Status.

## Wo die echten Logs liegen

**NICHT** `/home/claude/.claude/logs/telegram.log` — das ist nur das TUI-PTY-Capture, voll mit ANSI-Codes und Auto-Update-Spam.

**Echte Logs:**
```
/home/claude/.cache/claude-cli-nodejs/-home-claude-workspace/mcp-logs-plugin-telegram-telegram/*.jsonl
```

Eine Datei pro MCP-Verbindungs-Session, sortiert nach Timestamp. Enthält strukturiert:
- `notifications/claude/channel: <Telegram-Nachricht>`
- `Calling MCP tool: reply`
- `Tool 'reply' completed successfully`

Wenn die letzte Datei alt ist (Tage) → Plugin ist tot trotz `active`-Status.

## Diagnose-Befehle

```bash
# Service-Status
sudo systemctl status claude-telegram.service

# Letzte 200 systemd-Zeilen
sudo journalctl -u claude-telegram.service -n 200 --no-pager

# Echte MCP-Logs (sortiert nach mtime)
sudo ls -lt /home/claude/.cache/claude-cli-nodejs/-home-claude-workspace/mcp-logs-plugin-telegram-telegram/ | head

# Letzte MCP-Log-Datei lesen
sudo tail -f /home/claude/.cache/claude-cli-nodejs/-home-claude-workspace/mcp-logs-plugin-telegram-telegram/$(sudo ls -t /home/claude/.cache/claude-cli-nodejs/-home-claude-workspace/mcp-logs-plugin-telegram-telegram/ | head -1)
```

## Auto-Updater abschalten + Update-Strategie

Claude Code wird via Native-Installer in `/home/claude/.local/bin/claude` installiert (User-eigene Versionen-Verwaltung, kein system-weites npm). Auto-Updater ist trotzdem deaktiviert (`Environment="DISABLE_AUTOUPDATER=1"` in der Service-Unit), weil der Auto-Updater die Binary unter dem laufenden Prozess patcht — Drift, TUI-Spam, Crash-Risiko bei Breaking-Changes.

**Geplante Updates** übernimmt `claude-telegram-update.timer` (Sonntag 04:00 ±15 min): führt `claude update` als claude-User aus + `systemctl restart claude-telegram.service`.

**Sofort-Update manuell:**
```bash
sudo -iu claude /home/claude/.local/bin/claude update
sudo systemctl restart claude-telegram.service
```

**Timer-Status prüfen:**
```bash
systemctl list-timers claude-telegram-update.timer
sudo journalctl -u claude-telegram-update.service -n 50
```

## Wenn der Bot komplett kaputt ist

1. Service stoppen: `sudo systemctl stop claude-telegram.service`
2. Als claude einloggen: `sudo -iu claude`
3. Manuell starten und beobachten: `/home/claude/.local/bin/claude --channels plugin:telegram@claude-plugins-official`
4. Login + Permissions checken: `/login`, `/plugin list`
5. Bot-Token-Datei prüfen: `cat ~/.claude/channels/telegram/.env`
6. Allowlist prüfen: `cat ~/.claude/channels/telegram/access.json`
