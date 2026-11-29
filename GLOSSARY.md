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
Die Verknüpfung genau einer **Karte** mit genau einem **Inhalt** und einem **Wiedergabemodus**.
_Avoid_: Binding, Mapping

### Wiedergabe

**Wiedergabemodus**:
Legt fest, wie ein **Inhalt** abgespielt wird: _einzeln_, _Ordner der Reihe nach_ oder _Hörbuch_.
_Avoid_: Playmode, Abspielart

**Hörbuch**:
Ein **Wiedergabemodus**, der sich die Position merkt und beim nächsten Auflegen derselben **Karte** dort fortsetzt.
_Avoid_: Fortsetzen-Modus

**Hörbuch-Position**:
Die Stelle, an der ein **Hörbuch** fortgesetzt wird; sie gehört zur **Zuordnung**, nicht zum **Inhalt**, und verfällt, wenn sich die **Zuordnung** ändert.
_Avoid_: Lesezeichen, Fortschritt

**Entfernen-Verhalten**:
Einstellung, ob die Wiedergabe beim Abnehmen der **Karte** pausiert (Standard) oder weiterläuft, bis eine andere **Karte** aufgelegt oder gestoppt wird.
_Avoid_: Tonie-Modus

### Box

**Einrichtungsmodus**:
Zustand, in dem die Box ein eigenes WLAN aufspannt, damit die Weboberfläche ohne Heim-WLAN erreichbar ist; aktiv, solange noch kein WLAN eingerichtet ist oder wenn er bewusst gestartet wird.
_Avoid_: AP-Modus, Hotspot, Access Point

**Einrichtungstaste**:
Innenliegende, von außen nicht erreichbare Taste, die den **Einrichtungsmodus** startet und beendet; sie löst keinen Werksreset aus.
_Avoid_: AP-Taste, Reset-Taste
