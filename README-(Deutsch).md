# wufuc

[![All Releases](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?style=flat-square)](https://github.com/hot-YUser/wufuc/releases/latest)

[:us:](https://github.com/hot-YUser/wufuc/blob/micro/README.md) [:es:](https://github.com/hot-YUser/wufuc/wiki/README-(Espa%C3%B1ol)) [:fr:](https://github.com/hot-YUser/wufuc/wiki/README-(Fran%C3%A7ais)) [:it:](https://github.com/hot-YUser/wufuc/wiki/README-(Italiano)) [:hungary:](https://github.com/hot-YUser/wufuc/wiki/README-(Magyar)) [:brazil:](https://github.com/hot-YUser/wufuc/wiki/README-(Portugu%C3%AAs-Brasileiro)) [:ru:](https://github.com/hot-YUser/wufuc/wiki/README-(%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)) [:cn:](https://github.com/hot-YUser/wufuc/wiki/README-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) [:taiwan:](https://github.com/hot-YUser/wufuc/wiki/README-(%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87))

Das Tool schaltet die "Unsupported Hardware" Nachricht in Windows Update ab und erlaubt dir auf Windows 7 und 8.1 Systemen mit Intel Kaby Lake, AMD Ryzen oder anderen nicht unterstützten Prozessoren weiterhin Updates zu installieren.

## Downloads [![](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?sanitize=true)](../releases)

### Die neuste stabile Version kannst du [hier](../releases/latest) herunterladen!

Wenn du dich traust, kannst du von  die letzten instabilen Builds herunterladen. **Auf eigene Verantwortung!**

## Unterstützung :heart:

[**Hier kannst du Spenden!**](https://github.com/hot-YUser/wufuc/blob/micro/DONATE.md)

## Hintergrund

Der Changelog für die Windows Updates KB4012218 und KB4012219 enthielt folgendes:

> Enabled detection of processor generation and hardware support when PC tries to scan or download updates through Windows Update.

Damit wurde ein [Verfahrenswechel](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/) eingeleitet, den sie vor einiger Zeit verkündet hatten. Microsoft hatte verkündet, dass sie Windows 7 oder 8.1 auf Nächste Generation Intel, AMD und Qualcomm Prozessoren nicht mehr unterstützen werden.

Wer also nicht auf Windows 10 "upgraded" ist gea*****, obwohl der Erweiterte Support für Windows 7 und 8.1 bis zum 4. Januar 2020, respektiv zum 10. Januar 2023 läuft.

Das betrifft sogar Leute mit älteren Intel und AMD Prozessoren! Bisherige Meldungen:

- Intel Atom Z530
- Intel Atom D525
- Intel Core i5-M 560
- Intel Core i5-4300M
- Intel Core i7-4930K
- Intel Pentium B940
- AMD FX-6300
- AMD FX-8350
- AMD Turion 64 Mobile Technology ML-34

## Böses Microsoft!

Wenn du interessiert bist, kannst du meinen Artikel lesen wie ich den CPU Check herausgefunden habe -> [hier klicken](../tree/old-kb4012218-19).

## Wie funktioniert es?

Dies ist eine Zusammenfassung, was wufuc nach der Installation macht:

- Der Installer registriert einen geplanten Task der wufuc beim anmelden gestartet.
- Je nachdem wie Windows Update konfiguriert ist, wird wufuc:

- Danach wird wufuc ein paar Funktionen anfügen:

### Diverse Verbesserungen seit meiner Batchfile Methode:

- **Es werden keine Systemdateien mehr verändert!**
- Heuristisches patchen, wodurch der Patch auch nach updates funktionieren sollte.
- Es wird C benutzt!
- Keine externen Abhängigkeiten.

## Sponsoren

### [Advanced Installer](http://www.advancedinstaller.com/)

Die Installer-Pakete wurden mit Advanced Installer unter einer Open Source Lizenz erstellt. Die Intuitive und Freundliche Benutzeroberfläche von Advanced Installer hat es mir erlaubt einen vollwertigen Installer mit minimalem Aufwand zu erstellen. [Schaue es dir an!](http://www.advancedinstaller.com/)

## Viele dank an

- Wen Jia Liu ([@wj32](https://github.com/wj32)) [Process Hacker](https://github.com/processhacker2/processhacker), [phnt headers](https://github.com/processhacker2/processhacker/tree/master/phnt).
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) [x64dbg](https://github.com/x64dbg/x64dbg),[`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp).
- Tsuda Kageyu ([@TsudaKageyu](https://github.com/TsudaKageyu)) [minhook](https://github.com/TsudaKageyu/minhook).
