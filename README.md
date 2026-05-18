# WELLS-MO — сайт под Яндекс SEO

Готовый статический сайт для GitHub Pages.

## Что внутри

- Многостраничная структура с реальными URL.
- `robots.txt` с директивой Sitemap.
- `sitemap.xml` со всеми страницами.
- Уникальные `title` и `description`.
- Schema.org JSON-LD: LocalBusiness, Service, BreadcrumbList.
- Без Google Analytics, Google Maps и Google Fonts.
- Контакты:
  - телефон: 8 (981) 666-66-70
  - email: info@wells-mo.ru
  - Telegram: @nenaity
  - WhatsApp: https://wa.me/79816666670

## Как выложить на GitHub Pages

1. Создать репозиторий.
2. Загрузить все файлы из архива в корень репозитория.
3. В Settings → Pages выбрать ветку `main`, папку `/root`.
4. Для домена `wells-mo.ru` добавить файл `CNAME` со строкой:
   `wells-mo.ru`
5. В DNS оставить GitHub Pages A-записи и включить Enforce HTTPS в настройках Pages.

## Что заменить перед публикацией

- Добавить реальные фото в `/assets/` и заменить блоки-заглушки на странице `/nashi-raboty/`.
- Добавить код Яндекс.Метрики, если нужен счётчик.
- Добавить файл подтверждения Яндекс.Вебмастера или meta-тег `yandex-verification`.
- Для формы без открытия почтового клиента подключить Яндекс.Формы, FormSubmit или Telegram-бота.
