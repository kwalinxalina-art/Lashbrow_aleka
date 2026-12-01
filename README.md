<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#f8e4eb">
<title>LASHBROW ALEKA | Beauty Studio</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;1,500&family=Montserrat:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
--pink:#e9bdcc;--rose:#c77f99;
--dark:#603b4b;--light:#fff7f8;
--gold:#c6a36b;--white:#fff;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--light);color:var(--dark);font-family:Montserrat,sans-serif}
header{position:sticky;top:0;z-index:10;background:#fff9faee;backdrop-filter:blur(12px);border-bottom:1px solid #efd9e0}
nav{max-width:1100px;margin:auto;padding:17px 5%;display:flex;justify-content:space-between;align-items:center;gap:12px}
.logo{font-family:'Playfair Display',serif;font-size:21px;letter-spacing:2px}
.logo span{color:var(--rose)}
.navlinks{display:flex;gap:20px;font-size:12px}
a{color:inherit;text-decoration:none}
button,.btn{cursor:pointer}
.btn{display:inline-block;background:var(--dark);color:white;padding:14px 23px;border:0;border-radius:30px;font-weight:600;font-size:12px;transition:.2s}
.btn:hover{background:var(--rose)}
.lang{border:1px solid var(--pink);background:white;color:var(--dark);padding:8px 12px;border-radius:20px}
.lang.active{background:var(--rose);color:white}
.hero{padding:80px 5%;background:linear-gradient(125deg,#fff3f6,#f4dce5)}
.hero-inner{max-width:1100px;margin:auto;display:grid;grid-template-columns:1fr 1fr;gap:35px;align-items:center}
.tag{letter-spacing:3px;color:var(--rose);font-size:11px;font-weight:bold;text-transform:uppercase}
h1,h2,h3{font-family:'Playfair Display',serif}
h1{font-size:clamp(42px,6vw,72px);line-height:1.1;margin:18px 0}
h1 em{color:var(--rose)}
.hero p{line-height:1.9;color:#927782;font-size:14px}
.hero-image{height:420px;border-radius:48% 48% 20px 20px;background:linear-gradient(145deg,#e5afc0,#f9e5eb,#c9849c);display:grid;place-items:center;font-size:125px;box-shadow:0 20px 50px #a75f7d30}
section{padding:75px 5%}
.container{max-width:1100px;margin:auto}
.heading{text-align:center;margin-bottom:38px}
.heading h2{font-size:clamp(34px,5vw,48px);margin:12px 0}
.heading p{color:#967d87;font-size:13px;line-height:1.8}
.services{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}
.card{background:white;border:1px solid #efdce2;padding:24px 18px;border-radius:18px;box-shadow:0 10px 30px #74465a0a}
.card h3{font-size:23px;margin:14px 0}
.card p{font-size:12px;color:#927782;line-height:1.7}
.price{font-size:22px;font-weight:bold;color:var(--rose)}
.extra{background:#f9e9ee}
.price-list{max-width:750px;margin:auto;background:white;padding:28px;border-radius:20px;border:1px solid #efdce2}
.price-row{display:flex;justify-content:space-between;gap:15px;padding:15px 0;border-bottom:1px solid #f2e4e8;font-size:13px}
.price-row b{white-space:nowrap;color:var(--rose)}
.about{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center}
.about-image{min-height:290px;border-radius:22px;background:linear-gradient(140deg,#e6b4c4,#f9e8ed);display:grid;place-items:center;font-size:90px}
.about p{color:#927782;line-height:1.9;font-size:13px}
.booking{background:white}
.booking-box{max-width:720px;margin:auto;background:#fff8fa;border:1px solid #efdce2;padding:30px;border-radius:22px}
form{display:grid;grid-template-columns:1fr 1fr;gap:15px}
.field{display:grid;gap:8px}
.full{grid-column:1/-1}
label{font-size:12px;font-weight:bold}
input,select,textarea{width:100%;padding:13px;border:1px solid #ead3dc;border-radius:10px;font:13px Montserrat;background:white;color:var(--dark)}
input:focus,select:focus{outline:2px solid var(--pink)}
.options{display:grid;gap:12px;font-size:13px}
.options label{font-weight:400;display:flex;gap:9px;align-items:center}
.options input{width:auto;accent-color:var(--rose)}
.total{background:#f6e4eb;padding:20px;border-radius:14px;text-align:center}
.total strong{font-size:29px;color:var(--rose)}
form .btn{grid-column:1/-1}
.address{background:#603b4b;color:white;text-align:center}
.address p{line-height:1.9;color:#f2dce4;font-size:13px}
.address h2{font-size:38px}
footer{text-align:center;padding:23px;font-size:11px;color:#987f89}
@media(max-width:760px){
.navlinks{display:none}
.hero-inner,.about{grid-template-columns:1fr}
.hero-image{height:300px}
.services{grid-template-columns:1fr 1fr}
}
@media(max-width:430px){
.services{grid-template-columns:1fr}
form{grid-template-columns:1fr}
.full,form .btn{grid-column:auto}
.price-list{padding:18px}
.price-row{font-size:11px}
}
</style>
</head>
<body>

<header>
<nav>
<div class="logo">LASHBROW <span>ALEKA</span></div>
<div class="navlinks">
<a href="#services" data-t="services">Услуги</a>
<a href="#price" data-t="price">Прайс</a>
<a href="#about" data-t="about">О мастере</a>
<a href="#booking" data-t="booking">Запись</a>
</div>
<div>
<button class="lang active" id="ruBtn" onclick="setLang('ru')">RU</button>
<button class="lang" id="kkBtn" onclick="setLang('kk')">KZ</button>
</div>
</nav>
</header>

<section class="hero">
<div class="hero-inner">
<div>
<div class="tag">Beauty studio · Pavlodar</div>
<h1 data-t="hero">Твоя красота —<br><em>наша забота</em></h1>
<p data-t="intro">Профессиональное наращивание ресниц. Подчеркни свою красоту вместе с LASHBROW ALEKA.</p>
<br>
<a href="#booking" class="btn" data-t="book">Записаться онлайн</a>
</div>
<div class="hero-image">♡</div>
</div>
</section>

<section id="services">
<div class="container">
<div class="heading">
<div class="tag">Beauty services</div>
<h2 data-t="servicesTitle">Наши услуги</h2>
<p data-t="servicesText">Красивый взгляд начинается здесь</p>
</div>
<div class="services">
<div class="card"><div class="tag">01</div><h3 data-t="classic">Классика</h3><div class="price">4 500 ₸</div></div>
<div class="card"><div class="tag">02</div><h3>2D</h3><div class="price">5 000 ₸</div></div>
<div class="card"><div class="tag">03</div><h3>3D</h3><div class="price">5 500 ₸</div></div>
<div class="card"><div class="tag">04</div><h3>4D</h3><div class="price">6 500 ₸</div></div>
</div>
</div>
</section>

<section class="extra" id="price">
<div class="container">
<div class="heading">
<h2 data-t="priceTitle">Прайс-лист</h2>
<p data-t="priceText">Дополнительные услуги</p>
</div>
<div class="price-list">
<div class="price-row"><span data-t="wet">Мокрый эффект</span><b>+1 000 ₸</b></div>
<div class="price-row"><span data-t="fox">Лисий эффект</span><b>+500 ₸</b></div>
<div class="price-row"><span data-t="foreign">Снятие чужой работы</span><b>1 000 ₸</b></div>
<div class="price-row"><span data-t="own">Снятие моей работы при новом наращивании</span><b data-t="free">Бесплатно</b></div>
</div>
</div>
</section>

<section id="about">
<div class="container about">
<div class="about-image">✧</div>
<div>
<div class="tag">LASHBROW ALEKA</div>
<h2 data-t="aboutTitle">Красота в каждой детали</h2>
<p data-t="aboutText">Для меня важно, чтобы каждая процедура была комфортной, а результат подчёркивал твою индивидуальность. Буду рада видеть тебя в своей студии!</p>
</div>
</div>
</section>

<section class="booking" id="booking">
<div class="container">
<div class="heading">
<div class="tag">Online appointment</div>
<h2 data-t="bookingTitle">Онлайн-запись</h2>
<p data-t="bookingText">Выбери услугу и отправь заявку мастеру</p>
</div>
<div class="booking-box">
<form id="bookingForm">
<div class="field full">
<label data-t="nameLabel" for="name">Твоё имя</label>
<input id="name" required placeholder="Имя">
</div>
<div class="field full">
<label data-t="phoneLabel" for="phone">Номер телефона</label>
<input id="phone" type="tel" required placeholder="+7 777 000 00 00">
</div>
<div class="field full">
<label data-t="serviceLabel" for="service">Выбери наращивание</label>
<select id="service">
<option value="4500" data-t="optClassic">Классика — 4 500 ₸</option>
<option value="5000">2D — 5 000 ₸</option>
<option value="5500">3D — 5 500 ₸</option>
<option value="6500">4D — 6 500 ₸</option>
</select>
</div>
<div class="field full">
<label data-t="effectLabel">Дополнительные эффекты</label>
<div class="options">
<label><input type="checkbox" id="wet" value="1000"> <span data-t="wet">Мокрый эффект</span> (+1 000 ₸)</label>
<label><input type="checkbox" id="fox" value="500"> <span data-t="fox">Лисий эффект</span> (+500 ₸)</label>
</div>
</div>
<div class="field full">
<label data-t="removalLabel">Снятие</label>
<select id="removal">
<option value="0" data-t="noRemoval">Не требуется — бесплатно</option>
<option value="1000" data-t="foreign">Снятие чужой работы — 1 000 ₸</option>
<option value="0" data-t="own">Снятие моей работы с новым наращиванием — бесплатно</option>
</select>
</div>
<div class="field">
<label data-t="dateLabel" for="date">Дата</label>
<input type="date" id="date" required>
</div>
<div class="field">
<label data-t="timeLabel" for="time">Время</label>
<select id="time">
<option>10:00</option><option>11:00</option><option>12:00</option>
<option>13:00</option><option>14:00</option><option>15:00</option>
<option>16:00</option><option>17:00</option><option>18:00</option>
</select>
</div>
<div class="field full">
<label data-t="commentLabel" for="comment">Комментарий</label>
<textarea id="comment" rows="3" placeholder="Ваши пожелания..."></textarea>
</div>
<div class="total full">
<div data-t="total">Итого к оплате</div>
<strong id="total">4 500 ₸</strong>
</div>
<button type="submit" class="btn" data-t="send">Отправить заявку в WhatsApp</button>
</form>
</div>
</div>
</section>

<section class="address">
<div class="container">
<div class="tag" style="color:#e9bdcc">Visit us</div>
<h2>LASHBROW ALEKA</h2>
<p data-t="city">Город Павлодар</p>
<p data-t="street">Улица Едыге би, 76</p>
<p data-t="cabinet">4 этаж, кабинет 405</p>
<a class="btn" style="background:#e9bdcc;color:#603b4b;margin:15px" href="https://www.google.com/maps/search/?api=1&query=Едыге+би+76+Павлодар" target="_blank" data-t="map">Открыть карту</a>
<br><br>
<a href="https://wa.me/77767307899" style="color:#f5dce5">WhatsApp: +7 776 730 78 99</a><br><br>
<a href="https://www.instagram.com/lashbrow_aleka/" style="color:#f5dce5" target="_blank">Instagram: @lashbrow_aleka</a>
</div>
</section>

<footer>© <span id="year"></span> LASHBROW ALEKA · BEAUTY STUDIO ♡</footer>

<script>
const dict={
ru:{
services:"Услуги",price:"Прайс",about:"О мастере",booking:"Запись",
hero:"Твоя красота —<br><em>наша забота</em>",
intro:"Профессиональное наращивание ресниц. Подчеркни свою красоту вместе с LASHBROW ALEKA.",
book:"Записаться онлайн",servicesTitle:"Наши услуги",
servicesText:"Красивый взгляд начинается здесь",classic:"Классика",
priceTitle:"Прайс-лист",priceText:"Дополнительные услуги",
wet:"Мокрый эффект",fox:"Лисий эффект",
foreign:"Снятие чужой работы",
own:"Снятие моей работы при новом наращивании",
free:"Бесплатно",aboutTitle:"Красота в каждой детали",
aboutText:"Для меня важно, чтобы каждая процедура была комфортной, а результат подчёркивал твою индивидуальность. Буду рада видеть тебя в своей студии!",
bookingTitle:"Онлайн-запись",bookingText:"Выбери услугу и отправь заявку мастеру",
nameLabel:"Твоё имя",phoneLabel:"Номер телефона",
serviceLabel:"Выбери наращивание",effectLabel:"Дополнительные эффекты",
removalLabel:"Снятие",noRemoval:"Не требуется — бесплатно",
dateLabel:"Дата",timeLabel:"Время",commentLabel:"Комментарий",
total:"Итого к оплате",send:"Отправить заявку в WhatsApp",
city:"Город Павлодар",street:"Улица Едыге би, 76",
cabinet:"4 этаж, кабинет 405",map:"Открыть карту"
},
kk:{
services:"Қызметтер",price:"Бағалар",about:"Мастер туралы",booking:"Жазылу",
hero:"Сенің сұлулығың —<br><em>біздің қамқорлығымыз</em>",
intro:"Кәсіби кірпік ұзарту. LASHBROW ALEKA студиясымен сұлулығыңды айқында!",
book:"Онлайн жазылу",servicesTitle:"Біздің қызметтер",
servicesText:"Әдемі көзқарас осы жерден басталады",classic:"Классика",
priceTitle:"Бағалар тізімі",priceText:"Қосымша қызметтер",
wet:"Ылғалды эффект",fox:"Түлкі эффекті",
foreign:"Басқа шебердің жұмысын алу",
own:"Өз жұмысымды жаңа ұзартумен бірге алу",
free:"Тегін",aboutTitle:"Әр бөлшектегі сұлулық",
aboutText:"Әр процедураның жайлы өтуі және нәтиженің сенің сұлулығыңды айқындауы мен үшін маңызды. Студиямда күтемін!",
bookingTitle:"Онлайн жазылу",bookingText:"Қызметті таңдап, өтінім жібер",
nameLabel:"Есімің",phoneLabel:"Телефон нөмірі",
serviceLabel:"Кірпік ұзартуды таңда",effectLabel:"Қосымша эффектілер",
removalLabel:"Кірпікті алу",noRemoval:"Қажет емес — тегін",
dateLabel:"Күні",timeLabel:"Уақыты",commentLabel:"Түсініктеме",
total:"Жалпы төлем",send:"WhatsApp арқылы өтінім жіберу",
city:"Павлодар қаласы",street:"Едыге би көшесі, 76",
cabinet:"4-қабат, 405-кабинет",map:"Картаны ашу"
}
};

let currentLang="ru";
function setLang(lang){
currentLang=lang;
document.documentElement.lang=lang==="kk"?"kk":"ru";
document.querySelectorAll("[data-t]").forEach(el=>{
const key=el.dataset.t;
if(dict[lang][key])el.innerHTML=dict[lang][key];
});
document.getElementById("ruBtn").classList.toggle("active",lang==="ru");
document.getElementById("kkBtn").classList.toggle("active",lang==="kk");
localStorage.setItem("lashLang",lang);
}
setLang(localStorage.getItem("lashLang")||"ru");

const service=document.getElementById("service");
const wet=document.getElementById("wet");
const fox=document.getElementById("fox");
const removal=document.getElementById("removal");
const total=document.getElementById("total");

function calculate(){
let sum=Number(service.value)+
(wet.checked?1000:0)+
(fox.checked?500:0)+
Number(removal.value);
total.textContent=sum.toLocaleString("ru-RU")+" ₸";
return sum;
}
[service,wet,fox,removal].forEach(el=>el.addEventListener("change",calculate));

const date=document.getElementById("date");
const today=new Date();
date.min=new Date(today.getTime()-today.getTimezoneOffset()*60000).toISOString().slice(0,10);
document.getElementById("year").textContent=new Date().getFullYear();

document.getElementById("bookingForm").addEventListener("submit",function(e){
e.preventDefault();
const sum=calculate();
const ru=currentLang==="ru";
const serviceName=service.options[service.selectedIndex].text;
const message=[
ru?"Здравствуйте! Хочу записаться в LASHBROW ALEKA 💗":"Сәлеметсіз бе! LASHBROW ALEKA студиясына жазылғым келеді 💗",
(ru?"Имя: ":"Есімі: ")+document.getElementById("name").value,
(ru?"Телефон: ":"Телефон: ")+document.getElementById("phone").value,
(ru?"Услуга: ":"Қызмет: ")+serviceName,
(ru?"Мокрый эффект: ":"Ылғалды эффект: ")+(wet.checked?"Да":"Нет"),
(ru?"Лисий эффект: ":"Түлкі эффекті: ")+(fox.checked?"Да":"Нет"),
(ru?"Снятие: ":"Алу: ")+removal.options[removal.selectedIndex].text,
(ru?"Дата: ":"Күні: ")+date.value,
(ru?"Время: ":"Уақыты: ")+document.getElementById("time").value,
(ru?"Итого: ":"Жалпы: ")+sum+" ₸",
(ru?"Комментарий: ":"Түсініктеме: ")+document.getElementById("comment").value
].join("\n");
window.open("https://wa.me/77767307899?text="+encodeURIComponent(message),"_blank");
});
</script>
</body>
</html>
