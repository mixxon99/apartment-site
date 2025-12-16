<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Апартаменты в аренду</title>
  <style>
    body { margin:0; font-family: Arial, sans-serif; background:#f7f7f7; color:#333; }
    header { background:url('https://images.unsplash.com/photo-1505691938895-1758d7feb511') center/cover no-repeat; height:80vh; color:white; display:flex; align-items:center; justify-content:center; text-align:center; }
    header h1 { font-size:48px; background:rgba(0,0,0,0.5); padding:20px; border-radius:10px; }
    section { padding:60px 10%; background:white; }
    h2 { text-align:center; margin-bottom:40px; }
    .features { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:20px; }
    .card { background:#fafafa; padding:20px; border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1); }
    .gallery { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:15px; }
    .gallery img { width:100%; border-radius:12px; }
    .price { font-size:32px; text-align:center; margin:20px 0; }
    .contact { text-align:center; }
    .btn { display:inline-block; padding:15px 30px; background:#2b7cff; color:white; text-decoration:none; border-radius:30px; font-size:18px; }
    footer { background:#222; color:white; text-align:center; padding:20px; }
  </style>
</head>
<body>

<header>
  <h1>Комфортные апартаменты посуточно</h1>
</header>

<section>
  <h2>Об апартаментах</h2>
  <div class="features">
    <div class="card">🏙 Центр города</div>
    <div class="card">🛏 2–4 гостя</div>
    <div class="card">📶 Бесплатный Wi‑Fi</div>
    <div class="card">🍳 Полностью оборудованная кухня</div>
  </div>
</section>

<section>
  <h2>Фотогалерея</h2>
  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1560448204-e02f11c3d0e2" />
    <img src="https://images.unsplash.com/photo-1522708323590-d24dbb6b0267" />
    <img src="https://images.unsplash.com/photo-1507089947368-19c1da9775ae" />
  </div>
</section>

<section>
  <h2>Стоимость</h2>
  <div class="price">от 70 € / ночь</div>
</section>

<section class="contact">
  <h2>Забронировать</h2>
  <p>Свяжитесь с нами удобным способом</p>
  <a class="btn" href="https://wa.me/000000000">Написать в WhatsApp</a>
</section>

<footer>
  <p>© 2025 Аренда апартаментов</p>
</footer>

</body>
</html>
