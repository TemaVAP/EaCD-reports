# Электроника и схемотехника — Лабораторные работы
# Electronics and Circuit Design — Laboratory Works
---
## 📕RU

Репозиторий содержит отчёты и исходный код к лабораторным работам по дисциплине «Электроника и схемотехника». Все проекты разработаны на языке Verilog для платы **Tang Nano 9K** (FPGA GW1NR-9) в среде **Gowin EDA**. Симуляция выполнялась с помощью **Icarus Verilog (iverilog/vvp)**, визуализация временных диаграмм — в **GTKWave**.

### Лабораторные работы

| № | Тема | Ключевые компоненты |
|---|------|---------------------|
| 1 | Установка ПО, симуляция тестового проекта `runner` | Icarus Verilog, VVP, GTKWave, бегущий огонь на светодиодах |
| 2 | Встроенные кнопки и светодиоды платы Tang Nano 9K | ШИМ-управление светодиодами, кнопки `up`/`down`, сдвиг градиента |
| 3 | Кнопочная клавиатура и DIP-переключатели | 8-битная клавиатура, двойной DIP-переключатель, суммирование входов |
| 4 | Семисегментный индикатор | Мультиплексирование 4 разрядов, вывод числа «3364» |

### Стек

- **Язык описания аппаратуры:** Verilog HDL
- **IDE:** Gowin EDA Education V1.9.9.03
- **Симуляция:** Icarus Verilog v12, VVP
- **Просмотр диаграмм:** GTKWave
- **Целевое устройство:** Tang Nano 9K (GW1NR-LV9QN88PC6/I5)

### Структура репозитория

```
lab1/   — тестовый проект runner (бегущий ноль по светодиодам)
lab2/   — ШИМ-управление светодиодами с кнопками
lab3/   — кнопочная клавиатура + DIP-переключатели
lab4/   — семисегментный индикатор (вывод «3364»)
```

---

## 📘EN

This repository contains reports and source code for laboratory assignments in the course **Electronics and Circuit Design**. All projects are written in Verilog for the **Tang Nano 9K** FPGA board (GW1NR-9) using **Gowin EDA**. Simulation was done with **Icarus Verilog (iverilog/vvp)** and waveforms were viewed in **GTKWave**.

### Labs Overview

| # | Topic | Key Features |
|---|-------|--------------|
| 1 | Toolchain setup, simulation of the test `runner` project | Icarus Verilog, VVP, GTKWave, LED running light |
| 2 | Onboard buttons and LEDs of Tang Nano 9K | PWM LED control, `up`/`down` buttons, gradient shift |
| 3 | Button keyboard and DIP switches | 8-key keypad, dual DIP switch, input summation |
| 4 | Seven-segment display | 4-digit multiplexing, displaying "3364" |

### Tech Stack

- **HDL:** Verilog
- **IDE:** Gowin EDA Education V1.9.9.03
- **Simulation:** Icarus Verilog v12, VVP
- **Waveform viewer:** GTKWave
- **Target device:** Tang Nano 9K (GW1NR-LV9QN88PC6/I5)

### Repository Structure

```
lab1/   — runner project (zero running through LED array)
lab2/   — PWM LED control with up/down buttons
lab3/   — button keyboard + DIP switches
lab4/   — seven-segment display (showing "3364")
```
