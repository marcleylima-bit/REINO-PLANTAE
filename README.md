<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Reino Plantae — Simulado ENEM</title>

<style>
:root{
  --verde:#167c4b;
  --escuro:#173c2a;
  --claro:#eaf5e9;
  --fundo:#f4f5ec;
  --cinza:#65756b;
  --borda:#dfe7da;
  --vermelho:#c94d42;
}

*{box-sizing:border-box}

body{
  margin:0;
  color:var(--escuro);
  background:var(--fundo);
  font-family:Arial,Helvetica,sans-serif;
}

button{font:inherit}

#app{min-height:100vh}

.tela{
  min-height:100vh;
  display:grid;
  place-items:center;
  padding:20px;
  background:
    radial-gradient(circle at 10% 10%,#dcebb8,transparent 25%),
    radial-gradient(circle at 90% 90%,#c8e5d1,transparent 28%),
    var(--fundo);
}

.cartao{
  width:min(750px,100%);
  padding:50px 35px;
  background:white;
  border:1px solid var(--borda);
  border-radius:28px;
  box-shadow:0 20px 60px rgba(23,60,42,.12);
}

.inicio{text-align:center}

.folha{
  width:75px;
  height:75px;
  display:grid;
  place-items:center;
  margin:0 auto 22px;
  color:var(--verde);
  background:#e3f0c2;
  border-radius:22px;
  font-size:38px;
}

.categoria{
  margin:0 0 12px;
  color:var(--verde);
  font-size:13px;
  font-weight:bold;
  letter-spacing:2px;
  text-transform:uppercase;
}

h1{
  margin:0;
  font-family:Georgia,serif;
}

.inicio h1{
  font-size:clamp(48px,9vw,80px);
  font-weight:normal;
}

.descricao{
  max-width:580px;
  margin:22px auto 30px;
  color:var(--cinza);
  font-size:18px;
  line-height:1.6;
}

.dados{
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:10px;
  margin-bottom:30px;
}

.dados span{
  padding:10px 14px;
  background:#f0f5e5;
  border-radius:50px;
  font-size:14px;
}

.botao{
  padding:15px 22px;
  color:white;
  background:var(--verde);
  border:0;
  border-radius:13px;
  font-weight:bold;
  cursor:pointer;
  box-shadow:0 10px 25px rgba(22,124,75,.2);
}

.botao:hover{background:#0f6840}

.botao:disabled{
  opacity:.4;
  cursor:not-allowed;
}

.aviso{
  margin-top:18px;
  color:var(--cinza);
  font-size:13px;
}

.quiz{
  min-height:100vh;
  padding:25px;
}

.cabecalho,
.progresso,
.questao{
  width:min(900px,100%);
  margin-left:auto;
  margin-right:auto;
}

.cabecalho{
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:18px;
}

.marca{
  font-family:Georgia,serif;
  font-size:21px;
  font-weight:bold;
}

.marca span{color:var(--verde)}

.contador{
  color:var(--cinza);
  font-size:14px;
  font-weight:bold;
}

.progresso{
  height:7px;
  margin-bottom:30px;
  overflow:hidden;
  background:#dce4d7;
  border-radius:20px;
}

.barra{
  height:100%;
  background:linear-gradient(90deg,var(--verde),#b9dc6b);
  transition:.3s;
}

.questao{
  padding:clamp(25px,5vw,50px);
  background:white;
  border:1px solid var(--borda);
  border-radius:25px;
  box-shadow:0 18px 55px rgba(23,60,42,.09);
}

.questao h1{
  margin-bottom:28px;
  font-size:clamp(23px,4vw,35px);
  font-weight:normal;
  line-height:1.3;
}

.alternativas{
  display:grid;
  gap:12px;
}

.alternativa{
  width:100%;
  display:flex;
  align-items:center;
  gap:15px;
  padding:14px 17px;
  color:#35473c;
  text-align:left;
  background:#fbfcf9;
  border:1px solid var(--borda);
  border-radius:14px;
  cursor:pointer;
}

.alternativa:hover{
  border-color:#84b494;
  background:#f5f9f2;
}

.alternativa.selecionada{
  border-color:var(--verde);
  background:var(--claro);
  box-shadow:0 0 0 2px rgba(22,124,75,.1);
}

.letra{
  min-width:35px;
  height:35px;
  display:grid;
  place-items:center;
  color:var(--verde);
  border:1px solid #cad8c7;
  border-radius:9px;
  font-size:13px;
  font-weight:bold;
}

.selecionada .letra{
  color:white;
  background:var(--verde);
  border-color:var(--verde);
}

.acoes{
  display:flex;
  justify-content:space-between;
  align-items:center;
  gap:15px;
  margin-top:28px;
}

.anterior{
  padding:12px 0;
  color:var(--verde);
  background:transparent;
  border:0;
  font-weight:bold;
  cursor:pointer;
}

.anterior:disabled{
  opacity:.3;
  cursor:not-allowed;
}

.resultado{
  min-height:100vh;
  padding:40px 20px;
  background:var(--fundo);
}

.resumo{
  width:min(760px,100%);
  margin:0 auto 25px;
  padding:40px 25px;
  text-align:center;
  background:white;
  border-radius:25px;
  box-shadow:0 18px 55px rgba(23,60,42,.1);
}

.pontuacao{
  width:130px;
  height:130px;
  display:grid;
  place-content:center;
  margin:20px auto;
  background:#eaf4d5;
  border:10px solid #badb72;
  border-radius:50%;
}

.pontuacao strong{
  font-family:Georgia,serif;
  font-size:48px;
  line-height:1;
}

.pontuacao span{
  color:var(--cinza);
  font-weight:bold;
}

.resumo h1{font-size:31px}

.resumo p{
  color:var(--cinza);
  line-height:1.6;
}

.refazer{
  padding:14px 20px;
  color:var(--verde);
  background:var(--claro);
  border:0;
  border-radius:12px;
  font-weight:bold;
  cursor:pointer;
}

.correcoes{
  width:min(760px,100%);
  display:grid;
  gap:15px;
  margin:auto;
}

.correcao{
  padding:23px;
  background:white;
  border:1px solid var(--borda);
  border-radius:18px;
}

.correcao.correta{border-left:6px solid var(--verde)}
.correcao.errada{border-left:6px solid var(--vermelho)}

.titulo{
  display:flex;
  align-items:center;
  gap:10px;
}

.icone{
  width:28px;
  height:28px;
  display:grid;
  place-items:center;
  color:white;
  background:var(--verde);
  border-radius:50%;
  font-weight:bold;
}

.errada .icone{background:var(--vermelho)}

.titulo h2{
  margin:0;
  font-size:18px;
}

.correcao p{
  color:#45564b;
  line-height:1.6;
}

.explicacao{
  padding:12px 14px;
  background:#f4f7ee;
  border-radius:10px;
}

@media(max-width:600px){
  .cartao{padding:40px 20px}
  .dados{display:grid}
  .quiz{padding:15px}
  .alternativa{align-items:flex-start;padding:13px}
  .questao{border-radius:20px}
}
</style>
</head>

<body>
<main id="app"></main>

<script>
const questoes=[
  {
    pergunta:"Em uma área urbana, musgos foram encontrados principalmente em muros úmidos e pouco iluminados. A preferência desse grupo por locais úmidos está relacionada, principalmente,",
    alternativas:[
      "à necessidade de água para o deslocamento dos gametas masculinos durante a fecundação.",
      "à utilização da água como fonte de glicose para a respiração celular.",
      "à presença de sementes que somente germinam quando estão submersas.",
      "à ausência de clorofila nas células responsáveis pela reprodução.",
      "à produção de frutos que precisam absorver água diretamente do ambiente."
    ],
    correta:0,
    explicacao:"As briófitas dependem de água para que os gametas masculinos alcancem o gameta feminino."
  },
  {
    pergunta:"O surgimento das sementes representou uma importante vantagem evolutiva para as plantas terrestres porque",
    alternativas:[
      "realiza diretamente a polinização da planta.",
      "substitui completamente a necessidade de fotossíntese.",
      "protege o embrião e fornece condições para sua dispersão e sobrevivência.",
      "transforma os gametas masculinos em vasos condutores.",
      "permite reprodução exclusivamente assexuada."
    ],
    correta:2,
    explicacao:"A semente protege o embrião, contém reserva nutritiva e favorece sua sobrevivência e dispersão."
  },
  {
    pergunta:"O tecido responsável por transportar os açúcares produzidos nas folhas até raízes, frutos e regiões em crescimento é o",
    alternativas:[
      "xilema.",
      "floema.",
      "estômato.",
      "meristema.",
      "parênquima aquífero."
    ],
    correta:1,
    explicacao:"O floema transporta açúcares e outras substâncias orgânicas produzidas pela planta."
  },
  {
    pergunta:"Após a fecundação de uma flor, o ovário e os óvulos originam, respectivamente,",
    alternativas:[
      "a semente e o embrião.",
      "o fruto e as sementes.",
      "o pólen e o fruto.",
      "o fruto e as pétalas.",
      "as sementes e o fruto."
    ],
    correta:1,
    explicacao:"O ovário normalmente origina o fruto, enquanto os óvulos originam as sementes."
  },
  {
    pergunta:"Os grupos sem vasos e sementes; com vasos sem sementes; com sementes nuas; e com flores e frutos são, respectivamente,",
    alternativas:[
      "pteridófitas, briófitas, angiospermas e gimnospermas.",
      "briófitas, gimnospermas, pteridófitas e angiospermas.",
      "briófitas, pteridófitas, gimnospermas e angiospermas.",
      "gimnospermas, pteridófitas, briófitas e angiospermas.",
      "briófitas, angiospermas, gimnospermas e pteridófitas."
    ],
    correta:2,
    explicacao:"A sequência é: briófitas, pteridófitas, gimnospermas e angiospermas."
  },
  {
    pergunta:"Em períodos de seca, certas plantas fecham parcialmente seus estômatos. Isso pode diminuir a fotossíntese porque reduz",
    alternativas:[
      "a entrada de gás carbônico na folha.",
      "o transporte de glicose pelo xilema.",
      "a absorção de luz pelas raízes.",
      "a produção de pólen no caule.",
      "a produção de clorofila."
    ],
    correta:0,
    explicacao:"O fechamento dos estômatos economiza água, mas diminui a entrada de gás carbônico utilizado na fotossíntese."
  },
  {
    pergunta:"O surgimento dos grãos de pólen e do tubo polínico foi importante para a conquista do ambiente terrestre porque",
    alternativas:[
      "permitiu que a fecundação deixasse de depender diretamente de água externa.",
      "deu origem aos vasos condutores das briófitas.",
      "possibilitou a produção de frutos nas gimnospermas.",
      "eliminou a alternância de gerações.",
      "tornou o gametófito dominante nas angiospermas."
    ],
    correta:0,
    explicacao:"O pólen e o tubo polínico transportam os gametas masculinos sem depender diretamente de água externa."
  }
];

const letras=["A","B","C","D","E"];
const app=document.getElementById("app");

let atual=0;
let respostas=Array(questoes.length).fill(null);

function inicio(){
  app.className="tela";
  app.innerHTML=`
    <section class="cartao inicio">
      <div class="folha">☘</div>
      <p class="categoria">Biologia • Preparação ENEM</p>
      <h1>Reino Plantae</h1>

      <p class="descricao">
        Teste seus conhecimentos em 7 questões e receba a
        correção comentada somente no final.
      </p>

      <div class="dados">
        <span><b>7</b> questões</span>
        <span><b>5–10</b> minutos</span>
        <span><b>ENEM</b> nível básico</span>
      </div>

      <button class="botao" onclick="mostrarQuestao()">
        Começar simulado →
      </button>

      <p class="aviso">O gabarito fica escondido durante o teste.</p>
    </section>
  `;
}

function selecionar(indice){
  respostas[atual]=indice;
  mostrarQuestao();
}

function mostrarQuestao(){
  const q=questoes[atual];

  const opcoes=q.alternativas.map((texto,indice)=>`
    <button
      class="alternativa ${respostas[atual]===indice?"selecionada":""}"
      onclick="selecionar(${indice})"
    >
      <span class="letra">${letras[indice]}</span>
      <span>${texto}</span>
    </button>
  `).join("");

  app.className="quiz";
  app.innerHTML=`
    <header class="cabecalho">
      <div class="marca"><span>☘</span> Reino Plantae</div>
      <div class="contador">${atual+1} de ${questoes.length}</div>
    </header>

    <div class="progresso">
      <div class="barra" style="width:${((atual+1)/questoes.length)*100}%"></div>
    </div>

    <section class="questao">
      <p class="categoria">Questão ${atual+1}</p>
      <h1>${q.pergunta}</h1>

      <div class="alternativas">${opcoes}</div>

      <div class="acoes">
        <button
          class="anterior"
          onclick="voltar()"
          ${atual===0?"disabled":""}
        >
          ← Anterior
        </button>

        <button
          class="botao"
          onclick="avancar()"
          ${respostas[atual]===null?"disabled":""}
        >
          ${atual===questoes.length-1?"Finalizar e corrigir":"Próxima →"}
        </button>
      </div>
    </section>
  `;
}

function voltar(){
  if(atual>0){
    atual--;
    mostrarQuestao();
  }
}

function avancar(){
  if(respostas[atual]===null)return;

  if(atual<questoes.length-1){
    atual++;
    mostrarQuestao();
  }else{
    resultado();
  }
}

function resultado(){
  const pontos=respostas.reduce((total,resposta,indice)=>{
    return total+(resposta===questoes[indice].correta?1:0);
  },0);

  let mensagem="Revise o conteúdo e tente novamente.";

  if(pontos===7){
    mensagem="Excelente! Você dominou o conteúdo básico.";
  }else if(pontos>=5){
    mensagem="Muito bem! Revise apenas os pontos que errou.";
  }else if(pontos>=3){
    mensagem="Bom começo! Revise classificação e reprodução.";
  }

  const correcoes=questoes.map((q,indice)=>{
    const acertou=respostas[indice]===q.correta;

    return`
      <article class="correcao ${acertou?"correta":"errada"}">
        <div class="titulo">
          <span class="icone">${acertou?"✓":"×"}</span>
          <h2>Questão ${indice+1}</h2>
        </div>

        <p>
          <strong>
            ${acertou
              ?"Você acertou!"
              :"Sua resposta: "+letras[respostas[indice]]
            }
          </strong>
        </p>

        <p>
          <strong>Resposta correta: ${letras[q.correta]}</strong>
          — ${q.alternativas[q.correta]}
        </p>

        <p class="explicacao">${q.explicacao}</p>
      </article>
    `;
  }).join("");

  app.className="resultado";
  app.innerHTML=`
    <section class="resumo">
      <p class="categoria">Resultado final</p>

      <div class="pontuacao">
        <strong>${pontos}</strong>
        <span>/ 7</span>
      </div>

      <h1>${mensagem}</h1>

      <p>Confira abaixo a correção comentada de cada questão.</p>

      <button class="refazer" onclick="refazer()">
        Refazer simulado
      </button>
    </section>

    <section class="correcoes">${correcoes}</section>
  `;
}

function refazer(){
  atual=0;
  respostas=Array(questoes.length).fill(null);
  mostrarQuestao();
  window.scrollTo(0,0);
}

inicio();
</script>
</body>
</html>
