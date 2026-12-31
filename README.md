# MDT Enhanced (MDTE)

**Deine Mythic+-Route – besser im Blick.**

[![Addon license: GPL v2](https://img.shields.io/badge/addon%20license-GPL--2.0--only-blue.svg)](LICENSE)

**Addon-Lizenz:** GPL-2.0-only · [Lizenz & Credits](LICENSING.md) · [Drittanbieter-Hinweise](THIRD_PARTY_NOTICES.md)

MDT Enhanced ist eine unabhängige Erweiterung für Mythic Dungeon Tools (MDT) in World of Warcraft Retail. Das Addon ergänzt die Dungeon-Karte um Routenpfeile, Pull-Informationen, Gruppenplanung und deine persönliche Mythic+-Erfahrung. Es richtet sich an Tanks, Heiler und Schadensausteiler, die ihre Routen bewusst planen und gemeinsam verbessern möchten.

## Entwicklungsstand: 0.6.15-alpha

Zusammengeführter WCL-freier Entwicklungsstand mit Peer-Versionsprüfung, GPLv2 und privater Offline-Analytics. Noch keine Testerfreigabe.

## Aktuelle Testversion: 0.6.13-alpha

**Downloadstatus:** PAUSIERT

Historischer Versionsstand. Downloads vorübergehend zurückgezogen; WCL-freier Entwicklungsstand wird praktisch geprüft.

- **Kompatibilität:** vorgesehen für WoW Retail 12.1.5 / 12.1.7 und Mythic Dungeon Tools 6.3.39.
- **Voraussetzung:** Mythic Dungeon Tools muss installiert und aktiviert sein.
- **Status:** Alpha. Die vollständige praktische Abnahme steht noch aus.

[Testerportal öffnen](https://1982chris.github.io/MDTE-Tester/) · [Changelog](CHANGELOG.md)

## Funktionen

- **Routenpfeile und Pull-Planung:** automatische und manuelle Verbindungen, Wegpunkte, Pull-Reihenfolge sowie Gegnerprozente.
- **Gegner und Fähigkeiten:** Informationen zu bekannten Gegnerzaubern, wichtigen Unterbrechungen, CC und Effekten mit WoW-Zaubertooltips.
- **Gefahrenanalyse:** nachvollziehbare Grund- und Gruppengefahr als Planungsmodell; fehlende Daten werden gekennzeichnet. Keine Garantie für Schaden, Erfolg oder tatsächliche Cooldown-Verfügbarkeit.
- **Aktuelle Gruppe und Simulation:** erkannte Rollen und Fähigkeiten sowie frei zusammenstellbare Fünfergruppen und gespeicherte Vorlagen.
- **Persönliche Statistik:** WoW-Saisonhistorie des Charakters (auch Runs vor Installation), getrennte MDTE-Messungen und aufklappbare Instanz-/Key-Stufen im Spiel-Popup. Historische Todeszahlen sind nicht verfügbar.
- **Community Sync:** standardmäßig aktiver, abschaltbarer Austausch numerischer Key-Zusammenfassungen zwischen MDTE-Nutzern in der Gruppe, außerhalb von Instanzen und Kampf. Passende Stichproben können einen begrenzten Dungeon-Zeitdruckzuschlag liefern; keine validierte Prognose einzelner Pulls.
- **Zwischen-Pull-Bewertung:** berücksichtigt lesbare Bereitschaft der Gruppe und eigene nachweisbar verfügbare oder nicht verfügbare Cooldowns außerhalb des Kampfes. Andere Spieler-CDs bleiben unbekannt.
- **Messdaten:** historische Versionen enthielten WCL-Zauberbeobachtungen. Neuer Entwicklungsstand: ausschließlich lokale Kampflogs, lokale Statistiken und kein WCL-Import. Private Offline-Run-Auswertung mit Filtern, Details und Stichprobengrenzen implementiert; Praxisabnahme offen.
- **Benutzeroberfläche:** öffnet zusammen mit MDT und lässt sich andocken oder frei positionieren; Designanpassung an unterstützte MDT-Darstellungen.

Die alten Testpakete wurden aus der aktuellen Download-Verteilung entfernt. Eine WCL-freie Testversion folgt nach praktischer Abnahme. [MDTE Analytics – Roadmap](ANALYTICS.md).

## Installation

1. Nach erneuter Freigabe die aktuelle Tester-ZIP herunterladen und entpacken.
2. Den Ordner `MDTEnhanced` nach `World of Warcraft/_retail_/Interface/AddOns/` kopieren.
3. WoW starten und sowohl MDT als auch MDT Enhanced aktivieren.
4. `/mdt` oder `/mdte` verwenden, um die Planung zu öffnen. Über **Eigene Statistik** im Pulls-Reiter oder `/mdtestats` das Statistikfenster öffnen. WoW nach dem Update vollständig neu starten.

## Datenschutz und Einstellungen

Historische WoW-Daten werden nur angezeigt und nicht in den Community-Datenbestand übernommen. Der Community-Austausch nutzt den WoW-Gruppenkanal; keine Namen, GUIDs oder Rohlogs im Datensatz, der Absender ist technisch erkennbar. Sync lässt sich im Optionsmenü oder mit `/mdtesync off` abschalten; der Analyse-Einfluss ist separat abschaltbar. Mit `/mdtesync clear` lokale Community-Daten löschen und Sync deaktivieren. Bereits weitergegebene Daten verbleiben bei Empfängern. Keine externe Software oder Zugangsdaten erforderlich. Live-Erfassung, Community-Austausch und Statistik müssen im echten Client noch validiert werden.

## Mitmachen

Teste MDTE in deinen Mythic+-Runs und teile deine Erfahrungen. Auf dem [Testerportal](https://1982chris.github.io/MDTE-Tester/#testen) findest du eine Checkliste und kannst einen Testbericht als Textdatei herunterladen. Fehler und Vorschläge können als [GitHub Issue](https://github.com/1982Chris/MDTE-Tester/issues) gemeldet werden. Bitte nenne die Addon-Version, den Dungeon, die Key-Stufe und nachvollziehbare Schritte – ohne Zugangsdaten oder andere persönliche Informationen.

Entwickelt von **1982Chris**. MDT Enhanced ist ein eigenständiges, inoffizielles Community-Addon.

## Synchronisierung der Projektseiten

Die freigegebene öffentliche README, `CHANGELOG.md`, verlinkte Tester-ZIPs und Lizenzdateien im Hauptbranch sind die gemeinsame Quelle. Das GitHub-Testerportal und die [Projekt-Site](https://mdt-enhanced.cleverdingo1024.chatgpt.site) prüfen beim Öffnen, bei erneutem Fokus und alle fünf Minuten bei sichtbarer Seite den aktuellen Versionsstand. Bei unvollständigen Releases oder nicht erreichbarer Quelle bleibt der letzte Stand gekennzeichnet; Testerberichte und private Entwicklung bleiben getrennt. Statische Funktions-, Roadmap- und Rechtshinweise werden separat abgeglichen.

Das Testerportal dient der Vorveröffentlichungsphase. MDTE ist das Hauptprojekt; zentrale freiwillige Combatlog-Datensammlung für das Vorhersagemodell ist geplant. Analytics kann später eigenständig werden.
