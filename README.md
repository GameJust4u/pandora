# BL9D — набор на Пандору

## Файлы
- BL9D.html — форма записи (заливай как index.html или отдельной страницей)
- manifest.webmanifest — описание PWA-приложения
- icon-512.png / icon-192.png / apple-touch-icon.png / favicon-96.png — иконки

## Публикация (GitHub Pages)
1. Залей все файлы в репозиторий (в корень).
2. calendar-страница: переименуй BL9D.html в index.html, если это главная.
3. Settings -> Pages -> Deploy from a branch, ветка main, папка / (root).

## Установка на телефон
- Android: меню (три точки) -> «Добавить на главный экран»
- iPhone: «Поделиться» -> «На экран “Домой”»

## Вебхук
Заявки отправляются на вебхук, адрес зашит в BL9D.html (константа WEBHOOK).
Формат сообщения: { "content": "текст заявки" }.
