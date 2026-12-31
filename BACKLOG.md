# Backlog – Sport-Dashboard

Ideen, Bugs und Optimierungen einfach als Checkbox-Punkt sammeln.

## Offen

### Batch 2: Login & Mobile-Navigation
- [ ] **2.1 Sync-Modal als Start-Screen ("Login"):** Beim Öffnen der App `#syncModal` sofort automatisch öffnen, sofern noch keine Live-Daten geladen sind, sodass URL und Token direkt eingegeben werden können (ohne vorherigen Klick auf „Apps Script Sync“).
- [ ] **2.2 Mobile Bottom-Tab-Bar:** Auf Smartphones (`@media (max-width: 720px)`) die Menüleiste (`.tabs`) unten fixieren (`position: fixed; bottom: 0`), kompakt mit Icons statt Text (mit `aria-label`/`title`). `main`-Padding unten entsprechend anpassen.
- [ ] **2.3 Kapazitäten-Matrix mobil optimieren:** Auf Smartphones (`@media (max-width: 640px)`) für `.cap-table` Umbrüche bei Kategorienamen erlauben, die Spalte `Signal / Quelle` unter den Bereichsnamen ziehen (oder ausblenden) und Badges kompakter darstellen, sodass alle 4 Wochen möglichst ohne horizontales Scrollen sichtbar sind.

### Batch 3: Neue Features (einzeln mit /plan umsetzen)
- [ ] **3.1 Tab 2 „Wochenplanung“ → Automatische Trainingsvorschläge:** Statt statischer Platzhalter basierend auf den vergangenen Trainings sinnvolle Vorschläge für die aktuelle Woche generieren (Regel: immer mindestens 1 Ruhetag Abstand zwischen intensiven Einheiten).
- [ ] **3.2 Geführter Trainings-Modus („Training starten“):** Im Tab „1. Aktueller Plan“ einen Button „Training starten“ ergänzen. Öffnet eine Vollbild-Karteikarten-Ansicht (Swipe/Buttons vor & zurück) pro Übung inkl. Timer. Nach der letzten Übung des Kraftteils (`## 2. Kraftteil`) einen Button „Neue Runde Kraftteil starten“ anbieten (Runden 1–3), bevor es zu `## 3. Dehnen & Mobility` weitergeht.

## Ideen / Später
- [ ] **Zone-1-Hinweis:** Optional einen kurzen Warn-/Info-Badge in der Zonen-Karte anzeigen, falls der Zone-1-Anteil in den letzten 4 Wochen > 65 % liegt.
- [ ] **Übungsbilder einbinden:** Bilder aus `Images/` (`Cat-Cow.jpeg`, `Prone Y-T-W.jpeg`, `World's Greatest Stretch.jpeg`) optional bei den Übungszeilen im Tab „1. Aktueller Plan“ verlinken.
- [ ] Export/Download der aktuellen Auswertung als Markdown-Zusammenfassung für den KI-Check-in.

## Erledigt
- [x] **1.1 Heatmap standardmäßig rechts (aktuell) starten:** Beim Rendern in `renderHeatmap()` den `.heatmap-scroll`-Container automatisch nach rechts (`scrollLeft = scrollWidth`) scrollen, sodass aktuelle Tage sofort sichtbar sind und ältere nach links gescrollt werden.
- [x] **1.2 KPI-Karten auf 4-Wochen-Fenster umstellen:** In `renderStats()` Gesamtvolumen (4W + absolute Differenz `vs. Vorzeitraum`), Zone 2 (4W, darunter `Zones 4–5` ohne Vergleich) und Ausgleichs-Einheiten (4W) auf das 4-Wochen-Fenster umgestellt.
- [x] **1.3 6-Wochen-Trend-Box ohne grünen Hintergrund:** Grünen Hintergrund/Akzentrand bei `.cap-table tbody tr.selected` entfernt (`.cap-spark-wrap` nutzt neutrales `var(--surface-2)`), sodass Grün nur noch in der SVG-Linie/Punkten verwendet wird.
- [x] **0.1 Alte `Skript.txt`-Logik entfernen:** `parseSkriptConfig()` und den automatischen `fetch("./Skript.txt")`-Aufruf in `autoLoadData()` aus `Index.html` löschen (inkl. Hinweistexte im Sync-Modal und `#sourceInfo`), damit beim Start kein unnötiger 404-Hinweis mehr erscheint.
- [x] **0.2 Leere aktuelle Woche (`W53`) sauber labeln:** In `renderBodyProxy()` bei Wochen ohne Log-Einträge statt „Blind Spot“ das Label „Offen“ oder „Keine Daten“ anzeigen (insbesondere für die noch laufende Woche).
- [x] **0.3 Quellen-Spalte (`SIGNAL / QUELLE`) verfeinern:** `fallbackHits` aus `scoreDomainForBucket()` in `renderBodyProxy()` nutzen, um zwischen `Zonen (8×)`, `Mix (X× Z, Y× Proxy)` und `Proxy (ohne Zonen)` zu unterscheiden.
- [x] Doppelte Deklaration von `scoreDomainForBucket()` entfernen und saubere `zoneWeights`-Logik aktivieren.
- [x] `ZONE_META` und `CAPACITY_DOMAINS` für ehrlichere Cardio-Bewertung (Z1-Gewicht auf `0.1` gesenkt) anpassen.
- [x] `.gitignore` anlegen (`Skript.txt`, `.env`, `.DS_Store`, `.vscode/`, `Archiv/` ausgeschlossen) und `Skript.txt` entfernt.