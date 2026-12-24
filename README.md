# Knight Lab — шахматный ИИ-тренер

Независимый инструмент для анализа завершённых шахматных партий. Ввод никнейма Chess.com загружает публичный архив; Stockfish 17.1 Lite с NNUE рассчитывает анализ локально в браузере. Пароль или API-ключ не нужен.

## Публикация на GitHub Pages

Загрузите **содержимое** распакованного архива в корень публичного репозитория (index.html, app.mjs, style.css, папка vendor и остальные файлы). Не загружайте сам архив. В Settings → Pages → Build and deployment выберите Deploy from a branch, main и / (root), затем Save. Файл .nojekyll отключает обработку Jekyll. Если репозиторий назван USERNAME.github.io, сайт доступен по https://USERNAME.github.io/; иначе — https://USERNAME.github.io/REPOSITORY/.

## Сторонние компоненты

- Chess.js 1.4.0, BSD-2-Clause: см. vendor/chess-LICENSE.txt и https://github.com/jhlywa/chess.js/tree/v1.4.0
- Stockfish.js 17.1 Lite single-threaded, GPLv3: см. vendor/stockfish-LICENSE.txt. Исходный код и инструкции сборки: https://github.com/nmrugg/stockfish.js. Исходный движок: https://github.com/official-stockfish/Stockfish. Пакет: https://www.npmjs.com/package/stockfish/v/17.1.0.

Приложение не является официальным продуктом Chess.com. Использовать движок для подсказок во время незавершённых игр против других людей нельзя.
