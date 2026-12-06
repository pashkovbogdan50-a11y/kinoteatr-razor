# Кінотеатр «Зоряний» — ASP.NET Core Razor Pages

Навчальна практика 1 (ОК32), практикум 2. **Варіант 14 – Screening (сеанси кінотеатру).**
Студент: Пашков Богдан, група 731.

## День 3: синтаксис Razor, макет на Bootstrap 5, таблиця і картки
- Модель `Screening` (MovieTitle, HallName, StartTime, TicketPrice, FreeSeats, Is3D).
- Власний макет, меню в частковому представленні `_Menu` з підсвіткою активного пункту, секція `Header`.
- Список сеансів: таблиця і картки (`_ScreeningCard`), перемикач `?view=table|cards`.
- Правило варіанта: `FreeSeats = 0` → «Аншлаг» (червоний).
- Підсумковий рядок з LINQ (`Sum`, `Average`, `Count`), головна сторінка з банером.

Звіт: [`report/Звіт_День3_Варіант14.html`](report/Звіт_День3_Варіант14.html) (завантажте і відкрийте в браузері).

## Запуск
```
cd Cinema
dotnet run --launch-profile http
```
Відкрити http://localhost:5065
