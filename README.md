# to-examine-
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>G21 LINK SCANNER</title>

<style>

body{
    margin:0;
    background:#030303;
    color:#00ff66;
    font-family:Tahoma;
    overflow-x:hidden;
}

/* خلفية هكر */
.matrix{
    position:fixed;
    width:100%;
    height:100%;
    z-index:-1;
    background:
    repeating-linear-gradient(
        90deg,
        rgba(0,255,0,0.05) 0px,
        rgba(0,255,0,0.05) 2px,
        transparent 2px,
        transparent 50px
    );
    animation:bgmove 8s linear infinite;
}

@keyframes bgmove{
    from{transform:translateY(0);}
    to{transform:translateY(-50px);}
}

.container{
    width:90%;
    max-width:700px;
    margin:60px auto;
    background:#0b0b0b;
    border:2px solid #00ff66;
    border-radius:20px;
    padding:25px;
    box-shadow:0 0 25px #00ff66;
}

h1{
    text-align:center;
    color:red;
    text-shadow:0 0 15px red;
}

input{
    width:100%;
    padding:16px;
    margin-top:20px;
    border:none;
    border-radius:12px;
    background:#111;
    color:#00ff66;
    border:1px solid #00ff66;
    font-size:16px;
    box-sizing:border-box;
}

button{
    width:100%;
    padding:16px;
    margin-top:15px;
    border:none;
    border-radius:12px;
    background:red;
    color:white;
    font-size:18px;
    font-weight:bold;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    background:#00ff66;
    color:black;
    box-shadow:0 0 20px #00ff66;
}

.result{
    display:none;
    margin-top:25px;
    padding:20px;
    border-radius:15px;
    line-height:2;
}

.safe{
    background:#052e16;
    border:1px solid #00ff66;
}

.medium{
    background:#3b2f00;
    border:1px solid orange;
    color:#ffcc66;
}

.danger{
    background:#3b0000;
    border:1px solid red;
    color:#ff6666;
}

.bar{
    width:100%;
    height:24px;
    background:#111;
    border-radius:30px;
    overflow:hidden;
    margin-top:15px;
    border:1px solid #333;
}

.fill{
    width:0%;
    height:100%;
    transition:1s;
}

.info{
    margin-top:15px;
    background:#111;
    padding:12px;
    border-radius:12px;
    border:1px solid #222;
}

.footer{
    margin-top:30px;
    text-align:center;
    color:#00ff66;
}

.footer span{
    color:red;
    font-weight:bold;
}

.loading{
    display:none;
    margin-top:15px;
    color:white;
    text-align:center;
}

</style>
</head>
<body>

<div class="matrix"></div>

<div class="container">

<h1>☠ G21 LINK SCANNER ☠</h1>

<input type="text" id="url" placeholder="ضع الرابط لفحصه">

<button onclick="scan()">فحص الرابط</button>

<div class="loading" id="loading">
جارِ الفحص...
</div>

<div class="result" id="result">

<div id="text"></div>

<div class="bar">
<div class="fill" id="fill"></div>
</div>

<div class="info" id="details"></div>

</div>

<div class="footer">
Telegram :
<span>@G21_G2</span>
</div>

</div>

<script>

async function scan(){

    let url = document.getElementById("url").value.trim();

    let result = document.getElementById("result");
    let text = document.getElementById("text");
    let fill = document.getElementById("fill");
    let details = document.getElementById("details");
    let loading = document.getElementById("loading");

    if(url === ""){
        alert("ضع رابط");
        return;
    }

    loading.style.display = "block";
    result.style.display = "none";

    let risk = 0;
    let reasons = [];

    // HTTPS
    if(url.startsWith("http://")){
        risk += 40;
        reasons.push("يستخدم HTTP غير الآمن");
    }else{
        reasons.push("يستخدم HTTPS آمن");
    }

    // روابط مختصرة
    let shorteners = [
        "bit.ly",
        "tinyurl",
        "t.co",
        "goo.gl",
        "cutt.ly"
    ];

    shorteners.forEach(site=>{
        if(url.includes(site)){
            risk += 25;
            reasons.push("رابط مختصر مشبوه");
        }
    });

    // كلمات خطيرة
    let badWords = [
        "login",
        "verify",
        "gift",
        "free",
        "bonus",
        "hack",
        "casino",
        "steamfree",
        "crack"
    ];

    badWords.forEach(word=>{
        if(url.toLowerCase().includes(word)){
            risk += 10;
            reasons.push("يحتوي كلمات تصيد");
        }
    });

    // وجود @
    if(url.includes("@")){
        risk += 35;
        reasons.push("وجود @ داخل الرابط");
    }

    // رابط طويل
    if(url.length > 120){
        risk += 15;
        reasons.push("الرابط طويل بشكل مريب");
    }

    // IP بدل الدومين
    let ipRegex = /(\\d{1,3}\\.){3}\\d{1,3}/;

    if(ipRegex.test(url)){
        risk += 30;
        reasons.push("يستخدم IP مباشر");
    }

    // دومين غريب
    let suspiciousDomains = [
        ".xyz",
        ".tk",
        ".ru",
        ".gq"
    ];

    suspiciousDomains.forEach(d=>{
        if(url.includes(d)){
            risk += 20;
            reasons.push("دومين عالي الخطورة");
        }
    });

    if(risk > 100){
        risk = 100;
    }

    setTimeout(()=>{

        loading.style.display = "none";
        result.style.display = "block";

        if(risk <= 25){

            result.className = "result safe";

            text.innerHTML = `
            ✅ الرابط آمن نسبياً<br>
            نسبة الخطورة : ${risk}%
            `;

            fill.style.background = "#00ff66";
        }

        else if(risk <= 60){

            result.className = "result medium";

            text.innerHTML = `
            ⚠ الرابط متوسط الخطورة<br>
            نسبة الخطورة : ${risk}%
            `;

            fill.style.background = "orange";
        }

        else{

            result.className = "result danger";

            text.innerHTML = `
            ☠ الرابط خطير أو ملغم محتمل<br>
            نسبة الخطورة : ${risk}%
            `;

            fill.style.background = "red";
        }

        fill.style.width = risk + "%";

        details.innerHTML = `
        <b>تفاصيل الفحص:</b><br><br>
        ${reasons.join("<br>")}
        `;

    },1500);
}

</script>

</body>
</html>
