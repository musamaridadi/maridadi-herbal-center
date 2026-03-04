<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maridadi Herbal Center</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin:0;
    padding:0;
    background:#f4f8f4;
}

header{
    background:#1b4332;
    color:white;
    text-align:center;
    padding:50px 20px;
}

section{
    padding:50px 20px;
    max-width:1000px;
    margin:auto;
}

h2{
    color:#1b4332;
    text-align:center;
}

.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 4px 12px rgba(0,0,0,0.1);
    text-align:center;
}

.price{
    color:#d00000;
    font-weight:bold;
}

button{
    background:#25D366;
    color:white;
    border:none;
    padding:10px 20px;
    border-radius:6px;
    cursor:pointer;
}

button:hover{
    background:#1ebe5d;
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:15px;
}

.whatsapp-float{
    position:fixed;
    bottom:20px;
    right:20px;
    background:#25D366;
    color:white;
    padding:15px 18px;
    border-radius:50px;
    text-decoration:none;
    font-weight:bold;
}
</style>
</head>

<body>

<header>
    <h1>Maridadi Herbal Center</h1>
    <p>Dawa za Asili | Miti Shamba | Afya Bora kwa Asili</p>
</header>

<section>
    <h2>Bidhaa Zetu</h2>
    <div class="products">

        <div class="card">
            <h3>Dawa ya Afya ya Mwili</h3>
            <p>Husaidia kuimarisha mwili na kuongeza nguvu.</p>
            <p class="price">Tsh 30,000</p>
            <a href="https://wa.me/255713155647?text=Habari%20nahitaji%20Dawa%20ya%20Afya%20ya%20Mwili" target="_blank">
                <button>Agiza WhatsApp</button>
            </a>
        </div>

        <div class="card">
            <h3>Dawa ya Tumbo</h3>
            <p>Husaidia kutuliza tumbo na mmeng'enyo.</p>
            <p class="price">Tsh 20,000</p>
            <a href="https://wa.me/255713155647?text=Habari%20nahitaji%20Dawa%20ya%20Tumbo" target="_blank">
                <button>Agiza WhatsApp</button>
            </a>
        </div>

        <div class="card">
            <h3>Dawa ya Kinga</h3>
            <p>Husaidia kuimarisha kinga ya mwili.</p>
            <p class="price">Tsh 35,000</p>
            <a href="https://wa.me/255713155647?text=Habari%20nahitaji%20Dawa%20ya%20Kinga" target="_blank">
                <button>Agiza WhatsApp</button>
            </a>
        </div>

    </div>
</section>

<footer>
    <p>&copy; 2026 Maridadi Herbal Center</p>
</footer>

<a href="https://wa.me/255713155647?text=Habari%20nahitaji%20maelezo%20zaidi%20kuhusu%20dawa%20zenu" 
   target="_blank" 
   class="whatsapp-float">
   WhatsApp
</a>

</body>
</html>
