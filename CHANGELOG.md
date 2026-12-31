# Changelog – Sport-Dashboard

## 2026-12-31 (Batch 1)
- **1.1 Heatmap standardmäßig rechts starten** (`renderHeatmap()`, Tab-Wechsel `stats`): `.heatmap-scroll` wird nach dem Rendern und beim Wechsel auf den Tab „3. Auswertungen“ automatisch nach rechts gescrollt (`scrollLeft = scrollWidth`); Klicks auf einzelne Tage deaktivieren das automatische Zurückscrollen (`autoScroll = false`).
- **1.2 KPI-Karten auf 4-Wochen-Fenster umgestellt** (`renderStats()`): Gesamtvolumen (4W) mit absoluter Differenz (`vs. Vorzeitraum`), Zone 2 (Base, 4W) mit `Zones 4–5` (4W, ohne Vergleich) und Ausgleichs-Einheiten (4W) nutzen dasselbe 28-Tage-Fenster.
- **1.3 Trend-Box / ausgewählte Zeile ohne grünen Hintergrund** (`.cap-table tbody tr.selected`): Grünen Hintergrund (`rgba(52, 211, 153, 0.08)`) und Akzentlinie entfernt; `.cap-spark-wrap` nutzt bereits neutrales `var(--surface-2)`.

## 2026-12-31
- **0.1 Alte `Skript.txt`-Logik entfernt** (`#sourceInfo`, `parseSkriptConfig()`, `autoLoadData()`, `#btnReloadData`): Kein automatischer `fetch("./Skript.txt")`-Aufruf und kein 404-Hinweis mehr beim Start; „Neu laden“ prüft vorhandene URL-/Token-Eingaben.
- **0.2 Leere Wochen in der Kapazitäten-Matrix sauber gelabelt** (`renderBodyProxy()`): Wochen ohne Log-Einträge zeigen `Offen` (laufende Woche) bzw. `Keine Daten` (vergangene Wochen) statt `Blind Spot`.
- **0.3 Signal-/Quellen-Spalte verfeinert** (`renderBodyProxy()`): Nutzt `fallbackHits` aus `scoreDomainForBucket()`, um zwischen `Zonen (X×)`, `Mix (X× Z, Y× Proxy)`, `Proxy (ohne Zonen)` und `Keine Daten` zu unterscheiden.
