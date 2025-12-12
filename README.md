# Atividades
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Relatório de Troca de Turno</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
      background-color: #f5f5f5;
    }
    h1 {
      text-align: center;
    }
    .section {
      margin-bottom: 20px;
      background-color: #fff;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    textarea, input[type="text"] {
      width: 100%;
      padding: 10px;
      margin-top: 5px;
      margin-bottom: 10px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      padding: 10px 20px;
      margin-top: 10px;
      border: none;
      background-color: #007BFF;
      color: white;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background-color: #0056b3;
    }
    #relatorioFinal {
      white-space: pre-wrap;
      background-color: #fff;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
  </style>
</head>
<body>
  <h1>Relatório de Troca de Turno</h1>

  <div class="section">
    <h3>Rompimentos</h3>
    <input type="text" id="rompimentosInput" placeholder="Ex: Rompimento CKJ<>PUP, equipe de Canaã Coelho...">
    <button onclick="adicionarItem('rompimentos')">Adicionar</button>
    <ul id="rompimentos"></ul>
  </div>

  <div class="section">
    <h3>Atividades Pendentes</h3>
    <input type="text" id="pendentesInput" placeholder="Descreva a atividade pendente">
    <button onclick="adicionarItem('pendentes')">Adicionar</button>
    <ul id="pendentes"></ul>
  </div>

  <div class="section">
    <h3>Atividades Programadas</h3>
    <input type="text" id="programadasInput" placeholder="Descreva a atividade programada">
    <button onclick="adicionarItem('programadas')">Adicionar</button>
    <ul id="programadas"></ul>
  </div>

  <div class="section">
    <h3>Chamados com Operadoras</h3>
    <input type="text" id="operadorasInput" placeholder="Ex: Circuito da Telebras teve um flap...">
    <button onclick="adicionarItem('operadoras')">Adicionar</button>
    <ul id="operadoras"></ul>
  </div>

  <div class="section">
    <h3>Observações</h3>
    <textarea id="observacoesInput" rows="4" placeholder="Escreva suas observações aqui..."></textarea>
  </div>

  <button onclick="gerarRelatorio()">Gerar Relatório</button>

  <div class="section">
    <h3>Relatório Final</h3>
    <div id="relatorioFinal"></div>
  </div>

  <script>
    const itens = {
      rompimentos: [],
      pendentes: [],
      programadas: [],
      operadoras: []
    };

    function adicionarItem(tipo) {
      const input = document.getElementById(`${tipo}Input`);
      const ul = document.getElementById(tipo);
      if (input && ul && input.value.trim() !== '') {
        itens[tipo].push(input.value.trim());
        const li = document.createElement('li');
        li.textContent = input.value.trim();
        ul.appendChild(li);
        input.value = '';
      }
    }

    function gerarRelatorio() {
      const now = new Date();
      const dataHora = now.toLocaleString();
      let relatorio = `Relatório de Troca de Turno - ${dataHora}\n\n`;

      relatorio += `Rompimentos\n`;
      itens.rompimentos.forEach(i => relatorio += `- ${i}\n`);

      relatorio += `\nAtividades Pendentes\n`;
      itens.pendentes.forEach(i => relatorio += `- ${i}\n`);

      relatorio += `\nAtividades Programadas\n`;
      itens.programadas.forEach(i => relatorio += `- ${i}\n`);

      relatorio += `\nChamados com Operadoras\n`;
      itens.operadoras.forEach(i => relatorio += `- ${i}\n`);

      relatorio += `\nObservações\n${document.getElementById('observacoesInput').value}\n`;

      document.getElementById('relatorioFinal').textContent = relatorio;
    }
  </script>
</body>
</html>
