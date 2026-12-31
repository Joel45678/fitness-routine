# Changelog – Sport-Dashboard

## 2026-12-31 (3.2 Geführter Trainings-Modus)
- **3.2 Geführter Vollbild-Karteikarten-Modus** (`#btnStartWorkout`, `#workoutOverlay`, `parseWorkoutTimerSeconds()`, `buildWorkoutSteps()`, `openWorkoutMode()`, `renderWorkoutCard()`, `workoutStartNextRound()`, `workoutJumpToMobility()`, isolierter `workout.timer`): Parst Abschnitte `1–3` via bestehendem `parseMarkdownSections()` (beachtet 3×-Regel), ignoriert Halte-Cues wie `je 2 Sek. halten` beim Timer, bietet Vor-/Zurück-Buttons, Touch-Swipe, Tastatursteuerung (`ArrowLeft`/`ArrowRight`/`Escape`), unabhängigen Countdown-Timer (Start/Pause/Reset + visuelles/akustisches Ende-Signal ohne Konflikt mit `.timer-bar`), Kraftteil-Runden `1/3 → 2/3 → 3/3` (inkl. vorzeitigem Wechsel zu `Dehnen & Mobility`) sowie Fallbacks bei fehlenden Abschnitten/Zeiten. Unbeteiligte Funktionen (`buildPrompt()`, Sync, `scoreDomainForBucket()`, `renderStats()`, `renderWeek()`) unberührt.

## 2026-12-31 (3.1 Automatische Wochenvorschläge)
- **3.1 Tab 2 „Wochenplanung“ – Automatische Trainingsvorschläge** (`isIntensiveSession()`, `analyzeTrainingHistory()`, `buildWeeklySuggestions()`, `renderWeek()`, `#weekSuggestionsCard`): Statisches Platzhalter-Formular (`#planDaySelect`/`#planSportSelect`/`#btnSavePlannedDay`) komplett durch eine kompakte, datengetriebene Übersicht für die verbleibenden Tage der Woche ersetzt (Basis: 4–6W Historie, harter ≥ 1-Ruhetag-Puffer zwischen intensiven Einheiten inkl. Vorwoche, `Mobility kurz` bei hoher Wochenlast, kein Back-to-Back-Balance, neutraler Fallback ohne Log-Daten). `buildPrompt()` und alle übrigen Tabs bleiben unberührt.

## 2026-12-31 (2.4 Floating-Pill Tab-Bar)
- **2.4 Floating-Pill Mobile-Tab-Bar** (`@media (max-width: 720px)`, `.tabs`, `.tab`, `.tab.active`): Schwebende Kapsel (`border-radius: 999px`, `width: min(calc(100% - 28px), 380px)`, `bottom: calc(14px + env(safe-area-inset-bottom))`, `backdrop-filter: blur(18px) saturate(150%)`, Schatten), aktiver Tab als Pill hervorgehoben; `main`-Padding unten auf `96px` und `.timer-bar`-Offset auf `80px` (+ `safe-area-inset-bottom`) nachgezogen.

## 2026-12-31 (Fix 1.3b & Batch 2)
- **1.3b `.zone-trend-panel` neutralisiert** (CSS `.zone-trend-panel`): Grünen `linear-gradient`-Hintergrund und `var(--accent-border)` durch neutrales `var(--surface-2)` bzw. `var(--border)` ersetzt.
- **2.1 Sync-Modal als Start-Screen** (`autoLoadData()`): Öffnet `#syncModal` automatisch, wenn beim Start keine Zugangsdaten vorhanden sind und `!state.loaded` gilt (sowie bei fehlgeschlagenem Start-Sync).
- **2.2 Mobile Bottom-Tab-Bar** (`@media (max-width: 720px)`, `.tabs`, `.tab-icon`, `.tab-label`): `.tabs` unten fixiert mit kompakten Inline-SVG-Icons (`aria-label`/`title`), `header`-`backdrop-filter` auf Mobile entfernt (damit `position: fixed` am Viewport ankert), `main`-Padding und `.timer-bar`-Position unten angepasst.
- **2.3 Kapazitäten-Matrix mobil optimiert** (`@media (max-width: 640px)`, `.cap-matrix-table`, `renderBodyProxy()`): Umbrüche bei Kategorienamen, kompaktere Badges, `Signal / Quelle`-Spalte mobil ausgeblendet (`.cap-signal-col`) und als Untertitel unter dem Bereichsnamen angezeigt (`.cap-signal-sub`). `#healthMetricsCard` bleibt unberührt.

## 2026-12-31 (Batch 1)
- **1.1 Heatmap standardmäßig rechts starten** (`renderHeatmap()`, Tab-Wechsel `stats`): `.heatmap-scroll` wird nach dem Rendern und beim Wechsel auf den Tab „3. Auswertungen“ automatisch nach rechts gescrollt (`scrollLeft = scrollWidth`); Klicks auf einzelne Tage deaktivieren das automatische Zurückscrollen (`autoScroll = false`).
- **1.2 KPI-Karten auf 4-Wochen-Fenster umgestellt** (`renderStats()`): Gesamtvolumen (4W) mit absoluter Differenz (`vs. Vorzeitraum`), Zone 2 (Base, 4W) mit `Zones 4–5` (4W, ohne Vergleich) und Ausgleichs-Einheiten (4W) nutzen dasselbe 28-Tage-Fenster.
- **1.3 Trend-Box / ausgewählte Zeile ohne grünen Hintergrund** (`.cap-table tbody tr.selected`): Grünen Hintergrund (`rgba(52, 211, 153, 0.08)`) und Akzentlinie entfernt; `.cap-spark-wrap` nutzt bereits neutrales `var(--surface-2)`.

## 2026-12-31
- **0.1 Alte `Skript.txt`-Logik entfernt** (`#sourceInfo`, `parseSkriptConfig()`, `autoLoadData()`, `#btnReloadData`): Kein automatischer `fetch("./Skript.txt")`-Aufruf und kein 404-Hinweis mehr beim Start; „Neu laden“ prüft vorhandene URL-/Token-Eingaben.
- **0.2 Leere Wochen in der Kapazitäten-Matrix sauber gelabelt** (`renderBodyProxy()`): Wochen ohne Log-Einträge zeigen `Offen` (laufende Woche) bzw. `Keine Daten` (vergangene Wochen) statt `Blind Spot`.
- **0.3 Signal-/Quellen-Spalte verfeinert** (`renderBodyProxy()`): Nutzt `fallbackHits` aus `scoreDomainForBucket()`, um zwischen `Zonen (X×)`, `Mix (X× Z, Y× Proxy)`, `Proxy (ohne Zonen)` und `Keine Daten` zu unterscheiden.
