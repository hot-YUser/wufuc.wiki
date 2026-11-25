# wufuc

[![Todas las versiones](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?style=flat-square)](https://github.com/hot-YUser/wufuc/releases/latest)

[:us:](https://github.com/hot-YUser/wufuc/blob/micro/README.md) [:de:](https://github.com/hot-YUser/wufuc/wiki/README-(Deutsch)) [:fr:](https://github.com/hot-YUser/wufuc/wiki/README-(Fran%C3%A7ais)) [:it:](https://github.com/hot-YUser/wufuc/wiki/README-(Italiano)) [:hungary:](https://github.com/hot-YUser/wufuc/wiki/README-(Magyar)) [:brazil:](https://github.com/hot-YUser/wufuc/wiki/README-(Portugu%C3%AAs-Brasileiro)) [:ru:](https://github.com/hot-YUser/wufuc/wiki/README-(%D1%80%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9)) [:cn:](https://github.com/hot-YUser/wufuc/wiki/README-(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) [:taiwan:](https://github.com/hot-YUser/wufuc/wiki/README-(%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87))

Deshabilita el mensaje de “Hardware No Soportado” en Windows Update, y permite continuar instalando actualizaciones en sistemas Windows 7 y Windows 8.1 con Procesador Intel Kaby Lake, AMD Ryzen u otros procesadores no soportados.

## Descargas [![](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg)](../../releases)

**[Click aquí para última versión estable](../releases/latest) - La mayoría de la gente querrá esta versión.**

## Prefacio

El registro de cambios para las actualizaciones de Windows KB4012218 y KB4012219 incluyen lo siguiente:

> Habilita la detección de la generación del procesador y soporte de Hardware cuando la PC intenta buscar o descargar actualizaciones a través de Windows Update

Estas actualizaciones marcaron la implementación de un [cambio de política](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/) que fue anunciado hace un tiempo atrás, donde Microsoft declaró que no darían soporte para Windows 7 o 8.1 en procesadores de la siguiente generacion generación de Intel, AMD o Qualcomm.

Esto fue básicamente una gran "jodete" a cualquiera que decidiera no "actualizar" sus sistemas a Windows 10, especialmente considerando que el soporte extendido para Windows 7 y 8.1 no termina hasta Enero 4 del 2020 y Enero 10 del 2023 respectivamente.

## Algunas personas con procesadores antiguos Intel y AMD también están siendo afectados!

He recibido reportes de los siguientes CPUs que han sido bloqueados de recibir actualizaciones:

- [Intel Atom Z530](../issues/7)
- [Intel Atom D525](../issues/34)
- [Intel Core i5-M 560](../issues/23)
- [Intel Core i5-4300M](../issues/24)
- [Intel Pentium B940](../issues/63)
- [AMD FX-8350](../issues/32)
- [AMD Turion 64 Mobile Technology ML-34](../issues/80)

## Microsoft Malo!

Si estas interesado, puedes leer mi artículo original después de descubrir el chequeo de CPU [aquí (en ingles)](../tree/old-kb4012218-19).

Básicamente, dentro del archivo de sistema llamado `wuaueng.dll` hay dos funciones responsables del chequeo de CPU: `IsDeviceServiceable(void)` y `IsCPUSupported(void)`.

`IsDeviceServiceable` simplemente llama a `IsCPUSupported` una vez, y entonces re-usa el resultado que recibe en subsecuentes llamadas.

## Características

- Habilita Windows Update en PCs con Procesadores no Soportados.
- Escrito en C, el mejor lenguaje de programación :sunglasses:
- Completamente software gratis.
- No modifica archivos de sistema.
- Parcheo basado en patrones de Byte, lo que significa que usualmente continuará trabajando incluso si salen nuevas actualizaciones.
- Absolutamente cero dependencias.

## Como funciona

Esta es una explicación básica de que hace wufuc cuando lo instalas:

- El instalador registra a wufuc como una tarea programada que inicia automáticamente al arrancar el equipo/al inicio de sesión del usuario.
- Dependiendo como este el servicio de Windows Update configurado para funciona, wufuc intervendrá de una de las siguientes maneras:

-  **Proceso compartido**: Se insertara a si mismo al servicio de hospedaje de procesos sobre el que Windows Update funciona cuando inicie.
-  **Proceso propio**: Esperara a que el servicio de Windows Update inicie y se insertara en el mismo.

Una vez insertado, wufuc reemplaza alguna de las siguientes funciones según sea necesario:

Si wufuc es cargado por un proceso `svchost.exe` que no está relacionado con Windows Update, entonces se pone en un estado inactivo y los ganchos no son aplicados.

## Sponsors

### [Advanced Installer](https://www.advancedinstaller.com/)

Los paquetes de instalación son creados con Advanced Installer usando una [licencia de código abierto](http://www.advancedinstaller.com/free-license.html). La interfaz de usuario intuitiva y amigable de Advanced Installer me permitió crear un instalador completo rápidamente con el mínimo esfuerzo. Pruebenlo!

## Agradecimientos especiales

- Wen Jia Liu ([@wj32](https://github.com/wj32)) por su increíble programa [Process Hacker](https://github.com/processhacker2/processhacker) el cual ha sido absolutamente instrumental en el desarrollo de wufuc, y también por sus cabeceras [`phnt`](https://github.com/processhacker2/processhacker/tree/master/phnt).
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) por su algoritmo [`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp) de [x64dbg](https://github.com/x64dbg/x64dbg) y su plantilla para reportar problemas que adapte para este proyecto.
- Tsuda Kageyu ([@TsudaKageyu](https://github.com/TsudaKageyu)) por su excelente libreria [minhook](https://github.com/TsudaKageyu/minhook).
