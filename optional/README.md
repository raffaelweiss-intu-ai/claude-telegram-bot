# Optionale Komfort-Features

Dieses Verzeichnis enthält **optionale** Anpassungen, die das Arbeiten mit Claude Code bequemer machen — aber Sicherheits-Tradeoffs mitbringen. Du brauchst sie nicht, um den Telegram-Bot zu betreiben.

## `bash_aliases`

Bash-Wrapper-Funktion, die `claude` immer mit `--permission-mode bypassPermissions` startet. Damit musst du in der Claude-Code-Session keine Tool-Aufrufe mehr einzeln bestätigen.

**Wann sinnvoll:** Auf einem reinen Arbeits-VPS, wenn du Claude Code als persönliche Coding-Umgebung nutzt und keinen Bock auf Permission-Prompts hast.

**Risiko:** Claude darf alles ausführen, was der Shell-User darf. Wenn der User sudo-Rechte hat → root-Zugriff für Claude.

**Installation:**
```bash
cp bash_aliases ~/.bash_aliases
source ~/.bash_aliases
```

**Nicht sinnvoll für den Bot-User `claude`** — der hat ohnehin keine sudo-Rechte und der Service startet ohne Wrapper.

---

## Was hier NICHT enthalten ist

Im privaten Setup des Repo-Autors gibt es noch:

- **NOPASSWD-sudoers-Regel** für autonomes Debugging durch Claude-Sessions
- **Spezifische Claude-Settings** mit eigener Statusline und Plugin-Liste

Diese sind absichtlich nicht im Public-Repo, weil sie:
- entweder für Anfänger zu riskant sind (sudoers ohne Passwort = jeder Claude-Lauf kann beliebig root-Befehle ausführen),
- oder zu individuell sind (Statusline, persönliche Marketplaces).

Wenn du tiefer in solche Härtungen / Anpassungen einsteigen willst: komm in die [intu.Business Academy](https://www.skool.com/intu-business-academy-iba-4966/about).
