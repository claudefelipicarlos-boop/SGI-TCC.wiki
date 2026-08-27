Achados de Teste — SGI (26/08/2026)
Suíte de testes automatizados (CT, UI, INT, API, SEC, PERF) rodada contra o código real do sistema. 5 achados reais ainda sem correção, documentados abaixo com o trecho de código que prova o problema.

Nota: não tenho acesso ao navegador rodando o app nesta sessão, então as "evidências" aqui são o código-fonte real (mais forte que print de tela — mostra a causa, não só o sintoma). Se quiser, tire um print da tela reproduzindo cada cenário e adicione nas seções abaixo.


🔴 INT-001 — Numeração de OS não é atômica (condição de corrida)
Duas OS criadas ao mesmo tempo podem receber o mesmo número (OS-XXXX).

const snap=await db.collection('ordens_servico').get();

const num=`OS-${2900+snap.size+1}`;

Lê o tamanho da coleção e grava em duas chamadas separadas — sem transação. Comparar com o padrão correto, já usado em Máquina/Técnico/Peça:

async function proximoCodigo(tipoContador,prefixo){

  const ref=db.collection('contadores').doc(tipoContador);

  const novoSeq=await db.runTransaction(async tx=>{

    const snap=await tx.get(ref);

    const atual=(snap.exists&&snap.data().seq)||0;

    const novo=atual+1;

    tx.set(ref,{seq:novo},{merge:true});

    return novo;

  });

  return `${prefixo}-${String(novoSeq).padStart(4,'0')}`;

}


🔴 PERF-001 — Mesma causa raiz: custo de leitura cresce sem limite
Cada OS nova lê a coleção inteira só pra contar quantos documentos já existem (3.000 OS cadastradas = 3.000 documentos lidos pra gerar 1 número). proximoCodigo() lê sempre exatamente 1 documento, não importa o tamanho da coleção.


🔴 SEC-001 — Regra do Firestore não isola dados por cliente
allow read, write: if request.auth != null;

Só exige estar logado — não compara o clienteId do documento com o da conta. Qualquer conta autenticada consegue ler/gravar dados de outro cliente usando o SDK do Firestore direto, contornando as telas do app.


🔴 SEC-002 — XSS armazenado (nome de cliente vira código malicioso)
function popularClientesConta(){

  const sel=document.getElementById('ct-cliente');if(!sel)return;

  const v=sel.value;

  sel.innerHTML='<option value="">Selecione...</option>'+[...CL].sort((a,b)=>(a.nome||'').localeCompare(b.nome||'')).map(c=>`<option value="${c.id}">${c.nome}</option>`).join('');

  sel.value=v;

}

${c.nome} entra direto no innerHTML, sem escapar. Um cliente cadastrado com nome <img src=x onerror="..."> executa o script no navegador de quem abrir essa tela. Mesmo padrão aparece em ~48 pontos do index.html.


🔴 SEC-003 — Endpoint de WhatsApp sem autenticação
def _cors(self):

    self.send_header("Access-Control-Allow-Origin",  "*")

    self.send_header("Access-Control-Allow-Methods", "GET, POST, OPTIONS")

    self.send_header("Access-Control-Allow-Headers", "Content-Type")

O endpoint /enviar (dispara mensagem real de WhatsApp) aceita qualquer requisição, de qualquer origem (Access-Control-Allow-Origin: *), sem senha nem token.


Correções recomendadas (resumo)
INT-001 / PERF-001 — trocar a numeração de OS por um contador transacional (proximoCodigo), igual ao já usado em MAQ/TEC/PC.
SEC-001 — regra do Firestore comparando resource.data.clienteId com o clienteId da conta logada.
SEC-002 — função escapeHtml() aplicada a todo valor de usuário antes de entrar em innerHTML.
SEC-003 — exigir uma chave de API no header, e restringir Access-Control-Allow-Origin ao domínio real do app.

![diagrama](diagramas_achados.png)