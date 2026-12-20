# Шаблон записи публикации для `index.html`

Используйте этот шаблон при добавлении новой публикации в `index.html`.
Вставляйте запись в секцию соответствующего года (самые новые записи — сверху секции).

## Шаблон

```html
<p class="article">
  <span lang="en">Название статьи (English title)</span>
  / Авторы
  // Журнал/конференция, год, том/номер/страницы.
  <br class="inline">
  <a class="btn pdf" href="./Papers/Publications/FILE.pdf" target="_blank" rel="noopener noreferrer">pdf</a>
  <a class="btn doi" href="https://doi.org/10.xxxx/xxxxx" target="_blank" rel="noopener noreferrer">DOI: 10.xxxx/xxxxx</a>
  <a class="btn arXiv" href="https://arxiv.org/abs/xxxx.xxxxx" target="_blank" rel="noopener noreferrer">arXiv.xxxx.xxxxx</a>
  <a class="btn online" href="https://example.com" target="_blank" rel="noopener noreferrer">online</a>
  <a class="btn sharedit" href="https://rdcu.be/xxxxx" target="_blank" rel="noopener noreferrer">SharedIt pdf</a>
  <a class="btn edn" href="https://www.elibrary.ru/item.asp?id=XXXX" target="_blank" rel="noopener noreferrer">EDN: XXXX</a>
</p>
```

## Вариант для русскоязычного заголовка

```html
<p class="article">Название статьи на русском
  / Авторы
  // Журнал, год, том, №, с. XX–YY.
  <br class="inline">
  <a class="btn pdf" href="./Papers/Publications/FILE.pdf" target="_blank" rel="noopener noreferrer">pdf</a>
  <a class="btn doi" href="https://doi.org/10.xxxx/xxxxx" target="_blank" rel="noopener noreferrer">DOI: 10.xxxx/xxxxx</a>
</p>
```

## Примечания

- Удаляйте неиспользуемые ссылки/кнопки.
- Для DOI используйте формат `https://doi.org/...`.
- Для англоязычного заголовка добавляйте `lang="en"` на `<span>` заголовка.
- Для черновиков/корректур используйте классы `draft` / `corr`.
- Служебные пометки (например, заключение/статус) можно оставлять в HTML-комментарии внутри записи.
