# ESPuino-Zephyr

Eigene Firmware für die ESPuino-Musikbox-Hardware: Kinder legen eine **Karte** auf, die Box spielt den zugeordneten **Inhalt** von SD-Karte oder Spotify.

## Language

### Karten und Inhalte

**Karte**:
Ein RFID-Tag, identifiziert über seine UID, das einem **Inhalt** zugeordnet sein kann.
_Avoid_: Tag, Chip, Figur

**Inhalt**:
Das, was eine **Karte** abspielt: eine MP3-Datei oder ein Ordner auf der SD-Karte, oder eine **Spotify-Quelle**.
_Avoid_: Medium, Track (wenn das Ganze gemeint ist)

**Spotify-Quelle**:
Eine Spotify-Playlist, ein Album oder ein Track, auf das ein **Inhalt** verweist.
_Avoid_: Spotify-Link, URI (im fachlichen Sprachgebrauch)

**Zuordnung**:
Die Verknüpfung genau einer **Karte** mit genau einem **Inhalt**. Es gibt keine Wiedergabemodi: jeder **Inhalt** läuft der Reihe nach und wird an seiner **Wiedergabe-Position** fortgesetzt.
_Avoid_: Binding, Mapping

### Wiedergabe

**Wiedergabe-Position**:
Die Stelle (Datei bzw. Track und Position darin), an der der **Inhalt** einer **Karte** beim nächsten Auflegen fortgesetzt wird; sie gehört zur **Zuordnung**, nicht zum **Inhalt**, verfällt, wenn sich die **Zuordnung** ändert, und springt am Ende des **Inhalts** auf den Anfang zurück.
_Avoid_: Hörbuch-Position, Lesezeichen, Fortschritt, Wiedergabemodus, Hörbuch-Modus

**Entfernen-Verhalten**:
Einstellung, ob die Wiedergabe beim Abnehmen der **Karte** pausiert (Standard) oder weiterläuft, bis eine andere **Karte** aufgelegt oder gestoppt wird.
_Avoid_: Tonie-Modus

### Box

**Spotify-Verbindung**:
Die eingerichtete Erlaubnis der Box, im Spotify-Account des Besitzers **Inhalte** selbst zu starten; sie besteht, bis sie entzogen wird oder ungültig wird. Ohne sie ist die Box nur ein Spotify-Connect-Lautsprecher, und **Spotify-Quellen** lassen sich keiner **Karte** zuordnen.
_Avoid_: Token, OAuth, Web-API-Zugang

**Einrichtungsmodus**:
Zustand, in dem die Box ein eigenes WLAN aufspannt, damit die Weboberfläche ohne Heim-WLAN erreichbar ist; aktiv, solange noch kein WLAN eingerichtet ist oder wenn er bewusst gestartet wird.
_Avoid_: AP-Modus, Hotspot, Access Point

**Einrichtungstaste**:
Innenliegende, von außen nicht erreichbare Taste, die den **Einrichtungsmodus** startet und beendet; sie löst keinen Werksreset aus.
_Avoid_: AP-Taste, Reset-Taste
