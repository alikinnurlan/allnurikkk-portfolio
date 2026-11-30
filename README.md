# allnurikkk — портфолио AI-креатора

Сайт-портфолио: AI-фото, ролики, персонажи и AI-сопровождение брендов.
Связь — Telegram [@allnurikkk](https://t.me/allnurikkk).

## Что внутри

Только папка `site/` — статический сайт без сборки и без серверной части:

- `index.html` — главная;
- `case-pipf.html`, `case-invino.html`, `case-manki.html` — кейсы;
- `img/`, `media/`, `works/` — изображения и видео;
- `404.html` — страница «не найдено»;
- `_headers`, `vercel.json` — заголовки безопасности для Netlify / Cloudflare Pages / Vercel;
- `robots.txt`.

## Выкладка

- **GitHub Pages:** Settings → Pages → Source: «GitHub Actions». Дальше сайт выкладывается сам при каждом изменении `site/` (файл `.github/workflows/pages.yml`).
- **Netlify / Cloudflare Pages / Vercel:** папка для публикации — `site`, команды сборки нет.

## Безопасность

- В сайте нет ключей, токенов и переменных окружения; данные посетителей не собираются.
- Файлы `.env` в репозиторий не попадают (`.gitignore`).
- Если появится форма или бот: ключи — только на сервере, без приставок `NEXT_PUBLIC_` / `VITE_`; ключ Supabase `service_role` в браузер не передавать.

## Права

© Нурлан Аликин (allnurikkk). Все работы, изображения и видео — собственность автора или заказчиков.
Использование без разрешения запрещено.
