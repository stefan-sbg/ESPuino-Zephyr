# ESPuino Complete rev5.1 – Hardware-Steckbrief für Zephyr

Recherche zu [#4](https://github.com/stefan-sbg/ESPuino-Zephyr/issues/4) (Map: [#2](https://github.com/stefan-sbg/ESPuino-Zephyr/issues/2)).
Stand: 2026-11-29.

**Quellen-Stände** (alle Code-Links sind Permalinks):

- ESPuino-Firmware `biologist79/ESPuino` @ `cd74e9b` (2026-11-07) – im Folgenden **[ESPuino]**
- ESPuino-Handbuch `biologist79/ESPuino-Docs` @ `6db481b` (2026-11-07) – **[Docs]**
- Forum-Thread „ESPuino Complete“, Eröffnungspost von biologist (Hardware-Autor), zuletzt bearbeitet 2026-11-28 – **[Forum]**: <https://forum.espuino.de/t/espuino-complete/3817>
- Zephyr `zephyrproject-rtos/zephyr` `main` @ `add26c0` (2026-11-28) – **[Zephyr]**

**Wichtigste Einschränkung:** Den rev5.1-Schaltplan (`Schematics_rev5.1.pdf`) gibt es nur als Anhang im [Forum] (`/uploads/short-url/1ndb7EjAGFYLnirFxwsvEmAzbVX.pdf`). Ohne Login liefert die Adresse HTTP 404. KiCad-Dateien sind noch nicht veröffentlicht. Laut [Forum] hat der Autor Ende November 2026 den Versand eingestellt und will die Dateien „in Kürze“ veröffentlichen. Alles, was nur der Schaltplan zeigen könnte, steht unten als **unbekannt/abgeleitet**. Die Pin-Belegung stammt aus der Firmware (`settings-complete.h`). Das [Docs]-Pinout ist ausdrücklich aus dieser Datei übernommen ([Docs complete.md#pinout-referenz](https://github.com/biologist79/ESPuino-Docs/blob/6db481b8493de5dd08d294631dc71aaeb4bbba64/docs/hardware/complete.md)).

[sc]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/settings-complete.h
[set]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/settings.h
[pio]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/platformio.ini
[port]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/Port.cpp
[power]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/Power.cpp
[powerh]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/Power.h
[sys]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/System.cpp
[btn]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/Button.cpp
[bat]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/Battery.cpp
[batv]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/BatteryMeasureVoltage.cpp
[ap]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/AudioPlayer.cpp
[rc522]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/RfidMfrc522.cpp
[pn5180]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/RfidPn5180.cpp
[rot]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/RotaryEncoder.cpp
[sd]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/SdCard.cpp
[led]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/src/Led.cpp
[part]: https://github.com/biologist79/ESPuino/blob/cd74e9bc1c5ce07a2d92d407e9412f531e0436c9/custom_16mb_ota.csv
[docs]: https://github.com/biologist79/ESPuino-Docs/blob/6db481b8493de5dd08d294631dc71aaeb4bbba64/docs/hardware/complete.md
[docsakku]: https://github.com/biologist79/ESPuino-Docs/blob/6db481b8493de5dd08d294631dc71aaeb4bbba64/docs/hardware/akku.md
[forum]: https://forum.espuino.de/t/espuino-complete/3817
[z-devkitc]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/boards/espressif/esp32_devkitc/esp32_devkitc_procpu.dts
[z-devkitc-pinctrl]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/boards/espressif/esp32_devkitc/esp32_devkitc-pinctrl.dtsi
[z-wrover]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/boards/espressif/esp_wrover_kit/esp_wrover_kit_procpu.dts
[z-common]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/dts/xtensa/espressif/esp32/esp32_common.dtsi
[z-pca-series]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/gpio/gpio_pca_series.c
[z-pca-binding]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/dts/bindings/gpio/nxp,pca_series.yaml
[z-pca95xx]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/gpio/gpio_pca95xx.c
[z-ws2812k]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/led_strip/Kconfig.ws2812
[z-feather]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/boards/adafruit/feather_esp32_v2/adafruit_feather_esp32_v2_procpu.dts
[z-qdec]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/dts/bindings/input/gpio-qdec.yaml
[z-pcnt]: https://github.com/zephyrproject-rtos/zephyr/tree/add26c03d61f469481fefca6256da82a3aff831a/drivers/sensor/espressif/pcnt_esp32
[z-adc]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/adc/adc_esp32.c
[z-sdhc]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/sdhc/sdhc_esp32.c
[z-sdhc-binding]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/dts/bindings/sdhc/espressif,esp32-sdhc-slot.yaml
[z-i2s]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/i2s/Kconfig.esp32
[z-gpio]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/drivers/gpio/gpio_esp32.c
[z-poweroff]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/soc/espressif/common/poweroff.c
[z-deepsleep]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/samples/boards/espressif/deep_sleep/boards/esp32_devkitc_procpu.overlay
[z-deepsleep-main]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/samples/boards/espressif/deep_sleep/src/main.c
[z-spiram]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/soc/espressif/common/Kconfig.spiram
[z-part16]: https://github.com/zephyrproject-rtos/zephyr/blob/add26c03d61f469481fefca6256da82a3aff831a/dts/vendor/espressif/partitions_0x1000_amp_16M.dtsi
[idf-gpio]: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/gpio.html
[pr113367]: https://github.com/zephyrproject-rtos/zephyr/pull/113367
[pr91254]: https://github.com/zephyrproject-rtos/zephyr/pull/91254
[riot]: https://github.com/RIOT-OS/RIOT/blob/master/drivers/mfrc522/mfrc522.c
[miguel]: https://github.com/miguelbalboa/rfid

---

## 1. Kurzfassung

- **Modul:** ESP32-WROVER(-E) mit **16 MB Flash und 8 MB PSRAM** ([Forum], [Docs], [sc] Kopfkommentar „ESP32-WROVER-E 16MB“). Unter Zephyr sind von den 8 MB PSRAM nur die **unteren 4 MB** per `k_malloc()` nutzbar ([z-spiram]).
- **Pinout:** Die Vorgaben aus dem Ticket stimmen für rev5.1 alle mit [sc] überein. Ein Detail weicht ab: Der Lade-IC ist ein **TP5000** (LFP oder LiPo, per Lötjumper JP5 umschaltbar), kein reiner LiFePO4-Lader ([Forum], [sc]).
- **Neu in rev5.1** gegenüber 5.0/5.0.1 ([Forum]):
  - eine Platine für LFP und LiPo statt zwei getrennter
  - **zwei SGM809-Spannungswächter**, per JP6 gewählt: LFP ≈ 2,75 V, LiPo ≈ 3,15 V
  - RC-Puffer fest eingebaut (JP7 entfällt), Lade-LED fest aktiv (JP4)
  - seit 09/2026 ist der Reset-Taster ab Werk bestückt
- **Aufwecken:** nur über den **Interrupt-Ausgang des PCA9555 an GPIO36** (ext0, LOW), also über jeden Taster am Port-Expander, auch den Drehgeber-Taster ([btn], [sc]). Der **RC522 kann nicht wecken**: Er hat kein LPCD ([Forum]) und ist im Deep-Sleep ohne Strom (JP8 = 2+3, „kein LPCD“; [Forum]).
- **Zephyr:** Für alle Peripherien außer dem RC522 gibt es Treiber im Baum: PCA9555, ESP32-I2S, SDHC (1-bit), ADC, PCNT/gpio-qdec, WS2812 über SPI, gpio-keys, `sys_poweroff` mit `GPIO_INT_WAKEUP`. Einen **RC522-Treiber gibt es in Zephyr nicht**.
- **Empfehlung RC522:** einen eigenen, kleinen Out-of-Tree-Treiber im App-Repo schreiben, nach dem Vorbild der Apache-2.0-Arbeit aus [PR #113367][pr113367] (geschlossen, `transceive`-API). Die ISO14443A-Logik (REQA/Anticollision/Select) kommt aus [miguelbalboa/rfid][miguel] (Unlicense). Der RIOT-Treiber ist LGPL-2.1 und daher weniger günstig.
- **Empfehlung Board:** ein **eigenes Out-of-Tree-Board `espuino_complete`** (procpu/appcpu) im App-Repo, das die Struktur von `esp32_devkitc` übernimmt. Ein Overlay auf `esp32_devkitc` müsste Flash-Größe, Partitionen und fast jede pinctrl-Gruppe überschreiben. Zum ersten Anschalten reicht es aber.

## 2. Hardware-Steckbrief (Signal → Pin)

`PE1xx` = PCA9555-Kanal (`100–107` = Port 0 Bit 0–7, `108–115` = Port 1 Bit 0–7; [port] Kopfkommentar). PCA9555-Adresse **0x20** (A0–A2 an GND), am I2C-Bus SCL=GPIO4, SDA=GPIO13 ([set], [sc]).

| Signal | Pin | Hinweise / Quelle |
|---|---|---|
| I2S DOUT → MAX98357A | GPIO25 | [sc] |
| I2S BCLK | GPIO27 | [sc] |
| I2S LRC (WS) | GPIO26 | [sc] |
| Verstärker-Enable (`GPIO_PA_EN`) | PE113 | Ausgang. Die Firmware schaltet ihn bei Kopfhörer aus ([ap] `AudioPlayer_HeadphoneVolumeManager`). Dass er den SD_MODE-Pin des MAX98357A treibt, ist eine Vermutung (Schaltplan nicht einsehbar). |
| Kopfhörer-Enable (`GPIO_HP_EN`) | – | laut [sc] auf der Complete „not available“ |
| Grundverstärkung MAX98357A | JP2/JP3 | ohne Jumper +9 dB, JP2 = +3 dB (empfohlen), JP3 = +15 dB ([Forum]) |
| SD-MMC CLK | GPIO14 | 1-bit-SDMMC, feste IOMUX-Pins ([sc], [Forum]) |
| SD-MMC CMD | GPIO15 | Strapping-Pin ([idf-gpio]) |
| SD-MMC D0 | GPIO2 | Strapping-Pin ([idf-gpio]). SPI-SD wird von der Platine **nicht** unterstützt ([sc]). |
| RFID CS (RC522 „SDA“ / PN5180 „NSS“) | GPIO21 | SPI ([sc], [Forum] RFID-Tabelle) |
| RFID MOSI / MISO / SCK | GPIO23 / GPIO19 / GPIO18 | VSPI-Standardpins ([sc]). ESPuino taktet den RC522 mit 1 MHz ([rc522] `SPI.setFrequency(1000000)`). |
| RFID RST | GPIO22 | in [sc] nur für PN5180 definiert. Für den RC522 laut [Forum] „nicht benötigt“. Ob die Leitung am RC522-NRSTPD sinnvoll treibbar ist: **unbekannt**. |
| RFID BUSY (PN5180) | GPIO33 | [sc] |
| RFID IRQ (PN5180, LPCD) | GPIO32 | nur mit JP1 (1+2) verbunden, sonst frei auf Ext.Conn1 ([Forum], [Docs]) |
| RC522 über I2C | I2C-Bus GPIO4/13, Adresse 0x28 | Die Firmware erkennt das automatisch ([set] `RFID_READER_TYPE_RUNTIME 0`, `MFRC522_ADDR 0x28`). Auf der Complete ginge das nur über den **unbestückten 5-poligen I2C-Stecker** (Ableitung aus [Forum]: Der 10-polige RFID-Stecker ist SPI-belegt). Für v1 SPI nehmen. |
| Drehgeber CLK | GPIO34 | nur Eingang, keine internen Pull-ups ([idf-gpio]). Externer 10k-Pull-up nötig, ist auf dem „Drehencoder by ESPuino“ vorhanden ([Forum]). |
| Drehgeber DT | GPIO39 | wie CLK. Achtung ESP32-Erratum GPIO-3.11 (siehe §7). |
| Drehgeber-Taster | PE105 | `ROTARYENCODER_BUTTON` ([sc]). Standard: kurz = Play/Pause, lang = Sleep ([set] BUTTON_3). |
| Taster Next | PE102 | [sc] |
| Taster Previous | PE100 | [sc] |
| Taster Play/Pause | PE101 | [sc] |
| Taster 4 / Taster 5 | PE103 / PE104 | optional ([sc]); alle Taster active-low ([set] `BUTTON_x_ACTIVE_STATE 0`) |
| Kopfhörer-Erkennung (`HP_DETECT`) | PE108 | LOW = Kopfhörer steckt ([sc]: Standard ohne `DETECT_HP_ON_HIGH`), Entprellung 1000 ms ([set]) |
| Peripherie-Strom (`POWER`) | PE114 | **invertiert**: HIGH = Peripherie aus ([sc] `INVERT_POWER`, [powerh]) |
| PCA9555 INT → ESP | GPIO36 | Port-Expander-Interrupt **und** Weckpin (`PE_INTERRUPT_PIN` = `WAKEUP_BUTTON` = 36, [sc]) |
| Neopixel-Daten | GPIO12 | WS2812B, GRB ([set]); Ringgröße einstellbar, Standard 24 ([led]). GPIO12 ist Strapping-Pin (MTDI, siehe §7). |
| Akkuspannung (ADC) | GPIO35 (ADC1_CH7) | Teiler 300k/100k (Faktor 4), Dämpfung 0 dB, Offset −0,04 V ([sc]) |
| Frei auf Ext.Conn1 | GPIO0, GPIO5, GPIO32; PE109, PE112 | GPIO0 = Boot-Strapping; GPIO5 = optionaler IR-Empfänger; PE109/PE112 „bisher ohne Verwendung“ ([Docs], [Forum]). `BUTTONS_LED` wäre PE109 (auskommentiert, [sc]). |
| PE106, PE107, PE115 | – | in [sc] nicht belegt. Beschaltung **unbekannt** (Schaltplan). |
| UART0 TX/RX | GPIO1 / GPIO3 | Konsole und Flashen über USB-C ([Forum]). Welcher USB-UART-Chip und welche Auto-Reset-Schaltung verbaut sind: **unbekannt**. |
| PSRAM | GPIO16 / GPIO17 | auf dem WROVER intern belegt ([idf-gpio]); in Zephyr reserviert ([z-devkitc] `gpio-reserved-ranges`) |
| Hallsensor (optional) | GPIO32 | nur per Benutzer-Support ([sc]) – für v1 nicht relevant |

### Steckverbinder ([Forum], Abschnitt Features/Anschlüsse)

| Stecker | Pole | Inhalt |
|---|---|---|
| Buttons | 5 × JST-PH 2 | Prev, PPlay, Next, Btn_4, Btn_5 |
| Neopixel | JST-PH 3 | |
| Drehgeber | JST-PH 5 | CLK, DT, BTN + Versorgung (Pin-Reihenfolge laut Platinendruck, nicht verifiziert); Pull-ups an CLK/DT/BTN nötig |
| RFID | JST-PH 10 | 5V (liefert nur 3,3 V), 3,3V, RST, CS, MOSI, MISO, SCK, BUSY, IRQ, GND |
| Lautsprecher | JST-PH 2 | MAX98357A, ca. 1 W an 4 Ω |
| Kopfhörerplatine | JST-PH 6 | optionale externe Platine (MS6324-DAC + LM4808M) |
| PowerOff-Switch | JST-PH 2 | geschlossen = 3,3 V aus |
| I2C extern | JST-PH 5 | ab Werk unbestückt |
| Ext.Conn1 / Ext.Conn2 / Ext.USB / Ext. CHRG-LED | – | siehe [Forum] |

## 3. Modul, Flash, PSRAM

- **ESP32-WROVER mit 16 MB Flash, 8 MB PSRAM** ([Forum] Features, [Docs] Tabelle). [sc] nennt ausdrücklich „ESP32-WROVER-E 16MB“.
- Die ESPuino-PlatformIO-Umgebung `env:complete` nutzt `board = esp-wrover-kit`, `flash_size = 16MB` und `custom_16mb_ota.csv` ([pio]). Die Partitionen sind 2 × 6,25 MB App (OTA), 256 kB NVS und ca. 3,2 MB SPIFFS ([part]).
- Zephyr:
  - `esp32_devkitc` setzt PSRAM schon auf 8 MB, Flash aber auf **4 MB** ([z-devkitc]).
  - Eine fertige 16-MB-Partitionstabelle (MCUboot, AMP-Variante) liegt unter `dts/vendor/espressif/partitions_0x1000_amp_16M.dtsi` ([z-part16]).
  - **Nur die unteren 4 MB PSRAM** sind über `k_malloc()` erreichbar ([z-spiram]: „In ESP32, if SPIRAM size is greater than 4MB, only lower 4MB can be allocated using k_malloc()“).
- Chip-Revision (ECO): **unbekannt**. Für ESP32 < rev3 warnt Zephyr vor einem nicht umgangenen PSRAM-Cache-Erratum ([z-spiram]). Die ESPuino-Umgebung setzt deshalb `-mfix-esp32-psram-cache-issue` ([pio]). → Am Gerät mit `esptool chip_id` prüfen.

## 4. Stromversorgung, Abschaltung, Deep-Sleep und Aufwecken

### Hardware ([Forum], [Docs])

- Versorgung über USB-C und/oder Akku. Der **TPS63000** (Buck-Boost) liefert konstant 3,3 V. Lader **TP5000** mit maximal 1 A; JP5 schaltet die Ladeschlussspannung von 3,6 V (LFP) auf 4,2 V (LiPo).
- **2 × SGM809** (rev5.1): Über JP6 ist genau einer aktiv (1+2 = LFP ≈ 2,75 V, 2+3 = LiPo ≈ 3,15 V). Der aktive Wächter schaltet die 3,3-V-Versorgung ab, wenn die Spannung darunter fällt. Ein RC-Glied puffert kurze Einbrüche. Bei fast leerem Akku kann es 2–3 Minuten lang zu Neustart-Schleifen kommen, bevor die Box ganz aus bleibt. **Die Software sieht den Wächter nicht.** Es gibt kein Status-Signal an einem GPIO, soweit ohne Schaltplan erkennbar.
- **PowerOff-Switch:** legt die Ausgangsseite des Schaltreglers still. Der ESP32 ist dann ganz aus, nur das Laden läuft weiter.
- **„3,3 V switched“** (auf Ext.Conn1) liegt nur an, solange der ESP32 nicht im Deep-Sleep ist. „3,3 V“ liegt immer an. Geschaltet wird über PE114 (`POWER`, invertiert; [sc]).
- Welche Verbraucher genau am geschalteten Zweig hängen (Neopixel? MAX98357A? Drehgeber?), ist **unbekannt** (Schaltplan). Bekannt ist: Der RFID-Leser hängt über **JP8** am Strom. Mit 2+3 („kein LPCD“, Standard für RC522) ist er im Deep-Sleep stromlos, mit 1+2 dauerhaft versorgt (für PN5180-LPCD) ([Forum] JP8). Der PCA9555 muss dauerhaft versorgt sein, weil sein INT die Box weckt. Das ist eine Ableitung.

### Was ESPuino beim Einschlafen tut ([sys] `System_DeepSleepManager`, [power], [port])

1. `System_PreparePowerDown()`: Module herunterfahren, beim RC522 `PCD_SoftPowerDown()` ([rc522]).
2. `Power_PeripheralOff()` setzt PE114 auf HIGH, die Peripherie geht aus.
3. 200 ms warten.
4. `Port_Exit()` → `Port_MakeSomeChannelsOutputForShutdown()`: **HP_DETECT (PE108) und PA_EN werden auf Ausgang LOW gesetzt**, damit sie den Chip im Schlaf nicht per Interrupt wecken. Danach werden die Input-Register gelesen, um anstehende IRQs zu löschen.
   - Feinheit bei `INVERT_POWER`: PE114 bleibt Eingang mit gesetztem Output-Bit. Damit liegt er über den internen Pull-up des PCA9555 auf HIGH.
5. `esp_deep_sleep_start()`.

### Weckquellen

| Quelle | Mechanismus | Quelle |
|---|---|---|
| Jeder Taster am PCA9555 (PE100–105, inkl. Drehgeber-Taster) | PCA9555-INT zieht GPIO36 auf LOW → `esp_sleep_enable_ext0_wakeup(36, 0)` | [btn], [sc] („all pins connected to port-expander can wake up ESPuino“) |
| Drehen am Drehgeber | **weckt nicht**: GPIO34/39 sind nicht als Weckquelle eingerichtet | [btn] (nur `WAKEUP_BUTTON`) |
| RC522 | **weckt nicht**: kein LPCD, stromlos | [Forum] JP1/JP8 |
| PN5180 mit LPCD | ext1 auf GPIO32 (ALL_LOW), CS/RST per `gpio_hold_en` gehalten; JP1 + JP8 = 1+2 | [pn5180] |
| Timer | nicht genutzt. Fehlt die SD-Karte, geht die Box nach 20 s schlafen und lässt sich dann nur per Taster wecken. | [sd], [set] |
| USB anstecken | **unbekannt/vermutlich nein**: kein VBUS-Sense-Pin in [sc] | – |

Folgerung für v1: **Aufwecken nur per Taster bzw. Drehgeber-Druck.** Karte-auflegen-zum-Einschalten geht mit dem RC522 auf dieser Hardware nicht.

### Zephyr-Gegenstück

- `sys_poweroff()` ruft auf Espressif `esp_deep_sleep_start()` auf ([z-poweroff]).
- Ein GPIO mit `GPIO_INT_WAKEUP` wird im ESP32-GPIO-Treiber als **ext1**-Weckquelle mit der Polarität aus dem DT-Flag eingerichtet ([z-gpio] `esp_sleep_enable_ext1_wakeup_io`). Vorbild ist das Sample `samples/boards/espressif/deep_sleep` ([z-deepsleep], [z-deepsleep-main]). GPIO36 ist ein RTC-GPIO ([idf-gpio]).
- Mit `GPIO_ACTIVE_LOW` auf GPIO36 entspricht das funktional dem ext0-LOW von ESPuino. Alternativ kann man `esp_sleep_enable_ext0_wakeup()` aus der HAL direkt aufrufen, wie das Sample den Timer-Wakeup.

## 5. Akku: Messung und Schwellen

- Messung ([batv] `Battery_GetVoltage`):
  - 20 × `analogReadMilliVolts(35)` mitteln, mit 4 multiplizieren (Teiler 300k/100k), Offset addieren (Standard −0,04 V, über das Web-UI kalibrierbar und im NVS gespeichert; [sc]).
  - Dämpfung **0 dB** (laut [sc] Messbereich ca. 0,1–0,95 V am Pin, also bis ca. 3,8 V Akkuspannung).
  - Bei **LiPo (4,2 V → 1,05 V am Pin)** würde der ADC bei voller Ladung sättigen. Das ist eine Ableitung aus [sc]-Kommentar und Teiler, für LFP-Betrieb unkritisch.
- **Standard-Schwellen** (für alle Boards, passen zu LFP; alle im Web-UI änderbar; [set]):

  | Wert | Standard | Bedeutung |
  |---|---|---|
  | `s_warningLowVoltage` | **3,0 V** | darunter zyklische Neopixel-Warnung, optional Ansage ([bat]) |
  | `s_warningCriticalVoltage` | **2,9 V** | „fast leer“. Löst **nur** dann Deep-Sleep aus, wenn `shutdownBatCrit` gesetzt ist (Standard: aus) – beim Booten sofort, im Betrieb beim nächsten Messen ([bat]) |
  | `s_voltageIndicatorLow` | **2,9 V** | 0 % / 0 LEDs |
  | `s_voltageIndicatorHigh` | **3,3 V** | 100 % / alle LEDs |
  | `s_batteryCheckInterval` | 10 min | Messintervall, erste Messung nach 10 s |

- Ladestand = lineare Interpolation zwischen Indicator-Low und -High ([batv] `Battery_EstimateLevel`).
- Bei LFP ist das ungenau, weil die Spannung zwischen 10 % und 80 % bei etwa 3,2 V flach verläuft ([Forum] Akkubetrieb, [docsakku]).
- Während USB lädt, ist die Messung nicht aussagekräftig ([Forum]).
- Kein Coulomb-Zähler verbaut ([Forum]). Ein Lade- oder USB-Status-Pin zum ESP ist in [sc] nicht vorhanden. Die Lade-LED hängt direkt am TP5000.
- Hardware-Untergrenze: SGM809 bei ≈ 2,75 V (LFP). Das liegt unter der Software-„kritisch“-Schwelle von 2,9 V ([Forum]).

## 6. Kopfhörer-Erkennung

- Eingang **PE108**, LOW = Kopfhörer steckt ([sc]). Die externe Kopfhörerplatine (MS6324 + LM4808M) hängt am 6-poligen Stecker ([Forum], [Docs]).
- Hardware: Steckt ein Stecker in der Buchse, wird der Lautsprecher **automatisch** abgeschaltet ([Forum] Anschlüsse/Kopfhörerplatine).
- Firmware ([ap] `AudioPlayer_HeadphoneVolumeManager`): Wechselt der Zustand, schaltet sie nach 1000 ms Entprellung um:
  - Kopfhörer: `GPIO_PA_EN` (PE113) LOW, Max-Lautstärke = `maxVolumeHp` (Standard 11 von 21), erzwungen Stereo
  - Lautsprecher: PA_EN HIGH, `maxVolumeSp`, Mono gemäß Einstellung
- Unbekannt (Schaltplan): wie die 6 Pole belegt sind (I2S-Signale + 3,3 V + GND + HP_DETECT?) und ob das I2S parallel zum MAX98357A läuft.

## 7. Fallstricke der Pinbelegung

- **GPIO36/GPIO39 (Erratum GPIO-3.11):** ESP-IDF rät: „Please do not use the interrupt of GPIO36 and GPIO39 when using ADC or Wi-Fi and Bluetooth with sleep mode enabled.“ ([idf-gpio]). Auf der Complete liegen hier **PCA9555-INT (36)** und **Drehgeber-DT (39)**. ESPuino umgeht das teilweise:
  - Pegel-Interrupt `ONLOW` mit erneutem Lesen ([port]).
  - Drehgeber über PCNT statt GPIO-IRQ ([rot] `ESP32Encoder::attachHalfQuad`).
  → Unter Zephyr für den Drehgeber **PCNT** bevorzugen. PCA9555-INT pegelgesteuert oder mit Plausibilitäts-Nachlesen behandeln, Wi-Fi-Modem-Sleep im Blick behalten.
- **GPIO34–39 sind reine Eingänge ohne Pull-ups** ([idf-gpio]). Die Pull-ups müssen extern sein ([Forum]: 10k an CLK/DT).
- **Strapping-Pins:** GPIO0, 2, 12, 15 ([idf-gpio] → ESP32-Datenblatt „Boot Configurations“). GPIO12 (MTDI) wählt die Flash-Spannung. Ein Neopixel-Datenpin, der beim Reset HIGH liegt, kann das Booten verhindern. Bei ESPuino geht das in der Praxis gut, pinctrl sollte den Pin aber LOW initialisieren.
- **ADC2 ist mit Wi-Fi nicht nutzbar** ([idf-gpio]). Der Akku-ADC an GPIO35 ist ADC1, also unproblematisch.
- **Zephyr-Defaults von `esp32_devkitc` kollidieren** ([z-devkitc], [z-devkitc-pinctrl]):
  - `i2c0` liegt dort auf 21/22: 21 ist RFID-CS, 22 RFID-RST.
  - `spim2` liegt auf 12/13/14/15: Neopixel und SD.
  - `i2s0` liegt auf 32/33/25 und muss auf 26/27/25.
  - `spim3`-CS liegt auf 5 und muss auf 21.

## 8. Zephyr-Treiber je Peripherie

| Peripherie | Zephyr-Treiber / Binding | Status / Anmerkung |
|---|---|---|
| PCA9555 | `nxp,pca9555` (gpio_pca_series, mit `int-gpios`) oder älter `nxp,pca95xx` (`CONFIG_GPIO_PCA95XX_INTERRUPT`) | vorhanden ([z-pca-series], [z-pca-binding], [z-pca95xx]). Wird ein GPIO-Controller, daher funktionieren `gpio-keys` und `GPIO_ACTIVE_LOW` auf PE-Pins. |
| Taster | `gpio-keys` (Input-Subsystem) auf PCA9555-Pins | vorhanden. Langdruck und Kombinationen in der App. |
| Drehgeber | `espressif,esp32-pcnt` (Sensor-API, `SENSOR_CHAN_ROTATION`/`ENCODER_COUNT`) oder generisch `gpio-qdec` (Input-Subsystem) | beide vorhanden ([z-pcnt], [z-qdec]). Wegen Erratum 3.11 eher PCNT. |
| I2S → MAX98357A | `espressif,esp32-i2s` (`CONFIG_I2S_ESP32`) | vorhanden ([z-i2s], Knoten `i2s0`/`i2s1` in [z-common]). Der MAX98357A braucht keinen Codec-Treiber (reiner I2S-Empfänger); in Zephyr gibt es auch keinen. Enable über PE113 als GPIO. |
| µSD (SDMMC 1-bit) | `espressif,esp32-sdhc` / `-sdhc-slot`, `bus-width = <1>` + `zephyr,sdmmc-disk` + FatFs | vorhanden ([z-sdhc], [z-sdhc-binding]; Treiber akzeptiert Breite 1 und 4). Vorlage mit Slot 1, 14/15/2 im [z-wrover] (dort 4-bit). |
| Neopixel (WS2812B) | `worldsemi,ws2812-spi` (SPI2/HSPI, nur MOSI auf GPIO12) oder `worldsemi,ws2812-i2s` (`i2s1`) | vorhanden ([z-ws2812k]). Auf klassischem ESP32 ist `ws2812-spi` erprobt (Adafruit Feather ESP32 V2, [z-feather]). `ws2812_gpio` gibt es nur für nRF. Einen RMT-basierten WS2812-Treiber gibt es nicht. |
| Akku-ADC | `espressif,esp32-adc` (ADC1, Kanal 7), `zephyr,gain = "ADC_GAIN_1"` = 0 dB | vorhanden ([z-adc] `gain_to_atten`), mit HW-Kalibrierung |
| Kopfhörer-Erkennung | GPIO-Eingang am PCA9555 (gpio-keys oder `gpio_pin_interrupt_configure`) | vorhanden |
| Peripherie-Strom PE114 | GPIO-Ausgang; optional `regulator-fixed` mit `enable-gpios` | vorhanden |
| Deep-Sleep | `sys_poweroff()` + `GPIO_INT_WAKEUP` auf GPIO36 | vorhanden ([z-poweroff], [z-gpio], [z-deepsleep]) |
| RC522 (MFRC522) | – | **nicht in Zephyr**, siehe §9 |

## 9. RC522-Treiber: Optionen

| Option | Lizenz | Stand | Bewertung |
|---|---|---|---|
| **A. [PR #113367][pr113367]** (lukeb10, `nxp,mfrc522`, `drivers/rfid/mfrc522`) | Apache-2.0 | angelegt 2026-07-13, **ohne Merge geschlossen 2026-10-15**, nachdem er als „stale“ markiert war. Die Architecture-WG verwies auf #91254. | ca. 560 Zeilen, nur SPI. API: `mfrc522_enable()` + `mfrc522_transceive()`, Protokoll-Logik in der App. Binding **verlangt `reset-gpios`** (auf der Complete höchstens GPIO22, unklar ob verbunden). Getestet nur auf nucleo_f401re. Gute Vorlage für die Register- und SPI-Schicht. |
| **B. [PR #91254][pr91254]** (RFC: RFID-API `include/zephyr/drivers/rfid.h` + `subsys/rfid` ISO14443A + CR95HF-Treiber) | Apache-2.0 | **offen** seit 2025-06-07, zuletzt aktualisiert 2026-11-27 | Das ist die künftige „offizielle“ API, aber nicht gemergt. Einen MFRC522-Treiber enthält sie nicht. Für v1 nicht abwarten, die eigene API aber ähnlich schneiden (Transceive + ISO14443A-Schicht getrennt), damit ein späterer Umstieg leicht fällt. |
| **C. Port von [miguelbalboa/rfid][miguel]** (die Bibliothek, die ESPuino nutzt, als Fork `tueddy/rfid`, [pio]) | Unlicense | aktiv gepflegt (Push 2026-10) | Bewährt mit genau dieser Hardware (ESPuino). Enthält PICC-Logik (REQA/WUPA, Anticollision, Select, `PCD_SoftPowerDown`, `PCD_SetAntennaGain`). Arduino-C++, braucht eine dünne SPI-/Delay-Schicht. Lizenzfrei, also ohne Weiteres in GPL-3.0 übernehmbar. |
| **D. Port vom [RIOT-Treiber][riot]** | LGPL-2.1-only | im RIOT-Baum | sauberes C und selbst schon eine miguelbalboa-Ableitung. In einer GPL-3.0-Firmware nutzbar (LGPL-2.1 ist mit GPL-3 verträglich), bringt aber eine weitere Lizenzschicht ins Repo und kaum Mehrwert gegenüber C. |

**Empfehlung:** einen **eigenen Out-of-Tree-Treiber `nxp,mfrc522`** im App-Repo schreiben, der zwei Quellen kombiniert:

- Zephyr-Gerüst, DT-Binding und SPI-Transceive aus **A**, mit **`reset-gpios` optional** statt Pflicht (Soft-Reset über `CommandReg`).
- ISO14443A-Ablauf (UID lesen, Präsenz/Entfernen erkennen) und Feinheiten aus **C**, z. B. `TxModeReg`/`RxModeReg`/`ModWidthReg` vor `REQA` zurücksetzen und das Antennen-Aus/Ein nach erfolglosem Lesen, so wie ESPuino es macht ([rc522]).

Die API klein halten (`enable`/`transceive` + `iso14443a_read_uid`), angelehnt an #91254. Die Kartenerkennung läuft als Polling (ESPuino pollt ebenfalls), Interrupt- oder LPCD-Unterstützung fehlt, siehe §4. Aufwand: klein bis mittel.

## 10. Board-Basis: Empfehlung

**Eigenes Out-of-Tree-Board `espuino_complete`** (`boards/espuino/complete/`, Qualifier `esp32/procpu` und `appcpu`) im App-Repo, als Kopie von `boards/espressif/esp32_devkitc` ([z-devkitc]).

Begründung:

1. **Flash ist 16 MB statt 4 MB.** Dafür werden `&flash0` und die Partitionstabelle (`partitions_0x1000_amp_16M.dtsi`, [z-part16]) ersetzt, MCUboot-OTA braucht ohnehin eigene Slots.
2. **Fast jede pinctrl-Gruppe weicht ab** (§7): I2C auf 4/13, SPI3-CS auf 21, I2S0 auf 25/26/27, SDHC-Slot 1 mit 1-bit, SPI2 nur MOSI→12 für WS2812. Dazu kommen nicht vorhandene Devkit-Knoten wie der BOOT-Button `sw0` auf GPIO0 und die Touch-Konfiguration. Ein Overlay würde mehr überschreiben als übernehmen.
3. Die Board-Devicetree **beschreibt die Platine** (PCA9555 mit Kindern als `gpio-keys`, `HP_DETECT`, `PA_EN`, `POWER`-Regler, Akku-Teiler als `voltage-divider`, Neopixel-Strip, SD-Disk). Overlays bleiben dann für Varianten frei, z. B. PN5180 statt RC522 oder LiPo-Schwellen.
4. Sysbuild/MCUboot und `board.cmake` lassen sich 1:1 von devkitc übernehmen.

**Zum ersten Anschalten und für Spikes** reicht `esp32_devkitc/esp32/procpu` + Overlay, da die PSRAM-Größe (8 MB) schon stimmt. Flash bleibt dann aber bei 4 MB, was für Spotify/zspot plus OTA nicht genügt.

## 11. Offene Punkte / Unbekannt

1. **rev5.1-Schaltplan nicht frei abrufbar** (Forum-Anhang braucht Login). Daran hängen:
   - welche Verbraucher am geschalteten 3,3-V-Zweig (PE114) hängen
   - was PA_EN (PE113) konkret treibt
   - die Belegung des Kopfhörer-Steckers
   - ob RFID-RST (GPIO22) am RC522 wirkt
   - PE106/107/115
   - der USB-UART-Chip und die Auto-Reset-Schaltung
   - ob ein USB-/Lade-Status-Pin existiert

   → Vom Nutzer aus dem Forum laden lassen (eingeloggt) oder die angekündigte Veröffentlichung abwarten.
2. **ESP32-Chiprevision** (PSRAM-Erratum < rev3) am Gerät prüfen.
3. Das **Erratum GPIO-3.11** mit Wi-Fi-Powersave am PCA9555-INT (GPIO36) im Zephyr-Betrieb testen: Gibt es Phantom-Interrupts?
4. Ruhestrom im Deep-Sleep ist **nicht dokumentiert**.
5. Ist `ws2812-spi` auf SPI2 mit MOSI auf GPIO12 über die GPIO-Matrix ohne Konflikt mit dem SDHC-Slot 1 (IOMUX 14/15/2) einsetzbar? Plausibel, nicht verifiziert.
6. Für **LiPo-Betrieb** müssten die ESPuino-Standardschwellen angepasst werden, und der ADC sättigt bei 0 dB (§5). Für v1 ist LFP angenommen ([Forum]: LFP-Konfiguration auf dem Foto).
