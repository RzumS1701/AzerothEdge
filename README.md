![Azeroth Edge – Dashboard für WoW Forever](Banner.png)

# Azeroth Edge

Wie viel Gold hat die letzte Farmrunde gebracht? Was kann der Gegner vor dir fallen lassen? Und wo stehst du gerade im Dungeon? **Azeroth Edge** zeigt dir Beute, Charakterdaten und Karten auf einem zweiten Bildschirm. Die deutsche Oberfläche ist für das breite Touchdisplay des **Corsair XENEON EDGE** ausgelegt und läuft auch auf einem normalen Windows-Monitor.

<a href="https://github.com/RzumS1701/AzerothEdge/releases/latest/download/AzerothEdge-Setup.exe"><img src="Download.png" width="330" alt="Windows-Setup herunterladen"></a>

[Windows-Setup direkt herunterladen](https://github.com/RzumS1701/AzerothEdge/releases/latest/download/AzerothEdge-Setup.exe) · [Versionen und Prüfsummen](https://github.com/RzumS1701/AzerothEdge/releases) · [Fehler melden](https://github.com/RzumS1701/AzerothEdge/issues)

![Farmrunde mit Beute, Gegnern und Ertrag](Farm.png)

*Alle Vorschauen zeigen Beispieldaten. Figuren, Guthaben und Chatnachrichten sind frei erfunden.*

## Installation

Du brauchst Windows x64 mit .NET Framework 4.8 und eine lokale Installation von WoW Forever. Das Windows-Setup enthält Dashboard, Karten, Updater und das eigene WoW-Add-on.

1. Beende WoW. Lade **AzerothEdge-Setup.exe** über den Button oben herunter. Die ZIP-Datei ist für den Updater gedacht.
2. Starte das Setup. Falls die automatische Erkennung scheitert, wähle den Ordner `_forever_` mit der Datei `Wow.exe`. Kontrolliere die angezeigten Pfade vor der Installation.
3. Starte WoW und aktiviere **Azeroth Edge** in der Add-on-Liste. Der zugehörige Ordner heißt `Interface\AddOns\AzerothVendor`. Wer von KnuCompanion umsteigt, kann den alten Export deaktivieren.
4. Melde dich mit einem Charakter an und öffne **Azeroth Edge** über die Desktop-Verknüpfung. Mit `/aedge` prüfst du den Empfang im Spiel. Mit `/aedge send` forderst du frische Daten an.
5. Für einen eigenen iCUE-Startknopf wählst du als Programm `%LOCALAPPDATA%\Programs\AzerothEdge\AzerothStart.exe` aus.

Das Windows-Setup hat kein Herausgeberzertifikat. Windows kann deshalb einen unbekannten Herausgeber anzeigen. Die Datei `SHA256SUMS.txt` im jeweiligen Release enthält die Prüfsummen.

## Neun Ansichten

| Reiter | Was du dort siehst |
| --- | --- |
| **Farm** | Automatische Farmrunden, besiegte Gegner, letzte Beute, Goldsaldo und Ertrag pro Stunde. Nach 15 Minuten ohne Kill endet die automatische Runde. |
| **Charakter** | Klasse, angelegte Ausrüstung und Haltbarkeit. Ein Klick auf einen Gegenstand öffnet den passenden Eintrag bei Wowhead. |
| **Taschen** | Freie Plätze, Gegenstände und Stapelgrößen. |
| **Bank** | Zuletzt bekannte Bankbestände. Öffne die Bank einmal im Spiel, um die Daten einzulesen. |
| **Quests** | Aktive Aufgaben, Ziele und direkte Links zu Wowhead. |
| **Fortschritt** | Berufe und Fertigkeiten mit ihrem aktuellen Stand. |
| **Karte** | Gelände, eigene Position und unterstützte Dungeonpläne mit Bossen und Routen. |
| **Ziel** | Mögliche Beute des anvisierten Gegners und verfügbare Marktwerte. Die Abdeckung hängt von der Beutedatenbank ab. |
| **Instanz** | Dungeonkarte, persönliche Beute, Gruppenchat, Schlachtzugwarnungen, eingesammeltes Gold und bisherige Läufe. |

**Ein Beispiel für die Auswertung** – Du erbeutest einen Umhang, der beim Händler 1 Gold bringt und im Auktionshaus für 14 Gold angeboten wird. Der Marktpreis ist eine Schätzung. Wie viel Gold tatsächlich dazugekommen ist, siehst du am Goldsaldo. Die Marktdaten von Umbral Market beziehen sich auf **EU PvE, Allianz**. Einzelne Angebote können den Wert stark verzerren.

Über den **Pinsel** wechselst du zwischen Designs wie Frostblau, Smaragdwald und Glutkern. Der Charakter wechselt mit deiner Anmeldung im Spiel.

## Galerie

![Instanz mit Karte, Chat, Beute und Gold](Instanz.png)

<details>
<summary>Charakter, Taschen und Bank ansehen</summary>

![Ausrüstung des Beispielcharakters](Charakter.png)

![Taschenübersicht](Taschen.png)

![Bankbestände](Bank.png)

</details>

<details>
<summary>Quests und Fortschritt ansehen</summary>

![Questübersicht](Quests.png)

![Fortschritt und Berufe](Fortschritt.png)

</details>

<details>
<summary>Geländekarte und Gegnerbeute ansehen</summary>

![Kartenansicht](Karte.png)

![Aktuelles Ziel mit möglicher Beute](Ziel.png)

</details>

## Welche Add-ons brauche ich?

Für die Grundfunktionen reicht das mitgelieferte Add-on. KnuCompanion ist dafür nicht erforderlich. Je nach gewünschter Ansicht liefern weitere Add-ons zusätzliche Daten. Diese Erweiterungen installierst und aktualisierst du separat.

| Optionale Erweiterung | Wofür sie genutzt wird |
| --- | --- |
| ShortestPathForever | Zuordnung von Gebieten zur Geländekarte |
| DungeonNav | Eigene Position in unterstützten Instanzen |
| WhatItDrops | Beutetabellen für anvisierte Gegner. Aktiviere auch die passenden Datenmodule für EasternKingdoms, Kalimdor, Instances und Misc. |
| ForeverDungeonJournal | Bossbilder und Wappen |
| ForeverBestiaryPetHunter | Zuordnung von Kreaturenfamilien |
| Syndicator | Ergänzende Bankdaten |

Fehlt eine Position oder eine Beutetabelle, prüfe zuerst das passende Datenmodul. Manche Gebiete und Gegner sind nur teilweise erfasst.

## Datenempfang und Updates

- `/aedge normal` nutzt den regulären Empfang. `/aedge live` aktualisiert häufiger. Mit `/aedge minimal` reduziert das Add-on die zusätzlich geschriebenen Pufferzeilen.
- `/aedge turbo` nutzt für die Position im Freien eine optische Markierung im Spiel. Halte WoW im Vordergrund und öffne die Karte im Dashboard. Ist die Markierung nicht lesbar, greift der normale Empfang.
- Beim Start prüft Azeroth Edge GitHub auf neue Versionen. Schließe WoW und wähle **Pinsel → Update**, wenn eine neue Version verfügbar ist. Der Updater prüft die Signatur des Manifests und die Prüfsumme des Pakets.
- Die Versionsnummer des Add-ons kann von der des Dashboards abweichen. Ändert ein Spielpatch die WoW-Schnittstellen, kann eine neue Veröffentlichung nötig sein.

## Datenschutz und Feedback

Das Add-on schreibt Spieldaten einschließlich Gruppen- und Schlachtzugnachrichten lokal in `General.log`. Das Dashboard liest diese Daten auf deinem PC. Deine Spielprotokolle, Chatverläufe, Charaktere und Goldbestände werden bei der Updateprüfung nicht auf GitHub hochgeladen.

Für Preise und Updates stellt das Programm Verbindungen zu Umbral Market und GitHub her. Links zu Gegenständen und Quests öffnen externe Seiten. Bitte entferne Namen, Chatnachrichten und persönliche Pfade aus Fehlerberichten und Screenshots. Für einen [Fehlerbericht](https://github.com/RzumS1701/AzerothEdge/issues) helfen die beiden Versionsnummern, der betroffene Reiter und die Schritte zum Nachstellen.

## Wie das Projekt entstanden ist

Azeroth Edge ist ein privates Community-Projekt. Die Idee entstand beim Spielen auf einem zweiten Display. Das Projekt wurde per **Vibe Coding mit ChatGPT und Codex** entwickelt. Die Funktionen und das Design wurden im Spiel ausprobiert und anhand der Erfahrungen weiter angepasst.

Danke an KnuCompanion für die Vorarbeit beim Datenaustausch und an die Entwickler der unterstützten Add-ons. Lizenzhinweise zu übernommenen Komponenten liegen dem Paket bei. Azeroth Edge ist ein unabhängiges Fanprojekt ohne offizielle Verbindung zu Blizzard Entertainment oder Corsair.

<!-- azeroth-edge-release:start -->
## Aktuelle Version

[Dashboard v1.5.1 · Add-on 2.4.3](https://github.com/RzumS1701/AzerothEdge/releases/tag/v1.5.1)

### Fehlerbehebungen

- Umbral Market zeigt Stückpreise, regionale Verkaufspreise, Stapelwerte und Marktvergleiche mit Gold-, Silber- und Kupfermünzen an. Der Preisstand ist dezenter und zeigt bei heutigen Daten die Uhrzeit mit dem Hinweis „Heute“.
- Die Marktpreise im Tooltip verwenden dieselben Münzabstände und führenden Nullen wie Auctionator. Der Preisstand ist kompakter.
- In Scholomance bleibt der Positionspfeil an Raumübergängen sichtbar. Die automatische Etagenwahl berücksichtigt überlappende Räume, Treppen und die Höhe.

### Verbesserungen

- Der Updater installiert kompatible Add-on-Updates bei laufendem WoW. Danach genügt /reload im Spiel. Bei geänderten Ladeinformationen oder einer neuen Interface-Version wartet er weiterhin auf das Spielende.
- Umbral Market zeigt ab 30 % unter dem regionalen Durchschnitt einen grünen Hinweis. Der Preisstand zeigt das Alter der Daten, die Überschrift ist kräftiger und die Region dezenter.

### Installation

Für die Erstinstallation AzerothEdge-Setup.exe verwenden. Bestehende Installationen über Einstellungen → Updates aktualisieren. WoW für das Add-on-Update schließen.

Für Preise im Spiel zuerst das Dashboard starten und die Marktdaten laden lassen. Nach der ersten Einrichtung WoW neu starten. Später übernimmt /reload die neuen Preise.

Data by [Umbral Market](https://umbralmarket.com/forever)
<!-- azeroth-edge-release:end -->
