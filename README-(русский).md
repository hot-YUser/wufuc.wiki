# wufuc

[![All Releases](https://img.shields.io/github/downloads/hot-YUser/wufuc/total.svg?style=flat-square)](https://github.com/hot-YUser/wufuc/releases/latest)

Отключает сообщение "Оборудование не поддерживается" в Windows Update, и позволяет продолжать устанавливать обновления на системах Windows 7 и 8.1 с процессорами Intel Kaby Lake, AMD Ryzen, и другими не поддерживаемыми.

## Загрузки

**[Последние стабильные сборки](https://github.com/hot-YUser/wufuc/releases/latest) - Большинству подойдёт эта версия.**

## Пожертвование :heart:

[**Нажмите здесь для вариантов пожертвований!**](https://github.com/hot-YUser/wufuc/blob/micro/DONATE.md)

## Предпосылки

Примечания к выпуску для обновлений Windows KB4012218 и KB4012219 включает следующее:

> Включено распознавание поддержки поколения процессоров и оборудования когда ПК пытается скачать обновления через Windows Update.

Эти обновления знаменуют [смену политики](https://blogs.windows.com/windowsexperience/2016/01/15/windows-10-embracing-silicon-innovation/), анонсированную некоторое время назад, где Microsoft объявила, что больше не будет поддерживать Windows 7 или 8.1 для следующих поколений процессоров Intel, AMD и Qualcomm.

По существу, это то же, что показать средний палец всем, кто решит не "обновляться" до Windows 10, особенно учитывая то, что расширенный период поддержки для Windows 7 и 8.1 не закончится до 4 января 2020 и 10 января 2023 соответственно.

Это затронуло даже людей с более старыми процессорами Intel и AMD! Я получил отчеты пользователей о том, что на компьютерах со следующими процессорами было заблокировано получение обновлений:

- Intel Atom Z530
- Intel Atom D525
- Intel Core i5-M 560
- Intel Core i5-4300M
- Intel Core i7-4930K
- Intel Pentium B940
- AMD FX-6300
- AMD FX-8350
- AMD Turion 64 Mobile Technology ML-34

## Плохая Microsoft!

Если вам интересно, можете прочитать мою оригинальную записку об обнаружении проверки процессора [здесь](https://github.com/hot-YUser/wufuc/tree/old-kb4012218-19).

Версия tl;dr в основном, находится внутри системного файла с именем `wuaueng.dll`, и для проверки ЦП используются две функции: `IsDeviceServiceable(void)` и `IsCPUSupported(void)`. `IsDeviceServiceable` просто вызывает `IsCPUSupported` один раз, а затем повторно использует результат, который он получает при последующих вызовах.

## Возможности

- Включает Windows Update на ПК с неподдерживаемыми процессорами.
- Написано на языке C, лучшем языке программирования. :sunglasses:
- Полностью бесплатное (как свобода) программное обеспечение.
- Не модифицирует системные файлы.
- Основанный на байт-шаблоне, что означает, что с большой вероятностью он будет работать даже после появления новых обновлений.
- Абсолютно нет внешних зависимостей.

## Часто задаваемые вопросы

См. [FAQ.md](https://github.com/hot-YUser/wufuc/blob/micro/FAQ.md).

## Как это работает

Это краткое описание того, что делает wufuc при его установке:

- Установщик регистрирует запланированное задание, которое автоматически запускает wufuc при загрузке системы/входе в систему.
- В зависимости от того, как настроена служба Windows Update, wufuc будет:

  -  **Собственный процесс**: дожидается запуска службы обновления Windows, а затем внедряется в неё.

- После внедрения, wufuc перехватывает некоторые функции, если это необходимо:

  - Хук `RegQueryValueExW` необходим для обеспечения совместимости с UpdatePack7R2. Этот хук не применяется, когда `wuauserv` настроен на запуск в своем собственном процессе.

## Спонсоры

### [Advanced Installer](https://www.advancedinstaller.com/)

Пакеты установщика создаются с помощью Advanced Installer используя лицензию с [открытым исходным кодом](http://www.advancedinstaller.com/free-license.html). Интуитивно понятный и удобный пользовательский интерфейс Advanced Installer позволил мне быстро создать полную установку с минимальными усилиями. Проверьте это!

## Особая благодарность

- Wen Jia Liu ([@wj32](https://github.com/wj32)) за его потрясающую программу [Process Hacker](https://github.com/processhacker2/processhacker), а также за [phnt headers](https://github.com/processhacker2/processhacker/tree/master/phnt).
- Duncan Ogilvie ([@mrexodia](https://github.com/mrexodia)) за [x64dbg](https://github.com/x64dbg/x64dbg), его алгоритм [`patternfind.cpp`](https://github.com/x64dbg/x64dbg/blob/development/src/dbg/patternfind.cpp), и шаблон решения, который я адаптировал для этого проекта.
- Tsuda Kageyu ([@TsudaKageyu](https://github.com/TsudaKageyu)) за отличную библиотеку [minhook](https://github.com/TsudaKageyu/minhook).
