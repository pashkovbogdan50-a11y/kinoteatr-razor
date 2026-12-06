# Кінотеатр (Razor Pages) — навчальна практика

- Дисципліна «Навчальна практика 1 (ОК32)», ASP.NET Core Razor Pages, **варіант 14: Screening** (сеанси кінотеатру).
- Правило варіанта: FreeSeats = 0 → «Аншлаг» (червоний).
- Тексти сайту і звіти — українською.
- Код: `Cinema/` (.NET 9 SDK). Запуск: `dotnet run --project Cinema --launch-profile http` → http://localhost:5065
- Звіти: `report/` (самодостатній HTML з картинками). Скриншоти: headless Chrome; мобільні 375 px — через скрипт з CDP (у `--window-size` Chrome не стискає сторінку до 375).
- Кожен день практики — окремий коміт з назвою з методички.
