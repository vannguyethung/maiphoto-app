# MaiPhoto

Mac-App zum schnellen Aussortieren von Fotos und Videos nach einem Shooting: Karte einlesen, behalten oder verwerfen, Auswahl an Lightroom oder DaVinci Resolve übergeben oder als JPEG ausgeben. Alles läuft auf dem eigenen Mac, ohne Konto und ohne Cloud.

*MaiPhoto is a native macOS app for culling photos and videos. The interface is in German only.*

<p align="center">
  <a href="https://github.com/vannguyethung/maiphoto-app/blob/main/maiphoto.mp4"><img src="maiphoto-video.jpg" width="270" alt="Video zu MaiPhoto ansehen"></a><br>
  <a href="https://github.com/vannguyethung/maiphoto-app/blob/main/maiphoto.mp4">Video ansehen (48 Sekunden, mit Musik)</a>
</p>

## Was die App kann

- **Einlesen:** kopiert von der Speicherkarte und vergleicht jede Kopie per Prüfsumme. Auf der Karte wird nichts gelöscht.
- **RAW und JPEG gehören zusammen:** Eine Aufnahme ist eine Kachel und eine Entscheidung, auch wenn die Dateien in getrennten Ordnern liegen.
- **Sichten mit der Tastatur:** behalten, verwerfen, Sterne, Farben. Alle Tasten lassen sich ändern, ⌘Z nimmt jede Entscheidung zurück.
- **Vorschläge:** geschlossene Augen, Unschärfe, schiefer Horizont, das beste Bild einer Serie. Entscheiden tust immer du.
- **Personen und Kapitel:** erkennt Personen wieder, teilt den Tag in Kapitel und zeigt, wo in der Auswahl etwas fehlt.
- **Regler:** Weißabgleich, Belichtung, Kontrast, Lichter, Tiefen, Weiß und Schwarz für RAW-Fotos, mit Übergabe an Lightroom Classic.
- **Auf dem iPhone wischen:** Auswahl im eigenen WLAN über den Browser, ohne App.
- **Ausgeben:** Lightroom Classic (XMP), DaVinci Resolve (OTIO), Videoschnitte, JPEG-Kopien mit Vorlagen, Logo und Copyright.

Originale bleiben unverändert. Einzige Ausnahme ist „Speicher freigeben“: Das legt auf deinen Befehl nicht gebrauchte RAWs in den Papierkorb.

## Voraussetzungen

- Mac mit Apple-Chip (M1 oder neuer)
- macOS 14 oder neuer
- rund 300 MB Platz

Formate: RAF, CR2, CR3, NEF, ARW, ORF, RW2, DNG, JPEG, HEIF, TIFF, MOV und MP4. Am gründlichsten getestet ist die Fujifilm X100VI.

## Installieren

Die erste Version ist in Vorbereitung und erscheint unter [Releases](https://github.com/vannguyethung/maiphoto-app/releases). Dort steht dann auch, was sich je Version geändert hat.

1. `MaiPhoto-…-mac.zip` laden und doppelklicken.
2. `MaiPhoto.app` in den Ordner „Programme“ ziehen.
3. Öffnen und einmal freigeben, siehe unten.
4. Beim ersten Zugriff auf Ordner oder externe Laufwerke fragt macOS um Erlaubnis.

### Beim ersten Öffnen freigeben

MaiPhoto ist nicht bei Apple registriert und wurde nicht von Apple geprüft. macOS blockiert die App deshalb zuerst. So gibst du sie frei:

1. MaiPhoto doppelklicken und die Warnung mit „Fertig“ schließen. Nicht in den Papierkorb legen.
2. „Systemeinstellungen“ > „Datenschutz & Sicherheit“ öffnen und nach unten zu „Sicherheit“ scrollen.
3. Auf „Dennoch öffnen“ klicken und bestätigen, je nach macOS mit deinem Passwort. Die Taste ist etwa eine Stunde lang zu sehen.

Danach startet MaiPhoto normal per Doppelklick. Gib nur eine App frei, die du von dieser Seite geladen hast: [Releases](https://github.com/vannguyethung/maiphoto-app/releases). Mehr dazu [bei Apple](https://support.apple.com/de-de/102445).

### Download prüfen

Wer möchte, legt die Datei `.sha256` neben das ZIP und vergleicht:

```bash
shasum -a 256 -c MaiPhoto-*-mac.zip.sha256
```

## Updates

MaiPhoto fragt beim Start und danach einmal am Tag bei GitHub, ob es eine neue Version gibt, und zeigt sie auf der Startseite an. „Was ist neu“ listet die Änderungen seit deiner Version, „Herunterladen“ öffnet den Download im Browser. Danach MaiPhoto beenden und die alte App im Ordner „Programme“ ersetzen. Shootings, Entscheidungen und Einstellungen bleiben erhalten. Nach einem Update fragt macOS wahrscheinlich noch einmal nach der Freigabe und nach dem Zugriff auf Ordner.

Von Hand: „MaiPhoto“ > „Nach Updates suchen …“. Abschalten: in den Einstellungen.

## Datenschutz

- Fotos, Videos, Entscheidungen und erkannte Gesichter bleiben auf dem Mac. Es gibt keine Nutzungsstatistik.
- Ins Internet geht nur die Suche nach Updates. GitHub sieht dabei wie bei jedem Seitenaufruf die IP-Adresse.
- Gesichter werden örtlich verglichen und in `~/Library/Application Support/MaiPhoto` gespeichert. Bei Aufträgen für Kunden bist du dafür verantwortlich, dass du das darfst.
- Die Freigabe fürs iPhone läuft nur, solange du sie nutzt, nimmt nur Verbindungen aus dem lokalen Netz an und braucht den Schlüssel aus dem QR-Code. Sie ist nicht verschlüsselt, nutze sie deshalb nur im eigenen WLAN.

## Fragen und Fehler

Gern als [Issue](https://github.com/vannguyethung/maiphoto-app/issues). Bitte keine privaten Fotos anhängen, Issues sind öffentlich.

## Lizenzen

Verwendete Bestandteile stehen in [LICENSES.md](LICENSES.md). MaiPhoto selbst ist nicht quelloffen, alle Rechte vorbehalten.

Lightroom ist eine Marke von Adobe, DaVinci Resolve von Blackmagic Design, Fujifilm von FUJIFILM. MaiPhoto gehört zu keinem dieser Unternehmen.
