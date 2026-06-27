<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Formulário - Red Stars</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f3e5e5;
    padding:40px 15px;
}

.container{
    max-width:700px;
    margin:auto;
}

.header{
    background:#fff;
    border-top:10px solid #b71c1c;
    border-radius:10px;
    padding:35px;
    box-shadow:0 1px 3px rgba(0,0,0,.2);
    margin-bottom:20px;
}

.header h1{
    font-size:42px;
    margin-bottom:30px;
    font-weight:400;
}

.header p{
    line-height:1.7;
    font-size:18px;
}

.obrigatorio{
    color:#d93025;
    margin-top:20px;
}

.card{
    background:#fff;
    padding:30px;
    border-radius:10px;
    box-shadow:0 1px 3px rgba(0,0,0,.2);
    margin-bottom:15px;
}

label{
    display:block;
    font-size:22px;
    margin-bottom:20px;
}

span{
    color:#d93025;
}

input,
textarea,
select{
    width:100%;
    border:none;
    border-bottom:2px solid #ccc;
    outline:none;
    padding:10px 0;
    font-size:18px;
    transition:.3s;
    resize:none;
}

input:focus,
textarea:focus,
select:focus{
    border-color:#b71c1c;
}

textarea{
    min-height:120px;
}

button{
    background:#b71c1c;
    color:#fff;
    border:none;
    padding:14px 35px;
    border-radius:5px;
    font-size:18px;
    cursor:pointer;
    transition:.3s;
}

button:hover{
    background:#8b0000;
}

.footer{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-top:20px;
}

.clear{
    color:#b71c1c;
    text-decoration:none;
    font-weight:bold;
}
</style>

</head>
<body>

<div class="container">

<div class="header">
<h1>Formulário - Red Stars</h1>

<p>Olá!</p>

<p>
Seja bem-vindo(a) ao formulário para entrar no time! Antes de prosseguir, explicarei um pouco sobre o processo seletivo e o formulário. Peço que leia com atenção!
</p>

<br>

<p>
Estamos procurando pessoas comprometidas, responsáveis e dispostas a dedicar tempo ao nosso servidor.
</p>

<p class="obrigatorio">
* Indica pergunta obrigatória
</p>

</div>

<form>

<div class="card">
<label>Qual é o seu nome/nick no jogo? <span>*</span></label>
<input type="text" required>
</div>

<div class="card">
<label>Quantos anos você tem? <span>*</span></label>
<input type="number" required>
</div>

<div class="card">
<label>Para você o que é responsabilidade? <span>*</span></label>
<textarea required></textarea>
</div>

<div class="card">
<label>Quanto tempo por dia você joga brawl stars? <span>*</span></label>
<input type="text" required>
</div>

<div class="card">
<label>Você tem quantos troféus? <span>*</span></label>

<select required>
<option value="">Selecione</option>
<option>-50k</option>
<option>50k+</option>
</select>

</div>

<div class="card">
<label>Por que devemos escolher você para entrar no time? <span>*</span></label>
<textarea required></textarea>
</div>

<div class="footer">
<button type="submit">Enviar</button>

<a href="#" class="clear">Limpar formulário</a>
</div>

</form>

</div>

</body>
</html>
