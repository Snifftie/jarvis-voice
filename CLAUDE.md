# Hinweise für Claude

Obsidian-Plugin „Jarvis Voice“ (`main.js`, `manifest.json`, `styles.css`). Ein Push auf `main` legt das Release der Version aus `manifest.json` neu an.

- Es gilt der Arbeitsstandard aus dem Wissensspeicher (`90-Claude/Arbeitsstandard.md`), auch Regel 8.
- **Erst Entwurf, dann Goldfisch, dann Code (Alex 2.12.2026):** Vor einer neuen Funktion oder einer Änderung an der Schnittstelle zu Jarvis schreibt die bauende Sitzung einen kurzen Entwurf (`docs/specs/<aufgabe>.md`) und lässt ihn von frischen Unteragenten ohne Gesprächsverlauf prüfen (Verstehen, Kritik, Umsetzungsreife). Prüfer und Ablauf liegen in `Snifftie/Jarvis` (`.claude/egm/`, Skill `goldfisch-pruefung`). Nicht nötig bei Tippfehlern, Texten und kleinen Fehlerbehebungen.
- Keine Notizen, keine Schlüssel im Repo (es ist öffentlich). Version in `manifest.json` bei jeder Änderung am Plugin erhöhen.
