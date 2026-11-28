<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZeroLoss Arb</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1020;color:#edf2ff;font-family:Arial,sans-serif}
.container{max-width:850px;margin:auto;padding:16px}
header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
.logo{background:#35d5a0;color:#07121d;font-weight:bold;padding:12px;border-radius:12px}
h1{font-size:22px;margin:0 0 4px}
h2{font-size:17px}
.muted{color:#98a6c3;font-size:13px}
.card{background:#121b2e;border:1px solid #26344d;border-radius:16px;padding:16px;margin:12px 0}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.highlight{background:#132b39}
.big{font-size:26px;font-weight:bold;margin-top:8px}
label{display:block;color:#9baac7;font-size:13px;margin:10px 0 5px}
input{width:100%;background:#091224;color:white;border:1px solid #293954;border-radius:10px;padding:12px;font-size:16px}
button{width:100%;padding:13px;border:0;border-radius:11px;background:#35d5a0;color:#06121b;font-weight:bold;font-size:16px;margin-top:14px}
.secondary{background:#24334c;color:white}
table{width:100%;border-collapse:collapse;font-size:13px}
td{padding:10px 4px;border-bottom:1px solid #27344d}
.green{color:#35d5a0}
.red{color:#ff7185}
.notice{background:#0a1426;border:1px dashed #293954;padding:12px;border-radius:12px;color:#9baac7;font-size:12px;line-height:1.5}
@media(max-width:480px){.container{padding:12px}.big{font-size:23px}}
</style>
</head>
<body>
<div class="container">
<header>
<div>
<div style="display:flex;align-items:center;gap:10px">
<div class="logo">Z</div>
<div>
<h1>ZeroLoss Arb</h1>
<div class="muted">Painel de arbitragem</div>
</div>
</div>
</div>
<div class="muted">SIMULAÇÃO</div>
</header>

<div class="grid">
<div class="card highlight">
<div class="muted">Capital de referência</div>
<div class="big" id="capitalShow">$1,000.00</div>
</div>
<div class="card highlight">
<div class="muted">Lucro líquido</div>
<div class="big" id="profitShow">$0.00</div>
</div>
</div>

<div class="card">
<h2>Simulador de oportunidade</h2>

<label>Capital (USD)</label>
<input id="capital" type="number" value="1000" step="0.01">

<label>Quantidade do ativo</label>
<input id="quantity" type="number" value="20" step="0.000001">

<label>Preço de compra (USD)</label>
<input id="buy" type="number" value="50" step="0.000001">

<label>Preço de venda (USD)</label>
<input id="sell" type="number" value="50.20" step="0.000001">

<label>Taxa de compra (%)</label>
<input id="buyFee" type="number" value="0.1" step="0.001">

<label>Taxa de venda (%)</label>
<input id="sellFee" type="number" value="0.1" step="0.001">

<label>Taxa de saque (USD)</label>
<input id="withdrawFee" type="number" value="0.50" step="0.01">

<label>Taxa de depósito (USD)</label>
<input id="depositFee" type="number" value="0.50" step="0.01">

<button onclick="calculate()">CALCULAR RESULTADO</button>
<button class="secondary" onclick="resetTest()">RESTAURAR TESTE</button>
</div>

<div class="card">
<h2>Detalhamento dos custos</h2>
<table>
<tr><td>Valor da compra</td><td id="buyTotal">$0.00</td></tr>
<tr><td>Taxa de compra</td><td id="buyCost">$0.00</td></tr>
<tr><td>Valor da venda</td><td id="sellTotal">$0.00</td></tr>
<tr><td>Taxa de venda</td><td id="sellCost">$0.00</td></tr>
<tr><td>Saque + depósito</td><td id="transferCost">$0.00</td></tr>
<tr><td><b>Resultado líquido</b></td><td id="net">$0.00</td></tr>
</table>

<div class="notice" id="status" style="margin-top:12px">
Aguardando cálculo.
</div>
</div>

<div class="card">
<h2>Histórico de simulações</h2>
<table>
<thead>
<tr><td>Compra</td><td>Venda</td><td>Resultado</td></tr>
</thead>
<tbody id="history">
<tr><td colspan="3" class="muted">Nenhuma simulação.</td></tr>
</tbody>
</table>
</div>

<div class="notice">
Protótipo de demonstração. Não conectado a corretoras.
Preços inseridos manualmente. Não executa ordens nem garante lucro.
As taxas precisam ser verificadas nas corretoras.
</div>
</div>

<script>
function money(n){
return new Intl.NumberFormat("en-US",{style:"currency",currency:"USD"}).format(n);
}

function calculate(){
let capital=Number(document.getElementById("capital").value)||0;
let qty=Number(document.getElementById("quantity").value)||0;
let buy=Number(document.getElementById("buy").value)||0;
let sell=Number(document.getElementById("sell").value)||0;
let bf=(Number(document.getElementById("buyFee").value)||0)/100;
let sf=(Number(document.getElementById("sellFee").value)||0)/100;
let wf=Number(document.getElementById("withdrawFee").value)||0;
let df=Number(document.getElementById("depositFee").value)||0;

let buyTotal=buy*qty;
let buyCost=buyTotal*bf;
let sellTotal=sell*qty;
let sellCost=sellTotal*sf;
let transferCost=wf+df;
let net=sellTotal-sellCost-buyTotal-buyCost-transferCost;

document.getElementById("capitalShow").textContent=money(capital);
document.getElementById("profitShow").textContent=money(net);
document.getElementById("buyTotal").textContent=money(buyTotal);
document.getElementById("buyCost").textContent=money(buyCost);
document.getElementById("sellTotal").textContent=money(sellTotal);
document.getElementById("sellCost").textContent=money(sellCost);
document.getElementById("transferCost").textContent=money(transferCost);
document.getElementById("net").textContent=money(net);

let status=document.getElementById("status");

if(net>0){
status.textContent="Resultado positivo nesta simulação, após as taxas informadas. Não é garantia de lucro real.";
status.className="notice green";
}else if(net<0){
status.textContent="Resultado negativo: as taxas e custos superam a diferença de preço.";
status.className="notice red";
}else{
status.textContent="Resultado zerado nesta simulação.";
status.className="notice";
}

let history=document.getElementById("history");

if(history.querySelector("td[colspan]")){
history.innerHTML="";
}

let row=document.createElement("tr");

row.innerHTML="<td>"+money(buy)+"</td><td>"+money(sell)+"</td><td class='"+(net>=0?"green":"red")+"'>"+money(net)+"</td>";

history.prepend(row);
}

function resetTest(){
document.getElementById("capital").value=1000;
document.getElementById("quantity").value=20;
document.getElementById("buy").value=50;
document.getElementById("sell").value=50.20;
document.getElementById("buyFee").value=0.1;
document.getElementById("sellFee").value=0.1;
document.getElementById("withdrawFee").value=0.50;
document.getElementById("depositFee").value=0.50;
calculate();
}

calculate();
</script>
</body>
</html>
It was only came
