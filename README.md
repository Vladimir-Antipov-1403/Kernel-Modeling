# Kernel Modeling — Лендинг

AI-студия разработки программных продуктов. Статический лендинг без зависимостей.

## 📁 Структура проекта

```
kernel-modeling/
├── index.html      # Основная страница
├── styles.css      # Стили
├── script.js       # JavaScript (меню, scroll)
├── favicon.svg     # Иконка сайта
├── robots.txt      # SEO
└── README.md       # Эта инструкция
```

## 🚀 Локальный запуск

### Вариант 1: Просто открыть файл
Откройте `index.html` в браузере двойным кликом.

### Вариант 2: Локальный сервер (рекомендуется)

**Python 3:**
```bash
cd kernel-modeling
python3 -m http.server 8000
# Открыть http://localhost:8000
```

**Node.js:**
```bash
npx serve .
# Или установить глобально: npm install -g serve
```

**VS Code:**
Установите расширение "Live Server" и нажмите "Go Live".

---

## 🌐 Деплой

### Cloudflare Pages (рекомендуется) ⭐

**Сложность:** ⭐☆☆☆☆ | **Стоимость:** Бесплатно

1. Создайте аккаунт на [cloudflare.com](https://cloudflare.com)
2. Перейдите в **Workers & Pages** → **Create application** → **Pages**
3. Выберите **Direct Upload**
4. Загрузите папку `kernel-modeling` целиком
5. Готово! Сайт доступен по адресу `xxx.pages.dev`

**Подключение домена:**
1. В Cloudflare: **Websites** → **Add a site** → укажите `kernel-modeling.ru`
2. Укажите NS-серверы у регистратора домена
3. В **Pages** → ваш проект → **Custom domains** → добавьте домен

---

### Netlify

**Сложность:** ⭐☆☆☆☆ | **Стоимость:** Бесплатно

1. Создайте аккаунт на [netlify.com](https://netlify.com)
2. Перейдите в **Sites** → **Add new site** → **Deploy manually**
3. Перетащите папку `kernel-modeling` в окно браузера
4. Готово! Сайт на `xxx.netlify.app`

**Подключение домена:**
- **Site settings** → **Domain management** → **Add domain**

---

### GitHub Pages

**Сложность:** ⭐⭐☆☆☆ | **Стоимость:** Бесплатно

1. Создайте репозиторий на GitHub
2. Загрузите файлы:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/kernel-modeling.git
git push -u origin main
```
3. В репозитории: **Settings** → **Pages** → **Source: main branch**
4. Сайт на `your-username.github.io/kernel-modeling`

---

### Vercel

**Сложность:** ⭐☆☆☆☆ | **Стоимость:** Бесплатно

1. [vercel.com](https://vercel.com) → **Add New** → **Project**
2. Импортируйте из GitHub или загрузите напрямую
3. Готово!

---

## ✏️ Настройка

### Контакты
В `index.html` замените:
- `https://t.me/mrskllr` — ваш Telegram
- `<!-- PLACEHOLDER: email@kernel-modeling.ru -->` — ваш email

### Домен
В `index.html` замените:
- `https://kernel-modeling.ru` → ваш реальный домен (в canonical, og:url, микроразметке)

### Аналитика (опционально)
Добавьте перед `</head>`:

**Яндекс.Метрика:**
```html
<script>
   (function(m,e,t,r,i,k,a){...})
</script>
```

**Google Analytics:**
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXX"></script>
```

### Форма обратной связи (если понадобится)
1. Создайте аккаунт на [formspree.io](https://formspree.io)
2. Создайте форму, получите endpoint
3. Добавьте форму в HTML и раскомментируйте код в `script.js`

---

## 📝 Чек-лист перед запуском

- [ ] Заменить Telegram username
- [ ] Добавить email
- [ ] Обновить домен в мета-тегах
- [ ] Проверить отображение на мобильных
- [ ] Добавить аналитику
- [ ] Проверить скорость на PageSpeed Insights

---

## 📊 Производительность

Ожидаемые показатели PageSpeed Insights:
- **Performance:** 95–100
- **Accessibility:** 95–100
- **Best Practices:** 100
- **SEO:** 100

Общий размер: ~35 КБ (без сжатия)

---

Сделано для Kernel Modeling | 2025
