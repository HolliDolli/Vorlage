# Vorlage

Basisvorlagen für ESPHome-Projekte:

- `vorlage-d1.yaml`: Wemos D1 mini (ESP8266)
- `vorlage-lolin.yaml`: Lolin32 Lite (ESP32, ESP-IDF)
- `vorlage-nrf.yaml`: Pro Micro / SuperMini nRF52840 (Zigbee, siehe unten)
- `vorlage-h2.yaml`: Super Mini ESP32-H2 (Zigbee, siehe unten)

Enthalten (D1 und Lolin): WLAN mit drei Netzen und Fallback-Access-Point, API, OTA, Zeit aus Home Assistant und SNTP, Onboard-LED mit Signal- und Manuell-Modus sowie Diagnose-Entitäten (Version, IP, SSID, BSSID, Reset-Grund, WLAN-Signal, Uptime, Heap) und Buttons für Restart, Safe Mode und Factory Reset.

## Verwendung

1. Passende Vorlage unter dem neuen Projektnamen kopieren.
2. In `substitutions` die Werte `name` (Hostname, nur Kleinbuchstaben, Ziffern und Bindestrich) und `friendly_name` (Anzeigename in Home Assistant) anpassen.
3. `secrets.example.yaml` nach `secrets.yaml` kopieren und die Werte eintragen. `secrets.yaml` wird nicht eingecheckt.

## Onboard-LED

Nach dem Boot Signal-Modus: Die LED zeigt wie `status_led` den Zustand an (schnell blinken bei Fehler, langsam bei Warnung, z. B. ohne WLAN- oder API-Verbindung, sonst aus). Switch „LED manuell“ schaltet auf manuell, dann schaltet der Switch „LED“ die LED. Fällt im Manuell-Modus ein Fehler oder eine Warnung an, geht „LED manuell“ automatisch aus und die LED zeigt wieder den Status. Anders als `status_led` blinkt sie bei lang blockierenden Vorgängen nicht weiter.

## Vorlage NRF (Pro Micro / SuperMini nRF52840)

`vorlage-nrf.yaml` ist die Variante für den nRF52840 (nice!nano-Klon). Der Chip hat kein WLAN, die Anbindung an Home Assistant läuft per Zigbee über Zigbee2MQTT. Daher fehlen WLAN, API, OTA über Netz, Zeit aus Home Assistant/SNTP und die WLAN-Diagnose.

- Flashen: Board per USB anschließen, RST zweimal kurz gegen GND, dann `zephyr.uf2` aus `.esphome/build/<name>/.pioenvs/<name>/zephyr/` auf das Laufwerk kopieren oder `esphome upload` verwenden.
- Anlernen: Zigbee2MQTT „Permit join“ aktivieren, Gerät starten. Zigbee2MQTT ab 2.8.0 nötig, damit Namen mit Leerzeichen gehen.
- Nach jeder Änderung an Zigbee-Entitäten (Komponenten, Namen) das Gerät in Zigbee2MQTT entfernen, neu anlernen und neu interviewen.
- Pro Gerät höchstens 8 Endpunkte, jede über Zigbee sichtbare Entität (mit `name`) belegt einen. Über Zigbee gehen nur `sensor`, `binary_sensor`, `switch` und `number`; Entitäten nur mit `id` bleiben intern.
- Onboard-LED (P0.15): Nach dem Boot Signal-Modus – blinkt, solange das Gerät nicht im Zigbee-Netz ist, im Netz aus. Switch „LED manuell“ schaltet auf manuell, dann schaltet der Switch „LED“ die LED. Verliert das Gerät im Manuell-Modus das Netz, geht „LED manuell“ automatisch aus. Beide belegen je einen Endpunkt.
- Die Zigbee-Zeitquelle kennt auf dem nRF52 keine Zeitzone.
- Hängt Peripherie am VCC-Pin, muss die Schiene über P0.13 eingeschaltet werden: `power_supply:` mit `id: ext_vcc`, `pin: P0.13`, `enable_on_boot: true`, `enable_time: 500ms` (Zeit am eigenen Board messen).
- Bootet das Board nicht, `dcdc: false` unter `nrf52:` setzen. Passt der Standard-Bootloader nicht, `bootloader:` setzen (z. B. `adafruit_nrf52_sd140_v6`; Version steht in `INFO_UF2.TXT` auf dem UF2-Laufwerk).
- Gehen Boot-Meldungen im Log verloren: `logger: wait_for_cdc: true` (Setup wartet bis zu 10 s auf den USB-Port).
- Bei Boot-Schleife nach Konfig-Änderung `wipe_on_boot: true` setzen, flashen, danach wieder entfernen.

## Vorlage H2 (Super Mini ESP32-H2)

`vorlage-h2.yaml` ist die Zigbee-Variante für den ESP32-H2. Wie beim nRF52840 gibt es kein WLAN; Anbindung per Zigbee über Zigbee2MQTT, Router mit Dauerstrom.

- Flashen über USB (`esphome run` bzw. `esphome upload`); falls der Port nicht erscheint, BOOT gedrückt halten und RST kurz drücken.
- Kein OTA: Die Zigbee-Komponente hat kein OTA, der normale ESPHome-OTA braucht WLAN.
- Keine 8-Endpunkte-Grenze wie beim nRF52.
- Onboard-LED: RGB-LED (WS2812) an GPIO8, weiß mit 30 % Helligkeit. Signal-Modus und Switches „LED manuell“ und „LED“ wie bei der NRF-Vorlage.
- Die Zigbee-Zeitquelle läuft hier mit Zeitzone `Europe/Berlin`.

## Hinweise

- D1: `restore_from_flash` ist bewusst `false`: Der Flash hat nur begrenzt viele Schreibzyklen. Nur in Projekten aktivieren, die selten geänderte Einstellungen per `restore_value` speichern müssen.
- Bei zwei Zeitquellen muss jede Komponente mit `time_id` (z. B. `uptime`, `sun`) die Quelle ausdrücklich angeben. Zeitgesteuerte Auslöser (`on_time`) nur an einer der beiden Quellen festlegen, sonst lösen sie doppelt aus.
- `web_server` ist bewusst nicht enthalten, weil er auf dem ESP8266 viel Flash und RAM braucht.
- D1: `logger: baud_rate: 0` setzen, wenn die UART-Pins GPIO1/GPIO3 anderweitig genutzt werden.
