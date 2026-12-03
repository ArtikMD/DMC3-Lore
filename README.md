# Devil May Cry 3 — Лор (Landing Page)

Статический лендинг-сайт по лору **Devil May Cry 3: Dante's Awakening** для размещения на **GitHub Pages**.

## Структура

```
dmc3-lore/
├── index.html          # Главная страница
├── css/
│   └── style.css       # Стили
├── images/
│   ├── temen-ni-gru.jpg
│   ├── dante.jpg
│   ├── vergil.jpg
│   ├── lady.jpg
│   ├── arkham.jpg
│   ├── amulet.jpg
│   ├── duel.jpg
│   └── portal.jpg
└── README.md
```

## Как запустить локально (Linux)

```bash
# Перейти в папку
cd dmc3-lore

# Простой способ — Python
python3 -m http.server 8080

# Или с PHP
php -S localhost:8080

# Или с Node (если есть)
npx serve .
```

Открой в браузере: http://localhost:8080

## Как выложить на GitHub Pages

1. Создай новый репозиторий на GitHub (например `dmc3-lore`).
2. Залей содержимое этой папки в репозиторий:

```bash
git init
git add .
git commit -m "Initial commit: DMC3 Lore landing"
git branch -M main
git remote add origin https://github.com/ТВОЙ_ЮЗЕРНЕЙМ/dmc3-lore.git
git push -u origin main
```

3. В настройках репозитория → **Settings** → **Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)`
   - Save

Через пару минут сайт будет доступен по адресу:
`https://ТВОЙ_ЮЗЕРНЕЙМ.github.io/dmc3-lore/`

## Особенности

- Полностью статический (HTML + CSS + JS)
- Адаптивный дизайн
- Тёмная готическая тема в стиле DMC
- Навигация с якорями
- Готов к GitHub Pages без сборщиков

## Примечание

Изображения сгенерированы специально для этого проекта.  
Все права на персонажей и вселенную Devil May Cry принадлежат **Capcom**.
