# Changelog – Sport-Dashboard

## 2026-12-31
- **0.1 Alte `Skript.txt`-Logik entfernt** (`#sourceInfo`, `parseSkriptConfig()`, `autoLoadData()`, `#btnReloadData`): Kein automatischer `fetch("./Skript.txt")`-Aufruf und kein 404-Hinweis mehr beim Start; „Neu laden“ prüft vorhandene URL-/Token-Eingaben.
- **0.2 Leere Wochen in der Kapazitäten-Matrix sauber gelabelt** (`renderBodyProxy()`): Wochen ohne Log-Einträge zeigen `Offen` (laufende Woche) bzw. `Keine Daten` (vergangene Wochen) statt `Blind Spot`.
- **0.3 Signal-/Quellen-Spalte verfeinert** (`renderBodyProxy()`): Nutzt `fallbackHits` aus `scoreDomainForBucket()`, um zwischen `Zonen (X×)`, `Mix (X× Z, Y× Proxy)`, `Proxy (ohne Zonen)` und `Keine Daten` zu unterscheiden.
