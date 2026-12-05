# HTML & CSS — Lab Works (`labs` branch)

Навчальний репозиторій із лабораторними та практичними роботами з **HTML** і **CSS**: від базової семантики й таблиць до інтерактивних інтерфейсів на **Pure CSS** (без JavaScript) та адаптивної верстки за принципом **Mobile First**.

У корені репозиторію розташована навігаційна сторінка ([index.html](index.html) / [styles.css](styles.css)), яка об'єднує посилання на всі виконані роботи.

---

## Зміст робіт / Projects Overview

### Лабораторна робота 1 ([`lab1/`](lab1/)) — HTML Basics
- **[task1.html](lab1/task1.html)** — вкладені списки (`<ol>`, `<ul>`), оформлення хімічних і математичних формул (`<sub>`, `<sup>`, `<i>`, HTML entities), а також виведення прикладу HTML-структури через `<pre>` з екрануванням тегів.
- **[task2.html](lab1/task2.html)** — таблична верстка геометричної композиції у стилі Піта Мондріана (`colspan`, `rowspan` та стилізація клітинок).
- **[task3.Panchenko.html](lab1/task3.Panchenko.html)** — навчальна стаття-конспект «Що таке CSS?» зі змістом та якірною навігацією (`<nav>`), абревіатурами (`<abbr>`), таблицею прикладів, блоками коду та кнопкою з `alert()`.

---

### Лабораторна робота 3 ([`lab3/`](lab3/)) — CSS Selectors, Pseudo-classes & Pure CSS Interactivity
- **[task1.html](lab3/task1.html) / [task1.css](lab3/task1.css)** — семантична стаття (`<article>`, `<header>`, `<hgroup>`) та стилізація абзаців за допомогою структурних псевдокласів `:first-of-type` і `:last-of-type`.
- **[task2.html](lab3/task2.html) / [task2.css](lab3/task2.css)** — стилізація посилань за attribute selectors (`a[href^="http"]`, `a[href^="https"]`, `a[href^="https://www"]`) та іконка зовнішнього посилання через `a[target^="_blank"]::after`.
- **[task3.html](lab3/task3.html) / [task3.css](lab3/task3.css)** — таблиця («зебра») з підсвічуванням парних рядків (`tr:nth-child(2n)`) та окремих стовпців (`td:nth-child(2n+3)`).
- **[task4.html](lab3/task4.html) / [task4.css](lab3/task4.css)** — інтерактивна фільтрація кольорових міток (`червоні`, `зелені`, `сині`) на **Pure CSS** через приховані чекбокси та `:checked ~ ...`.
- **[task5.html](lab3/task5.html) / [task5.css](lab3/task5.css)** — сторінка «Основи CSS» із перемикачем **Light / Dark theme** без JavaScript (`:has(#theme-switcher:checked)` + CSS Custom Properties), таблицею властивостей і кастомними маркерами списку (`::before`).

---

### Лабораторна робота 5 ([`lab5/`](lab5/)) — «HOMETELLE» Storefront (Pure CSS, no Flexbox/Grid/JS)
- **[index.html](lab5/index.html) / [style.css](lab5/style.css)** — вітрина інтернет-магазину товарів для дому **HOMETELLE**, реалізована **без JavaScript, Flexbox та CSS Grid** (на `inline-block` та `@media`):
  - фільтрація за 5 серіями (`All`, `Autumn`, `Ghost`, `Sport`, `Spring`, `Winter`) на прихованих радіокнопках;
  - перемикач режимів **Grid / List View** (`#grid-view`, `#list-view`);
  - інтерактивний 5-зірковий рейтинг на **Pure CSS** (`direction: rtl`, `:checked ~ label`);
  - однакова висота карток та зображень (`object-fit: cover`), адаптація під мобільні, планшети й десктопи.

---

### Лабораторна робота 6 ([`lab6/`](lab6/)) — «MoodPlate» Recipe Slider
- **[index.html](lab6/index.html) / [style.css](lab6/style.css)** — кулінарна добірка сніданків у форматі горизонтального слайдера зі стрілками перемикання на радіокнопках (`#slide1`–`#slide5`), показом інгредієнтів і способу приготування при наведенні (`:hover`), а також модальним переглядом фото через `:target`.

---

### Лабораторна робота 7 ([`lab7/`](lab7/)) — Flexbox Layout
- **[task2.html](lab7/task2.html) / [styles2.css](lab7/styles2.css)** — розподіл ширини чотирьох текстових колонок у рядку за допомогою `flex` (пропорції `1:2:1:1`).
- **[task3.html](lab7/task3.html) / [styles3.css](lab7/styles3.css)** — адаптивний Flexbox-макет сторінки з `header`, `aside`, `main`, `section` і `footer` (уривок Марселя Пруста «Swann’s Way»).
- **[task5.html](lab7/task5.html) / [styles5.css](lab7/styles5.css)** — адаптивне навігаційне меню «Flexbox Studio» з полем пошуку (`flex: 1`) та перебудовою на екранах `<= 700px` і `<= 420px`.
- **[task6.html](lab7/task6.html) / [styles6.css](lab7/styles6.css)** — адаптивна фотогалерея букетів на `flex-wrap: wrap` зі звичайними та широкими (`.wide`) картками.

---

### Лабораторна робота 8 ([`lab8/`](lab8/)) — CSS Grid Layout
- **[task3.html](lab8/task3.html) / [styles3.css](lab8/styles3.css)** — 12-колонковий каркас сторінки (`HEADER`, `MENU`, `CONTENT`, `FOOTER`) на `display: grid` та `grid-template-areas` з адаптацією під мобільні екрани.

---

### Підсумкова робота ([`last lab/`](last%20lab/)) — «Book for cook» Dessert Catalog
- **[index.html](last%20lab/index.html) / [styles.css](last%20lab/styles.css)** — адаптивний каталог десертів із фільтрацією карток за категоріями на **Pure CSS** (`:has(...)`), інтерфейсом фільтра калорій на десктопі та версткою за принципом **Mobile First** (Mobile, Tablet та Desktop на **CSS Grid** і **Flexbox**).
