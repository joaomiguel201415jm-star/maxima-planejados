<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Máxima Planejados</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #171411;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  padding: 22px 18px;
  background: #100e0c;
  border-bottom: 1px solid #bd9143;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  color: #e5b75e;
  font-size: 23px;
  font-weight: bold;
}

.logo span {
  display: block;
  color: white;
  font-size: 12px;
  font-weight: normal;
  margin-top: 5px;
}

.hero {
  padding: 65px 22px;
  background:
  linear-gradient(90deg, #171411 5%, #171411bb),
  url("https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?w=1000");
  background-size: cover;
  background-position: center;
}

.hero h1 {
  font-size: 34px;
  max-width: 350px;
  line-height: 1.2;
}

.hero h1 span {
  color: #e5b75e;
}

.hero p {
  margin-top: 15px;
  color: #ddd;
  line-height: 1.5;
}

.btn {
  display: inline-block;
  margin-top: 25px;
  padding: 14px 20px;
  background: #c99b4b;
  color: #171411;
  text-decoration: none;
  border-radius: 8px;
  font-weight: bold;
}

.search {
  padding: 20px;
}

.search input {
  width: 100%;
  padding: 17px;
  border: none;
  border-radius: 30px;
  font-size: 15px;
  outline: none;
}

section {
  padding: 20px;
}

h2 {
  font-size: 24px;
  margin-bottom: 20px;
}

h2 span {
  color: #e5b75e;
}

.categories {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.category {
  background: #29231c;
  padding: 20px 10px;
  border: 1px solid #8f6b36;
  border-radius: 10px;
  text-align: center;
  color: #f0c879;
  font-weight: bold;
}

.models {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 13px;
}

.model {
  background: #29231c;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid #493b29;
}

.model img {
  width: 100%;
  height: 125px;
  object-fit: cover;
}

.model h3 {
  font-size: 14px;
  padding: 12px;
}

.contact {
  padding: 25px 20px;
  text-align: center;
  background: #242019;
}

.whatsapp {
  display: block;
  padding: 16px;
  margin-top: 15px;
  background: #20b95b;
  color: white;
  text-decoration: none;
  font-weight: bold;
  border-radius: 10px;
}

footer {
  text-align: center;
  padding: 25px;
  color: #b8a98e;
  font-size: 13px;
}

.model.hidden {
  display: none;
.sugestoes {
  background: #29231c;
  border-radius: 10px;
  margin-top: 8px;
  overflow: hidden;
}

.sugestao {
  padding: 13px;
  border-bottom: 1px solid #493b29;
  color: #e5b75e;
  cursor: pointer;
}

.sugestao:active {
  background: #493b29;
}
.localizacao {
  margin: 20px;
  padding: 25px 18px;
  background: #29231c;
  border: 1px solid #bd9143;
  border-radius: 12px;
  text-align: center;
  line-height: 1.8;
}

.localizacao h2 {
  color: #e5b75e;
  margin-bottom: 15px;
}

.localizacao strong {
  color: #e5b75e;
}

.localizacao-destaque {
  margin-top: 15px;
  color: #e5b75e;
  font-weight: bold;
}

</style>
</head>

<body>

<header>
  <div class="logo">
    MÁXIMA PLANEJADOS
    <span>Seu espaço, do seu jeito!</span>
  </div>
  <div>☰</div>
</header>

<div class="hero">
  <h1>Projetos feitos sob medida para transformar <span>seu ambiente.</span></h1>
  <p>Qualidade, criatividade e móveis planejados para você.</p>
  <a href="#modelos" class="btn">Conheça nossos modelos</a>
</div>


<div class="search">
  <input
    type="text"
    id="pesquisa"
    placeholder="🔎 Pesquise seu móvel..."
    autocomplete="off"
    oninput="buscarMoveis()"
  >

  <div id="sugestoes" class="sugestoes"></div>
</div>


<section>
  <h2><span>Nossas</span> categorias</h2>
  <div class="categories">
    <div class="category">🍽️ Cozinhas</div>
    <div class="category">🚪 Guarda-roupas</div>
    <div class="category">📺 Painéis de TV</div>
    <div class="category">🗄️ Armários</div>
    <div class="category">🛏️ Quartos</div>
    <div class="category">💻 Escritórios</div>
  </div>
</section>

<section id="modelos">
  <h2>Nossos <span>projetos</span></h2>

  
<div class="models" id="lista">

  <div class="model" data-search="cozinha cozinha planejada cozinha com ilha cozinha americana">
    <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=600">
    <h3>Cozinha planejada</h3>
  </div>

  <div class="model" data-search="guarda roupa armário quarto porta correr">
    <img src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=600">
    <h3>Guarda-roupa moderno</h3>
  </div>

  <div class="model" data-search="closet closet moderno roupas">
    <img src="https://images.unsplash.com/photo-1618221195710-dd6b41faaea6?w=600">
    <h3>Closet moderno</h3>
  </div>

  <div class="model" data-search="painel tv rack sala televisão">
    <img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=600">
    <h3>Painel de TV</h3>
  </div>

  <div class="model" data-search="quarto cama cabeceira planejado">
    <img src="https://images.unsplash.com/photo-1616594039964-ae9021a400a0?w=600">
    <h3>Quarto planejado</h3>
  </div>

  <div class="model" data-search="escritório mesa computador home office">
    <img src="https://images.unsplash.com/photo-1497366754035-f200968a6e72?w=600">
    <h3>Escritório planejado</h3>
  </div>

  <div class="model" data-search="banheiro armário gabinete">
    <img src="https://images.unsplash.com/photo-1620626011761-996317b8d101?w=600">
    <h3>Armário de banheiro</h3>
  </div>

  <div class="model" data-search="sala rack móvel moderno">
    <img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?w=600">
    <h3>Sala planejada</h3>
  </div>

</div>

  <p id="semResultado" style="display:none; padding:20px;">
    Nenhum móvel encontrado.
  </p>
</section>

<div class="contact">
<section class="localizacao">
  <h2>📍 Onde estamos?</h2>

  <p>
    Estamos localizados em
    <strong>Axixá - Maranhão</strong>.
  </p>

  <p>
    Realizamos entregas para
    <strong>São Luís</strong>
    e regiões próximas.
  </p>

  <p class="localizacao-destaque">
    Máxima Planejados — levando qualidade até você!
  </p>
</section>

  <h2>Vamos planejar seu móvel?</h2>
  <p>Converse diretamente com a Máxima Planejados!</p>

  <a class="whatsapp"
     href="https://wa.me/5598991205041"
     target="_blank">
    ☎ FALAR PELO WHATSAPP
  </a>
</div>

<footer>
  © 2026 Máxima Planejados<br>
  Seu espaço, do seu jeito!
</footer>

<script>

const catalogo = [
  "Cozinha planejada",
  "Cozinha com ilha",
  "Cozinha americana",
  "Guarda-roupa planejado",
  "Guarda-roupa com porta de correr",
  "Closet moderno",
  "Painel de TV moderno",
  "Rack suspenso",
  "Armário de banheiro",
  "Quarto planejado",
  "Quarto infantil",
  "Mesa de escritório",
  "Escritório planejado",
  "Sapateira planejada",
  "Balcão de cozinha",
  "Móveis para espaços pequenos",
  "Armário sob medida"
];

function buscarMoveis() {
  const campo = document.getElementById("pesquisa");
  const termo = campo.value.toLowerCase().trim();
  const modelos = document.querySelectorAll(".model");
  const sugestoes = document.getElementById("sugestoes");

  let encontrados = 0;

  modelos.forEach(modelo => {
    const nome = (
  modelo.innerText + " " +
  modelo.dataset.search
).toLowerCase();
    const aparece = nome.includes(termo);

    modelo.classList.toggle("hidden", !aparece);

    if (aparece) encontrados++;
  });

  document.getElementById("semResultado").style.display =
    encontrados === 0 ? "block" : "none";

  sugestoes.innerHTML = "";

  if (termo === "") return;

  const resultados = catalogo.filter(item =>
    item.toLowerCase().includes(termo)
  );

  resultados.slice(0, 6).forEach(item => {
    const opcao = document.createElement("div");

    opcao.className = "sugestao";
    opcao.textContent = "🔎 " + item;

    opcao.onclick = function() {
      campo.value = item;
      buscarMoveis();
      sugestoes.innerHTML = "";
    };

    sugestoes.appendChild(opcao);
  });
}

</script>

</body>
</html>
