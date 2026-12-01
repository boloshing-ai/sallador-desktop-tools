# Sensus

**English** · [Русский](#русский)

A desktop widget with your PC's sensors: clocks, loads, memory, temperatures, fans, power and network. Show only what you need: every sensor can be turned on or off.

Version 1.3.2 · Developer: **Sallador**

<img src="../docs/sensus.png" width="340">

## What it shows

Without any extra software (SATA temperatures need administrator rights, see *Install*):

- **Processor:** effective clock (like Task Manager), load, processes, threads.
- **Memory:** load, used, free, virtual memory used and load, system cache.
- **Graphics card:** load, clock, memory clock, temperature, fan speed, video memory load and usage. On NVIDIA cards also power draw, TDP % and fan %.
- **Drives:** temperatures of NVMe drives and of SATA drives (read from SMART; a drive in standby shows **asleep** and is not woken up), free space on every drive.
- **Network:** download and upload speed for each network adapter.
- **System:** uptime, battery charge on laptops.

With **AIDA64** (optional), everything AIDA64 measures:

- CPU, motherboard, GPU hotspot and GPU memory temperatures;
- CPU, chassis and pump fans;
- CPU power and other power readings;
- voltages and currents.

Windows does not let ordinary programs read CPU and motherboard sensors without a kernel driver, so Sensus takes them from AIDA64. To enable this, in AIDA64 open **Preferences → Hardware Monitoring → External Applications** and turn on **Enable shared memory**. Sensus picks the sensors up automatically. AIDA64 sometimes stops publishing some drives (for example SATA drives) in its shared memory while still showing them itself; Sensus then keeps the row and shows **no data** until AIDA64 publishes the drive again.

## Features

- **Choose sensors.** Double-click the widget or choose **Choose sensors…** in the menu. A switch for every sensor, grouped like the widget.
- **Colour hints.** Temperatures turn yellow at 70 °C and red at 85 °C.
- **Refresh** every 1, 2 or 5 seconds.
- **One or two columns.** Menu → *Layout*: one column, two columns, or automatic (two columns only when one does not fit on the screen). Whatever still does not fit scrolls with the mouse wheel.
- **Windows 11 design.** Acrylic background, Mica settings window, rounded corners, Segoe UI Variable, light/dark theme and accent colour. Drag it anywhere; it stays on the desktop after *Show desktop* (Win + D). Optional "always on top".
- **Russian and English interface.**
- **Light on resources.** About 3 MB of RAM. Native C++ / Win32, no .NET or browser engine, no driver.

## Install

Run `Sensus_Setup_1.3.2.exe` from [Releases](../../../releases) and confirm the UAC prompt. It installs to `C:\Program Files\Sensus` and creates two Task Scheduler tasks (folder `Sallador`), so Sensus starts with administrator rights — needed for SATA SMART temperatures — without a UAC prompt each time. An older per-user installation is removed automatically. Uninstall from *Settings → Apps*.

Silent install:

```
Sensus_Setup_1.3.2.exe /S [/D=<folder>] [/nodesktop] [/noautostart] [/nolaunch]
uninstall.exe /uninstall /S
```

`Sensus.exe /demo` shows sample data.

## Build

Visual Studio 2022 (C++ workload) → run `build.bat`. It produces `bin\Sensus.exe` and `dist\Sensus_Setup_1.3.2.exe`.

Settings are stored in `HKCU\Software\Sallador\Sensus`.

---

<a id="русский"></a>

# Sensus

[English](#sensus) · **Русский**

Виджет для рабочего стола с датчиками компьютера: частоты, загрузка, память, температуры, вентиляторы, мощность и сеть. Показывает только то, что вам нужно: любой параметр можно включить или выключить.

Версия 1.3.2 · Разработчик: **Sallador**

## Что показывает

Без дополнительных программ (для температуры SATA-дисков нужны права администратора, см. «Установка»):

- **Процессор:** реальная частота (как в Диспетчере задач), загрузка, число процессов и потоков.
- **Память:** загрузка, занято, свободно, занято и загрузка виртуальной памяти, системный кэш.
- **Видеокарта:** загрузка, частота, частота видеопамяти, температура, обороты вентилятора, загрузка и объём занятой видеопамяти. На видеокартах NVIDIA ещё мощность, TDP в процентах и вентилятор в процентах.
- **Накопители:** температура NVMe-дисков и SATA-дисков (читается из SMART; спящий диск показывается как **«сон»** и не будится), свободное место на каждом диске.
- **Сеть:** скорость загрузки и отдачи для каждого сетевого адаптера.
- **Система:** время работы, заряд батареи на ноутбуках.

С **AIDA64** (по желанию) — всё, что измеряет AIDA64:

- температуры процессора, материнской платы, горячей точки и памяти видеокарты;
- вентиляторы процессора, корпуса и помпы;
- мощность процессора и другие показатели питания;
- напряжения и токи.

Windows не даёт обычным программам читать датчики процессора и материнской платы без драйвера ядра, поэтому Sensus берёт их из AIDA64. Чтобы это включить, в AIDA64 откройте **Настройки → Аппаратный мониторинг → Внешние приложения** и включите **общую память** (Enable shared memory). Sensus подхватит датчики автоматически. Иногда AIDA64 перестаёт передавать в общую память часть дисков (например, SATA), хотя сама их показывает; тогда Sensus оставляет строку и пишет **«нет данных»**, пока AIDA64 снова не начнёт их передавать.

## Возможности

- **Выбор параметров.** Двойной щелчок по виджету или пункт меню **«Выбрать параметры…»**. Для каждого датчика есть переключатель; датчики сгруппированы так же, как в виджете.
- **Цветовые подсказки.** Температура становится жёлтой при 70 °C и красной при 85 °C.
- **Обновление** каждые 1, 2 или 5 секунд.
- **В один или два ряда.** Меню → «Расположение»: в один ряд, в два ряда или автоматически (два ряда, только если в один не помещается). То, что всё равно не помещается, прокручивается колесом мыши.
- **Дизайн Windows 11.** Подложка Acrylic, окно параметров с Mica, скруглённые углы, Segoe UI Variable, светлая/тёмная тема и акцентный цвет. Виджет можно перетащить куда угодно; он остаётся на рабочем столе после «Свернуть все окна» (Win + D). Можно закрепить поверх всех окон.
- **Интерфейс на русском и английском.**
- **Экономный.** Около 3 МБ памяти. Нативный C++ / Win32, без .NET, браузерного движка и драйверов.

## Установка

Запустите `Sensus_Setup_1.3.2.exe` из [Releases](../../../releases) и подтвердите запрос UAC. Программа ставится в `C:\Program Files\Sensus` и создаёт два задания в Планировщике (папка `Sallador`): так Sensus запускается с правами администратора — они нужны для температуры SATA-дисков из SMART — без запроса UAC при каждом запуске. Старая установка в профиль пользователя удаляется автоматически. Удаление — «Параметры → Приложения».

Тихая установка:

```
Sensus_Setup_1.3.2.exe /S [/D=<папка>] [/nodesktop] [/noautostart] [/nolaunch]
uninstall.exe /uninstall /S
```

`Sensus.exe /demo` показывает пример данных.

## Сборка

Visual Studio 2022 (компонент C++) → запустите `build.bat`. Получите `bin\Sensus.exe` и `dist\Sensus_Setup_1.3.2.exe`.

Настройки хранятся в `HKCU\Software\Sallador\Sensus`.
