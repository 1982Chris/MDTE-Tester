# Changelog – MDT Enhanced

Die Versionshistorie dokumentiert nachvollziehbar umgesetzte Änderungen. Frühere Entwicklungsstände sind dokumentiert. Nur ausdrücklich verlinkte Tester-Versionen stehen als Download bereit.

## 0.6.15-alpha – 01.01.2027 · öffentliche Test-Alpha

- Öffentliche Test-Alpha, ausdrücklich zur praktischen Prüfung freigegeben. Keine stabile Veröffentlichung; WoW-Praxisabnahme und Zwei-Client-Test offen.
- Peer-Versionsabgleich über den Gruppenkanal (numerisch, ungeprüft), /mdteversion; keine automatische Installation und keine direkte GitHub-Abfrage im Spiel.
- GPL-2.0-only für eigenen Addon-Code; vollständige Lizenz, Herkunftshinweise und Generator im ZIP. Gegnerdaten exakt gegen MDT 6.3.39 geprüft.
- WCL-Import deaktiviert. Lokale Messdaten-Vorlagen leer; keine WCL-Messdaten, privaten Daten, externen Collector- oder Discord-Tools im Addon-ZIP.
- Offline-Prüfung: alle 16 Lua-Dateien syntaktisch und Lua-Standardtests bestanden; Gruppentest 7.061/7.061 Prüfungen, 20 Gruppen × 20 Pulls. Separate private Analytics: 22 Python-Tests und JS-DOM-Test bestanden; Browser-/WoW-Praxisabnahme offen.
- Keine zentrale Datenbank, kein Community-Upload und keine validierte Schadens-/Erfolgsprognose. Historische WCL-haltige ZIPs bleiben zurückgezogen.

[Tester-ZIP 0.6.15-alpha herunterladen](MDT_Enhanced_0.6.15-alpha_Tester.zip)

SHA-256: `96609962b946bb2d86ad9ec9d573aaf43f2a7f45a29bea9b5f22d9b4d397caec`

## Datenstrategie – 31.12.2026

- MDTE Analytics: ausschließlich lokale Blizzard-Kampflogs im neuen Entwicklungsstand; WCL-Import gesperrt. 22 automatisierte Python-Tests und ein JS-DOM-Test bestanden. Private Offline-Run-Auswertung mit Build-/Saison-/Dungeon-/Key-Filtern, Pull-Kandidaten und Zauberstatistiken; kein Upload. Browser- und WoW-Praxisabnahme ausstehend.
- Historische WCL-haltige Downloads bleiben zurückgezogen; 0.6.15-alpha ist eine WCL-freie Addon-Test-Alpha. WoW-Praxisabnahme und Community-Infrastruktur offen. [Roadmap](ANALYTICS.md).

## Lizenzhinweis – 31.12.2026

- Addon-Code: GPL-2.0-only. [Lizenz & Credits](LICENSING.md) · [Vollständiger Lizenztext](LICENSE) · [Drittanbieter-Hinweise](THIRD_PARTY_NOTICES.md).
- Dokumentationsupdate; keine neue Addon-Version. Bestehende ZIPs sind historische Testerpakete; WCL-Datenrechte und vollständige Paketdokumentation stehen noch zur Klärung aus.

## 0.6.13-alpha - 31.12.2026 · historische Testversion

- Automatische Anzeige der verfügbaren Mythic+-Saisonhistorie des aktuellen Charakters, einschließlich Runs vor Addon-Installation.
- Getrennte Ansicht der eigenen MDTE-Messungen: keine Addition beider Quellen, keine doppelten Runs durch Vermischung.
- Automatische Aktualisierung; historische Todeszahlen nicht verfügbar. Unvollständige/unlesbare Einträge werden ausgelassen.
- Praktische Abnahme im WoW-Client und Lua-Laufzeittests stehen noch aus.

Download zurückgezogen (historisches WCL-Datenpaket).
## 0.6.12-alpha - 31.12.2026
- Verschiebbares Statistik-Popup im dunklen Gold-Design mit Instanz-/Key-Stufen, Quote ab fünf Runs und beobachteten Todeszahlen.

## 0.6.11-alpha - 31.12.2026
- Button Eigene Statistik im Pulls-Reiter als Alternative zum Chatbefehl.

## 0.6.10-alpha - 31.12.2026
- Neubewertung zwischen Pulls mit lesbarer Gruppenbereitschaft und eigenen Cooldowns. Unlesbare Informationen und andere aktuelle Spieler-CDs bleiben unbekannt; im Kampf keine Neubewertung. Abschaltbar.

## 0.6.9-alpha - 31.12.2026
- Vorbereitung auf empirische Pull-Messwerte und begrenzten Todeskontext-Zuschlag bei ausreichenden passenden Stichproben. Das aktuelle ausgelieferte Pull-Datenpaket ist leer; keine erlernte Pull-Prognose.

## 0.6.8-alpha - 31.12.2026
- Community Sync standardmäßig aktiv (abschaltbar); Analyse separat abschaltbar. Bei mindestens zehn passenden Peer-Runs begrenzter Dungeon-Zeitdruckzuschlag. Keine individuelle Pull-Messung.

## 0.6.7-alpha - 31.12.2026
- Austausch numerischer Key-Abschlussdaten im WoW-Gruppenkanal außerhalb von Instanz und Kampf. Deduplizierung, begrenzte Datenmenge und getrennte Patch-/Saisondaten. Zwei-Client-Praxistest offen.

## 0.6.6-alpha – 31.12.2026 · historische Testversion

### Neu
- Persönliche Mythic+-Erfahrung: abgeschlossene eigene Keys lokal erfassen und nach Dungeon und Key-Stufe getrennt auswerten.
- Anzeige von Abschlusszahl, In-Time-Ergebnissen, Zeiten und verfügbaren Todeszahlen in den Pull-Details und mit `/mdtestats`.

### Verbessert
- Persönliche Key-Erfassung ohne zusätzliches Programm oder Konto.
- Automatische WoW-Kampfprotokollierung nur noch nach ausdrücklicher Aktivierung mit `/mdtelog on`.

### Bekannte Einschränkungen
- Die praktische Abnahme der persönlichen Key-Erfassung im echten WoW-Client steht noch aus.
- Kleine Stichproben werden gekennzeichnet; eigene Abschlussdaten sind noch keine konkrete Pull-Gefahrenprognose.
- WCL-Beobachtungen haben keinen gesicherten Patchstand; Grund- und Gruppengefahr bleiben Planungsmodelle.

Download zurückgezogen (historisches WCL-Datenpaket).
## 0.6.5-alpha – 31.12.2026

### Verbessert
- Anzeige beobachteter Gegnerzauber, Casts und erfolgreicher Gruppenunterbrechungen in den Pull-Details.
- Beobachtete Messwerte und modellbasierte Bewertungen werden getrennt dargestellt.

### Bekannte Einschränkungen
- Keine automatisch ermittelte Fehlkick-Quote, keine sichere Zuordnung der Messdaten zu einzelnen Pulls.

## 0.6.4-alpha

### Neu und verbessert
- Grundgefahr und aktive bzw. simulierte Gruppengefahr getrennt anzeigen.
- Einflussfaktoren und Datenqualität der Gefahrenbewertung nachvollziehbar darstellen.
- Gruppensimulation mit fünf Spezialisierungen, Gruppenfähigkeiten und gespeicherten Vorlagen.
- Fehlende oder unbestätigte Fähigkeiten transparent kennzeichnen.

### Bekannte Einschränkungen
- Planungsheuristik, keine Vorhersage von Schaden, erfolgreichem Abschluss oder realen Cooldowns.

## 0.6.3-alpha (dokumentierter Entwicklungsstand)

- Gruppensimulation mit frei auswählbaren Klassen und Spezialisierungen; in 0.6.4 weiter ausgebaut.

## 0.5.2-alpha

- Originale WoW-Zaubertooltips für bekannte Gegnerfähigkeiten.

## 0.5.1-alpha

- Dynamische Aufteilung der Fensterhöhe zwischen Pull-Liste und Gegnerdetails.

## 0.5.0-alpha

- Grundlegende Gefahrenanalyse für Pulls mit verständlichen Gefahrenstufen und Kennzeichnung fehlender Daten.
