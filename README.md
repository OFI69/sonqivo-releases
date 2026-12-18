# SONQIVO – Music Practice Studio

Das Übungsstudio für Musiker: Songs langsamer spielen **ohne Tonhöhenänderung**, Tonhöhe ändern, Passagen als A-B-Loop wiederholen, Marker setzen, Equalizer, Tempo-Trainer, Bibliothek mit Playlisten und Notizen – als eigenständiges Windows-Programm.

© 2026 Thorsten Opificius

## Download
Die aktuelle Version steht unter **[Releases](../../releases/latest)**.

- **`SONQIVO-Setup.exe`** – Installer (empfohlen): installiert ohne Administratorrechte, legt auf Wunsch ein Desktop-Symbol und einen Startmenü-Eintrag an und lässt sich über „Apps & Features“ deinstallieren.
- **`SONQIVO-portable.zip`** – ohne Installation: entpacken und `SONQIVO.exe` starten.

> Windows meldet beim ersten Start evtl. „Der Computer wurde durch Windows geschützt“ (SmartScreen), weil das Programm noch nicht signiert ist. Mit **Weitere Informationen → Trotzdem ausführen** startet es.

## Funktionen
| Funktion | Free | Pro |
| --- | :---: | :---: |
| Abspielen, Tempo (ohne Tonhöhe), Tonhöhe, A-B-Loops, Marker | ✔ | ✔ |
| Bibliothek, Playlisten, Notizen, Tags bearbeiten | bis 10 Songs | unbegrenzt |
| Spektrumanalyzer | ✔ | ✔ |
| Wellenform zoomen und navigieren, eigene Tastenkürzel | ✔ | ✔ |
| Playlist-Backup importieren (`.sonqpack`) | ✔ | ✔ |
| Playlist-Backup erstellen (Export) | – | ✔ |
| Metronom synchron zum Song, Taktraster, Einrasten von Loops/Markern | – | ✔ |
| Farbschemata: Dunkel, Dunkelgrau, Hell | ✔ | ✔ |
| Oberfläche in Deutsch oder Englisch (umschaltbar unter System → Einstellungen) | ✔ | ✔ |
| Equalizer (6 Bänder) | – | ✔ |
| BPM-Erkennung | – | ✔ |
| Tempo-Trainer (von xx % bis max. xx %, mit großer Tempoanzeige) | – | ✔ |
| Gespeicherte Loop-Regionen | – | ✔ |
| Anzählen vor dem Start oder vor jedem Loop-Durchlauf | – | ✔ |
| Getunte Songs als MP3 speichern | – | ✔ |
| Noten & PDF zum Song, mit virtuellen Notizzetteln | – | ✔ |
| Eigene Tempo-, Tonhöhen-, EQ- und Loop-Werte je Playlist | – | ✔ |

Pro wird mit einem persönlichen Lizenzschlüssel freigeschaltet (Reiter „Lizenz & Updates“). Ein Schlüssel gilt für alle Updates innerhalb einer Hauptversion (z. B. alle 1.x-Versionen).

## Playlist-Backup
In der Pro-Version: Rechtsklick auf eine Playlist → **Backup erstellen (Export) …** sichert die Playlist mit den Original-Audiodateien und den gespeicherten Einstellungen in einer `.sonqpack`-Datei (ZIP). Wählbar sind einzelne Songs und die Inhalte: Audiodateien, Tags, Notizen, Tunings, Marker, Loops, PDFs mit Notizzetteln. Das Importieren ist auch in Free möglich: **📦 Import** in der Seitenleiste oder per Drag & Drop der Datei ins Fenster. Songs, die schon in der Bibliothek sind, werden nicht doppelt angelegt; die Free-Grenze von 10 Songs wird beachtet.

> **Urheberrecht:** Das Backup ist für die Sicherung der eigenen Playlist gedacht. Die Weitergabe urheberrechtlich geschützten Materials (z. B. MP3-Dateien oder Noten) an andere ist verboten.

## Metronom und Taktraster (Pro)
Der Klick läuft synchron zu den Schlägen im Song und folgt dem Tempo-Regler. Tempo und Startpunkt bestimmt SONQIVO automatisch („Automatisch ausrichten“); von Hand lässt sich nachjustieren. Senkrechte Rasterlinien in der Wellenform zeigen die Schläge, Loops und Marker rasten auf Wunsch am Raster ein. Bei live gespielten Songs mit schwankendem Tempo kann ein festes Raster driften. Eine Feinkorrektur für die Geräte-Latenz steht unter System → Einstellungen.

## Wellenform und Tastenkürzel
`+` / `−` zoomen, `0` zeigt den ganzen Song, `Z` zoomt auf den Loop, Strg + Pfeil schiebt die Ansicht, Umschalt + Pfeil springt 1 Sekunde, Bild auf / Bild ab springt von Marker zu Marker. Alle Tasten lassen sich unter System → Einstellungen → „Tastenkürzel …“ ändern. Fußschalter, die sich wie eine Tastatur verhalten, können so belegt werden.

## Anzählen (Pro)
Im Reiter „Loops“ zählt SONQIVO 1 oder 2 Takte an, beim Start oder vor jedem Loop-Durchlauf. Dafür muss das Tempo (BPM) des Songs bekannt sein.

## Noten & PDF (Pro)
Zu jedem Song lassen sich eine oder mehrere PDFs anhängen (Knopf „PDF“ bei den Notizen). Sie erscheinen untereinander in einem eigenen Fenster. Virtuelle Notizzettel können auf die Seiten geklebt, verschoben, eingefärbt und zugeklappt werden; die PDF selbst bleibt unverändert.

## Eigene Werte je Playlist (Pro)
Playlist auswählen und links darunter den Haken „Eigene Werte der Playlist“ setzen: Tempo, Tonhöhe, Equalizer und der aktive Loop werden dann für jeden Song nur in dieser Playlist gespeichert. Marker, gespeicherte Loop-Regionen und Taktraster gelten weiter für den Song.

## Symbole in der Songliste
📝 Notiz · 📄 PDF angehängt · 🔧 Werte verändert · 🔧★ eigene Werte der Playlist. Beim Zeigen auf den Titel erscheinen die Details.

## System-Menü
Über **⚙ System** in der Kopfzeile erreichst du die Einstellungen (Farbschema, Metronom-Feinkorrektur), „Was ist neu“, Kontakt und „Fehler melden“.

## Daten
Importierte Songs, Notizen und Einstellungen liegen unter `%APPDATA%\SONQIVO`. Die Originaldateien bleiben unverändert.

## Updates
SONQIVO prüft beim Start (abschaltbar) auf neue Versionen über die Releases dieser Seite. Dabei wird nur die kleine Datei `version.json` abgerufen; der Server sieht dabei technisch bedingt die IP-Adresse.

## Änderungen
Siehe [CHANGELOG.md](CHANGELOG.md).
