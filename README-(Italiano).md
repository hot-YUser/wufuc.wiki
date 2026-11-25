> :exclamation: **It has been a while since this translation was updated and may be out of date or inaccurate for the current release. These translations are provided by volunteers and can be updated by anyone. If you would like to contribute and can translate the latest version of the official [README](https://github.com/hot-YUser/wufuc/blob/micro/README.md) it would be greatly appreciated.**

# wufuc

Disabilita il messaggio "Hardware non Supportato" in Windows Update, e ti permette di continuare a installare aggiornamenti sui sistemi Windows 7 e 8.1 con Intel Kaby Lake, AMD Ryzen, o altri processori non supportati.

## Downloads [![](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?sanitize=true)](../releases)

[**Clicca qui per l'ultima versione stabile**](../releases/latest)

 **Non funzionante finchè AppVeyor non aggiunge il supporto per WDK a Visual Studio 2017 ([appveyor/ci#1554](https://github.com/appveyor/ci/issues/1554))**

## Prefazione

Il changelog per Windows updates KB4012218 e KB4012219 include il seguente:

> Attivata il rilevamento della generazione del processore e supporto hardware quando il PC tenta di cercare o scaricare aggiornamenti attraverso Windows Update.

Questi aggiornamenti hanno segnato l'implementazione di un [cambio di politica](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/) annunciato un pò di tempo fa, dove Microsoft ha annunciato che non avrebbe supportato Windows 7 o 8.1 sulle nuove generazioni di processori Intel, AMD e Qualcomm. Questo era essenzialmente un grosso dito medio a chiunque decidesse di non "aggiornare" alla pila di :merda: fumante conosciuta come Windows 10, considerando specialmente che i periodi di supporto esteso per Windows 7 and 8.1 non finiranno fino al 4 Gennaio del 2020 e al 10 Gennaio del 2023 rispettivamente.

## Anche qualcuno con processori Intel e AMD precedenti ne è colpito!

Ho ricevuto segnalazione da utenti che le seguenti CPU sono bloccate dal ricevere aggiornamenti:

- [Intel Atom Z530](../issues/7)
- [Intel Atom D525](../issues/34)
- [Intel Core i5-M 560](../issues/23)
- [Intel Core i5-4300M](../issues/24)
- [Intel Pentium B940](../issues/63)
- [AMD FX-8350](../issues/32)
- [AMD Turion 64 Mobile Technology ML-34](../issues/80)

## Microsoft Cattiva!

Se sei interessato, puoi leggere il mio scritto originale alla scoperta della verifica delle CPU [qui](../../tree/old-kb4012218-19).

## Caratteristiche

- Attiva Windows Update su PC con processori non supportati.
- Scritto in C, il """"""miglior"""""" linguaggio di programmazione. :sunglasses:
- Software completamente gratis (e libero).
- Non modifica alcun file di sistema.
- Patching basato sul byte pattern, significa che solitamente continuerà a funzionare anche dopo nuovi aggiornamenti.
- Assolutamente zero dipendenze.

## Come Funziona

Praticamente, dentro ad un file di sistema chiamato `wuaueng.dll` ci sono due funzioni responsabili per la verifica della CPU: `IsDeviceServiceable(void)` e `IsCPUSupported(void)`. `IsDeviceServiceable` semplicemente chiama `IsCPUSupported` una volta, e poi riutilizza il risultato che riceve nelle chiamate seguenti. La mia patch approfitta di questo comportamento modificando un paio di valori booleani e praticamente facendo credere a Windows Update di aver già verificato il tuo processore, e il risultato è che era effettivamente supportato.

- L'installer registra wufuc come un Application Verifier provider personalizzato.
- Quando un processo `svchost.exe` parte, Windows PE loader carica automaticamente wufuc nello spazio del suo indirizzo virtuale.
- Dopodichè, wufuc controlla la riga di comando del processo in cui è stato caricato, poi installa qualche hook API quando necessario:

  - L'hook `RegQueryValueExW` è necessario per provvedere alla compatibilità dei tentativi di aggirare la verifica della CPU da terze parti. (see issue [#100](../issues/100))

- Se wufuc viene caricato da un processo `svchost.exe` non connesso a Windows Update, va in uno stato di quiescienza e nessun hook è applicato.

## Sponsors

### [Advanced Installer](http://www.advancedinstaller.com/)

I pacchetti d'installazione sono stati creati con Advanced Installer utilizzando una [licenza open source](http://www.advancedinstaller.com/free-license.html). L'interfaccia intuitiva e semplice di Advanced Installer mi ha permesso di creare rapidamente un installer completo con il minimo sforzo. [Dagli un'occhiata!](http://www.advancedinstaller.com/)

## Ringraziamenti Speciali

- Alex Ionescu ([@ionescu007](https://github.com/ionescu007)) per il suo [presentazione di *"Hooking Nirvana"* al REcon 2015](https://www.youtube.com/watch?v=bqU0y4FzvT0) e la sua corrispondente [repository di codice d'esempio](https://github.com/ionescu007/HookingNirvana). wufuc v0.8+ non sarebbe stato possibile senza il suo lavoro.
- Wen Jia Liu ([@wj32](https://github.com/wj32)) per il suo fantastico programma [Process Hacker](https://github.com/processhacker2/processhacker) che è stato assolutamete essenziale nello sviluppo di wufuc, ed anche per i suoi header [`phnt`](https://github.com/processhacker2/processhacker/tree/master/phnt).
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) per il suo algoritmo [`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp) da [x64dbg](https://github.com/x64dbg/x64dbg).
