# 4. Prototipagem

## Resumo
O SGI foi prototipado direto em código funcional (HTML/CSS/JS), não em uma ferramenta de design separada. O sistema tem **10 telas reais**: Login/Cadastro, Dashboard, Ordens de Serviço, Agenda, Relatórios, Cadastro de Máquinas (Ativos), Estoque, Técnicos e Peças, WhatsApp e Configurações — cobrindo **15 requisitos funcionais** já implementados. A identidade visual usa a fonte **Inter**, ícones **Tabler** e uma paleta de cores semântica com base **navy** (`#0C2340`), onde cada cor tem um significado fixo: verde = concluído, vermelho = atrasado, azul = planejado, âmbar = vence hoje. Dois pontos ainda precisam de confirmação antes da entrega: responsividade para celular e status real de PWA instalável (ver Requisitos Não Funcionais abaixo).

> Esta página foi atualizada com base no código real do sistema (`index.html` / `servidor.py`), e não em um protótipo do Figma — a equipe optou por prototipar direto em HTML/CSS/JS funcional em vez de usar uma ferramenta de design separada.

## 4.1 Requisitos Funcionais
| Código | Requisito | Descrição |
|---|---|---|
| RF01 | Autenticação | Login e cadastro de usuário com e-mail e senha (com confirmação de senha no cadastro). |
| RF02 | Dashboard | Exibir indicadores em tempo real: OS atrasadas, que vencem hoje, planejadas e concluídas, além da lista das próximas OS. |
| RF03 | Cadastrar Ordem de Serviço | Criar OS vinculada a máquina, planta, tipo e prioridade/criticidade. |
| RF04 | Acompanhar status da OS | Badge de pendências no menu lateral, com contagem atualizada. |
| RF05 | Registrar horas de execução | Comparar horas estimadas x horas reais gastas em cada OS. |
| RF06 | Agenda | Visualização em calendário das manutenções, filtrável por planta e status. |
| RF07 | Ações em massa | Reagendar várias OS de uma vez, com seleção múltipla. |
| RF08 | Cadastrar Ativos (máquinas) | Nome, local, planta, status, horas de uso e tag/identificador do equipamento. |
| RF09 | Listar por criticidade | Filtrar ativos e OS por nível de criticidade. |
| RF10 | Controlar Estoque | Cadastro com busca, categoria e status (baixo / ok / esgotado). |
| RF11 | Cadastrar Técnicos e Peças | Gestão da equipe técnica e de contatos/peças/fornecedores. |
| RF12 | Gerar Relatórios | Filtros por mês, ano, planta e tipo, com KPIs consolidados. |
| RF13 | Alertas automáticos via WhatsApp | Tela dedicada mostrando status do servidor de envio (`servidor.py`) e histórico de mensagens enviadas. |
| RF14 | Configurar destinatários | Definir quem recebe os alertas automáticos. |
| RF15 | Busca global | Campo de busca único para localizar informações no sistema. |

## 4.2 Requisitos Não Funcionais
| Código | Categoria | Descrição |
|---|---|---|
| RNF01 | Desempenho | Interface reativa via JavaScript puro, sem recarregar a página a cada ação. |
| RNF02 | Segurança | Autenticação obrigatória (tela de login) antes de acessar qualquer dado do sistema. |
| RNF03 | Usabilidade | Modal de confirmação antes de ações destrutivas (ex: excluir ativo); feedback visual via toast após cada ação. |
| RNF04 | Consistência visual | Paleta de cores semânticas aplicada em todo o sistema (verde = concluído, vermelho = atrasado, azul = planejado, âmbar = vence hoje). |
| RNF05 | Compatibilidade | Testado em Chrome; usa a fonte Inter e ícones Tabler Icons via CDN. |
| RNF06 | Responsividade | 🟡 **Ainda não confirmada no código** — não foram encontradas media queries (`@media`) no `index.html` atual. O layout em sidebar visto no desktop pode não se adaptar automaticamente a telas pequenas ainda. Vale testar em celular antes da apresentação. |
| RNF07 | PWA (instalável/offline) | 🟡 **Ainda não confirmada** — não foi encontrado `manifest.json` nem registro de Service Worker no `index.html` atual. Hoje o sistema roda como página web comum (via XAMPP), não como PWA instalável. Se o README continuar chamando o sistema de "PWA", vale ajustar o texto ou implementar essas duas peças antes da entrega. |

## 4.3 Personas

### Persona 1 — Carlos Mendes
- **Idade:** 42 anos
- **Profissão:** Dono de empresa de manutenção industrial de pequeno porte (8 funcionários)
- **Objetivos:** organizar a carteira de clientes, reduzir esquecimentos de manutenções preventivas, acompanhar indicadores do negócio
- **Dificuldades:** perde controle das OS quando a demanda aumenta; depende de anotações e WhatsApp pessoal
- **Conhecimento tecnológico:** básico a intermediário — usa celular e planilhas, nunca usou um sistema de gestão dedicado
- **Necessidades:** dashboard simples, alertas automáticos, pouco tempo de aprendizado

### Persona 2 — Renata Alves
- **Idade:** 29 anos
- **Profissão:** Técnica de manutenção, responsável por agendamentos numa empresa de médio porte
- **Objetivos:** visão clara da agenda por planta, evitar conflitos de horário entre técnicos, registrar rapidamente cada visita (horas reais x estimadas)
- **Dificuldades:** informações espalhadas entre papel, WhatsApp e planilha; retrabalho ao repassar dados
- **Conhecimento tecnológico:** intermediário — confortável com apps e sistemas web
- **Necessidades:** calendário visual, relatórios por período, cadastro rápido de ativos

## 4.4 Fluxo de Interação de Dados

```mermaid
flowchart TD
    A[Usuario faz login] --> B[Dashboard: indicadores e proximas OS]
    B --> C[Abre Ordem de Servico]
    C --> D[Vincula planta, maquina e prioridade]
    D --> E{Tipo de manutencao}
    E -->|Preventiva| F[Agenda calendario com data]
    E -->|Corretiva| G[Tecnico registra horas reais e observacoes]
    F --> H[Alerta automatico via WhatsApp - servidor.py]
    G --> I[OS concluida - badge atualizado]
    H --> I
    I --> J[Relatorios: KPIs por mes/planta/tipo]
    J --> K[Estoque e Ativos atualizados conforme uso]
```

**Explicação:** o fluxo passa por login, dashboard, abertura de OS (vinculada a planta/máquina), execução (preventiva agendada ou corretiva registrada com horas reais), alerta automático via WhatsApp, e fechamento com atualização de indicadores, relatórios, estoque e ativos — cobrindo o ciclo completo, não só a abertura da OS.

## 4.5 Heurísticas de Nielsen
> Análise feita em cima do sistema real (não mais genérica).

1. **Visibilidade do status do sistema** ✅ — badge de pendências no menu, contadores do dashboard (atrasadas/vence hoje/planejadas/concluídas) e status do servidor WhatsApp sempre visíveis.
2. **Compatibilidade com o mundo real** ✅ — termos do próprio setor (OS, planta, ativo, criticidade, preventiva/corretiva).
3. **Controle e liberdade do usuário** ✅ — modal de confirmação antes de excluir um ativo, permitindo cancelar a ação.
4. **Consistência e padrões** ✅ — paleta de cores semânticas fixa (verde/vermelho/azul/âmbar) usada em todas as telas para o mesmo tipo de status.
5. **Prevenção de erros** ✅ — `confirm-modal` genérico reaproveitado nas ações destrutivas do sistema.
6. **Reconhecimento em vez de memorização** ✅ — menu lateral fixo com ícones e labels, sem exigir comandos decorados.
7. **Flexibilidade e eficiência de uso** ✅ — ação em massa (reagendar várias OS de uma vez) e busca global.
8. **Estética e design minimalista** ✅ — dashboard com só os 4 indicadores essenciais, sem poluição visual.
9. **Ajuda a reconhecer, diagnosticar e corrigir erros** 🟡 — existe um campo de erro dedicado nos formulários de login/cadastro (`l-err`, `c-err`); vale conferir se as mensagens são realmente claras (ex: "senha incorreta" vs um erro genérico).
10. **Ajuda e documentação** 🔴 — não foi encontrada nenhuma seção de ajuda/tooltip no código. Se o professor perguntar na banca, essa é a heurística mais fraca hoje — pode valer uma resposta pronta tipo "não implementamos ajuda in-app por priorizar o core do sistema no tempo disponível".

## 4.6 Protótipo — Telas do Sistema Real

| Tela | Objetivo | Componentes principais |
|---|---|---|
| **Login / Cadastro** | Autenticar o usuário | Campos de e-mail e senha (+ confirmação no cadastro), mensagens de erro dedicadas |
| **Dashboard** | Visão geral do dia a dia | 4 cards de indicadores (atrasadas, vence hoje, planejadas, concluídas), lista de próximas OS |
| **Ordens de Serviço** | Gerenciar o ciclo de manutenção | Tabela de OS, formulário com planta/máquina/tipo/prioridade, campo de horas reais x estimadas |
| **Agenda** | Planejar manutenções no tempo | Calendário (`calgrid`), filtro por planta e status, ação em massa de reagendamento |
| **Relatórios** | Apoiar decisões gerenciais | Filtros por mês/ano/planta/tipo, KPIs consolidados |
| **Cadastro / Máquinas (Ativos)** | Gerenciar o parque de equipamentos | Nome, local, planta, status, horas de uso, tag, lista por criticidade |
| **Estoque** | Controlar peças e insumos | Busca, categoria, indicadores de status (baixo/ok/esgotado) |
| **Técnicos e Peças** | Gerenciar equipe e contatos | Cadastro de técnicos e peças/fornecedores |
| **WhatsApp** | Acompanhar os alertas automáticos | Status do servidor (`servidor.py`), histórico de mensagens enviadas, configuração de destinatários |
| **Configurações** | Dados do usuário logado | Perfil (nome, e-mail, avatar) |

*(Se quiser anexar prints de cada tela na Wiki, é só rodar o sistema, tirar um print de cada uma das 10 telas acima e me mandar — eu formato certinho com legenda embaixo de cada imagem.)*

## 4.7 UI / UX

- **Identidade visual:** tema navy (`#0C2340`) como cor de base, transmitindo seriedade e confiabilidade — adequado ao contexto industrial.
- **Paleta de cores (real, usada no código):**

| Uso | Cor | Hex |
|---|---|---|
| Base / navegação | Navy | `#0C2340` |
| Concluído | Verde | `#059669` |
| Atrasado | Vermelho | `#DC2626` |
| Planejado | Azul | `#2563EB` |
| Vence hoje / alerta | Âmbar | `#D97706` |
| Ação destrutiva | Vermelho escuro | `#B91C1C` |
| Escala neutra | Cinza (9 tons) | `#F6F7F9` a `#161B23` |

- **Tipografia:** fonte **Inter** (`'Inter', system-ui, sans-serif`), boa legibilidade em telas de qualquer tamanho.
- **Ícones:** biblioteca **Tabler Icons**, consistente em todas as telas do menu.
- **Componentes de feedback:** modal de confirmação (`confirm-modal`), notificações toast, badge de contagem em tempo real no menu.
- **Acessibilidade e responsividade:** ver observação nos Requisitos Não Funcionais (RNF06/RNF07) — pontos a confirmar/ajustar antes da entrega final.
