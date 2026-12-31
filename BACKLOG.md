# Backlog – Sport-Dashboard

Ideen, Bugs und Optimierungen einfach als Checkbox-Punkt sammeln.

## Optimierungen

- [ ] **2.5 Tab 3 "Auswertung" → Markieren des akteullen Tages in der Heatmap:** Der Punkt des aktuellen Tages soll in der Heatmap mit einem dezenten weißen Rahmen umrandet und markiert sein.

### UI-Feinschliff (Bento Mobile & Desktop)
*(alle erledigt)*

### Neue Features (einzeln mit /plan umsetzen)
*(alle erledigt)*

## Ideen / Später
- [ ] **Zone-1-Hinweis:** Optional einen kurzen Warn-/Info-Badge in der Zonen-Karte anzeigen, falls der Zone-1-Anteil in den letzten 4 Wochen > 65 % liegt.
- [ ] **Übungsbilder einbinden:** Bilder aus `Images/` (`Cat-Cow.jpeg`, `Prone Y-T-W.jpeg`, `World's Greatest Stretch.jpeg`) optional bei den Übungszeilen im Tab „1. Aktueller Plan“ verlinken.
- [ ] Export/Download der aktuellen Auswertung als Markdown-Zusammenfassung für den KI-Check-in.

## Erledigt
- [x] **3.3 Bento-Startseite (`#tab-plan`) für Mobile & Desktop (ohne Funktionsverlust):** `#tab-plan` auf volles Desktop-Raster (`1120px`) mit 4-Spalten-Bento (2-Spalten-Bento mobil) umgebaut: Leistungs-Kreis (`Kraft & Dehnen` aktuelle Woche gegen `40 Min.`, gedeckelt bei `100 %`, inkl. `4W-Ø` in Subtext & Tooltip), 3×-Regel-Zähler (`X/3`), 28-Tage-Dots (neutral, nur `Kraft & Dehnen`), Meta-Chips (Dauer mit Uhr-Icon, Equipment mit Hantel-Icon, Stand; ohne Frequenz), CTA-Kachel („Training starten“) mit `+ Einheit loggen` & `3×-Regel simulieren`; `#btnReloadData` & redundantes `#btnFinishWorkout` entfernt, `KI-Check-in kopieren` unverändert; Dosierung + Timer horizontal (`.ex-actions`), Pausen-Hinweis/`.ex-desc`/`.ex-why` auf Desktop sichtbar und mobil kompakt ausgeblendet. `#workoutOverlay`, `buildWorkoutSteps()`, `parseMarkdownSections()`, `buildPrompt()` und Timer-Isolation unangetastet.
- [x] **3.2 Geführter Trainings-Modus („Training starten“):** Button `#btnStartWorkout` in Tab 1 öffnet das Vollbild-Karteikarten-Overlay `#workoutOverlay` mit Parsing von `## 1. Aufwärmen`, `## 2. Kraftteil`, `## 3. Dehnen & Mobility` (inkl. 3×-Regel-Skip), Vor-/Zurück-Buttons, Touch-Swipe, Pfeiltasten/Esc, eigenem Countdown-Timer (Start/Pause/Reset, visuelles & optionales Web-Audio-Signal, isoliert von `.timer-bar`), Kraftteil-Runden 1–3 und sauberen Fallbacks.
- [x] **3.1 Tab 2 „Wochenplanung“ → Automatische Trainingsvorschläge:** Statisches Platzhalter-Formular komplett durch datengetriebene Wochenvorschläge (`analyzeTrainingHistory()`, `buildWeeklySuggestions()`, `renderWeek()`) auf Basis der letzten 4–6 Wochen ersetzt (≥ 1 Ruhetag Abstand zwischen intensiven Einheiten inkl. Vorwoche, kurze Mobility-Variante bei hoher Wochenlast, sauberer Fallback bei leeren Daten).
- [x] **2.4 Floating-Pill Mobile-Tab-Bar:** Auf Smartphones (`<= 720px`) `.tabs` als schwebende Kapsel (`border-radius: 999px`, Abstand zu Rändern & `safe-area-inset-bottom`, `backdrop-filter`, Schatten) über den Inhalt gelegt; aktiven Tab als Pill hervorgehoben sowie `main`-Padding (`96px`) und `.timer-bar`-Offset (`80px`) angepasst.
- [x] **1.3b Grünen Hintergrund/Rahmen von `.zone-trend-panel` entfernen:** Auf neutrales `var(--surface-2)` und `var(--border)` umgestellt (Grün bleibt nur im SVG-Graphen/Pills).
- [x] **2.1 Sync-Modal als Start-Screen ("Login"):** `#syncModal` öffnet beim Start automatisch, sofern noch keine Live-Daten geladen sind (`!state.loaded`).
- [x] **2.2 Mobile Bottom-Tab-Bar:** Auf Smartphones (`@media (max-width: 720px)`) `.tabs` unten fixiert mit kompakten Inline-SVG-Icons (`aria-label`/`title`), `header`-`backdrop-filter` deaktiviert, `main`-Padding und `.timer-bar`-Abstand unten angepasst.
- [x] **2.3 Kapazitäten-Matrix mobil optimieren:** Auf Smartphones (`@media (max-width: 640px)`) `.cap-matrix-table` mit Umbrüchen, kompakten Badges und `Signal / Quelle` unter dem Bereichsnamen (`.cap-signal-sub`), ohne die Gesundheitstabelle zu beeinflussen.
- [x] **1.1 Heatmap standardmäßig rechts (aktuell) starten:** Beim Rendern in `renderHeatmap()` den `.heatmap-scroll`-Container automatisch nach rechts (`scrollLeft = scrollWidth`) scrollen, sodass aktuelle Tage sofort sichtbar sind und ältere nach links gescrollt werden.
- [x] **1.2 KPI-Karten auf 4-Wochen-Fenster umstellen:** In `renderStats()` Gesamtvolumen (4W + absolute Differenz `vs. Vorzeitraum`), Zone 2 (4W, darunter `Zones 4–5` ohne Vergleich) und Ausgleichs-Einheiten (4W) auf das 4-Wochen-Fenster umgestellt.
- [x] **1.3 6-Wochen-Trend-Box ohne grünen Hintergrund (Kapazitäten-Matrix):** Bei `.cap-table tbody tr.selected` und `.cap-spark-wrap` neutralisiert; das eigentliche `6W-Trend`-Panel (`.zone-trend-panel`) ist als `1.3b` unter `## Offen` neu aufgenommen.
- [x] **0.1 Alte `Skript.txt`-Logik entfernen:** `parseSkriptConfig()` und den automatischen `fetch("./Skript.txt")`-Aufruf in `autoLoadData()` aus `Index.html` löschen (inkl. Hinweistexte im Sync-Modal und `#sourceInfo`), damit beim Start kein unnötiger 404-Hinweis mehr erscheint.
- [x] **0.2 Leere aktuelle Woche (`W53`) sauber labeln:** In `renderBodyProxy()` bei Wochen ohne Log-Einträge statt „Blind Spot“ das Label „Offen“ oder „Keine Daten“ anzeigen (insbesondere für die noch laufende Woche).
- [x] **0.3 Quellen-Spalte (`SIGNAL / QUELLE`) verfeinern:** `fallbackHits` aus `scoreDomainForBucket()` in `renderBodyProxy()` nutzen, um zwischen `Zonen (8×)`, `Mix (X× Z, Y× Proxy)` und `Proxy (ohne Zonen)` zu unterscheiden.
- [x] Doppelte Deklaration von `scoreDomainForBucket()` entfernen und saubere `zoneWeights`-Logik aktivieren.
- [x] `ZONE_META` und `CAPACITY_DOMAINS` für ehrlichere Cardio-Bewertung (Z1-Gewicht auf `0.1` gesenkt) anpassen.
- [x] `.gitignore` anlegen (`Skript.txt`, `.env`, `.DS_Store`, `.vscode/`, `Archiv/` ausgeschlossen) und `Skript.txt` entfernt.