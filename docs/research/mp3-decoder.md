# MP3-Decoder für Zephyr auf ESP32-WROVER-E

Recherche zu Ticket [#5](https://github.com/stefan-sbg/ESPuino-Zephyr/issues/5) (Karte: [#2](https://github.com/stefan-sbg/ESPuino-Zephyr/issues/2)).
Stand: 2026-11-29. Geprüfte Quellstände: minimp3 `48e3a08`, dr_libs `dfbebc3`, micro-mp3 `07c18fa`, ESP32-audioI2S `79bc6da`, Zephyr `main` `add26c0` (v4.5.99).

## Frage

Welcher MP3-Decoder eignet sich für lokale MP3s von SD (FATFS) unter Zephyr auf dem ESP32-WROVER-E (klassischer ESP32, 240 MHz, Dual-Core Xtensa LX6, FPU nur Single Precision, 4 MB PSRAM), Ausgabe 16-bit PCM über I2S an MAX98357A? Die Firmware ist GPL-3.0, zspot (Tremor/Vorbis) läuft auf demselben Chip und braucht ca. 300 KB Heap. Gefordert: Seek (Hörbuch-Fortsetzen), ID3 überspringen, VBR robust.

## Kurzfassung / Empfehlung

**microMP3 (esphome-libs/micro-mp3) als eigenes Zephyr-Modul.** Es ist Apache-2.0 und damit GPL-3.0-kompatibel. Es ist ein reiner Fixed-Point-Decoder (OpenCore/PacketVideo). Für genau diesen Chip gibt es veröffentlichte Messwerte: 128 kbps in Echtzeit bei 31,5 % eines Kerns, 320 kbps bei 35,7 %, und das mit dem Decoder-Zustand im PSRAM. Der Zustand braucht ca. 21–28 KB. ID3v2/ID3v1/APE-Skip und Xing/LAME-Behandlung sind schon eingebaut, und das Projekt wird aktiv gepflegt (Releases 2026, Tests, Fuzzing, ISO-Konformanztest). Seek gibt es nicht als API. Wir bauen ihn in der eigenen Abspielschicht: Byte-Offset speichern, Frame-Resync, `reset()`, erste Frames verwerfen. Für Zeit-Seek kommt die Xing-TOC dazu, die wir selbst parsen. Das ist ohnehin der robusteste Weg für lange Hörbücher.

**Fallback:** minimp3 (CC0) bzw. dr_mp3 (Public Domain/MIT-0). Beide sind GPL-kompatibel, rechnen aber in Float. Auf dem ESP32 gibt es keine eigenen Messwerte, und ein Autor berichtet von zu wenig Leistung. **Ausgeschlossen:** libhelix-mp3 und alles, was davon abstammt, auch der MP3-Decoder in ESP32-audioI2S, den ESPuino nutzt. Grund ist die Lizenz RPSL, laut FSF GPL-inkompatibel. Ebenfalls ausgeschlossen ist Espressifs `esp_audio_codec`: Binär-Blob, Lizenz nur für Espressif-Produkte.

## Vergleich

| Kriterium | **microMP3** (OpenCore) | **minimp3** | **dr_mp3** | **libhelix-mp3** (+ Ableger) | **libmad** | **esp_audio_codec** |
|---|---|---|---|---|---|---|
| Lizenz | Apache-2.0 [1] | CC0-1.0 [5] | Public Domain / MIT-0 [8] | RPSL/RCSL [10] | GPL-2.0-or-later [14] | Espressif Modified MIT, nur ESP-Produkte, Binärbibliothek [16] |
| GPL-3.0-kompatibel | **ja** (FSF [17]) | **ja** (FSF [17]) | **ja** | **nein** (FSF [17]) | **ja** (v2-or-later) | **nein** (Zusatzbeschränkung, kein Quellcode) |
| Arithmetik | Fixed-Point [1] | Float (FPU, Single) [5] | Float (Basis minimp3) [8] | Fixed-Point [10] | Fixed-Point [14] | – |
| Decoder-RAM | ~21,3 KB Zustand + 1,5 KB Eingabepuffer; PCM 4,5 KB vom Aufrufer [1] | 6,7 KB `mp3dec_t` + **16,3 KB `scratch` auf dem Stack** (gemessen, s. u.) [5][6] | `drmp3` enthält `mp3dec` + 9 KB PCM-Puffer + Eingabepuffer (Default 64 KB, einstellbar) [8] | ~23,8 KB Zustand (gemessen, s. u.) | ~24 KB dauerhaft + 10 KB temporär (ESP8266-Port) [14] | 28 KB (ESP32-S3) [16] |
| PSRAM-fähig | ja, eingebaut (prefer/only/internal) [1] | ja, wenn `scratch` umgelagert wird [6] | ja, Allocation-Callbacks [8] | ja (malloc) | ja (malloc) | – |
| CPU ESP32 @240 MHz | **Messwert:** 128 kbps RTF 0,315, 320 kbps RTF 0,357 (Zustand im PSRAM) [2] | kein verlässlicher Messwert; „zu langsam ≥ 32 kHz“ (2022) [7] | wie minimp3 | kein veröffentlichter Messwert gefunden | ESP8266 @160 MHz schafft 128 kbps/44,1 kHz [15] | nur ESP32-S3: 8,17 % [16] |
| Seek | keine API; Resync + `reset()` in der App [1] | `mp3dec_ex_seek`: Byte-Seek oder samplegenau über Index aus **Vollscan** [5] | `drmp3_seek_to_pcm_frame`: Seek-Tabelle (Vollscan) oder Brute-Force ab Dateianfang [8] | App-seitig | App-seitig | – |
| ID3 / VBR-Header | ID3v2 (auch mitten im Stream), ID3v1, APE; Xing/Info/LAME inkl. gapless [1] | ID3v1/v2-Skip, VBR-Tag (in `minimp3_ex.h`) [5] | ID3v1/v2, APE, Xing/LAME/VBRI [8] | nicht eingebaut; ID3 kann falschen Sync auslösen [12] | nicht eingebaut | – |
| Sprache / Build | C++ (Wrapper + OpenCore-C++), CMake [1] | C, Single-Header [5] | C, Single-Header [8] | C (+ ASM) | C | Binär |
| Pflege | aktiv (v0.4.0 Juni 2026, CI, Fuzzing, ISO-Konformanz) [1][3] | wieder aktiv (Commits Nov. 2026) [4] | aktiv (Commits Nov. 2026) [9] | Fork chmorgan: letzter Commit Okt. 2023 [11] | Upstream 0.15.1b (2004) [14] | aktiv |

### Messwerte im Detail

**microMP3 auf ESP32 (240 MHz, Quad-PSRAM), 48 kHz Stereo, 30 s Clip, ein Task** [2]:

| Bitrate | Wall-Clock | RTF (Anteil eines Kerns) |
|---|---|---|
| 64 kbps | 8,2 s | 0,272 |
| 128 kbps | 9,4 s | 0,315 |
| 320 kbps | 10,7 s | 0,357 |

- Der Decoder-Zustand lag dabei komplett im PSRAM. Laut Autor ist der klassische ESP32 pro Stream etwa 4× langsamer als der S3, wegen Quad-PSRAM und weil Cache-Optimierungen fehlen [2].
- Gemessen wurde mit 48 kHz. 44,1 kHz bedeutet ca. 8 % weniger Frames pro Sekunde und damit eher weniger Last (eigene Rechnung).
- Wenn der Zustand im internen RAM liegt, sollte er laut Autor schneller sein („prefer internal RAM for better decode throughput“) [1].
- Footprint pro Stream: 28 172 Bytes (Zustand + Eingabepuffer + PCM-Puffer). Task-Stack ca. 5 KB [2].

**minimp3, eigene Messung (Host, `sizeof`, `MINIMP3_NO_SIMD`, `MINIMP3_ONLY_MP3`):** `mp3dec_t` = 6 668 Bytes, `mp3dec_scratch_t` = 16 256 Bytes. Der Scratch-Puffer ist eine lokale Variable in `mp3dec_decode_frame()` [5]. Chris Morgan ist genau daran unter Zephyr gescheitert: Selbst 10 KB Stack reichten nicht. Er hat `scratch` dann in `mp3dec_t` verlegt [6]. Im selben Zephyr-Projekt (STM32H7) dauerte ein Frame 51 ms, ungefähr ein Viertel der Echtzeit. Er führt das auf die Float-Implementierung zurück [6]. Ob die FPU dort aktiv war, geht aus dem Beitrag nicht hervor. Dass ein Float-Decoder auf dem LX6 zu langsam ist, ist damit nicht belegt, aber auch nicht widerlegt.

**Helix vs. minimp3 (FastLED, Host x86-64):** minimp3-float braucht 0,60× der Zyklen von Helix, minimp3-fixed (FastLED-Fork, nicht upstream) 1,59×. FastLED hat Helix ausdrücklich wegen RPSL/RCSL entfernt [13]. Ein Fixed-minimp3 auf ESP32-C6 @160 MHz lief mit 1,51× Echtzeit, belegte also etwa zwei Drittel eines Kerns [13].

**libhelix-mp3, eigene Messung (Host, `sizeof` der Zustandsstrukturen aus `coder.h`):** zusammen ca. 23,8 KB. Davon entfallen 8,7 KB auf `SubbandInfo` und 6,9 KB auf `IMDCTInfo`.

**Espressif esp_audio_codec:** MP3 44,1 kHz Stereo braucht 28 KB und 8,17 % CPU, gemessen nur auf ESP32-S3R8. Für alle Decoder werden ca. 20 KB Task-Stack empfohlen [16].

## Lizenz: Details

- **libhelix-mp3** steht unter RPSL 1.0, wahlweise RCSL [10]. Die FSF schreibt: „The RPSL is a free software license that is GPL-incompatible … it requires that derivative works be licensed under the terms of the RPSL“ [17]. Davon betroffen sind auch alle Ableger:
  - esp-libhelix-mp3 (die Komponente selbst ist Apache-2.0, eingebettet ist aber Helix) [12]
  - Lefucjusz/Helix-MP3-Decoder (der Wrapper ist GPL-3.0, der Kern bleibt Helix) [18]
  - das Zephyr-Modul 547895019/zephyr_libhelix-mp3 [19]
  - der MP3-Decoder in **ESP32-audioI2S**. Laut Dateikopf ist er ein Port von „libhelix_HMP3DECODER“, steht im Repository aber nur unter GPL-3.0 [20]. ESPuino pinnt ESP32-audioI2S v4.0.1 [21]. Diesen Code sollten wir **nicht** übernehmen, obwohl ESPuino-Code ansonsten übernommen werden darf.
- **Apache-2.0** ist laut FSF „compatible with version 3 of the GNU GPL“ [17]. Für microMP3 müssen wir LICENSE und NOTICE mitliefern [1].
- **CC0** ist laut FSF mit der GPL kompatibel. Die FSF weist aber darauf hin, dass CC0 ausdrücklich keine Patentlizenz gewährt [17]. Die MP3-Patente sind abgelaufen, daher ist das hier unkritisch.
- **esp_audio_codec**: „Redistribution … FOR USE WITH NON-ESPRESSIF PRODUCTS is strictly prohibited“. Ausgeliefert wird nur als Binärbibliothek (`lib/esp32` …) [16]. Beides ist eine weitere Beschränkung bzw. es fehlt der Quellcode, also nicht GPL-3.0-tauglich.

## Seek für den Hörbuch-Modus

Keiner der Kandidaten bietet einen Seek, der für lange VBR-Dateien von SD ohne Vollscan zugleich schnell und genau ist:

- **minimp3_ex** seekt samplegenau nur über einen Index, und der entsteht durch einen Scan der ganzen Datei. Mit `MP3D_DO_NOT_SCAN` ist die Dauer nur bekannt, wenn ein VBR-Tag vorhanden ist. Nach einem Seek werden 2 Frames vordekodiert und verworfen (`MINIMP3_PREDECODE_FRAMES`). Der Standard-IO-Puffer ist 128 KB groß (`MINIMP3_IO_SIZE`) [5].
- **dr_mp3** seekt ohne Seek-Tabelle per Brute-Force ab Dateianfang. Die Tabelle selbst entsteht ebenfalls per Scan (`drmp3_calculate_seek_points`) [8]. Die Xing-TOC wird zwar erkannt (TOC-Flag), dient aber nur dazu, den Header-Frame zu überspringen [8].
- **ESP32-audioI2S** (ESPuino-Referenz) seekt proportional nach Bytes: `getBitRate()/8 * sec` [20]. Bei VBR ist das ungenau.
- **microMP3** hat keine Seek-API. Der Decoder resynchronisiert aber selbst auf Frame-Header („leading-garbage resync“, „corrupt-frame recovery“ sind getestet), und `reset()` setzt den Zustand zurück [1].

**Vorgeschlagener Ansatz (decoderunabhängig):**

1. Zum Fortsetzen den **Byte-Offset** des zuletzt gespielten Frames speichern, nicht die Zeit. Beim Fortsetzen zu diesem Offset seeken, `reset()` aufrufen und 1–2 Frames verwerfen, weil das Bit-Reservoir bis 511 Bytes zurückreicht [5]. So ist das Fortsetzen ohne Scan exakt, auch bei VBR.
2. Für Zeitangaben und Vor-/Zurückspulen: Xing-TOC (100 Stützpunkte) auswerten, falls vorhanden; sonst CBR-Proportionalität. Die Position läuft während der Wiedergabe als Zähler mit (Summe der Samples pro Frame).
3. ID3v2 am Anfang überspringt microMP3 selbst [1]. Den Start-Offset der Audiodaten sollten wir trotzdem selbst ermitteln, damit Seek-Berechnungen nicht im Tag landen.

## Integration als Zephyr-Modul

- In Zephyr `main` gibt es **kein** MP3-Modul: `west.yml` enthält keinen Eintrag zu MP3/Helix/minimp3 (eigene Prüfung im Stand `add26c0`). Als einzige Zephyr-Integration fanden wir 547895019/zephyr_libhelix-mp3, einen einzelnen Commit von 2025 mit `zephyr/module.yml`, Kconfig `LIBHELIXMP3` und CMake über `zephyr_library_named`. Das taugt als Vorlage für die Struktur, wegen der Lizenz aber nicht als Code [19].
- **microMP3** baut außerhalb von ESP-IDF als normales CMake-Projekt. Die einzige Plattformabhängigkeit ist `heap_caps_malloc` hinter `#ifdef ESP_PLATFORM`, sonst wird `malloc` verwendet [1].
  - Aufwand: ein Repo, ein Fork oder `modules/` im Projekt mit `zephyr/module.yml`, `CMakeLists.txt` (`zephyr_library()` + `cmake/sources.cmake` wiederverwenden) und `Kconfig`.
  - Den Allocator auf Zephyrs `shared_multi_heap_alloc(SMH_REG_ATTR_EXTERNAL, …)` umbiegen. Den Shared-Multi-Heap richtet Zephyr bei aktivem `SOC_FAMILY_ESPRESSIF_SPIRAM` standardmäßig ein [22][23].
  - C++ wird gebraucht. zspot setzt bereits `CONFIG_CPP=y` und `CONFIG_STD_CPP20=y` [24], dadurch entstehen keine Zusatzkosten.
- **minimp3/dr_mp3**: Header-only, die Integration ist trivial (eine `.c`-Datei). Zusätzlich nötig: `scratch` aus dem Stack holen [6], `CONFIG_FPU=y`, das der ESP32-SoC per `CPU_HAS_FPU` erlaubt [25], und bei mehreren Float-Threads `CONFIG_FPU_SHARING` [26].

## RAM-Budget im Verhältnis zu zspot

- microMP3 braucht pro Stream ca. 28 KB. Das kann komplett ins PSRAM, und der Task-Stack bleibt bei ca. 5 KB [2]. Gegenüber den ca. 300 KB Heap von zspot ist das vernachlässigbar.
- Den SD-Lesepuffer (FATFS) und den PCM-Ringpuffer zum I2S legen wir ebenfalls ins PSRAM. Ausnahme ist der Puffer, den der I2S-DMA direkt liest: Der muss im internen RAM liegen. Das ist Annahme und Planung, nicht verifiziert, und gehört in das I2S-Ticket.
- Lokale MP3 und Spotify spielen laut Karte (#2) nicht gleichzeitig. Die CPU-Last von ca. ⅓ Kern fällt also nur während der lokalen Wiedergabe an.

## Offene Punkte / Risiken

- Für **Zephyr** auf dem ESP32 gibt es noch keinen Messwert. Die microMP3-Zahlen stammen aus ESP-IDF mit `-O2` [2]. Cache- und PSRAM-Konfiguration unter Zephyr können abweichen. Darum als Erstes einen Benchmark-Spike (`native_sim` + Hardware) mit den Clips aus [2] einplanen.
- Die Codegröße (Flash) von microMP3 ist nicht veröffentlicht. Ohne Xtensa-Toolchain haben wir sie nicht gemessen. Der OpenCore-Teil umfasst ca. 12 700 Zeilen C++ (eigene Zählung). Bei 4 MB+ Flash ist das unkritisch, sollte aber im Spike geprüft werden.
- microMP3 hat einen Maintainer und gehört zum Open-Home-Foundation-Umfeld (ESPHome) [1]. Als Ausweg steht das OpenCore-Original unter Apache-2.0 zur Verfügung [1].
- `reset()` gibt den Speicher frei, der nächste `decode()` alloziert neu [1]. Bei häufigem Seek kann das den Heap fragmentieren. Eventuell einen Patch für „reset ohne free“ vorsehen.

## Quellen

1. microMP3 README: https://github.com/esphome-libs/micro-mp3/blob/main/README.md, NOTICE: https://github.com/esphome-libs/micro-mp3/blob/main/NOTICE, Quellcode: https://github.com/esphome-libs/micro-mp3/blob/main/src/mp3_decoder.cpp
2. microMP3 ESP32-Benchmark: https://github.com/esphome-libs/micro-mp3/blob/main/examples/decode_benchmark/README.md
3. microMP3 Releases: https://github.com/esphome-libs/micro-mp3/releases
4. minimp3 Commits: https://github.com/lieff/minimp3/commits/master
5. minimp3 README/Quellcode: https://github.com/lieff/minimp3, https://github.com/lieff/minimp3/blob/master/minimp3.h, https://github.com/lieff/minimp3/blob/master/minimp3_ex.h
6. Chris Morgan, „Mp3 Decoding On Embedded“ (minimp3 unter Zephyr): http://cmorgan.org/2023/10/05/mp3-decoding-on-embedded.html
7. Phil Schatzmann, „The minimp3 Decoder on an ESP32?“: https://www.pschatzmann.ch/home/2022/05/14/the-minimp3-codec-on-an-esp32/
8. dr_mp3: https://github.com/mackron/dr_libs/blob/master/dr_mp3.h
9. dr_libs Commits: https://github.com/mackron/dr_libs/commits/master
10. libhelix-mp3 (chmorgan) LICENSE/README: https://github.com/chmorgan/libhelix-mp3/blob/master/LICENSE.txt, https://github.com/chmorgan/libhelix-mp3
11. libhelix-mp3 Commits: https://github.com/chmorgan/libhelix-mp3/commits/master
12. esp-libhelix-mp3: https://github.com/chmorgan/esp-libhelix-mp3
13. FastLED Issue #4138 (Helix vs. minimp3, Entfernung von Helix wegen RPSL): https://github.com/FastLED/FastLED/issues/4138
14. libmad im ESP8266Audio (COPYRIGHT, VERSION, README.ESP8266): https://github.com/earlephilhower/ESP8266Audio/tree/master/src/libmad
15. ESP8266Audio README: https://github.com/earlephilhower/ESP8266Audio/blob/master/README.md
16. Espressif esp_audio_codec (README, LICENSE, lib/): https://github.com/espressif/esp-adf-libs/tree/master/esp_audio_codec
17. FSF License List (RPSL, Apache-2.0, CC0): https://www.gnu.org/licenses/license-list.html
18. Lefucjusz/Helix-MP3-Decoder: https://github.com/Lefucjusz/Helix-MP3-Decoder
19. zephyr_libhelix-mp3: https://github.com/547895019/zephyr_libhelix-mp3
20. ESP32-audioI2S (README, `src/mp3_decoder/mp3_decoder.cpp`, `Audio::setTimeOffset`): https://github.com/schreibfaul1/ESP32-audioI2S, https://github.com/schreibfaul1/ESP32-audioI2S/blob/master/src/mp3_decoder/mp3_decoder.cpp, https://github.com/schreibfaul1/ESP32-audioI2S/blob/master/src/Audio.cpp
21. ESPuino platformio.ini (Pin auf ESP32-audioI2S v4.0.1): https://github.com/biologist79/ESPuino/blob/master/platformio.ini
22. Zephyr Kconfig.spiram (ESP32-PSRAM, `SHARED_MULTI_HEAP`): https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/espressif/common/Kconfig.spiram
23. Zephyr esp_psram.c (`SMH_REG_ATTR_EXTERNAL`): https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/espressif/common/esp_psram.c
24. zspot prj.conf: https://github.com/walidbadar/zspot/blob/main/app/prj.conf
25. Zephyr ESP32 SoC Kconfig (`select CPU_HAS_FPU`): https://github.com/zephyrproject-rtos/zephyr/blob/main/soc/espressif/esp32/Kconfig
26. Zephyr arch/Kconfig (`FPU`, `FPU_SHARING`): https://github.com/zephyrproject-rtos/zephyr/blob/main/arch/Kconfig
27. Zephyr west.yml (keine MP3-Module): https://github.com/zephyrproject-rtos/zephyr/blob/main/west.yml
