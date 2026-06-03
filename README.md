# AbhimanyuKumarPandit-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Coin Collection Gallery</title>

<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: Arial, sans-serif;
    }

    body {
        background: #f4f4f4;
    }

    header {
        background: #222;
        color: white;
        text-align: center;
        padding: 20px;
    }

    .gallery {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
        padding: 30px;
    }

    .coin-card {
        background: white;
        border-radius: 10px;
        overflow: hidden;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        transition: transform 0.3s;
    }

    .coin-card:hover {
        transform: scale(1.03);
    }

    .coin-card img {
        width: 100%;
        height: 220px;
        object-fit: cover;
    }

    .coin-info {
        padding: 15px;
    }

    .coin-info h3 {
        margin-bottom: 8px;
    }

    footer {
        text-align: center;
        padding: 15px;
        background: #222;
        color: white;
        margin-top: 20px;
    }
</style>
</head>
<body>

<header>
    <h1>🪙 Coin Collection Gallery</h1>
    <p>Showcase your rare and collectible coins</p>
</header>

<section class="gallery">

    <div class="coin-card">
        <img src="https://images.unsplash.com/photo-1610375461246-83df859d849d?w=800" alt="Gold Coin">
        <div class="coin-info">
            <h3>Gold Coin</h3>
            <p>Ancient collectible gold coin.</p>
        </div>
    </div>

    <div class="coin-card">
        <img src="https://images.unsplash.com/photo-1621416894569-0f39ed31d247?w=800" alt="Silver Coin">
        <div class="coin-info">
            <h3>Silver Coin</h3>
            <p>Historic silver currency.</p>
        </div>
    </div>

    <div class="coin-card">
        <img src="https://images.unsplash.com/photo-1579621970563-ebec7560ff3e?w=800" alt="Rare Coin">
        <div class="coin-info">
            <h3>Rare Coin</h3>
            <p>Limited edition collector's item.</p>
        </div>
    </div>

</section>

<footer>
    © 2026 Coin Collection Gallery
</footer>

</body>
</html>
