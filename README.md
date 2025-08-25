<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Moss Store – Ремонт и продажа техники</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      color: #333;
    }
    header {
      background: #222;
      color: white;
      padding: 15px 40px;
      position: sticky;
      top: 0;
      z-index: 1000;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    header h1 {
      margin: 0;
      font-size: 22px;
      color: #00c853;
    }
    nav a {
      color: white;
      margin-left: 20px;
      text-decoration: none;
      font-size: 16px;
    }
    nav a:hover {
      color: #00c853;
    }
    section {
      padding: 60px 20px;
      max-width: 1000px;
      margin: auto;
    }
    section h2 {
      text-align: center;
      margin-bottom: 30px;
      color: #00c853;
    }
    .services, .buy-sell, .contacts {
      background: white;
      padding: 30px;
      border-radius: 8px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      margin-bottom: 40px;
    }
    ul {
      list-style: none;
      padding: 0;
    }
    ul li {
      padding: 10px 0;
      border-bottom: 1px solid #ddd;
    }
    .contacts p {
      margin: 10px 0;
    }
    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 20px;
    }
    .btn {
      display: inline-block;
      background: #00c853;
      color: white;
      padding: 12px 20px;
      margin-top: 15px;
      border-radius: 6px;
      text-decoration: none;
      transition: 0.3s;
    }
    .btn:hover {
      background: #009624;
    }
  </style>
</head>
<body>

  <header>
    <h1>Moss Store</h1>
    <nav>
      <a href="#services">Услуги</a>
      <a href="#buy-sell">Скупка/Продажа</a>
      <a href="#contacts">Контакты</a>
    </nav>
  </header>

  <section id="home">
    <h2>Добро пожаловать в Moss Store</h2>
    <p style="text-align:center; max-width:700px; margin:auto;">
      Мы занимаемся ремонтом телефонов, ноутбуков и часов. Устанавливаем аксессуары, стёкла, плёнки и гидрогель. 
      Также предлагаем скупку и продажу техники по честным ценам.
    </p>
  </section>

  <section id="services" class="services">
    <h2>Наши услуги</h2>
    <ul>
      <li>Ремонт телефонов</li>
      <li>Ремонт ноутбуков</li>
      <li>Ремонт часов</li>
      <li>Установка аксессуаров</li>
      <li>Продажа и установка стёкол/плёнок/гидрогеля</li>
    </ul>
  </section>

  <section id="buy-sell" class="buy-sell">
    <h2>Скупка и продажа техники</h2>
    <p>
      Moss Store покупает и продаёт смартфоны, ноутбуки и другую электронику. 
      Прозрачные условия, честная оценка и быстрые сделки.
    </p>
    <a href="tel:+79990000000" class="btn">Оставить заявку</a>
  </section>

  <section id="contacts" class="contacts">
    <h2>Контакты</h2>
    <p><b>Адрес:</b> г. Москва, ул. Примерная, 10</p>
    <p><b>Телефон:</b> <a href="tel:+79990000000">+7 (999) 000-00-00</a></p>
    <p><b>WhatsApp:</b> <a href="https://wa.me/79990000000">Написать</a></p>
    <p><b>Telegram:</b> <a href="https://t.me/yourusername">@yourusername</a></p>
    <iframe src="https://yandex.ru/map-widget/v1/-/CCU5QGfGhD" width="100%" height="300" style="border:0;" allowfullscreen></iframe>
  </section>

  <footer>
    <p>&copy; 2025 Moss Store – Ремонт и продажа техники</p>
  </footer>

</body>
</html>
