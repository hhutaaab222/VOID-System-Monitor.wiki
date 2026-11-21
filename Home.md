<h1><span>VOID System Monitor</span></h1><blockquote><p><span>A lightweight terminal-based system monitoring utility written in Python.</span></p></blockquote><p><strong><span>VOID</span></strong><span> — это консольная утилита для мониторинга системных ресурсов компьютера в реальном времени. Она предоставляет информацию о загрузке процессора, оперативной памяти, дисковом пространстве, температуре CPU и характеристиках системы.</span></p><p><span>Проект ориентирован на минимализм, производительность и удобство использования, с интерфейсом в стиле тёмного терминала и неоновой зелёной цветовой схемой.</span></p><div><hr></div><h2><span>Overview</span></h2><p><span>VOID System Monitor позволяет отслеживать основные параметры компьютера непосредственно из терминала без необходимости использовать графические приложения.</span></p><p><span>Утилита использует Python и библиотеку </span><code><span>psutil</span></code><span> для получения системной информации и мониторинга ресурсов.</span></p><h3><span>Основные возможности</span></h3><ul><li><p><span>Мониторинг загрузки CPU в реальном времени</span></p></li><li><p><span>Мониторинг использования оперативной памяти (RAM)</span></p></li><li><p><span>Мониторинг занятого и свободного пространства диска</span></p></li><li><p><span>Мониторинг температуры процессора</span></p></li><li><p><span>Информация об операционной системе</span></p></li><li><p><span>Информация о ядре и архитектуре системы</span></p></li><li><p><span>Информация о процессоре и количестве ядер</span></p></li><li><p><span>Отображение текущей частоты CPU</span></p></li><li><p><span>Графические индикаторы нагрузки в терминале</span></p></li><li><p><span>Автоматическое обновление показателей</span></p></li><li><p><span>Поддержка Linux и Windows для основных функций мониторинга</span></p></li></ul><div><hr></div><h2><span>Interface</span></h2><p><span>VOID использует минималистичный терминальный интерфейс с акцентом на читаемость и визуальную простоту.</span></p><h3><span>Design philosophy</span></h3><ul><li><p><span>Dark terminal aesthetic</span></p></li><li><p><span>Neon green accent color</span></p></li><li><p><span>Minimalist information layout</span></p></li><li><p><span>Real-time system statistics</span></p></li><li><p><span>ASCII branding</span></p></li><li><p><span>Lightweight execution</span></p></li></ul><div><hr></div><h2><span>Monitored parameters</span></h2><h3><span>CPU</span></h3><p><span>Отображает текущую загрузку процессора в процентах.</span></p><p><span>Дополнительно выводится информация о:</span></p><ul><li><p><span>Физических ядрах</span></p></li><li><p><span>Логических потоках</span></p></li><li><p><span>Частоте процессора</span></p></li></ul><p><span>Для мониторинга загрузки используется </span><code><span>psutil.cpu_percent()</span></code><span>.</span></p><h3><span>RAM</span></h3><p><span>Отображает процент используемой оперативной памяти.</span></p><p><span>VOID получает данные о памяти через </span><code><span>psutil.virtual_memory()</span></code><span>.</span></p><h3><span>DISK</span></h3><p><span>Отображает:</span></p><ul><li><p><span>Общий объём диска</span></p></li><li><p><span>Использованное пространство</span></p></li><li><p><span>Свободное пространство</span></p></li><li><p><span>Процент использования</span></p></li></ul><p><span>Все значения объёма памяти отображаются в гигабайтах (GB).</span></p><h3><span>CPU Temperature</span></h3><p><span>VOID считывает температуру процессора через доступные аппаратные датчики.</span></p><p><span>На Linux для получения температурных данных используется </span><code><span>psutil.sensors_temperatures()</span></code><span>.</span></p><p><span>Температурный мониторинг зависит от доступности датчиков и поддержки со стороны операционной системы.</span></p><div><hr></div><h2><span>System information</span></h2><p><span>При запуске VOID отображает основную информацию о системе:</span></p>
Parameter | Description
-- | --
OS | Операционная система
Kernel | Версия ядра
Architecture | Архитектура системы
Hostname | Имя компьютера
CPU Cores | Количество физических ядер
Logical Threads | Количество логических потоков
CPU Frequency | Текущая частота процессора

<p><span>Некоторые аппаратные показатели, особенно температура CPU, зависят от операционной системы, оборудования и доступных драйверов датчиков.</span></p><div><hr></div><h2><span>Project structure</span></h2><p><span>Текущая версия проекта использует компактную структуру, в которой основная логика мониторинга находится в </span><code><span>main.py</span></code><span>.</span></p><pre><code><span>VOID-System-Monitor/
│
├── main.py
└── README.md</span></code></pre><p><span>В дальнейшем проект может быть разделён на отдельные модули для улучшения структуры и поддержки.</span></p><div><hr></div><h2><span>Roadmap</span></h2><p><span>Планируемые направления развития VOID:</span></p><ul><li><span><input type="checkbox" disabled=""></span><div><p><span>Цветовая индикация температуры CPU</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Температурные предупреждения</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Мониторинг отдельных ядер CPU</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Мониторинг GPU</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Мониторинг сетевой активности</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Мониторинг процессов</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Улучшенный интерфейс терминала</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Настройки интервала обновления</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Конфигурационный файл</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Поддержка нескольких накопителей</span></p></div></li><li><span><input type="checkbox" disabled=""></span><div><p><span>Оптимизация обновления интерфейса</span></p></div></li></ul><div><hr></div><h2><span>Philosophy</span></h2><p><span>VOID создаётся с идеей простого, информативного и минималистичного системного мониторинга.</span></p><p><span>Без лишних элементов интерфейса. Без ненужной нагрузки. Только система, её состояние и информация, которая действительно имеет значение.</span></p><p><strong><span>Monitor your system. Know what runs.</span></strong></p><div><hr></div><h2><span>Author</span></h2><p><span>GitHub: </span><a href="https://github.com/hhutaaab222"><span>hhutaaab222</span></a></p><p><span>Project: </span><a href="https://github.com/hhutaaab222/VOID-System-Monitor"><span>VOID System Monitor</span></a></p># VOID System Monitor

> A lightweight terminal-based system monitoring utility written in Python.

**VOID** — это консольная утилита для мониторинга системных ресурсов компьютера в реальном времени. Она предоставляет информацию о загрузке процессора, оперативной памяти, дисковом пространстве, температуре CPU и характеристиках системы.

Проект ориентирован на минимализм, производительность и удобство использования, с интерфейсом в стиле тёмного терминала и неоновой зелёной цветовой схемой.

---

## Overview

VOID System Monitor позволяет отслеживать основные параметры компьютера непосредственно из терминала без необходимости использовать графические приложения.

Утилита использует Python и библиотеку `psutil` для получения системной информации и мониторинга ресурсов.

### Основные возможности

- Мониторинг загрузки CPU в реальном времени
- Мониторинг использования оперативной памяти (RAM)
- Мониторинг занятого и свободного пространства диска
- Мониторинг температуры процессора
- Информация об операционной системе
- Информация о ядре и архитектуре системы
- Информация о процессоре и количестве ядер
- Отображение текущей частоты CPU
- Графические индикаторы нагрузки в терминале
- Автоматическое обновление показателей
- Поддержка Linux и Windows для основных функций мониторинга

---

## Interface

VOID использует минималистичный терминальный интерфейс с акцентом на читаемость и визуальную простоту.

### Design philosophy

- Dark terminal aesthetic
- Neon green accent color
- Minimalist information layout
- Real-time system statistics
- ASCII branding
- Lightweight execution

---

## Monitored parameters

### CPU

Отображает текущую загрузку процессора в процентах.

Дополнительно выводится информация о:

- Физических ядрах
- Логических потоках
- Частоте процессора

Для мониторинга загрузки используется `psutil.cpu_percent()`.

### RAM

Отображает процент используемой оперативной памяти.

VOID получает данные о памяти через `psutil.virtual_memory()`.

### DISK

Отображает:

- Общий объём диска
- Использованное пространство
- Свободное пространство
- Процент использования

Все значения объёма памяти отображаются в гигабайтах (GB).

### CPU Temperature

VOID считывает температуру процессора через доступные аппаратные датчики.

На Linux для получения температурных данных используется `psutil.sensors_temperatures()`.

Температурный мониторинг зависит от доступности датчиков и поддержки со стороны операционной системы.

---

## System information

При запуске VOID отображает основную информацию о системе:

| Parameter       | Description                   |
| --------------- | ----------------------------- |
| OS              | Операционная система          |
| Kernel          | Версия ядра                   |
| Architecture    | Архитектура системы           |
| Hostname        | Имя компьютера                |
| CPU Cores       | Количество физических ядер    |
| Logical Threads | Количество логических потоков |
| CPU Frequency   | Текущая частота процессора    |

---

## Requirements

- Python 3.10+
- psutil
- Terminal with ANSI escape sequence support

### Python dependency

```bash
pip install psutil
```

---

## Installation

Клонируйте репозиторий:

```bash
git clone https://github.com/hhutaaab222/VOID-System-Monitor.git
```

Перейдите в директорию проекта:

```bash
cd VOID-System-Monitor
```

Установите зависимость:

```bash
pip install psutil
```

---

## Usage

Запустите утилиту командой:

```bash
python main.py
```

После запуска VOID отображает информацию о системе, характеристиках процессора и дисковом пространстве.

Для перехода к мониторингу в реальном времени нажмите `ENTER`.

После этого утилита начинает постоянно обновлять показатели системных ресурсов.

Для завершения работы:

```text
Ctrl + C
```

---

## Architecture

VOID построен на основе отдельных функций, каждая из которых отвечает за определённую часть мониторинга.

### Core functions

| Function            | Description                               |
| ------------------- | ----------------------------------------- |
| `get_system_info()` | Получение информации об ОС и системе      |
| `get_cpu_info()`    | Получение характеристик CPU               |
| `get_cpu()`         | Получение загрузки процессора             |
| `get_cpu_temp()`    | Получение температуры процессора          |
| `get_ram()`         | Получение загрузки RAM                    |
| `get_disk_info()`   | Получение информации о диске              |
| `make_bar()`        | Создание графического индикатора нагрузки |
| `render_monitor()`  | Отображение текущих показателей           |
| `show_header()`     | Отображение логотипа и заголовка          |
| `pause()`           | Пауза перед переходом к мониторингу       |
| `clear_screen()`    | Очистка терминала                         |

---

## Technologies

VOID использует следующие технологии:

| Technology        | Purpose                                                    |
| ----------------- | ---------------------------------------------------------- |
| Python            | Основной язык программирования                             |
| psutil            | Мониторинг системных ресурсов                              |
| ANSI Escape Codes | Управление выводом терминала и цветами                     |
| OS module         | Взаимодействие с операционной системой                     |
| Platform module   | Определение операционной системы и системных характеристик |

---

## Compatibility

| Feature                 | Linux            | Windows          |
| ----------------------- | ---------------- | ---------------- |
| CPU monitoring          | Supported        | Supported        |
| RAM monitoring          | Supported        | Supported        |
| Disk monitoring         | Supported        | Supported        |
| System information      | Supported        | Supported        |
| CPU information         | Supported        | Supported        |
| CPU temperature         | Sensor dependent | Sensor dependent |
| ANSI terminal interface | Supported        | Supported        |

Некоторые аппаратные показатели, особенно температура CPU, зависят от операционной системы, оборудования и доступных драйверов датчиков.

---

## Project structure

Текущая версия проекта использует компактную структуру, в которой основная логика мониторинга находится в `main.py`.

```text
VOID-System-Monitor/
│
├── main.py
└── README.md
```

В дальнейшем проект может быть разделён на отдельные модули для улучшения структуры и поддержки.

---

## Roadmap

Планируемые направления развития VOID:

- [ ] Цветовая индикация температуры CPU
- [ ] Температурные предупреждения
- [ ] Мониторинг отдельных ядер CPU
- [ ] Мониторинг GPU
- [ ] Мониторинг сетевой активности
- [ ] Мониторинг процессов
- [ ] Улучшенный интерфейс терминала
- [ ] Настройки интервала обновления
- [ ] Конфигурационный файл
- [ ] Поддержка нескольких накопителей
- [ ] Оптимизация обновления интерфейса

---

## Philosophy

VOID создаётся с идеей простого, информативного и минималистичного системного мониторинга.

Без лишних элементов интерфейса. Без ненужной нагрузки. Только система, её состояние и информация, которая действительно имеет значение.

**Monitor your system. Know what runs.**

---

## Author

GitHub: [[hhutaaab222](https://github.com/hhutaaab222)](https://github.com/hhutaaab222)

Project: [[VOID System Monitor](https://github.com/hhutaaab222/VOID-System-Monitor)](https://github.com/hhutaaab222/VOID-System-Monitor)