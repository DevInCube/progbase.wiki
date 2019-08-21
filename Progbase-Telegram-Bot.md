## Отримання сповіщень від сайту Progbase через бота Telegram

Типи сповіщень:
* Успішне завантаження рішення завдання на сайт
* Отримання оцінки та\або коментаря до рішення від викладача

Для використання цієї можливості потрібно:

1. Зареєстуватись в [Telegram](https://telegram.org) та встановити `username` профіля.  
Telegram можна встановити як додаток на смартфон, персональний комп'ютер, або використовувати [веб-версію](https://web.telegram.org) у браузері.
1. На сайті Progbase на [сторінці профілю][profile] внести у поле `username` вашого *Telegram* профіля.    
    ![Profile][profile-edit]
1. Знайти у *Telegram* бота з іменем `ProgbaseBot` і підключити його.  
    <img src="https://raw.githubusercontent.com/wiki/PublicHadyniak/progbase/images/progbasebot.jpg" width="400">
1. Знову повернутись на [сторінку Progbase профілю][profile] і нажати "протестувати". Бот повинен надіслати вам тестове оповіщення.

Якщо бот повідомляє Вас про те, що користувача із таким іменем не знайдено, переконайтеся, що Ви попередньо заповнили поле із Telegram іменем на [сторінці профілю Progbase][profile].

Для відключення сповіщень перейдіть на [сторінку Progbase профілю][profile] і видаліть з поля `username` ваше *Telegram* ім'я.

[profile]: https://progbase.herokuapp.com/profile
[bot-sample]: https://raw.githubusercontent.com/wiki/PublicHadyniak/progbase/images/progbasebot.jpg
[profile-edit]: https://raw.githubusercontent.com/wiki/PublicHadyniak/progbase/images/profile_telegram.png