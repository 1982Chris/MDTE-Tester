# MDTE Analytics – Entwicklungsroadmap
Stand: 01.01.2027

**Entwicklungsstand:** WCL-Import deaktiviert; nachvollziehbare Messwerte aus lokalen Blizzard-Kampflogs. Historische WCL-haltige Downloads bleiben zurückgezogen. WCL-freie Addon-Test-Alpha 0.6.15-alpha freigegeben; der private Collector und die Offline-Analytics sind separat und nicht Teil des Addon-ZIPs. GPL-2.0-only für eigenen Addon-Code.

| Schritt | Status |
| --- | --- |
| WCL-Import sperren, lokale Exportquelle trennen | Implementiert, 22 Python-Tests und JS-DOM-Test bestanden |
| Private lokale SQLite- und JSON-Auswertung | Implementiert, WoW-Praxisabnahme offen |
| WCL-freies Testerpaket | Addon 0.6.15-alpha freigegeben, Paketprüfung bestanden; WoW-Praxisabnahme ausstehend |
| Persönliche Offline-Run-Auswertung | Implementiert; Filter, letzte 200 Runs, Pull-Kandidaten und Zauberstatistiken. Browser-/WoW-Abnahme offen |
| Persönliche Gefahrenkalibrierung, Schadensmengen und Rollenbezug | Geplant; nur anhand belastbarer Daten |
| Freiwilliger datensparsamer Export | Geplant, kein Upload aktiv |
| Community-Datenbank, API, Analytics-Portal | Geplant, Datenschutz und Nutzungsrechte zuerst |
| Empirische Risikokalibrierung, Routenvorschläge | Geplant |

Das bestehende MDT-Erfordernis bleibt unverändert. Persönliche Rohlogs werden nicht hochgeladen; eine zentrale Statistikplattform ist noch nicht verfügbar.

Die private Offline-Ansicht verwendet nur lokale abgeschlossene Keys. Der beobachtete Todesanteil für passende Pull-Kandidaten wird erst ab zehn verschiedenen Runs und eindeutig zugeordneter Saison angezeigt. Keine Prognose oder Aussage über persönliche Tode; keine Änderung des Risikoscores.

**Priorität:** MDTE ist das Hauptprojekt. Zentrale freiwillige Combatlog-Datensammlung für das Vorhersagemodell ist geplant. Eigenständiges Analytics-Portal erst später optional; Testerportal nur für die Vorveröffentlichungsphase. Kein Upload aktiv.
