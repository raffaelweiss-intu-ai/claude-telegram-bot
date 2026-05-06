# Architektur-Notizen

## Warum PTY-Wrapper (`script -qefc`)

Ab Claude Code v2.1.87 verlangt der TUI-Modus eine echte TTY. systemd liefert keine. Lösung: `script -qefc "<cmd>" /dev/null` legt eine Pseudo-TTY um den Prozess.

```ini
ExecStart=/usr/bin/script -qefc "/home/claude/.local/bin/claude --channels plugin:telegram@claude-plugins-official --dangerously-skip-permissions" /dev/null
```

- `-q` = quiet, kein "Script started"-Banner
- `-e` = exit-Code von claude weiterreichen
- `-f` = flush nach jedem Schreiben (sonst landet stderr verzögert in journald)
- `/dev/null` = kein Logfile von `script` selbst

## Warum `--dangerously-skip-permissions`

Ohne dieses Flag fragt Claude bei jedem Tool-Aufruf nach Bestätigung. Ein headless Bot kann nicht antworten — Permission-Prompts blockieren ihn. Mit dem Flag werden alle Tool-Aufrufe automatisch erlaubt.

Risiko ist akzeptabel weil:
- Der `claude`-User hat keine sudo-Rechte
- Telegram-Allowlist limitiert wer den Bot ansprechen kann
- Bot-Token-Datei ist nur für `claude` lesbar

## Channels-System

Das Telegram-Plugin nutzt Claude Codes neues `--channels` System (statt klassischem MCP). Channels sind bidirektional: Plugin schickt eingehende Nachrichten als `notifications/claude/channel`, Claude antwortet via `reply`-Tool.

Channel-State liegt unter `~claude/.claude/channels/telegram/`:
- `.env` — Bot-Token
- `access.json` — Allowlist + Group-Policies
- `bot.pid` — PID des Long-Poller-Prozesses

## Auto-Updater abschalten + wöchentlicher Update-Timer

Claude Code wird via Native-Installer (`~/.local/bin/claude`) als claude-User installiert — Schreibrechte sind also vorhanden. Der eingebaute Auto-Updater wird trotzdem deaktiviert:

```ini
Environment="DISABLE_AUTOUPDATER=1"
```

Grund: Der Auto-Updater patcht die Binary unter dem laufenden Prozess (Drift In-Memory ↔ Disk), kann TUI-Status spammen und bei Breaking-Changes spontan Crashes auslösen.

Stattdessen läuft `claude-telegram-update.timer` jeden Sonntag um 04:00 (±15 min) und führt `claude update` + `systemctl restart claude-telegram` aus — kontrolliertes Update-Fenster mit geplantem Restart.

Sofort-Update manuell:
```bash
sudo -iu claude /home/claude/.local/bin/claude update
sudo systemctl restart claude-telegram.service
```

## Berechtigungs-Architektur

| Prinzipal | Rechte | Begründung |
|-----------|--------|------------|
| `claude` (Bot-User) | keine sudo, kein Schreibzugriff auf System | Telegram-Bot soll nichts am System ändern können |
| `raffael` (Mensch) | `ALL=(ALL) NOPASSWD: ALL` | Autonomes Debugging durch Claude Code als raffael |
| `raffael` in `adm`-Gruppe | `journalctl` ohne sudo | Schnelle Log-Analyse |
| `gh`-Token | Scopes `repo`, `read:org`, `gist` (kein `delete_repo`) | Sicherheit durch Ausschluss gefährlicher Einzel-Berechtigungen |

## Bypass-Permissions-Warning unterdrücken

Beim Start mit `--dangerously-skip-permissions` zeigt die TUI einen roten Warning-Bildschirm der per Enter bestätigt werden muss. Workaround in `~/.bash_aliases`:

```bash
claude() { command claude --permission-mode bypassPermissions "$@"; }
```

`--permission-mode bypassPermissions` aktiviert denselben Modus, gilt aber als "konfiguriert" und triggert die Warning nicht.

(Im Service-Unit weiterhin `--dangerously-skip-permissions` verwendet — da läuft das Ganze ohnehin durch PTY und es gibt niemanden der eine Warning sehen würde.)

## Workspace-Trust-Prompt

Bei jedem Start fragt Claude "Do you trust this workspace?". Setting in `~/.claude.json`:

```json
{
  "projects": {
    "/home/raffael": {
      "hasTrustDialogAccepted": true
    }
  }
}
```

Wird nur persistiert wenn die Session sauber via `/exit` oder Ctrl+D beendet wird (nicht Ctrl+C / Disconnect). Der Wert hängt am `lastGracefulShutdown`-Flag.
