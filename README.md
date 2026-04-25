# Ruble Real Estate — сайт-визитка

Премиальная одностраничная визитка для Романа Фомичёва, private real estate broker в Дубае. Чистый HTML + CSS + vanilla JS, без сборщиков и зависимостей.

**Live:** https://roman-fomichev.netlify.app

## Запуск локально

Открыть `index.html` двойным кликом — или с локальным сервером (для корректной работы Google Fonts и `iframe` карты):

```bash
python3 -m http.server 8000
# открой http://localhost:8000
```

## Что внутри

- **Hero** — фото, заголовок с курсивными акцентами, два CTA, trust-badges, метрики 7+/200+/$80M+
- **Comparison** — таблица «Большое агентство vs Roman Fomichev» (на mobile — стопка карточек)
- **About** — портретное фото + 4 параграфа от первого лица
- **Services** — 4 карточки (off-plan, вторичка, аренда, коммерция) с буллетами и meta-строкой
- **Trust** — лицензии, маркетплейсы, партнёры-застройщики, гарантии
- **Portfolio** — 5 кейсов с inline-SVG иллюстрациями (placeholder для будущих фото)
- **Lead Magnet** — Off-plan каталог Q2 2026 + форма скачивания
- **Contact** — multi-step форма (4 шага) с прогресс-баром + контакты + Google Maps embed
- **Sticky WhatsApp** — круглая кнопка справа внизу на mobile

Дизайн-система: палитра off-white + бежевый + золотой акцент; Playfair Display + Inter (Cyrillic + Latin); editorial-style layout.

## Формы

Обе формы (lead magnet и multi-step contact) размечены под **Netlify Forms** — атрибуты `data-netlify="true"` + `form-name` + honeypot `company`. Чтобы Netlify начал ловить лиды:

1. Зайти в [Netlify Dashboard](https://app.netlify.com/sites/roman-fomichev/forms)
2. Site configuration → Forms → **Enable form detection** (если ещё не включено)
3. Сделать тестовый сабмит — после этого формы появятся в списке
4. Forms → Notifications → подключить уведомления (email/Slack/webhook)

## Деплой

Сайт хостится на Netlify. Текущий рабочий процесс:

- **Drag-and-drop:** zip всю папку (без `.git`) → перетащить в дашборд `roman-fomichev` → новая версия публикуется
- **Через GitHub:** в Netlify настроить Git-интеграцию с этим репо (Site configuration → Build & deploy → Continuous deployment) — каждый push в `main` запустит редеплой автоматически

## TODO для контента

Все плейсхолдеры помечены как `#XXXXX` или ведут на `#`:

- [ ] **RERA BRN #XXXXX** — в Hero (trust-badges), Trust block (Лицензии), Footer
- [ ] **Trade License #XXXXX** — в Trust block
- [ ] **Property Finder, Bayut, Dubizzle** ссылки — сейчас `#`
- [ ] **Логотипы партнёров-застройщиков** — сейчас текст Playfair, заменимы на SVG
- [ ] **Реальные фото портфолио** — сейчас стилизованные SVG (skyline, villa, apartment, retail, golf villa)
- [ ] **Реальное фото для hero** — желательно с фоном Burj Khalifa или премиальный офис

## Структура

```
ruble-site/
├── index.html       # весь сайт в одном файле (~80 KB)
├── roman.jpg        # портрет 533×800 (~67 KB)
└── README.md        # этот файл
```
