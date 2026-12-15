# Lab4_JMeterTests

Лабораторна робота №4 (Варіант 5): тестування продуктивності вебпорталу [censor.net](https://censor.net/) з використанням **Apache JMeter 5.6.3**.

## Вміст репозиторію
- `lab4_censor.jmx` — тестовий план JMeter (записаний сценарій перегляду новин із використанням `HTTP Request Defaults`, `HTTP Cookie Manager`, `Thread Group` та `Constant Timer` 2000 мс).
- `results.jtl` — журнал сирих результатів виконання навантажувального тесту.
- `report_censor/` — згенерований HTML-дашборд із графіками та зведеною статистикою ([index.html](./report_censor/index.html)).

## Запуск тесту (CLI-режим)
```bash
jmeter -n -t lab4_censor.jmx -l results.jtl -e -o report_censor
