# Recherche: zspot auf ESP32 classic und Spotify per Karte starten

Ticket: [#3](https://github.com/stefan-sbg/ESPuino-Zephyr/issues/3) · Map: [#2](https://github.com/stefan-sbg/ESPuino-Zephyr/issues/2) · Stand: 2026-11-29

Untersuchte Stände:

- zspot `main` @ [`41491c0`](https://github.com/walidbadar/zspot/tree/41491c023cb2db454fd515263a93ce980f76f9fd) (25.11.2026). Im Folgenden steht **`ZS`** für `https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd`.
- Zephyr @ `a844adec70f`, der Stand, den zspot pinnt ([`ZS/west.yml`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/west.yml)). Im Folgenden steht **`ZE`** für `https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b`.
- cspot `master` (https://github.com/feelfreelinux/cspot), Spotify-Developer-Doku mit Stand November 2026.

## Kurzantwort

1. **ESP32-WROVER-E: machbar, aber bisher von niemandem getestet.** Die Bibliothek `lib/zspot` enthält keinen S3-spezifischen Code. Was am S3 hängt, steckt nur in der App-Konfiguration (`app/socs/esp32s3_procpu.conf`, Board-Overlay, LVGL). Für den klassischen ESP32 braucht es eine eigene SoC-/Board-Konfiguration und ein knapperes Speicherbudget. Ohne Display und LVGL fällt der größte Brocken weg (1 MB LVGL-Pool). Die beiden echten Risiken sind:
   - die CPU- und Cache-Last beim Vorabladen, wenn Tremor, TLS und Wi-Fi gleichzeitig über den gemeinsamen 32-KB-Flash/PSRAM-Cache laufen;
   - die Regel „bei Flash-Schreibzugriffen ist PSRAM nicht erreichbar“. Sie betrifft Thread-Stacks im PSRAM, NVS-Writes und OTA.
2. **Eine Spotify-Quelle per Karte starten geht nur über die Spotify Web API.** zspot macht das selbst schon so (`webapi_play()` → `PUT /v1/me/player/play?device_id=<zspot-Geräte-ID>`). Die „Suche/Bibliothek“ der Demo-App ist ebenfalls Web API und kein internes Protokoll. Dafür braucht die Box eine **eigene Spotify-Developer-App des Nutzers** (Development Mode: Owner mit Premium, max. 5 User, Extended Quota nur für Firmen) sowie Client-ID und Refresh-Token (bei PKCE ohne Client-Secret) mit Scope `user-modify-playback-state`, verschlüsselt im Flash gespeichert.

**Empfehlung:** zspot als Bibliothek (`CONFIG_ZSPOT_UI=n`) auf einem eigenen Board `espuino_complete/esp32/procpu` mit PSRAM-lastiger Konfiguration betreiben. Ein frühes Spike-Ticket muss Speicher und Audio-Stabilität auf echter Hardware messen. Karten-Start über ein eigenes, schlankes Web-API-Modul nach dem Vorbild von `app/src/webapi.c`, mit **PKCE** und Onboarding über die Weboberfläche der Box.

---

## Frage 1: Läuft zspot auf dem ESP32-WROVER-E?

### 1.1 Was zspot heute voraussetzt

- Laut Doku braucht zspot „about 300 KB of heap for the protocol. With PSRAM (`CONFIG_ZSPOT_EXTERNAL_HEAP`) most of it comes from external memory“. Außerdem Zephyr 4.5 mit voller libstdc++ (C++20) und `protoc` beim Build. Quelle: [`ZS/doc/getting_started.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/getting_started.rst)
- Getestet ist nur der VIEWE UEDX32480035E-WB-A (ESP32-S3, 16 MB Flash, 8 MB Octal-PSRAM) sowie `native_sim`. Quellen: [`ZS/doc/hardware.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/hardware.rst), [`ZS/app/sample.yaml`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/sample.yaml)
- Für andere Boards nennt die Doku: IPv4, I2S hinter dem Alias `zspot-i2s`, optional einen Codec hinter `zspot-codec`, „enough RAM“. `native_sim` „shows the minimum set of overlays and options for a new board“. Quelle: [`ZS/doc/hardware.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/hardware.rst)
- Headless ist vorgesehen: „`CONFIG_ZSPOT_UI=n` builds the player for a device without a display … The rest is the same player: Spotify Connect, the stored credentials, the last song and the Web API.“ Quelle: [`ZS/doc/player.rst` (Without the screen)](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst)

### 1.2 S3-spezifischer Code bzw. Kconfig

- **In der Bibliothek gibt es keinen S3-Code.** Eine Suche nach `esp32|spiram|psram|CONFIG_SOC|cache` in `lib/`, `include/` und `app/src` findet nur generische Stellen:
  - `shared_multi_heap_aligned_alloc(SMH_REG_ATTR_EXTERNAL, …)` in [`ZS/lib/zspot/src/port/mem.c`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/port/mem.c);
  - die Section `.ext_ram.bss.*` unter `CONFIG_SOC_FAMILY_ESPRESSIF_SPIRAM` für den I2S-FIFO in [`ZS/lib/zspot/src/audio/i2s_sink.c`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/audio/i2s_sink.c) und für `pcm_tap.c`.

  Beides ist auf der ganzen Espressif-Familie verfügbar. Das Linker-Script des ESP32 classic kennt `.ext_ram.bss*` und `.mbedtls_heap*` ebenfalls ([`ZE/soc/espressif/esp32/default.ld`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/esp32/default.ld), Abschnitt „SPIRAM“).
- **Alles S3-Spezifische steckt in [`ZS/app/socs/esp32s3_procpu.conf`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/socs/esp32s3_procpu.conf):**
  - `CONFIG_SOC_ESP32S3_INSTRUCTION_CACHE_32KB`, `…DATA_CACHE_64KB` und Verwandte: gibt es auf dem ESP32 classic nicht.
  - `CONFIG_SOC_FAMILY_ESPRESSIF_SPIRAM_FETCH_INSTRUCTIONS` und `…_SPIRAM_RODATA`: hängen in Zephyr an `depends on SOC_SERIES_ESP32S2 || SOC_SERIES_ESP32S3` ([`ZE/soc/espressif/common/Kconfig.spiram`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/common/Kconfig.spiram), Z. 119–130). Laut zspot-Kommentar sorgen genau diese Optionen dafür, dass „the HAL also leaves the cache on while it writes to the flash“. Auf dem ESP32 classic **entfällt** dieser Schutz (siehe 1.5).
  - `SPIRAM_SPEED_80M`, `FLASH_FREQ_80M`, `FLASH_MODE_QIO`, `ESP_WIFI_HEAP_SPIRAM` und `ESP32_WIFI_NET_ALLOC_SPIRAM` gibt es auch auf dem ESP32 classic:
    - `SPIRAM_SPEED_80M` hängt nur an `FLASH_FREQ_80M` ([`Kconfig.spiram`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/common/Kconfig.spiram), Z. 86–88);
    - die Wi-Fi-Optionen hängen nur an `SOC_FAMILY_ESPRESSIF_SPIRAM` ([`ZE/drivers/wifi/esp32/Kconfig.esp32`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/drivers/wifi/esp32/Kconfig.esp32)).
- **Board:** In Zephyr ist `esp32_devkitc/esp32/procpu` der passende Ausgangspunkt. Seine DTS setzt `&psram0 { size = <DT_SIZE_M(8)>; }` und 4 MB Flash ([`ZE/boards/espressif/esp32_devkitc/esp32_devkitc_procpu.dts`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/boards/espressif/esp32_devkitc/esp32_devkitc_procpu.dts)). Für ESPuino Complete brauchen wir ohnehin ein eigenes Board: Pins, Flash-Größe und Partitionen für MCUboot.

### 1.3 PSRAM des ESP32 classic

- **Nur 4 MB sind adressierbar:** Der ESP32 kann „up to 4 MB of virtual addresses for external PSRAM“ nutzen ([ESP-IDF External RAM](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/external-ram.html)). Der Rest (WROVER-E hat 8 MB) ginge nur über die Himem-API ([ESP-IDF Heap Memory Allocation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/mem_alloc.html)), die Zephyr nicht anbietet. squeezelite-esp32 bestätigt das aus der Praxis: „the processor is only able to address 4MB and the remaining 4MB must be paginated“ ([README](https://github.com/sle118/squeezelite-esp32/blob/master-v4.3/README.md)).
- **Cache-Bug:** Zephyr: „ESP32 revisions below 3 have a PSRAM cache erratum that is not worked around“ ([`Kconfig.spiram`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/common/Kconfig.spiram), Z. 15–17). Rev 0/1 werden nur mit `SOC_ESP32_USE_UNSUPPORTED_REVISION` unterstützt ([`ZE/soc/espressif/common/Kconfig`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/common/Kconfig)). Espressif: „ESP32 rev v3.0 fixes the PSRAM cache issue found in rev v1.0“ ([ESP-IDF External RAM](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/external-ram.html)). Der WROVER-E enthält einen ESP32-D0WD-V3 bzw. D0WDR2-V3 (Rev v3.0/v3.1) ([WROVER-E-Datenblatt](https://documentation.espressif.com/esp32-wrover-e_esp32-wrover-ie_datasheet_en.html), [ESP32-Datenblatt](https://documentation.espressif.com/esp32_datasheet_en.html)). **Ein `-mfix-esp32-psram-cache-issue`-Workaround ist also nicht nötig**, und Zephyr hat ohnehin keinen.
- **Performance:** Externes RAM teilt sich den Cache mit dem Flash. Bei großen Zugriffen „speeds will fall back to the access speed of the external RAM“, und große Transfers verdrängen gecachten Flash-Code ([ESP-IDF External RAM](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/external-ram.html)). Auf dem S3 umgeht zspot das, indem Code und Rodata ins Octal-PSRAM kopiert werden. Diese Option gibt es auf dem classic nicht (s. o.).
- **DMA:** DMA-fähiger Speicher für SPI und I2S „excludes any external PSRAM“ ([ESP-IDF Heap Memory Allocation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/mem_alloc.html)). Der I2S-Slab von zspot ist ein statisches `K_MEM_SLAB_DEFINE_STATIC` und liegt damit im internen RAM, das passt ([`i2s_sink.c`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/audio/i2s_sink.c)). Dasselbe gilt für Neopixel-, SD- und RC522-Puffer von ESPuino.
- **PSRAM-Heap:** `SHARED_MULTI_HEAP` wird mit `SOC_FAMILY_ESPRESSIF_SPIRAM` automatisch aktiv. Die Heapgröße `SOC_FAMILY_ESPRESSIF_SPIRAM_HEAP_SIZE` steht per Default auf 1 MB ([`Kconfig.spiram`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/common/Kconfig.spiram), Z. 19–30). Aus diesem Heap holt zspot den C++-Free-Store (`operator new` → `zspot_mem_alloc`, [`ZS/lib/zspot/src/port/new.cpp`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/port/new.cpp)), die Thread-Stacks und den Mbed-TLS-Heap ([`ZS/lib/zspot/src/api/zspot_api.cpp`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/api/zspot_api.cpp), Z. 346–356). → **Der Heap muss vergrößert werden**, siehe Budget.

### 1.4 Speicherbudget (Schätzung aus den zspot-Defaults, nicht gemessen)

Grundlage: [`ZS/lib/zspot/Kconfig`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/Kconfig), [`ZS/app/prj.conf`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/prj.conf), [`ZS/app/socs/esp32s3_procpu.conf`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/socs/esp32s3_procpu.conf), [`ZS/doc/architecture.rst` (Memory)](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/architecture.rst).

| Posten | Größe (zspot-Default/S3-Wert) | Ort auf ESP32 classic |
|---|---|---|
| Protokoll-Stacks: main 16 K, mercury 8 K, queue 16 K, player 48 K („Tremor … heavy use of alloca()“), zeroconf 8 K, Web-API-Thread 8 K | ≈ 104 KB | PSRAM (`ZSPOT_STACKS_EXTERNAL`, „saves roughly 90 KB of internal RAM“), siehe 1.5 |
| Mbed-TLS-Heap `ZSPOT_EXTERNAL_TLS_HEAP_SIZE` | 256 KB auf S3 („default of 96 KB ran out“, mit Cover und Lyrics) | PSRAM (aus Shared Multi Heap). Headless ohne Cover/Lyrics sind voraussichtlich ~128–160 KB möglich, **messen** |
| C++-Free-Store und Decoder-Puffer, CDN-Chunks (2 × 14 KB) | Rest der „~300 KB“ | PSRAM |
| I2S-FIFO `ZSPOT_I2S_BUFFER_MS` = 2000 ms × 176 B/ms | ≈ 352 KB | PSRAM (`.ext_ram.bss`) |
| Netz-Puffer `NET_BUF_RX/TX_COUNT=768` × 128 B | ≈ 196 KB | PSRAM mit `ESP32_WIFI_NET_ALLOC_SPIRAM` (verschiebt `.noinit` von `libsubsys__net*.a`/`libdrivers__wifi.a`, [`ZE/soc/espressif/esp32/default.ld`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/esp32/default.ld), Z. 887–940) |
| LVGL-Pool 1 MB, Cover, Lyrics | 1 MB+ | **entfällt** (`CONFIG_ZSPOT_UI=n`) |
| libc-Arena (nanopb, Kleinobjekte) | 40 KB | intern |
| Wi-Fi Static RX Buffers (10 × 1,6 KB, „always taken from the system heap, also when ESP_WIFI_HEAP_SPIRAM is selected“) und Wi-Fi-Mindestheap 25,4 KB bei `ESP_WIFI_HEAP_SPIRAM` | ≈ 40 KB | intern ([`Kconfig.esp32`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/drivers/wifi/esp32/Kconfig.esp32)) |
| I2S-Slab 6 × 4 KB | 24 KB | intern (DMA) |
| Kernel- und Netz-Stacks (main 8 K, sysworkq 6 K, net rx/tcp/mgmt je 4 K, socket service 2,5 K, I2S-Feeder) | ≈ 30 KB | intern |

**PSRAM:** etwa 1,0–1,3 MB für zspot. Das passt in die 4 MB, auch mit MP3-Decoder, Webserver und Upload-Puffern von ESPuino. `SOC_FAMILY_ESPRESSIF_SPIRAM_HEAP_SIZE` muss dafür auf ~2 MB steigen.
**Intern:** etwa 135–150 KB für zspot und Netz. Der ESP32 hat 520 KB SRAM ([ESP32-Datenblatt](https://documentation.espressif.com/esp32_datasheet_en.html)), davon sind abzüglich IRAM, Cache (`SRAM0_CACHE_SIZE 0x10000`) und Reservierungen ([`ZE/soc/espressif/esp32/memory.h`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/soc/espressif/esp32/memory.h)) typischerweise nur ~200–300 KB als DRAM nutzbar. ESP-IDF zeigt als Beispiel DRAM-Regionen von 6 + 180 KiB plus D/IRAM 14 + 111 KiB ([Heap Memory Allocation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/mem_alloc.html)). → **Das ist eng, sollte aber reichen, wenn die Protokoll-Stacks im PSRAM liegen.** Liegen sie intern (+~104 KB), wird es voraussichtlich zu knapp.

### 1.5 Stolperstein: Flash-Schreibzugriffe und PSRAM

- Espressif: „When flash cache is disabled (for example, if the flash is being written to), the external RAM also becomes inaccessible.“ Zugriffe in dieser Phase lösen eine Exception aus. In ESP-IDF liegen Task-Stacks deshalb „in general“ nicht im externen RAM ([ESP-IDF External RAM](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/external-ram.html)).
- zspot warnt selbst bei `ZSPOT_STACKS_EXTERNAL`: „Not suitable when the application performs flash writes that disable the cache while playback runs.“ ([`ZS/lib/zspot/Kconfig`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/Kconfig), Z. 110–116). Der Web-API-Thread hat den Hinweis „no writing to the flash from there“ ([`ZS/app/src/webapi.h`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/src/webapi.h)). Auf dem S3 entschärft `SPIRAM_FETCH_INSTRUCTIONS`+`RODATA` das Problem, auf dem classic nicht.
- Zephyr bietet `CONFIG_ESP_FLASH_ASYNC(_WORK)`, das Flash-Operationen auf einen eigenen Workqueue-Thread verlagert ([`ZE/drivers/flash/Kconfig.esp32`](https://github.com/zephyrproject-rtos/zephyr/blob/a844adec70ff2802c3b769b47c03a3a52001b84b/drivers/flash/Kconfig.esp32)). Ob das genügt, damit keine anderen PSRAM-Stack-Threads und keine ISRs mit PSRAM-Daten während des Writes laufen, ist **nicht belegt und muss getestet werden**.
- zspot selbst schreibt den Flash nur in Pausen, weil „writing to the flash interrupts the audio“ ([`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst)).
- **Konsequenz für die Architektur:** Alle Flash-Writes (Settings/NVS, Zuordnungen, rotierte Refresh-Tokens, OTA in den MCUboot-Slot) laufen zentral über einen Thread mit internem Stack. Während Spotify-Wiedergabe sind OTA und unnötige Writes gesperrt bzw. die Wiedergabe wird pausiert.

### 1.6 Wi-Fi, TLS und Decoder gleichzeitig

- Pro Track baut zspot mehrere TLS-Verbindungen auf (Track-Lookup, CDN, beim Player zusätzlich Cover, Lyrics und Web API). Dazu kommt die AP-Session (Shannon, kein TLS). Session-Tickets ersparen Handshakes ([`ZS/doc/architecture.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/architecture.rst), „TLS sessions“). Headless entfallen Cover und Lyrics, das spart TLS-Kontexte und Heap.
- Die CDN-Verifikation ist per Default aus. Für Web API, Login und AP-Lookup bringt zspot 5 Root-Zertifikate mit (`app/certs`, gleiche Quelle). Wir sollten das übernehmen.
- **CPU:** cspot läuft nachweislich auf dem klassischen WROVER: „ESP32-WROVER are confirmed to work“ ([`cspot/targets/esp32/README.md`](https://github.com/feelfreelinux/cspot/blob/master/targets/esp32/README.md)). squeezelite-esp32 (cspot-basiert) nennt als Minimum „a WROVER module with 4MB of Flash and 4MB of PSRAM“, verlangt aber 240 MHz und QSPI 80 MHz und beschreibt das Gesamtsystem als „very delicate equilibrium between use of internal/external RAM, tasks priorities and buffer handling“, mit Stottern auf dem ESP32 (nicht S3) in bestimmten Konfigurationen ([squeezelite-esp32 README](https://github.com/sle118/squeezelite-esp32/blob/master-v4.3/README.md)). Unter Zephyr gibt es dafür **keine Messung**. Gefahr: der 48-KB-Player-Stack mit vielen `alloca()` im langsamen Quad-PSRAM.
- Gegenmittel, die zspot schon hat: 2 s PCM-FIFO, `ZSPOT_AUDIO_QUALITY_96/160/320` (Default 160) ([`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst)). Für den classic kommen hinzu: 160 kbit/s fest, `CONFIG_SPEED_OPTIMIZATIONS`, und notfalls nur den Player-Stack intern halten (wenn das RAM reicht).

### 1.7 Nötige Änderungen (Checkliste)

1. Eigene Board-Definition (Basis `esp32_devkitc_procpu`) mit `psram0`, Flash-Größe, MCUboot-Partitionen, I2S-Pins und Alias `zspot-i2s`.
2. Eine `socs/esp32_procpu.conf` als Gegenstück zu zspots S3-Datei:
   - `SOC_FAMILY_ESPRESSIF_SPIRAM=y`, 80 MHz Flash/PSRAM + QIO;
   - `ESP_WIFI_HEAP_SPIRAM`, `ESP32_WIFI_NET_ALLOC_SPIRAM`;
   - `SOC_FAMILY_ESPRESSIF_SPIRAM_HEAP_SIZE` ≈ 2 MB;
   - `MBEDTLS_HEAP_SIZE` klein + `ZSPOT_EXTERNAL_TLS_HEAP_SIZE` 128–256 KB;
   - `SPIRAM_BSS_RELOC_LIBS_AND_OBJS="libsubsys__net.a"`;
   - **ohne** Cache-Größen-, `FETCH_INSTRUCTIONS`- und `RODATA`-Optionen.
3. zspot als Bibliothek einbinden (west-Projekt bzw. `ZEPHYR_EXTRA_MODULES`), `CONFIG_ZSPOT_UI=n`, keine LVGL. Netz- und TLS-Parameter aus `app/prj.conf` übernehmen und kürzen (weniger TLS-Kontexte, `NET_MAX_CONN` neu bemessen).
4. Flash-Write-Disziplin (1.5) und Auslastungsmessung (Stack-Watermarks, `sys_heap`-Statistik, I2S-Underruns) als Teil des ersten Spikes.
5. Zephyr-Revision: zspot pinnt `main` nach v4.5. Unser west-Manifest sollte genau diese Revision übernehmen ([`ZS/west.yml`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/west.yml)).

---

## Frage 2: Spotify-Quelle per Karte starten

### 2.1 Was zspots internes API bzw. Protokoll kann

- Die C-API ([`ZS/include/zspot/zspot.h`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/include/zspot/zspot.h), [`ZS/doc/library.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/library.rst)) bietet nur lokale Steuerung: Pause, Next/Prev, Seek, Volume, Repeat und `zspot_queue_play(index)` für die **vom steuernden Client übergebene** Queue („The play queue handed over by the controlling app“). **Eine Funktion „spiele URI X“ gibt es nicht.**
- Der Kern spricht das alte Mercury-SPIRC-Protokoll (`hm://remote/user/<user>/`, [`ZS/lib/zspot/src/core/SpircHandler.cpp`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/core/SpircHandler.cpp), Z. 84) und lädt Metadaten über `hm://metadata/3/…` ([`TrackQueue.cpp`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/lib/zspot/src/core/TrackQueue.cpp)). Ein eigenes Context-Resolve (Playlist/Album → Trackliste) fehlt. librespot kann lokale Loads erst, seit es SPIRC durch den Dealer ersetzt hat („Replaced Mercury usage in `Spirc` with Dealer“, „Replaced `SpircLoadCommand` with `LoadRequest`…“, [librespot CHANGELOG](https://github.com/librespot-org/librespot/blob/dev/CHANGELOG.md)). Das in zspot nachzubauen wäre ein großes, undokumentiertes Protokollprojekt.
- **Die Suche und die Bibliothek der Demo-App laufen über die Web API**, nicht über das interne Protokoll: `/search`, `/me/playlists`, `/me/tracks` ([`ZS/app/src/library.c`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/src/library.c)). Die Doku dazu: „These use the Spotify Web API and need a one-time setup“ ([`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst), „Search and Your Library“).
- Das Session-Token aus login5 ist kein brauchbarer Ersatz. zspot: „The session's access token is issued to Spotify's own client and is rate limited on the public Web API (HTTP 429), so requests are authorised with a token obtained through OAuth instead“ ([`ZS/app/src/webapi.h`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/src/webapi.h)).

### 2.2 Wie zspot selbst „auf diesem Gerät abspielen“ macht

- `webapi_play(track_uri, context_uri, position_ms, done)` bzw. `webapi_start_playback(body)` senden `PUT https://api.spotify.com/v1/me/player/play?device_id=<zspot_device_id()>` mit `{"context_uri":…,"offset":{"uri":…},"position_ms":…}` oder `{"uris":[…]}` ([`ZS/app/src/webapi.c`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/src/webapi.c), Z. 63, 381–437). Das ist laut Doku der dokumentierte Weg für headless: „`webapi_play()` starts any track on the device“ ([`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst)).
- Damit die Web API das Gerät sieht, muss es bei Spotify registriert sein. Bei cspot ist das erst nach dem Zeroconf-Handover der Fall ([cspot README](https://github.com/feelfreelinux/cspot/blob/master/README.md)). zspot speichert die Credentials und meldet sich nach dem Booten selbst an (`CONFIG_ZSPOT_CREDENTIALS_STORED`, [`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst)). Nach einmaliger Übergabe per Connect ist die Box also adressierbar. Das passt zu „Ein Spotify-Account pro Box (Übergabe per Connect, gespeichert)“ aus #2.

### 2.3 Web-API-Endpoint und Rechte

- `PUT /me/player/play`, Scope `user-modify-playback-state`, „only works for users who have Spotify Premium“. Body: `context_uri` (Album, Artist, Playlist), `uris` (Tracks), `offset` (nur bei Album/Playlist), `position_ms`; `device_id` als Query ([Start/Resume Playback](https://developer.spotify.com/documentation/web-api/reference/start-a-users-playback)).
- Für Karten reicht damit: Playlist/Album → `{"context_uri":"spotify:playlist:…"}`, Track → `{"uris":["spotify:track:…"]}`. Der **einzige nötige Scope ist `user-modify-playback-state`**. zspot fordert zusätzlich `playlist-read-private playlist-read-collaborative user-library-read` für die Bibliotheksansicht an ([`ZS/scripts/spotify_authorize.py`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/scripts/spotify_authorize.py), Z. 23). Diese Scopes bräuchten wir nur, falls die Weboberfläche später Playlists zur Auswahl anbieten soll. Für v1 reicht das Einfügen eines Links bzw. einer URI.
- **Algorithmische und Spotify-eigene Editorial-Playlists:** Seit 27.11.2024 haben neue bzw. Dev-Mode-Apps keinen Zugriff mehr auf „Algorithmic and Spotify-owned editorial playlists“. Welche Endpoints das betrifft, sagt Spotify nicht ([Spotify Blog 2024-11-27](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api)). Ob `PUT /me/player/play` mit so einer `context_uri` scheitert, ist **offen und muss getestet werden** (z. B. „Dein Mix der Woche“, „Kinder-Hits“ von Spotify).

### 2.4 Developer-App-Beschränkungen (Stand Nov. 2026)

- Development Mode: „The app owner must have a Spotify Premium account“, „Up to 5 authenticated Spotify users“, jeder User muss auf der Allowlist stehen, sonst 403. Quota-Überschreitung liefert 429 ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)).
- Extended Quota: „as of May 15th 2025, Spotify only accepts applications from organizations (not individuals)“, unter anderem ab 250k MAU ([Quota modes](https://developer.spotify.com/documentation/web-api/concepts/quota-modes)). **Für dieses Projekt ist das unerreichbar.**
- Änderungen vom Februar 2026: Premium-Pflicht für den Owner, 5 User für neue Apps, 1 Client-ID pro Entwickler (seit Juli 2026 wieder 25), diverse Endpoints entfernt bzw. umbenannt. **Player-Endpoints sind nicht betroffen** ([February 2026 Migration Guide](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)).
- **Konsequenz:** Eine zentrale Client-ID des Projekts für alle Boxen funktioniert nicht (5-User-Grenze). **Jeder Box-Besitzer legt seine eigene Developer-App an** und ist deren Owner. Premium hat er ohnehin, weil zspot Premium voraussetzt ([`ZS/README.md`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/README.md)). Bei einem Account pro Box reicht das.

### 2.5 OAuth-Flow und Token-Speicherung auf der Box

- zspot nutzt den Authorization Code Flow **mit Client-Secret**: Client-ID, Secret und Refresh-Token werden per PC-Skript erzeugt und einmalig per Build auf das Gerät gebracht ([`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst), [`ZS/app/src/webapi.c`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/app/src/webapi.c), Z. 285–330). Für ESPuino ist das zu umständlich, weil es pro Gerät einen eigenen Build braucht.
- **PKCE** braucht kein Secret. Der Refresh sendet nur `grant_type=refresh_token`, `refresh_token` und `client_id` ([Refreshing tokens](https://developer.spotify.com/documentation/web-api/tutorials/refreshing-tokens)). Die Antwort „might not include a new refresh token“. Wenn doch ein neues kommt, muss es gespeichert werden ([PKCE flow](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow)). Das bedeutet einen Flash-Write, der die Regel aus 1.5 einhalten muss.
- **Redirect URI:** HTTPS ist Pflicht, außer bei Loopback (`127.0.0.1` bzw. `[::1]`). „`localhost` is not allowed“ ([Redirect URIs](https://developer.spotify.com/documentation/web-api/concepts/redirect_uri)). Die Box selbst (`http://192.168.x.y/…`) kann also **kein** Redirect-Ziel sein.
- Daraus ergibt sich ein praktikables Onboarding über die Weboberfläche:
  1. Der Nutzer legt die Developer-App an, mit Redirect `http://127.0.0.1:8888/callback` (wie bei zspot), und trägt die Client-ID in der Weboberfläche ein.
  2. Die Box erzeugt `code_verifier` und `code_challenge` und zeigt den Authorize-Link (Scope `user-modify-playback-state`).
  3. Nach der Zustimmung landet der Browser auf der nicht erreichbaren 127.0.0.1-URL. Der Nutzer kopiert die URL mit `?code=…` in die Weboberfläche.
  4. Die Box tauscht den Code gegen Access- und Refresh-Token und speichert Client-ID und Refresh-Token.
  - Alternative: zspots Python-Skript am PC, danach die Werte in die Weboberfläche einfügen.
- **Speicherung:** wie bei zspot über Zephyrs Secure Storage (PSA, AES-GCM mit gerätegebundenem Schlüssel) in den Settings. Das schützt nicht vor jemandem mit physischem Zugriff, solange keine Flash-Encryption aktiv ist ([`ZS/doc/player.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/player.rst)). Die Weboberfläche hat in v1 keinen Login (#2). Token und Client-ID dürfen deshalb **nie** zurückgelesen bzw. angezeigt werden, nur gesetzt oder gelöscht.

### 2.6 Ablauf „Karte aufgelegt“ (Vorschlag)

1. Karte → Zuordnung → Spotify-Quelle (URI).
2. Wenn die zspot-Session verbunden ist (`zspot_is_connected()`): Web-API-Token holen bzw. erneuern und `PUT /me/player/play?device_id=<zspot_device_id()>` senden. Ein eigener Thread mit Stack im PSRAM macht keine Flash-Writes; Refresh-Token-Rotation geht über den Flash-Thread.
3. Spotify überträgt die Wiedergabe per Connect auf die Box. zspot meldet `ZSPOT_EVENT_QUEUE_CHANGED`/`TRACK_INFO`/`PLAYBACK_START` mit `context_uri` ([`ZS/doc/library.rst`](https://github.com/walidbadar/zspot/blob/41491c023cb2db454fd515263a93ce980f76f9fd/doc/library.rst), Events). Daran sieht man, dass die richtige Quelle läuft.
4. Fehlerfälle: 401/403 (Token ungültig, nicht auf der Allowlist), 404 (Gerät oder Inhalt nicht gefunden), 429 (Quota), Premium abgelaufen. Diese gehen in das offene Thema „Spotify-Fehlerfälle“ der Map.
5. Karte entfernt → `zspot_set_pause(true)` lokal (Standard-Entfernen-Verhalten „pausieren“). Dafür ist kein Web-API-Aufruf nötig.

---

## Empfehlung

1. **zspot als Bibliothek, headless, auf eigenem ESP32-Board.** Die Bibliothek ist SoC-neutral. Wir schreiben eine SoC-Konfiguration für den classic (1.7) und holen von zspot nur `lib/zspot` (plus ggf. `webapi.c` als Vorlage, GPL-3.0-kompatibel).
2. **Zuerst ein Hardware-Spike** (eigenes Ticket, blockiert die Spotify-Implementierung): zspot headless auf dem ESPuino Complete bauen, 1 h Wiedergabe mit 160 kbit/s und Track-Wechseln. Dabei messen: internes RAM, Stack-Watermarks, PSRAM-Heap, I2S-Underruns, TLS-Heap-Spitzen. Dazu einen NVS-Write und einen Web-API-Aufruf während der Wiedergabe testen.
3. **Karten-Start über die Web API** mit einem schlanken eigenen Modul nach zspots `webapi.c`. Umstieg auf **PKCE** (kein Secret auf dem Gerät), nur Scope `user-modify-playback-state`, Onboarding per Weboberfläche mit eingefügter Callback-URL, Tokens im Secure Storage, keine Anzeige.
4. **Kein Nachbau von Context-Resolve/Dealer im Protokollkern** für v1.

## Offene Risiken

- **R1 Performance auf dem ESP32 classic (hoch):** Unter Zephyr gibt es dafür keine Messung. Flash-Code und PSRAM-Daten teilen sich einen kleinen Cache, Tremor nutzt einen PSRAM-Stack. Mögliche Folge: Stottern bei Track-Wechseln oder TLS-Handshakes.
- **R2 Flash-Writes vs. PSRAM (hoch):** Absturzgefahr, wenn ein Thread mit PSRAM-Stack oder eine ISR während eines Flash-Writes läuft. Ob `ESP_FLASH_ASYNC` ausreicht, ist ungeklärt. Betrifft OTA während Spotify, Settings-Writes und Token-Rotation.
- **R3 Internes RAM (mittel):** Die Schätzung von ~150 KB für zspot und Netz plus ESPuino-Peripherie (SD-SPI-DMA, Neopixel, RC522, Webserver, MP3-Decoder) ist eng. Muss gemessen werden.
- **R4 Flash-Größe und MCUboot (mittel):** zspot (C++20, Exceptions, libstdc++, Mbed TLS, Tremor) plus Webserver und MP3 mal zwei Slots. Die Flash-Größe des ESPuino-Complete-Moduls ist zu prüfen (devkitc-Default: 4 MB).
- **R5 Spotify-Plattform (mittel):** Dev-Mode-Regeln wurden 2024, 2025 und 2026 mehrfach verschärft. Nutzer brauchen eine eigene Developer-App. Spotify-eigene/algorithmische Playlists könnten per Web API nicht startbar sein (2.3). zspot nutzt das alte Mercury-SPIRC. Falls Spotify das abschaltet, wie librespot es durch den Dealer ersetzt hat, ist zspot betroffen und wir hängen am Upstream.
- **R6 Zephyr-Pin (niedrig bis mittel):** zspot pinnt einen `main`-Stand nach v4.5. Wir sind an Upstream-Updates und deren Zephyr-Sprünge gebunden.
- **R7 Onboarding-UX (niedrig):** Das Kopieren der 127.0.0.1-Callback-URL ist für Laien ungewohnt und braucht eine gute Anleitung in der Weboberfläche.
