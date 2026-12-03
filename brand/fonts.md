# Шрифты бренда

Характер логотипа: жирная округлая гротеск-антиква, дружелюбная, «надутые» буквы.
Поддержка кириллицы обязательна.

## Display — Nunito (800/900)

- Роль: заголовки, логотип-леттеринг, крупные цифры.
- Google Fonts: https://fonts.googleapis.com/css2?family=Nunito:wght@700;800;900&display=swap
- Fallback: `'Arial Rounded MT Bold', 'Helvetica Neue', Arial, sans-serif`

## Body — Manrope (400/500/600/700)

- Роль: основной текст, кнопки, подписи.
- Google Fonts: https://fonts.googleapis.com/css2?family=Manrope:wght@400;500;600;700&display=swap
- Fallback: `'Segoe UI', Roboto, Arial, sans-serif`

Подключение (оба семейства одной строкой):

```html
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800;900&family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Правила:
- Заголовки — только Nunito 800/900, плотный трекинг (`letter-spacing: -0.02em`).
- Не использовать другие семейства. Максимум два веса на экран.
