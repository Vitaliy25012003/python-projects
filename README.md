<p align="center">
  <img src="docs/screens/avatar-nyxmade.png" alt="nyxmade" width="96">
</p>

<h1 align="center">nyxmade</h1>

<p align="center">
  Небольшие Telegram-боты и программы для жизни и работы в Узбекистане.<br>
  Каждый делает одно дело и говорит по-узбекски, по-русски и по-английски.<br>
  <a href="https://t.me/nyxmade_dev"><b>Канал с обновлениями: t.me/nyxmade_dev</b></a>
</p>

---

## Боты / Botlar / Bots

| Бот | Что делает | Где |
|---|---|---|
| **Kuy** | Находит песню по названию или по голосовому: обложка, 30 секунд, текст, ссылки на Spotify, Apple Music, YouTube Music | [@kuy_music_uz_bot](https://t.me/kuy_music_uz_bot) |
| **Kassa** | Учёт доходов и налогов самозанятого в одном HTML-файле, без интернета и подписок | [@kassa_uz_shop_bot](https://t.me/kassa_uz_shop_bot) · [подробнее](#kassa) |
| **Sarrof** | Курс сума ЦБ, конвертер любых сумм, уведомление, когда доллар дошёл до нужного курса | скоро в [канале](https://t.me/nyxmade_dev) |
| **Hisob** | Счёт на оплату в PDF за минуту и напоминание, если клиент не заплатил | скоро |
| **So'z** | Слова для IELTS с переводом на узбекский и русский, тесты и повторение по дням | скоро |
| **Ish** | Резюме в PDF по нескольким вопросам, на трёх языках | скоро |
| **Navbat** | Онлайн-запись к барберу, мастеру или репетитору по одной ссылке | скоро |

<p align="center">
  <img src="docs/screens/hisob-invoice.png" alt="Hisob: счёт в PDF" height="300">
  &nbsp;
  <img src="docs/screens/ish-cv.png" alt="Ish: резюме в PDF" height="300">
</p>

Нужен бот под ваш бизнес? Пишите в [канал](https://t.me/nyxmade_dev) или в [Issues](../../issues).

<sub>O'zbekcha: Telegram uchun kichik botlar — musiqa, valyuta kursi, IELTS so'zlari, hisob-faktura, rezyume va ustaga onlayn yozilish. Yangiliklar: t.me/nyxmade_dev. · English: small Telegram bots for everyday life in Uzbekistan. Updates: t.me/nyxmade_dev.</sub>

---

<p align="center">
  <img src="docs/screens/kassa-desktop.png" alt="Kassa: главный экран" width="820">
</p>

<h2 align="center" id="kassa">Kassa</h2>

<p align="center">
  Деньги и налоги фрилансера под контролем. Без бухгалтера и подписок.<br>
  <a href="#kassa-ru">Русский</a> · <a href="#kassa-en">English</a>
</p>

<p align="center">
  <a href="https://t.me/kassa_uz_shop_bot"><b>Купить Kassa / Get Kassa</b></a>
</p>

---

### <a id="kassa-ru"></a>Kassa по-русски

Kassa появилась из простой задачи: считать налог самозанятого без таблиц и не вспоминать каждый месяц, до какого числа платить. Это один HTML-файл: открываете его в браузере, и всё работает. Без регистрации, без сервера, без интернета. Данные остаются на вашем компьютере или телефоне.

#### Что умеет

- **Считает налог сам.** Выбираете страну, Kassa подставляет ставку. Есть пресеты для самозанятых в Узбекистане и в России (НПД, с учётом вычета 10 000 ₽), а также своя ставка для любой страны.
- **Напоминает о сроках.** Сколько заплатить и до какого числа, сколько дней осталось. Оплаченные периоды отмечаются галочкой.
- **Следит за годовым лимитом.** Показывает, сколько лимита уже использовано, и прогнозирует, когда он закончится при нынешнем темпе.
- **Ловит забытые чеки.** Отдельно показывает поступления, по которым не выбит чек.
- **Предупреждает о зависимости от одного клиента,** если он приносит слишком большую долю дохода.
- **График по месяцам:** доход, налог и расходы за год.
- **Выгрузка в CSV** для таблиц и **резервная копия в JSON**, чтобы перенести данные на другое устройство.
- **8 языков:** русский, узбекский, английский, немецкий, французский, испанский, итальянский, польский.
- Работает на телефоне так же, как на компьютере.

<p align="center">
  <img src="docs/screens/kassa-phone.png" alt="Kassa на телефоне" width="300">
</p>

#### Почему один файл

Бухгалтерские сервисы просят деньги каждый месяц, а таблицу всё равно приходится допиливать самому. Kassa покупается один раз. Файл можно положить в облако, на флешку или в заметки, и он будет работать через пять лет так же, как сегодня.

#### Как получить

Полная версия продаётся здесь: **[@kassa_uz_shop_bot](https://t.me/kassa_uz_shop_bot)**.
После покупки вы получаете файл `kassa.html`. Откройте его в любом современном браузере (Chrome, Safari, Firefox, Edge).

#### Вопросы

Пишите в [Issues](../../issues) или на почту, указанную на странице покупки.

---

### <a id="kassa-en"></a>Kassa in English

Kassa keeps track of income, expenses and taxes for freelancers and the self-employed. It is a single HTML file: open it in a browser and you are done. No sign-up, no server, works offline. Your data stays on your own computer or phone.

#### What it does

- **Works out the tax for you.** Pick your country and Kassa sets the rate. Presets for the self-employed in Uzbekistan and Russia, plus a custom rate for anywhere else.
- **Reminds you of deadlines.** How much to pay, by when, and how many days are left. Tick periods off as you pay them.
- **Watches the yearly limit** and projects when you will hit it at your current pace.
- **Catches missing receipts** by listing payments you have not issued a receipt for.
- **Warns you when one client** brings in too large a share of your income.
- **Monthly chart** of income, tax and expenses.
- **CSV export** for spreadsheets and **JSON backup** to move your data to another device.
- **8 languages:** English, German, French, Spanish, Italian, Polish, Russian, Uzbek.
- Works on a phone just as well as on a laptop.

#### Why a single file

Accounting apps charge every month, and spreadsheets need setting up. Kassa is a one-time purchase. Keep the file in the cloud, on a USB stick or anywhere you like, and it will work the same in five years as it does today.

#### Get it

The full version is available here: **[@kassa_uz_shop_bot](https://t.me/kassa_uz_shop_bot)**.
You will receive `kassa.html`. Open it in any modern browser (Chrome, Safari, Firefox, Edge).

#### Questions

Open an [issue](../../issues) or use the e-mail on the purchase page.

---

<sub>© 2026 nyxmade. Все права защищены / All rights reserved. Это страница продукта, исходный код программы здесь не публикуется. Условия использования: [LICENSE.md](LICENSE.md).</sub>
