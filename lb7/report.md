# Лабораторна робота №7

## Статичний аналіз коду та автоматизація перевірок якості за допомогою GitHub Actions

**Виконала: Капінос Альона Олександрівна**  
**Група: 6.1213-2пі**  
**Дата: 23.11.2026**

## Середовище тестування

- Node.js: 22.24.0
- npm: 12.2.3
- ESLint: 10.17.0
- Vitest: 5.0.3
- Репозиторій: [AlyonaKap/software-quality](https://github.com/AlyonaKap/software-quality)
- Гілка: `lb7`

## Статичний аналіз

Для демонстрації статичного аналізу за допомогою ESLint у файл `src/order-utils.js` навмисно внесено кілька помилок.

![Результат ESLint до виправлення помилок](./%7BD1D3F3E4-A474-4898-B733-0E7E68F775A5%7D.png)

| Правило | Проблема | Виправлення |
|---|---|---|
| `no-unused-vars` | `'temporaryDiscount' is assigned a value but never used` | Видалення змінної `temporaryDiscount` |
| `no-unused-vars` | `'shippingCost' is defined but never used` | Використання змінної `shippingCost` у функції `calculateOrderWithDelivery` |
| `no-undef` | `'deliveryCost' is not defined` | Використання змінної `shippingCost` у функції `calculateOrderWithDelivery` замість `deliveryCost` |

| Етап | Errors | Warnings |
|---|---:|---:|
| До виправлення | 3 | 0 |
| Після виправлення | 0 | 0 |

## Результати тестування після впровадження правок

| Функція | Test Data | Expected | Actual | Result |
|---|---|---:|---:|---|
| `calculateOrderTotal` | 100, 3 | 300 | 300 | Passed |
| `calculateOrderWithDelivery` | 300, 100 | 400 | 400 | Passed |

![Результати тестування після виправлень](./%7BEBB835FE-C19F-442D-8167-0A01222F1070%7D.png)

## Continuous Integration

Workflow: **Code Quality**

| Етап | Expected | Actual | Workflow Run |
|---|---|---|---|
| Початковий запуск | Success | Success | [Запуск №49680681034](https://github.com/AlyonaKap/software-quality/actions/runs/49680681034) |
| Контрольоване порушення | Failure | Failure | [Запуск №49680417371](https://github.com/AlyonaKap/software-quality/actions/runs/49680417371) |
| Після виправлення | Success | Success | [Запуск №49679722222](https://github.com/AlyonaKap/software-quality/actions/runs/49679722222/job/153025459081) |

### Початковий запуск

![Початковий запуск GitHub Actions](./%7BC81F7EEC-EF4B-46AD-B079-C529AFAC3B36%7D.png)

### Контрольоване порушення

![Демонстрація контрольованого порушення](./%7BF13C5201-ED37-41AE-A021-4D4B3E8F1564%7D.png)

![Результат перевірки з контрольованим порушенням](./%7BAC4F9B4E-6AFE-40C5-95FB-D5ADB23015F2%7D.png)

### Після виправлення

![Запуск GitHub Actions після виправлення](./%7B874D37FF-F334-4417-AC5D-EF1D455BDBC3%7D.png)

## Аналіз невдалого запуску

- **Крок, що завершився помилкою** — `Run ESLint`.
- **Правило ESLint** — `no-unused-vars`.
- **Повідомлення ESLint** — `'unusedValue' is assigned a value but never used`.
- **Причина пропуску тестів.** Після помилки ESLint наступний крок отримав статус `Skipped`, тому тести в цьому запуску не виконувалися.
- **Виправлення** — видалення змінної `unusedValue`.

## Висновок

У ході лабораторної роботи було налаштовано статичний аналіз коду за допомогою ESLint і автоматизовано запуск перевірок у GitHub Actions. У файлі `order-utils.js` ESLint виявив три помилки, пов’язані з невикористаними та неоголошеними змінними. Після виправлення помилок перевірка ESLint і тести пройшли успішно. Контрольоване порушення правила `no-unused-vars` показало, що в разі помилки на кроці `Run ESLint` наступний крок із тестами пропускається.

Статичний аналіз допомагає виявляти типові помилки ще до запуску програми. Навіть після успішної перевірки в коді можуть залишатися логічні дефекти. Тому перевірку ESLint доповнюють модульні та інтеграційні тести, які перевіряють поведінку коду в заданих сценаріях.
