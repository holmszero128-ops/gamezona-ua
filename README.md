# GameZone UA — повна версія

Це готовий Node.js + Express + SQLite + Socket.IO сайт.

## Запуск
1. Встановити Node.js 20+.
2. У папці проєкту: `npm install`
3. Задати змінні:
   - `SESSION_SECRET` — довгий випадковий секрет.
   - `ADMIN_PASSWORD` — пароль власника Loki.
4. `npm start`
5. Відкрити `http://localhost:3000`.

## Власник
Перший акаунт `Loki` автоматично стає `admin`.
Для безпеки ОБОВ'ЯЗКОВО задай `ADMIN_PASSWORD` перед першим запуском.

## Онлайн
Socket.IO дає реальний обмін повідомленнями між підключеними користувачами.
SQLite зберігає акаунти, друзів і повідомлення.

## Публічне посилання
Цю папку можна розгорнути на Render, Railway, Fly.io або VPS.
Для production потрібен постійний диск для SQLite або заміна SQLite на PostgreSQL.
Також бажано ввімкнути HTTPS і змінити SESSION_SECRET.
