# Nieuwe firmware op de OSBee krijgen

Dit moet je zelf lokaal doen — vanaf deze cloud-omgeving is er geen netwerkpad
naar `192.168.2.11` (jouw wifi) en al helemaal geen USB-poort.

## 1. Repo lokaal klaarzetten

```
git clone https://github.com/KLoos1123/OSBeeWiFi-Firmware.git
cd OSBeeWiFi-Firmware
git checkout claude/osbee-interface-weather-6hzdxo   # of main, zodra de PR gemerged is
```

## 2. Toolchain (eenmalig)

- [VS Code](https://code.visualstudio.com/) + de **PlatformIO**-extensie.
- [Node.js](https://nodejs.org/) (LTS) — nodig voor de HTML-compressiestap.
- In de `OSBeeWiFi`-map: `npm install html-minifier-terser`.

De vroegere losse "html2raw"-tool bestaat niet meer in deze firmwareversie:
het HTML→PROGMEM-compressiestapje (`compress_htmls.mjs`) draait automatisch
mee als PlatformIO-prebuildstap, dus je hoeft er verder niks voor te doen.

## 3. Builden

Open de `OSBeeWiFi`-map (niet de repo-root) in VS Code als PlatformIO-project,
en klik **PlatformIO: Build** (vinkje onderin de statusbalk).

**Let op:** ik heb dit alleen kunnen valideren tot en met de HTML-compressie
(die werkt gegarandeerd — `node compress_htmls.mjs` heb ik hier echt
uitgevoerd). De volledige C++-build (ESP8266-platform + libraries) kon ik
in deze cloud-omgeving niet afmaken: één library-download werd geblokkeerd
door het netwerkbeleid van deze sessie, niet door de firmware zelf. Bij jou
thuis, met gewoon internet, zou dat probleem er niet moeten zijn, maar ik kan
niet garanderen dat de build in één keer foutloos doorloopt totdat jij het
zelf probeert.

Na een geslaagde build staat het resultaat in `.pio/build/d1_mini/firmware.bin`.

## 4. Flashen — OTA (aanbevolen, draadloos)

1. Ga naar `http://192.168.2.11/update` (of klik "Firmware Update" op de
   OSBee-hoofdpagina).
2. Upload `firmware.bin` via dat scherm.
3. Wacht tot het apparaat herstart (LCD blijft even donker/herstart).

`platformio.ini` heeft geen OTA-uploadconfiguratie (geen `upload_protocol =
espota`) — PlatformIO's eigen "Upload"-knop gaat dus over USB, niet OTA. Voor
draadloos moet je het `.bin`-bestand dus handmatig via de webinterface
uploaden, zoals hierboven.

## 5. Flashen — USB (terugval, als OTA faalt)

1. CH340-driver installeren (Windows/Mac; op Linux meestal niet nodig, wel
   root-rechten of een udev-regel voor `1a86:7523`).
2. OSBee in bootloader-modus: USB-kabel LOSKOPPELEN, pushbutton op de OSBee
   ingedrukt houden, kabel weer aansluiten, dan pas loslaten. LED blijft aan,
   LCD blijft donker — lukt dat niet, opnieuw proberen.
3. In VS Code: PlatformIO's "Upload" (gebruikt de USB-serial-instellingen die
   al in `platformio.ini` staan).

## 6. Testchecklist na het flashen

- [ ] Hoofdpagina laadt, status klopt (firmwareversie, zone-status)
- [ ] Zone 1 en zone 2 handmatig starten werkt
- [ ] Stop-knop (index.html, indien aanwezig) fysiek verifiëren — nergens
      gedocumenteerd of `dur=0` een lopende zone echt stopt
- [ ] Nieuw programma aanmaken via `/program`, per zone een duur instellen,
      opslaan, en verifiëren dat het ook echt op tijd start
- [ ] "Nu draaien" en "Verwijderen" op een bestaand programma testen
