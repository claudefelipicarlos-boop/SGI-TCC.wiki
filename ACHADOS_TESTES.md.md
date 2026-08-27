<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casos de Teste — SGI</h1>
<p>Sistema de Gestão Industrial — 1 caso de teste de cada tipo (Funcional, Interface, Integração, API, Segurança, Performance)</p>
<p><em>Estrutura de campos e prefixos de código conforme o "Modelo de Formulário de Teste de Software" fornecido pelo aluno.</em></p>
<h2>Sobre esta versão</h2>

Campo | Descrição
-- | --
Objetivo deste documento | Apresentação de hoje: 1 caso de teste representativo de cada tipo do modelo (CT, UI, INT, API, SEC, PERF), independente do resultado ter sido Aprovado ou Reprovado.
Método de execução | Casos CT/UI/INT/SEC: testes automatizados em Node.js (testes/test_tipos.js), executando o CÓDIGO REAL extraído de index.html. Caso API: teste automatizado em Python (testes/test_api.py), subindo o servidor HTTP REAL de servidor.py numa porta local e fazendo requisições HTTP de verdade (só a função que abre o Chrome via Selenium foi substituída por um dublê).
Suíte completa | Este documento mostra 1 caso de cada tipo. A suíte completa, com 23 casos (12 CT, 3 UI, 2 INT, 2 API, 3 SEC, 1 PERF — 18 aprovados, 5 reprovados), está documentada em Casos_de_Teste_SGI_Tipos.docx.


<p><strong>3 aprovados, 3 reprovados</strong> — os reprovados são achados reais (bug de concorrência, XSS, custo de performance), ainda sem correção aplicada.</p></body></html><!--EndFragment-->
</body>
</html>