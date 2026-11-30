# Huawei MediaPad T5 — Installationsanleitung für Intel-macOS

[English version](README.md) | **Deutsch**

**Erfolgreich auf einem AGS2-L09 getestet:** dauerhafte Bootloader-Entsperrung, TWRP, LineageOS 18.1 (Android 11), Google Play Store und SD-Karteneinrichtung. Ohne Windows, Linux-VM oder Homebrew. Das Tablet läuft laut Besitzer deutlich flüssiger.

## 1. Testumgebung und Hinweise

- Huawei MediaPad T5 AGS2-L09 (Agassi), Kirin 659, originales EMUI 8.0.0.
- Intel-Mac, Darwin 24.6.0, virtuelle Python-3.15-Umgebung, Apple Command Line Tools.
- Android SDK Platform-Tools, plattformübergreifende PotatoNV-Implementierung, Huawei USB Update Tool.
- Inoffizieller Erfahrungsbericht für ein einzelnes Gerät, keine allgemeine Kompatibilitätsgarantie. Entsperren und Formatieren löschen Daten. Vorher sichern. Falsche Loader, Recovery-Dateien oder Partitionen können das Gerät unbrauchbar machen.
- ROM und Google-Apps stammen aus 2022 und sind sicherheitstechnisch nicht aktuell. Banking-Apps, LTE, Kameras, DRM und weitere Hardwarefunktionen wurden nicht systematisch getestet.

## 2. Werkzeuge und Quellen

- [PotatoNV – Originalprojekt](https://github.com/kitsuned/PotatoNV)
- [Huawei USB Update Tool](https://github.com/Dlltec/huawei-usbupdate-tool)
- [libusb 1.0.30](https://github.com/libusb/libusb/releases/tag/v1.0.30)
- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [Installationsanleitung für das MediaPad T5](https://ministryofsolutions.com/huawei-mediapad-t5-lineage-18-android-11-ags2-w09-l09/)
- [LineageOS 18.1 Prague herunterladen](https://sourceforge.net/projects/darkjoker360-developements/files/Huawei/P8%20Lite%202017/Android-11/LineageOS/lineage-18.1-20220523-UNOFFICIAL-prague.img.xz/download)

Die genaue URL und Revision der plattformübergreifenden PotatoNV-Version wurden nicht festgehalten. Der lokale Ordner hieß `PotatoNV-crossplatform` und enthielt das Python-Modul `usrlock` mit der Option `--skip-bootloader`. Das originale Windows-Programm ersetzt dieses Python-Modul nicht. Vor Beginn die passende Crossplatform-Implementierung beschaffen und deren Hinweise zu Abhängigkeiten beachten. Die Befehle dokumentieren die funktionierende Umgebung, nicht eine lückenlos reproduzierbare Neuinstallation.

## 3. USB-Kommunikation unter macOS

Das Huawei-Gerät erschien im USB-Bootmodus als `12d1:3609` (HISILICON USB SER), aber macOS legte keinen seriellen Anschluss an. Direkter USB-Zugriff über libusb funktionierte.

libusb lokal kompilieren:

```sh
cd ~/Downloads
curl -fLO https://github.com/libusb/libusb/releases/download/v1.0.30/libusb-1.0.30.tar.bz2
tar -xjf libusb-1.0.30.tar.bz2
cd libusb-1.0.30
./configure --prefix="$HOME/.local"
make && make install
```

Huawei USB Update Tool kompilieren:

```sh
cd ~/Downloads
git clone https://github.com/Dlltec/huawei-usbupdate-tool.git
cd huawei-usbupdate-tool
make CXXFLAGS="-std=c++17 -Wall -Wextra -O2 -DB921600=921600 -I$HOME/.local/include -I$HOME/.local/include/libusb-1.0" LDFLAGS="-L$HOME/.local/lib -lusb-1.0 -lz"
./huawei_dload --test
```

Alle Protokoll-Selbsttests waren erfolgreich. Die Include-Pfade beheben die fehlende libusb.h, das Makro die fehlende Definition B921600 und -lz die zlib-Linkerfehler.

## 4. Bootloader entsperren

Der Hardware-USB-Downloadmodus wurde über den Testpoint des Geräts aktiviert. Die genaue Kontaktposition und Reihenfolge des Akkuanschlusses wurden nicht zuverlässig dokumentiert. Deshalb die modellspezifische Originalanleitung beachten und keine beliebigen Kontakte überbrücken.

Die direkte USB-Versionsabfrage lieferte `U` (0x55). Das USB-Tool übertrug erfolgreich die beiden originalen PotatoNV-Loader-Images aus `hisi65x_a`. In der ersten Fastboot-Sitzung wurde unlocked angezeigt, die Entsperrung war jedoch nur temporär. Nach Neustart meldete der originale Bootloader wieder locked.

Der zweite Schritt der Crossplatform-Version von PotatoNV scheiterte zunächst in `fastbootpy` bei `detach_kernel_driver` mit USBError 13 (fehlende Berechtigung). Das Ausführen der Python-Anwendung mit Administratorrechten und der lokal installierten libusb-Bibliothek löste den Fehler. Das Programm meldete erfolgreiche Schreibzugriffe auf USRKEY und WVLOCK sowie `Bootloader code updated`. Anschließend akzeptierte der originale Bootloader den neu festgelegten 16-stelligen Entsperrcode und führte einen Werksreset durch.

Nach dem Zurücksetzen wurde das Tablet ausgeschaltet und bei gedrückter Leiser-Taste per USB angeschlossen. Eine neue Fastboot-Sitzung bestätigte die dauerhafte Entsperrung:

```sh
cd ~/Downloads/platform-tools
./fastboot devices
./fastboot oem get-bootinfo
```

Erwartete Ausgabe: `(bootloader) unlocked`.

Für die eigentliche Loader- und Entsperrprozedur bitte die Originaldokumentation von PotatoNV und die entsprechende Crossplatform-Implementierung beachten. Persönlicher Entsperrcode und Gerätekennungen werden nicht veröffentlicht.

## 5. Android 11 vorbereiten

Verwendete Dateien:

- `lineage-18.1-20220523-UNOFFICIAL-prague.img.xz`
- `TWRP_3.4.0-0-warsaw_DarkJoker360_20200611.img`
- `Huawei-Decrypt-Emui_8.zip`
- `open_gapps-arm64-11.0-pico-20220215.zip`

Recovery und ZIP-Dateien stammen aus der oben verlinkten MediaPad-T5-Anleitung. In diesem Repository werden keine fremden Programmdateien weiterverbreitet.

Falls xz unter macOS fehlt, kann Python mit lzma-Unterstützung verwendet werden:

```sh
cd ~/Downloads
python3 -c "import lzma, shutil; f='lineage-18.1-20220523-UNOFFICIAL-prague.img'; shutil.copyfileobj(lzma.open(f+'.xz','rb'),open(f,'wb'))"
ls -lh lineage*.img
```

Das entpackte Image hatte eine Größe von 2.418.761.728 Byte.

## 6. TWRP installieren

Das dauerhaft entsperrte Tablet muss sich im normalen Fastboot-Modus befinden:

```sh
cd ~/Downloads/platform-tools
./fastboot devices
sudo ./fastboot -S 0 flash recovery_ramdisk "$HOME/Downloads/Mediapad-T5-Lineage-Tools/TWRP_3.4.0-0-warsaw_DarkJoker360_20200611.img"
```

Sending und Writing meldeten jeweils OKAY. Gewöhnliche Fastboot-Befehle hingen teilweise. Der obige Befehl funktionierte. Warnungen zur super-Partition und zum AVB-Footer verhinderten in diesem konkreten Test den Schreibvorgang nicht.

Zum Starten der Recovery während eines Neustarts die Lauter-Taste gedrückt halten und das USB-Kabel abziehen, sobald der Bildschirm schwarz wird. Wenn das originale Android noch startet, funktioniert alternativ das Aktivieren von USB-Debugging mit anschließendem `./adb reboot recovery`. Erscheint die EMUI-Recovery, wurde TWRP nicht gestartet. Erneutes Flashen der Recovery mit unmittelbar anschließendem Neustart bei gedrückter Lauter-Taste funktionierte im späteren Test ebenfalls.

## 7. Entschlüsselungspaket und Partitionen vorbereiten

In TWRP funktionierte **Advanced > ADB Sideload**, obwohl normales ADB unauthorized meldete. Zuerst Sideload am Tablet starten.

```sh
./adb devices
./adb sideload "$HOME/Downloads/Mediapad-T5-Lineage-Tools/Huawei-Decrypt-Emui_8.zip"
```

Das Gerät muss als sideload angezeigt werden. Das Terminal meldete Total xfer: 2.00x. Zusätzlich immer das Installationsergebnis in der Recovery kontrollieren.

Bei der ersten Installation wurde entsprechend der modellspezifischen Anleitung unter Advanced Wipe Folgendes gelöscht: Dalvik/ART Cache, Cache, Data, Internal Storage und System. **Vendor und MicroSD nicht löschen!** Dadurch werden das bisherige Betriebssystem und Benutzerdaten entfernt. Vorher sicherstellen, dass alle benötigten Dateien auf dem Mac vorhanden sind.

In TWRP Reboot > Bootloader auswählen und vor dem Flashen prüfen, ob Fastboot das Gerät erkennt.

## 8. LineageOS flashen

```sh
cd ~/Downloads/platform-tools
./fastboot devices
sudo ./fastboot -S 0 flash system "$HOME/Downloads/lineage-18.1-20220523-UNOFFICIAL-prague.img"
```

Im Test wurde das Image in sechs Sparse-Übertragungen aufgeteilt. Alle sechs Sending- und Writing-Vorgänge meldeten OKAY. Gesamtdauer: ungefähr 94 Sekunden. Die anfänglichen super-, AVB- und Sparse-Header-Warnungen verhinderten in diesem Fall die erfolgreiche Übertragung nicht. Tatsächliche FAILED-Meldungen beim Schreiben dürfen nicht ignoriert werden.

### Entscheidende Lösung für den Bootloop

Der erste Systemstart schlug fehl und führte zurück in die EMUI-Recovery. Nach dem erneuten Start von TWRP wurde das Problem durch **Wipe > Format Data**, Eingabe von `yes` und anschließenden Neustart behoben.

Format Data unterscheidet sich von Advanced Wipe. Die Formatierung löscht Benutzerdaten und kann als internen Speicher eingerichtete SD-Karten betreffen. System und Vendor nicht erneut löschen.

Wenn TWRP anbietet, seine eigene App zu installieren, **Do Not Install** auswählen.

## 9. Google Play Store installieren

Open GApps ARM64 Android 11 Pico funktionierte. Google-Apps sollten normalerweise vor dem ersten Systemstart installiert werden. In diesem Test wurden sie nachträglich mit einem TWRP-Werksreset vor dem Sideload hinzugefügt. Vorher Daten sichern, besonders bei als internem Speicher eingebundenen SD-Karten.

In TWRP erneut Advanced > ADB Sideload starten:

```sh
./adb sideload "$HOME/Downloads/Mediapad-T5-Lineage-Tools/open_gapps-arm64-11.0-pico-20220215.zip"
```

Erfolgreiche Installation am Tablet überprüfen, Reboot System auswählen und die optionale TWRP-App ablehnen. Der Besitzer bestätigte, dass der Google Play Store funktioniert.

## 10. Endergebnis und Einschränkungen

- Dauerhafte Bootloader-Entsperrung nach Neustart bestätigt.
- TWRP-Recovery funktioniert.
- Android 11 / LineageOS 18.1 läuft.
- Bootloop durch Format Data behoben.
- Google Play Store funktioniert.
- SD-Karte eingerichtet; genaue Konfiguration als interner Speicher nicht dokumentiert.
- Spürbar flüssigerer Betrieb laut Besitzer.

Dies ist ein Erfahrungsbericht, kein offizieller Support. Exakte Tool-Revisionen, Prüfsummen und Hardwaretests sind nicht vollständig dokumentiert. Downloads und Modellkompatibilität eigenständig prüfen. Ein Backup des funktionierenden Systems anlegen.

## Danksagung und Lizenz

Vielen Dank an die Entwickler und Mitwirkenden von PotatoNV, Huawei USB Update Tool, TWRP, DarkJoker360/LineageOS, Open GApps und der MediaPad-T5-Anleitung.

Die eigene Dokumentation steht unter [CC BY 4.0](LICENSE.md). Fremde Software behält ihre jeweiligen Lizenzen.
