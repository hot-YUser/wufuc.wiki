# wufuc

[![All Releases](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?style=flat-square)](https://github.com/hot-YUser/wufuc/releases/latest)

[:us:](https://github.com/hot-YUser/wufuc/blob/micro/README.md) [:es:](https://github.com/hot-YUser/wufuc/wiki/README-(Espa%C3%B1ol)) [:fr:](https://github.com/hot-YUser/wufuc/wiki/README-(Fran%C3%A7ais)) [:it:](https://github.com/hot-YUser/wufuc/wiki/README-(Italiano)) [:hungary:] [:brazil:](https://github.com/hot-YUser/wufuc/wiki/README-(Portugu%C3%AAs-Brasileiro)) [:ru:](https://github.com/hot-YUser/wufuc/wiki/README-(%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)) [:cn:](https://github.com/hot-YUser/wufuc/wiki/README-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) [:taiwan:](https://github.com/hot-YUser/wufuc/wiki/README-(%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87))

Kikapcsolja a Windows Update "Unsupported Hardware/Nem támogatott hardver" jelentését, és lehetővé teszi a frissítések telepítését Intel Kaby Lake, AMD Ryzen, vagy más nem támogatott processzoros Windows 7 és 8.1 rendszereken.

## Letöltések [![](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?sanitize=true)](../releases)

### A legfrissebb stabil verziót [itt](../releases/latest) találod!

A legfrissebb build-eket  találod. Tartalmazhat hibákat, ne irj hibajelentést ezekre a verziókra.

## Szponzorok

### [Advanced Installer](http://www.advancedinstaller.com/)

A telepítő csomagok Advanced Installerel lettek elkészítve, open source licenc alatt. Az Advanced Installer program intuitív és barátságos UI-jával gyorsan és kényelmesen el tudtam készíteni a telepítőt. [Nézd meg!](http://www.advancedinstaller.com/)

## Előszó

Az KB4012218 és KB4012219 kódszámú Windows frissítések leírása ezeket az információkat tartalmazta:

> Enabled detection of processor generation and hardware support when PC tries to scan or download updates through Windows Update.

Ez a frissítés lényegében egy [filozófiavĺtást](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/) jelentett, hogy a Microsoft nem fogja támogatni a Windows 7 vagy 8.1 következő generációs Intel, AMD és Qualcomm processzoron.

Pár felhasználónál régebbi Intel és AMD processors is érintettek! A következő processzorokról kaptunk eddig jelentést, hogy úgyszintén ki lettek zárva a frissítésekből:

- Intel Atom Z530
- Intel Atom D525
- Intel Core i5-M 560
- Intel Core i5-4300M
- Intel Core i7-4930K
- Intel Pentium B940
- AMD FX-6300
- AMD FX-8350
- AMD Turion 64 Mobile Technology ML-34

A szerző véleményéről evvel kapcsolatban legjobban az angol verzióból informálódhattok.

## Rossz Microsoft!

Ha érdekelnek a részletek, [itt](../tree/old-kb4012218-19) olvashatsz tovább.

## Hogy működik?

A wufuc a következő séma alapján dolgozik:

- A telepítő regisztrál egy munkacsomagot, ami a rendszer bootolásakor indul el.
- A Windows Update service konfigurálásától függően a wufuc:

  -  **Saját folyamat**: megvárja a Windows Update szervízfolyamat indulását ś utána fészkelődik be.

- A wufuc ezeket a függvényeket alakítja át:

  -  `RegQueryValueExW` a kompatibiltást biztosítja UpdatePack7R2. Ez nem aktív ha a `wuauserv` saját folyamatban fut.

## Szponsorok

### [Advanced Installer](https://www.advancedinstaller.com/)

A telepítő csomag Advanced Installerel lett készítve [open source license](http://www.advancedinstaller.com/free-license.html). Próbáld ki!

## Special thanks

- Wen Jia Liu ([@wj32](https://github.com/wj32)) [Process Hacker](https://github.com/processhacker2/processhacker), [phnt headers](https://github.com/processhacker2/processhacker/tree/master/phnt).
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) [x64dbg](https://github.com/x64dbg/x64dbg),[`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp).
- Tsuda Kageyu ([@TsudaKageyu](https://github.com/TsudaKageyu)) [minhook](https://github.com/TsudaKageyu/minhook).
