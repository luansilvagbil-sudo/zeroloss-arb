<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZeroLoss Arb</title>
<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:Arial,sans-serif;
  background:#0b1120;
  color:#e5e7eb;
}
header{
  padding:22px 16px;
  text-align:center;
  background:#111827;
  border-bottom:1px solid #263244;
}
h1{margin:0;color:#38bdf8}
header p{color:#94a3b8;margin:8px 0 0}
main{max-width:850px;margin:auto;padding:18px}
.card{
  background:#111827;
  border:1px solid #273449;
  border-radius:14px;
  padding:18px;
  margin-bottom:16px;
}
h2{margin-top:0;color:#38bdf8}
.grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
}
label{display:block;font-size:13px;color:#94a3b8}
input{
  width:100%;
  padding:12px;
  margin-top:6px;
  border-radius:8px;
  border:1px solid #334155;
  background:#0b1120;
  color:white;
  font-size:16px;
}
button{
  width:100%;
  padding:14px;
  border:0;
  border-radius:9px;
  margin-top:12px;
  background:#0284c7;
  color:white;
  font-size:16px;
  font-weight:bold;
}
button.secondary{background:#334155}
.result{
  padding:14px;
  background:#0b1120;
  border-radius:10px;
  margin-top:10px;
}
.result strong{color:#38bdf8}
.profit{color:#4ade80;font-size:24px}
.loss{color:#f87171;font-size:24px}
small{color:#94a3b8}
.history-item{
  padding:12px;
  border-bottom:1px solid #263244;
}
footer{
  text-align:center;
  padding:20px;
  color:#64748b;
  font-size:12px;
}
@media(max-width:500px){
  .grid{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
<h1>ZeroLoss Arb</h1>
<p>Simulador de arbitragem</p>
</header>

<main>

<div class="card">
<h2>Dados da operação</h2>

<div class="grid">
<div>
<label>Capital (USD)</label>
<input id="capital" type="number" value="1000">
</div>
<div>
<label>Quantidade</label>
<input id="quantity" type="number" value="1">
</div>
<div>
<label>Preço de compra (USD)</label>
<input id="buy" type="number" value="100" step="0.01">
</div>
<div>
<label>Preço de venda (USD)</label>
<input id="sell" type="number" value="105" step="0.01">
</div>
<div>
<label>Taxa de compra (%)</label>
<input id="buyFee" type="number" value="0.1" step="0.01">
</div>
<div>
<label>Taxa de venda (%)</label>
<input id="sellFee" type="number" value="0.1" step="0.01">
</div>
<div>
<label>Retirada (USD)</label>
<input id="withdraw" type="number" value="0">
</div>
<div>
<label>Depósito (USD)</label>
<input id="deposit" type="number" value="0">
</div>
</div>

<button onclick="calculate()">Calcular operação</button>
</div>

<div class="card">
<h2>Resultado</h2>

<div class="result">
Compra: <strong id="buyTotal">US$ 0.00</strong>
</div>

<div class="result">
Venda: <strong id="sellTotal">US$ 0.00</strong>
</div>

<div class="result">
Custos: <strong id="costs">US$ 0.00</strong>
</div>

<div class="result">
Resultado líquido:
<div id="profit" class="profit">US$ 0.00</div>
</div>

<div class="result">
Retorno:
<strong id="returnPct">0.00%</strong>
</div>
</div>

<div class="card">
<h2>Histórico</h2>
<div id="history"></div>
<button class="secondary" onclick="clearHistory()">
Limpar histórico
</button>
</div>

<div class="card">
<small>
Este sistema é apenas um simulador. Os valores são inseridos
manualmente. Não existe conexão com corretoras, execução
de operações reais ou garantia de lucro.
</small>
</div>

</main>

<footer>
ZeroLoss Arb — Simulação demonstrativa
</footer>

<script>
function money(value){
  return "US$ "+Number(value).toFixed(2);
}

function calculate(){
  const capital = Number(document.getElementById("capital").value);
  const quantity = Number(document.getElementById("quantity").value);
  const buy = Number(document.getElementById("buy").value);
  const sell = Number(document.getElementById("sell").value);
  const buyFee = Number(document.getElementById("buyFee").value)/100;
  const sellFee = Number(document.getElementById("sellFee").value)/100;
  const withdraw = Number(document.getElementById("withdraw").value);
  const deposit = Number(document.getElementById("deposit").value);

  if(quantity<=0 || buy<=0 || sell<=0){
    alert("Informe valores válidos.");
    return;
  }

  const purchase = quantity*buy;
  const sale = quantity*sell;
  const fees = purchase*buyFee + sale*sellFee;
  const costs = fees+withdraw+deposit;
  const net = sale-purchase-costs;
  const percent = purchase>0 ? (net/purchase)*100 : 0;

  document.getElementById("buyTotal").textContent=money(purchase);
  document.getElementById("sellTotal").textContent=money(sale);
  document.getElementById("costs").textContent=money(costs);

  const profitElement=document.getElementById("profit");
  profitElement.textContent=money(net);
  profitElement.className=net>=0 ? "profit" : "loss";

  document.getElementById("returnPct").textContent=
    percent.toFixed(2)+"%";

  const record={
    date:new Date().toLocaleString("pt-BR"),
    capital,
    quantity,
    buy,
    sell,
    net,
    percent
  };

  let history=JSON.parse(localStorage.getItem("zl_history")||"[]");
  history.unshift(record);
  history=history.slice(0,50);
  localStorage.setItem("zl_history",JSON.stringify(history));

  renderHistory();
}

function renderHistory(){
  const history=JSON.parse(localStorage.getItem("zl_history")||"[]");
  const element=document.getElementById("history");

  if(history.length===0){
    element.innerHTML="<small>Nenhuma simulação registrada.</small>";
    return;
  }

  element.innerHTML=history.map(item=>`
    <div class="history-item">
      <small>${item.date}</small><br>
      Compra: ${money(item.buy)} |
      Venda: ${money(item.sell)}<br>
      Resultado:
      <strong style="color:${item.net>=0?'#4ade80':'#f87171'}">
        ${money(item.net)}
      </strong>
      (${item.percent.toFixed(2)}%)
    </div>
  `).join("");
}

function clearHistory(){
  if(confirm("Deseja apagar todo o histórico?")){
    localStorage.removeItem("zl_history");
    renderHistory();
  }
}

renderHistory();
</script>

</body>
</html>
