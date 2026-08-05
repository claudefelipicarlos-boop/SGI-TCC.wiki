# 2. Estudo de Viabilidade

## 2.1 Viabilidade Operacional
**Conhecimentos necessários à equipe:**
- Lógica de programação e estruturas de dados
- Desenvolvimento front-end (HTML5, CSS3, JavaScript, conceitos de PWA)
- Back-end e API (Node.js/Express)
- Banco de dados relacional (MySQL — modelagem, consultas, integridade referencial)
- Versionamento de código (Git/GitHub)
- Noções de UX/UI e prototipação (Figma)
- Normas ABNT para documentação acadêmica

**Cursos/treinamentos:** a grade curricular do curso técnico em Desenvolvimento de Sistemas já cobre a maior parte desses conteúdos. Complementos pontuais são buscados em documentação oficial (Node.js, MySQL) e materiais gratuitos (MDN, W3Schools, YouTube) conforme surgem necessidades específicas durante o desenvolvimento.

**Divisão das atividades:** a equipe se divide por afinidade técnica — Felipi Braulino Sobottka concentra programação, banco de dados e pesquisa técnica; Gabriel Felipe Monteiro Pereira concentra documentação, formatação ABNT e gerenciamento de prazos. A rotina segue um padrão fixo: segunda a quarta para programação/pesquisa, quinta e sexta para formatação/revisão.

**Capacidade técnica da equipe:** já validada na prática — o sistema conta com um MVP funcional rodando, com cadastro, telas principais e integração inicial implementados, demonstrando que a equipe consegue concluir o escopo proposto dentro do prazo do curso técnico.

## 2.2 Viabilidade Técnica

**Infraestrutura utilizada:**

| Camada | Tecnologia |
|---|---|
| Front-end | HTML5, CSS3, JavaScript (PWA) |
| Armazenamento local | LocalStorage / JSON |
| Back-end | Node.js + Express |
| Banco de dados | MySQL |
| Integrações | WhatsApp (whatsapp-web.js) |
| Ambiente de desenvolvimento | XAMPP (local) |
| Versionamento | Git + GitHub |
| Prototipação | Figma |
| Editor de código | Visual Studio Code |

> **Nota para revisão:** parte do código já commitado no repositório usa Python (`servidor.py`). Se o back-end definitivo migrar total ou parcialmente para Python, esta tabela precisa ser atualizada antes da entrega final.

**Por que essas tecnologias foram escolhidas:** a abordagem PWA (HTML/CSS/JS) permite acesso via navegador em qualquer dispositivo, sem depender de loja de aplicativos; Node.js/Express usa a mesma linguagem do front-end, o que agiliza o desenvolvimento com uma equipe pequena; MySQL é gratuito, robusto e bem documentado, adequado ao volume de dados de uma pequena/média empresa de manutenção; o whatsapp-web.js permite alertas automatizados sem o custo de uma API comercial (detalhado em 2.4).

**Onde será utilizada:** ambiente local (XAMPP/Node) durante o desenvolvimento do TCC; para a demonstração final, está sendo avaliada hospedagem em provedor com camada gratuita.

Todas as ferramentas listadas são gratuitas ou de uso livre — não há licenças pagas envolvidas no desenvolvimento atual.

## 2.3 Viabilidade de Cronograma

| Etapa | Período | Responsável principal |
|---|---|---|
| Levantamento bibliográfico, definição do problema e objetivos (Cap. 1) | até 30/abr | Felipi (pesquisa) + Gabriel (redação) |
| Definição de arquitetura, stack e diagramas (Cap. 2) | até 03/jul | Felipi (arquitetura) + Gabriel (formatação) |
| Configuração de ambiente, banco de dados, back-end, front-end e integração WhatsApp (Cap. 3) | 21 a 25/set | Felipi (desenvolvimento) + Gabriel (documentação) |
| Testes, correção de bugs e entrega final do TCC | 19 a 23/out | Ambos |
| Treinamento para a banca (ensaio, simulação de perguntas) | 26/out a 13/nov | Ambos |
| Apresentação final (banca) | 16 a 20/nov | Ambos |

*(Cronograma detalhado disponível na planilha oficial de divisão de tarefas da equipe.)*

## 2.4 Viabilidade Econômica

O projeto foi desenvolvido inteiramente com **ferramentas gratuitas**: editor de código (VS Code), banco de dados (MySQL Community), versionamento (Git/GitHub), prototipação (Figma) e a biblioteca de integração com WhatsApp (whatsapp-web.js) não têm custo de licença. Durante o desenvolvimento, o ambiente roda localmente (XAMPP), sem custo de hospedagem.

**Estimativa de custo caso o sistema usasse soluções comerciais equivalentes:**

| Item | Estimativa comercial |
|---|---|
| Hospedagem (VPS) | R$ 30 a R$ 120/mês |
| Domínio .com.br | ≈ R$ 40/ano |
| WhatsApp Business API oficial — mensalidade do integrador (BSP) | R$ 200 a R$ 1.200/mês |
| WhatsApp Business API oficial — custo por conversa | R$ 0,04 a R$ 0,38, conforme categoria |
| Banco de dados gerenciado | R$ 0 (MySQL é gratuito) |

Ao optar por ferramentas gratuitas/open-source e pela biblioteca não oficial `whatsapp-web.js` em vez da API paga da Meta, a equipe evita um custo estimado em centenas de reais por mês que seria necessário numa versão comercial do sistema. Isso também orienta um possível modelo de precificação futuro: um plano gratuito/básico sustentado pela infraestrutura atual, com upgrade pago apenas se o volume de clientes exigir a API oficial do WhatsApp.

---
### Fontes consultadas
- Homehost, Hostinger e Guia do Host — faixas de preço de hospedagem VPS no Brasil (2026).
- Umbler, SleekFlow, Nice Chat e Agência Kaizen — tabelas de preço da API oficial do WhatsApp Business (2026).
