
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Glow Skin Fès - Pack تفتيح البشرة</title>
<style>
body {
    font-family: Arial, sans-serif;
    background: linear-gradient(to bottom, #fff8f0, #ffe4d9);
    color: #333;
    margin: 0;
    padding: 0;
}
header {
    background-color: #ff5a5a;
    padding: 25px;
    text-align: center;
}
header h1 {
    font-size: 26px;
    color: #fff;
}
.container {
    max-width: 600px;
    margin: auto;
    padding: 20px;
}
.product-image {text-align:center;}
.product-image img {max-width:100%;border-radius:12px;}
.benefits, .testimonials {margin:20px 0;}
.benefits ul {list-style:none;padding:0;}
.benefits li {margin:10px 0;font-size:16px;}
.cta {text-align:center;margin:25px 0;}
.cta a {
    background-color:#ff7f7f;
    color:#fff;
    text-decoration:none;
    padding:15px 35px;
    border-radius:10px;
    font-size:18px;
    display:inline-block;
}
.cta a:hover {background-color:#e04d4d;}
.testimonials p {
    background-color:#ffe9d9;
    padding:12px;
    border-radius:10px;
    margin:10px 0;
    font-size:15px;
}
footer {text-align:center;padding:20px;background-color:#ff5a5a;color:#fff;}
.countdown, .stock, .sold-today {
    text-align:center;font-size:18px;color:#d12b2b;margin:10px 0;font-weight:bold;
}
</style>
</head>
<body>

<header>
    <h1>✨ وداعاً للبقع الداكنة! Pack طبيعي لتفتيح البشرة 🌿</h1>
</header>

<div class="container">

<div class="product-image">
    <img src="https://i.imgur.com/your-image.jpg" alt="Pack تفتيح البشرة">
</div>

<div class="benefits">
<h2>فوائد Pack الطبيعي:</h2>
<ul>
<li>🌿 طبيعي وآمن لجميع أنواع البشرة</li>
<li>✨ يوحد لون البشرة ويعطي إشراقة</li>
<li>💧 يقلل البقع الداكنة تدريجياً</li>
<li>🚚 توصيل سريع داخل فاس + الدفع عند الاستلام</li>
</ul>
</div>

<div class="countdown" id="countdown">⏰ العرض محدود! تبقى: 48 ساعة فقط</div>
<div class="stock" id="stock">🛒 باقي 10 Pack فقط!</div>
<div class="sold-today" id="sold-today">📦 تم بيع 0 Pack اليوم</div>

<div class="cta">
<h2>💰 السعر: 149 درهم فقط</h2>
<p>🚚 التوصيل فاس: 15 درهم أو مجاني عند طلب جوج Pack</p>
<a href="https://wa.me/212XXXXXXX" target="_blank">اطلب الآن عبر WhatsApp</a>
</div>

<div class="testimonials">
<h2>تجارب الزبناء:</h2>
<p>“جربت Pack ومن أول أسبوع بان الفرق! 🌸” – سلمى، فاس</p>
<p>“منتوج رائع، توصيل سريع وخدمة ممتازة 👌” – ليلى، فاس</p>
</div>

</div>

<footer>
Glow Skin Fès | تواصل معنا عبر WhatsApp أو Messenger
</footer>

<script>
// Countdown timer
let hours = 48, minutes = 0, seconds = 0;
function updateCountdown() {
    if(seconds === 0){seconds=59;if(minutes===0){minutes=59;if(hours===0){document.getElementById('countdown').innerHTML="⏰ العرض انتهى!";clearInterval(timer);return;}else{hours--;}}else{minutes--;}}else{seconds--;}
    document.getElementById('countdown').innerHTML="⏰ العرض محدود! تبقى: " + hours + "h " + minutes + "m " + seconds + "s";
}
let timer = setInterval(updateCountdown, 1000);

// Stock updater
let stock = 10;
function updateStock() {
    if(stock > 0){
        stock--;
        document.getElementById('stock').innerHTML="🛒 باقي " + stock + " Pack فقط!";
        soldToday++;
        document.getElementById('sold-today').innerHTML="📦 تم بيع " + soldToday + " Pack اليوم";
    }
}

// Auto-update stock every 10 minutes
setInterval(function(){
    if(stock > 1){stock--;soldToday++;document.getElementById('stock').innerHTML="🛒 باقي " + stock + " Pack فقط!";document.getElementById('sold-today').innerHTML="📦 تم بيع " + soldToday + " Pack اليوم";}
}, 600000);

// Update stock when clicking button
let soldToday = 0;
document.querySelector('.cta a').addEventListener('click', updateStock);
</script>

</body>
</html>
