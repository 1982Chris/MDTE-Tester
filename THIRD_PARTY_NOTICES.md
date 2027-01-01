# Drittanbieter-Hinweise / Third-party notices

## Mythic Dungeon Tools (MDT)

- Projekt: [Nnoggie/MythicDungeonTools](https://github.com/Nnoggie/MythicDungeonTools)
- Rechte: Nnoggie und die jeweiligen MDT-Mitwirkenden; bestehende Urheberrechtshinweise bleiben erhalten.
- Upstream-Lizenz: [GNU GPL Version 2](https://github.com/Nnoggie/MythicDungeonTools/blob/master/LICENSE), gemäß veröffentlichtem Lizenztext und gegebenenfalls spezifischen Dateihinweisen.
- In MDTE wird MDT separat installiert und zur Laufzeit über Adapter und Schnittstellen genutzt. Es wird nicht mitgeliefert.
- `EnemyData.lua` ist aus den lokal installierten MDT-Dungeon-Metadaten und deutschen Übersetzungen erzeugt; für 0.6.15-alpha wurde der Bestand exakt gegen den offiziellen [MDT-Tag 6.3.39](https://github.com/Nnoggie/MythicDungeonTools/tree/6.3.39), Commit 39d0dd668e02aa63c5c66b7ca08f3f98a90f58cd, reproduziert. `GenerateEnemyData.py` reproduziert diese Aufbereitung. Die Daten-Datei enthält Versions- und SHA256-Herkunftsmetadaten. Rechte an der Upstream-Auswahl, Aufbereitung und Übersetzung werden nicht als eigene beansprucht. Der konkrete Upstream-Quellstand und vorhandene dateispezifische Hinweise sind vor jeder Freigabe zu prüfen und zu erhalten.

## Warcraft Logs / RPGLogs

- [Warcraft Logs](https://www.warcraftlogs.com/) — historische externe API-Datenquelle; Import deaktiviert.
- [API-Nutzungsbedingungen](https://www.archon.gg/wow/articles/help/rpg-logs-api-terms-of-service) gelten separat.
- Historische aggregierte WCL-Werte in `ObservedData.lua` waren keine pauschal unter GPL neu lizenzierte MDTE-Eigenschöpfung. Weitergabe- und Nutzungsrechte sind offen. Keine neue Verteilung dieses Datenpakets ohne Klärung; alternativ eine geprüfte datenfreie Fassung ausliefern.
- Lokale Messdaten, Nutzerberichte und Community-Daten sind ebenfalls getrennt von der Lizenz des Programm-Codes zu betrachten.

## Blizzard / World of Warcraft und UI

World of Warcraft, Blizzard sowie zugehörige Inhalte und Marken gehören ihren jeweiligen Rechteinhabern. Spielinterne Ressourcen werden referenziert, nicht als eigene Assets lizenziert. ElvUI wird optional über vorhandene Darstellungswerte angesprochen; keine ElvUI-Bibliothek wird im geprüften Addon-Paket mitgeliefert. MDTE ist nicht offiziell mit Blizzard, Nnoggie oder RPGLogs verbunden.

Die unabhängige Portal-Gestaltung und eingebettete Bilder sind nicht Gegenstand der Addon-GPL-Lizenz. Weitere Abhängigkeiten und Bildherkünfte vor Veröffentlichung separat dokumentieren.

## Datenstrategie – 31.12.2026
Warcraft-Logs-Import im neuen Entwicklungsstand deaktiviert. Historische Tester-Downloads zurückgezogen; Quellcode GPL-2.0-only. Neue Messwerte ausschließlich lokal aus Blizzard-Kampflogs. Community-Datenbank noch nicht umgesetzt.

0.6.15-alpha enthält leere lokale Messdaten-Vorlagen, keine WCL-Messwerte und keine externen Importtools.
