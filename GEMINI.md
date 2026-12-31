# Projekt-Regeln: Sport · Fitness-Routine Dashboard

## Architektur & Dateien
- **Hauptanwendung:** `Index.html` (Single-File HTML/CSS/JS, keine externen Build-Tools oder Frameworks).
- **Sync & Zugangsdaten:** Manueller Sync über das Modal (`#syncModal`) bzw. lokale Eingabe.
- **Testen ohne Live-Daten:** Für Logik- und Darstellungstests ausschließlich lokale Mock-/Beispieldaten verwenden, keine Live-Requests absetzen.
- **Medien:** `Images/` enthält lokale Übungsbilder.
- **Altstände:** `Archiv/` bleibt unangetastet.

## Technische Leitplanken
- **Datenmodell:** Hybrid-Modell in `CAPACITY_DOMAINS` (`zones_base`, `zones_hiit` basierend auf Zonen-Minuten `z1`–`z5` mit Proxy-Fallback; `sessions` für Kraft, Mobility, Stabilität).
- **Kein doppeltes Scoring:** Zonen-Minuten werden in `scoreDomainForBucket()` direkt über `zoneWeights` gewichtet (kein `Math.max(0.5, w)` mehr).
- **UI/Stil:** Dark-UI mit den bestehenden CSS-Variablen (`:root`) beibehalten. Minimalinvasive Änderungen bevorzugen.

## Workflow bei jeder Anfrage
1. Wenn ich einen Punkt aus `BACKLOG.md` umsetzen lassen möchte:
   - Lies den gewählten Punkt und prüfe nur die relevanten Funktionen in `Index.html`.
   - Ändere `Index.html` gezielt, ohne unbeteiligte Funktionen (z. B. Markdown-Renderer, Timer, Sync) anzufassen.
2. Nach jeder abgeschlossenen Änderung:
   - Markiere den Punkt in `BACKLOG.md` als `[x]` und verschiebe ihn in den Abschnitt `## Erledigt`.
   - Ergänze oben in `CHANGELOG.md` einen neuen Eintrag mit Datum (`YYYY-MM-DD`), kurzer Beschreibung und betroffener Funktion.
3. Keine Änderungen an `Skript.txt` oder echten Log-Daten.