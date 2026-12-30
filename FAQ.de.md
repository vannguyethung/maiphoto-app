# Häufige Fragen

[English](FAQ.md) · [Zurück zu MaiPhoto](README.de.md) · [Video-Anleitungen (Englisch)](TUTORIALS.md)

## Installation

### macOS öffnet MaiPhoto nicht. Ist die App kaputt?

Nein. MaiPhoto ist nicht bei Apple angemeldet, deshalb blockiert macOS die App beim ersten Mal. [So erlaubst du sie](README.de.md#beim-ersten-öffnen-freigeben).

### Läuft MaiPhoto auf einem Intel-Mac oder unter Windows?

Nein. MaiPhoto braucht einen Mac mit Apple-Chip (M1 oder neuer) und macOS 14 oder neuer.

## Allgemein

### Was passiert, wenn MaiPhoto unerwartet beendet wird?

Deine Entscheidungen sind noch da, MaiPhoto speichert jede sofort. Verloren geht höchstens, was du in dem Moment gerade noch gezogen hast, zum Beispiel ein Regler. Auf dem iPhone bleiben Entscheidungen gespeichert, bis der Mac sie übernommen hat.

### Verändert MaiPhoto meine Originale?

Nein. Deine Entscheidungen speichert MaiPhoto in einer eigenen Datei auf diesem Mac. Für Lightroom schreibt es Sterne, Farben, Stichwörter und Regler in kleine XMP-Dateien neben den RAWs. Originale bewegt MaiPhoto nur, wenn du sie selbst löschst oder „Speicher freigeben“ bestätigst, und dann immer in den Papierkorb.

### Wie aktualisiere ich MaiPhoto?

Gibt es eine neue Version, steht sie auf der Startseite. „Installieren“ lädt sie, tauscht die App aus und startet neu. Deine Shootings, Entscheidungen und Einstellungen bleiben. Danach kann macOS noch einmal fragen, ob MaiPhoto auf deine Ordner zugreifen darf.

### Wie lösche ich ein Foto oder Video?

Wähl es aus und drück ⌘⌫, oder klick unten auf den Papierkorb. RAW, JPEG und XMP-Datei gehen zusammen in den Papierkorb deines Macs. MaiPhoto fragt beim ersten Mal, danach erst wieder, wenn du das Shooting neu öffnest. ⌘Z holt die Dateien zurück, später geht das über „Ablage“ > „Zurücklegen …“, solange der Papierkorb nicht geleert ist.

### Werden verworfene Fotos gelöscht?

Nicht von selbst. „Verworfen“ ist nur eine Markierung, und ⌘Z nimmt sie zurück. Erst „Speicher freigeben“ legt verworfene RAWs in den Papierkorb, und nur, wenn du es bestätigst.

### Gehen meine Fotos ins Internet?

Nein. Auch Gesichter vergleicht MaiPhoto nur auf diesem Mac. Von selbst geht nur die Frage nach einer neuen Version ins Internet, und die kannst du in den Einstellungen abschalten. Alles andere startest du selbst: das Installieren einer neuen Version, eine Rückmeldung oder das Öffnen der Projektseite.

### Ich habe den Ordner verschoben. Was jetzt?

Öffne das Shooting und wähle „Ablage“ > „Ordner dieses Shootings ändern …“. Liegen die Fotos auf einem Laufwerk, schließ es zuerst an.

### Wie ordne ich meine Shootings?

Zieh sie links in die Reihenfolge, die du willst. Eine Überschrift wie „Hochzeit“ legst du mit dem Plus neben „Shootings“ an und ziehst die Shootings darunter. Löschst du eine Überschrift, bleiben ihre Shootings erhalten.

### Wie entferne ich ein Shooting aus MaiPhoto?

Klick links mit der rechten Maustaste auf das Shooting und wähl „Shooting aus MaiPhoto entfernen …“. Fotos und Videos bleiben, wo sie sind, ebenso XMP-Dateien und gespeicherte Kopien. MaiPhoto vergisst nur deine Entscheidungen, Bearbeitungen, Gesichter, iPhone-Freigaben und Vorschaubilder dazu. Das lässt sich nicht zurücknehmen. Was über „Speicher freigeben“ im Papierkorb liegt, kannst du weiter zurücklegen.

### Kann MaiPhoto die Karte auf zwei Laufwerke sichern?

Ja. Hak beim Einlesen „Zusätzlich auf ein zweites Laufwerk sichern“ an und wähl den Ordner. MaiPhoto vergleicht jede Kopie auf beiden Laufwerken mit der Karte.

### Wie lange dauert die Bewertung bei großen Shootings?

Gemessen auf einem MacBook mit M2 Pro: 2.153 Aufnahmen mit RAW und JPEG waren in rund viereinhalb Minuten bewertet, bei etwa 1,3 GB Arbeitsspeicher. Das läuft im Hintergrund, aussortieren kannst du sofort. Auf anderen Macs oder langsamen Laufwerken dauert es länger.

## Fotos aussortieren

### Warum sehe ich RAW und JPEG nur als ein Foto?

Sie gehören zur selben Aufnahme, deshalb entscheidest du nur einmal. Ist ein Paar falsch verbunden, trennst du es unter „Darstellung > Zuordnung“.

### Warum fehlt eine doppelte Datei wie „IMG_1 2.CR3“?

Sie ist eine genaue Kopie des Originals, deshalb blendet MaiPhoto sie aus. Gelöscht wird sie nicht. Sichtbar bleibt sie, wenn du schon über sie entschieden hast oder ihre XMP-Datei von der des Originals abweicht. „Speicher freigeben“ lässt ausgeblendete Kopien liegen.

### Warum steht bei einem Foto kein Fokus?

Bei dunklen Bildern ohne Gesicht oder mit sehr kleinen Gesichtern wäre die Angabe geraten. Dann lässt MaiPhoto sie weg.

### Erkennt MaiPhoto verwackelte Fotos?

Deutlich verwackelte ja. Sie stehen dann auf „Prüfen“ und werden nicht vorgeschlagen. Ganz leichtes Verwackeln kann noch als scharf gelten. Schau dir wichtige Fotos deshalb bei 100 % an.

### Ein Foto oder Video steht auf der Seite. Kann ich es drehen?

Ja, im Menü „Transformieren“ unter dem Bild oder mit den Tasten Komma (links) und Punkt (rechts), wenn du sie nicht geändert hast. Im Raster dreht das alle ausgewählten auf einmal. Das Original bleibt, wie es ist. Kopien und ausgegebene Videos sind gedreht. RAWs geben die Drehung beim ersten Import an Lightroom weiter, wenn neben ihnen noch keine Bearbeitung liegt. JPEGs und DNGs drehst du dort selbst, Clips in DaVinci Resolve ebenso.

### Kann ich Fotos zuschneiden?

Ja. Öffne das Foto groß und wähl „Transformieren“ > „Zuschneiden“, ab Werk Taste X. Zieh an den Ecken oder Seiten, verschieb den Rahmen oder nimm ein festes Format. Mit gedrückter Umschalttaste bleibt das Verhältnis gleich. Das Original bleibt ganz: Der Ausschnitt gilt für den JPEG-Export, geht an Lightroom mit und ist auch am iPhone zu sehen.

### Was sind Kapitel, und muss ich sie selbst anlegen?

Ein Kapitel ist ein Teil des Tages, etwa Trauung oder Feier. Klick über den Fotos auf das Buch und dann auf „Vorschlagen“. MaiPhoto teilt das Shooting dort, wo lange nicht fotografiert wurde oder die Bilder sich deutlich ändern. Was darauf zu sehen ist, erkennt es nicht, deshalb gibst du den Kapiteln selbst Namen. Grenzen kannst du verschieben und eigene Kapitel anlegen. Kapitel helfen beim Filtern, beim Vorschlagen einer Auswahl und beim Lückencheck. Ohne sie geht alles andere genauso.

### Kann MaiPhoto mir eine fertige Auswahl vorschlagen, zum Beispiel 40 Fotos fürs Album?

Ja. Sobald alle Fotos bewertet sind, klick in der Ansicht „Fotos“ auf „Auswahl vorschlagen“. Wähle Knapp, Mittel, Großzügig oder „Eigene Anzahl“ und gib die Zahl ein. Schon behaltene Fotos zählen mit. MaiPhoto verteilt die Auswahl auf deine Kapitel und zeigt darunter die nächstbesten Fotos. Ein Klick nimmt ein Foto heraus oder dazu. Behalten wird erst, wenn du es bestätigst. Die Auswahl richtet sich nach Schärfe, Augen und Aufnahmequalität, hält sich bei fast gleichen Bildern zurück und nutzt, was an fertig sortierten Shootings gelernt wurde. Welcher Moment dir wichtig ist, kann MaiPhoto nicht wissen.

### Auf welchem Gruppenfoto haben alle die Augen offen?

Öffne ein Foto der Serie groß und klick rechts unter „Gesichter“ auf „Gesichter vergleichen“. Jede Spalte ist ein Foto, jede Zeile eine Person. Rot heißt Augen zu, orange vielleicht zu. Darüber steht, wie viele die Augen offen haben, und du kannst gleich behalten oder verwerfen. Oben wechselst du zwischen den Gesichtern und den ganzen Bildern. Sehr kleine oder weggedrehte Gesichter kann MaiPhoto nicht beurteilen.

### Kann MaiPhoto lernen, welche Fotos mir gefallen?

Ja, wenn du es willst. Hak in den Einstellungen unter „Geschmack“ mindestens drei Shootings an, die du fertig sortiert hast. MaiPhoto prüft dann, ob es deine Auswahl damit besser trifft. Nur dann richtet sich „Auswahl vorschlagen“ danach. Es lernt aus Merkmalen wie Schärfe, Licht, Augen und Zahl der Personen. Warum dir ein Moment wichtig ist, erkennt es nicht. Alles bleibt auf deinem Mac.

### Wie kommt die gesparte Zeit in der Statistik zustande?

MaiPhoto zählt die gesichteten Fotos, nimmt sie mal den Sekunden, die du je Foto ohne die App ansetzt, und zieht deine echte Zeit ab. Voreingestellt sind 4 Sekunden. Genauer wird es, wenn du einmal stoppst, wie lange du für 50 Fotos von Hand brauchst, und den Schnitt einträgst. Pausen über zwei Minuten zählen nicht, ebenso mehr als 12 Fotos, die du mit einem Klick entscheidest.

### Die Bilder zweier Kameras stehen in falscher Reihenfolge.

Dann ging eine Kamerauhr falsch. Öffne „Aufnahme“ > „Kamerauhren abgleichen …“. Wähle links die Kamera, deren Uhr stimmt, und rechts die andere. Such auf beiden Seiten denselben Moment und klick auf „Übernehmen“.

### Wie finde ich alle Fotos einer Person?

In der Ansicht „Personen“ die Suche starten, eine Person anklicken und „Fotos zeigen“ wählen. Taucht jemand doppelt auf, beide mit ⌘-Klick markieren und zusammenlegen.

### Warum gibt es bei manchen Fotos keine Regler?

Die Regler wirken nur auf RAWs. Bei reinen JPEGs und bei DNG gibt es sie nicht.

### Wie kommen meine Fotos nach Apple Fotos?

Klick auf „Ausgeben“, wähl „JPEG-Kopien“ und speichere sie. Klick danach auf „Im Finder zeigen“ und zieh die Fotos oder den Ordner auf das Symbol von „Fotos“ im Dock.

### Sind meine Regler auch in den JPEG-Kopien?

Ja, wenn das RAW noch da ist. MaiPhoto erzeugt diese Kopien dann aus dem RAW, deshalb kann der Look der Kamera fehlen. Beim Ausgeben kannst du das abschalten. Ein Lightroom-Preset kommt nicht mit, das rechnet erst Lightroom.

## Presets aus Lightroom

### Kann ich meine Lightroom-Presets schon in MaiPhoto sehen?

Ja, die Presets, die du in Lightroom Classic als Favorit markiert hast. Öffne ein Foto groß, klick auf „Regler“ und dann oben auf „Presets“. Jedes Preset siehst du dort direkt an deinem Foto, bei RAWs und bei JPEGs. Ein Klick wendet es an, ⌘Z nimmt es zurück. Deine Originale bleiben, wie sie sind.

### Wie richte ich die Presets ein?

Markiere deine Presets in Lightroom als Favorit. Klick dann in MaiPhoto unter „Regler“ > „Presets“ auf „Einrichten“. Beim allerersten Mal legst du in Lightroom noch einen leeren Katalog an, MaiPhoto zeigt dir die drei Schritte und erkennt ihn von selbst. Danach rechnet Lightroom ein paar Beispiele, etwa eine halbe Minute je Preset. Du kannst solange weiterarbeiten, nur Lightroom muss offen bleiben. Ab dann brauchst du es für die Vorschau nicht mehr.

### Rührt das Einrichten meinen Lightroom-Katalog an?

Nein. MaiPhoto arbeitet mit Kopien weniger Fotos in einem eigenen kleinen Katalog. Der ist danach in Lightroom noch offen. MaiPhoto sagt es dir und bietet einen Knopf an, der deinen eigenen wieder öffnet.

### Ein Preset fehlt in der Liste oder ist grau.

MaiPhoto zeigt nur deine Favoriten. Klick in Lightroom im Entwickeln-Modul mit der rechten Maustaste auf das Preset und wähl „Zu Favoriten hinzufügen“. Zurück in MaiPhoto erscheint „Einrichten“ für das neue Preset. Dasselbe passiert, wenn du ein Preset in Lightroom änderst. Ist eins bei RAWs grau, fehlt auf diesem Mac das Profil dazu. Bei JPEGs kannst du es trotzdem nehmen.

### Wie wende ich ein Preset auf viele Fotos an?

Wähl es bei einem Foto aus und klick darunter auf „Preset übertragen auf“. Du kannst deine Auswahl, das Kapitel oder alle nicht verworfenen Fotos nehmen. ⌘Z macht alles auf einmal rückgängig. Hast du RAW und JPEG, bestimmst du oben in der Spalte, für welches von beiden das Preset gilt.

### Sieht das Foto in Lightroom genauso aus wie die Vorschau?

Fast. MaiPhoto lernt die Farben aus Beispielen, Lightroom rechnet das endgültige Bild mit deinem echten Preset. Am ehesten siehst du Unterschiede bei kräftigem Pink und sehr hellem Himmel. Körnung und Masken zeigt die Vorschau nicht. Enthält ein Preset KI-Masken, bietet Lightroom an, sie zu aktualisieren.

### Mein Preset kommt in Lightroom nicht an.

Bei JPEGs muss der Weg „Automatisch“ gewählt sein. So ist es ab Werk, und du findest ihn beim Ausgeben unter „Weitere Optionen“. RAWs bringen ihr Preset auf beiden Wegen mit. Fotos, die schon bearbeitet sind, behalten ihre Bearbeitung, damit nichts von dir verloren geht. Steht ein Foto schon im Katalog, importiert Lightroom es nicht noch einmal, dann wähl das Preset dort direkt.

## Videos

### Warum schlägt MaiPhoto bei einem Clip nichts vor?

Sehr kurze Clips bekommen keinen Vorschlag, ebenso Clips, die fast ganz brauchbar sind oder keine ruhige, scharfe Stelle haben. Vielleicht läuft auch die Auswertung noch.

### Wie schneide ich eine Stelle aus?

Öffne den Clip groß und zieh die Griffe am Anfang und Ende der Leiste. Oder drück beim Abspielen die Tasten für Anfang und Ende, ab Werk I und O. Behalte den Clip danach, sonst fehlt er beim Ausgeben. Das Original bleibt ganz.

### Kann ich ein Bild aus einem Video als Foto sichern?

Ja. Öffne den Clip groß, halte an der Stelle an und klick auf „Standbild“ oder drück die Taste dafür, ab Werk P. Beim ersten Mal fragt MaiPhoto nach dem Ordner. Das Foto hat die volle Auflösung des Clips, trägt die Aufnahmezeit und zeigt auch Drehung und LUT, wenn du sie siehst. Mehr Details als im Video gibt es nicht: Aus 4K werden etwa 8 Megapixel.

### Meine Clips sehen grau und flau aus.

Das ist Log-Material. Klick unter dem Clip auf „LUT“ und füge die LUT deiner Kamera hinzu. Das ändert nur die Ansicht, nicht den Clip.

### Was zählt bei der Videolänge mit?

Nur behaltene Clips: ihre Ausschnitte oder, wenn es keine gibt, der ganze Clip.

## iPhone

### Brauche ich eine App auf dem iPhone?

Nein. Am Mac „iPhone“ klicken, die Aufnahmen freigeben, den Code mit der iPhone-Kamera scannen und das Passwort eingeben, das am Mac steht.

### Kann ich auf dem iPhone auch begradigen und drehen?

Ja. Ist ein Foto schief, steht oben rechts „Auto“ mit dem Winkel: Ein Tipp richtet es gerade. Selbst einstellen geht mit dem Symbol mit den zwei Winkeln darüber. Schieb den Regler, bis es gerade steht, oder dreh das Bild in Vierteln, und tipp auf „Fertig“. Am Mac kommt es genauso an. Videos lassen sich nur drehen. Bei Freigaben aus einer älteren Fassung fehlt das Symbol, dann gib die Aufnahmen neu frei.

### Wie sehe ich das Foto auf dem iPhone größer?

Der Knopf mit den vier Ecken im Foto blendet alles andere aus, gewischt wird wie sonst. Die Adressleiste gehört zum Browser. Sie verschwindet, wenn du dort „Teilen“ und „Zum Home-Bildschirm“ antippst und MaiPhoto über das neue Symbol öffnest. Das Passwort fragt es dort noch einmal.

### Wie sicher ist die Verbindung zum iPhone?

Hinein kommt nur, wer im selben Netz ist, den QR-Code hat und das Passwort vom Mac eingibt. Das Passwort läuft nach zehn Minuten ab, und nach mehreren falschen Eingaben ist eine Weile gesperrt. „iPhone trennen“ sperrt auch schon verbundene Geräte aus. Die Verbindung ist aber nicht verschlüsselt: Nutze sie im eigenen WLAN, nicht in einem fremden wie im Café oder Hotel.

### Das iPhone lädt nicht.

Klick am Mac auf „iPhone“ und schau, ob die Freigabe eingeschaltet ist. Beide Geräte müssen im selben WLAN sein, und das Shooting muss am Mac offen bleiben. Hilft das nicht, erlaube in den Systemeinstellungen unter „Netzwerk“ > „Firewall“ eingehende Verbindungen für MaiPhoto.

## Lightroom und Speicherplatz

### Mit welchem Lightroom geht das?

Mit Lightroom Classic. Die Cloud-Fassung, die nur „Lightroom“ heißt, unterstützt MaiPhoto nicht.

### Wie kommen meine Fotos in Lightroom?

Klick auf „Ausgeben“, wähl „Lightroom“ und dann „An Lightroom senden“. Hast du Fotos behalten, nimmt MaiPhoto genau diese, dazu den Katalog, den du zuletzt benutzt hast. Beim ersten Mal richtet es in Lightroom eine kleine Erweiterung ein, dafür startet Lightroom einmal neu. Danach findest du die Fotos in Lightroom links unter „Sammlungen“.

### Meine Regler kommen in Lightroom nicht an.

Stell sie vor der ersten Übergabe ein und übergib das RAW mit, nicht nur das JPEG. Hat ein Foto schon eine Bearbeitung in seiner XMP-Datei, ändert MaiPhoto sie nicht. Bei Fotos, die schon im Katalog stehen, kommen die Regler nicht an. Lies dort keine Metadaten aus der Datei, das ersetzt deine Bearbeitung in Lightroom.

### In Lightroom erscheint kein Importfenster.

Ab Werk fügt Lightroom die Fotos ohne dieses Fenster hinzu. Hast du unter „Weitere Optionen“ das Importfenster gewählt, schließ in Lightroom andere offene Fenster und übergib noch einmal. Im Importfenster „Hinzufügen“ und dann „Importieren“ wählen.

### Wie schaffe ich Platz auf der Festplatte?

Klick links auf „Speicher freigeben“. Dort siehst du für jedes Shooting, wie viel möglich ist, und mit „Durchsehen“ jede einzelne Datei. MaiPhoto legt RAWs in den Papierkorb, die du verworfen hast oder von denen nur das JPEG bleiben soll. Soll von einem Foto nur das JPEG bleiben, behalte es und wähl dann „Aufnahme“ > „Nur JPEG behalten“. Frei wird der Platz erst, wenn du den Papierkorb leerst. Bis dahin holt „Zurücklegen“ alles zurück. Mehr Platz auf dem Mac schafft dort unten „Zwischenspeicher“: MaiPhoto erstellt diese Bilder bei Bedarf neu.
