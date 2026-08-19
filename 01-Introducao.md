# 1. Introdução

## 1.1 Integrantes da Equipe
- **Felipi Braulino Sobottka** — Desenvolvimento (front-end, armazenamento local e integrações) e Pesquisa Técnica. Responsável pela arquitetura do sistema, pelo armazenamento de dados (LocalStorage) e pela integração com WhatsApp via automação em Python (Selenium).
- **Gabriel Felipe Monteiro Pereira** — Documentação, Formatação e Gerenciamento do Projeto. Responsável pela redação do TCC, organização desta Wiki, formatação ABNT e acompanhamento do cronograma da equipe.

**Professor Orientador:** Prof. Pedro Ramires da Silva Amalfi Costa

## 1.2 Breve Descrição do TCC
O **SGI (Sistema de Gestão de Manutenção Industrial)** é uma aplicação web progressiva (PWA) desenvolvida para empresas prestadoras de serviços de manutenção em máquinas e equipamentos industriais.

**Necessidade que atende:** essas empresas costumam controlar suas operações — carteira de clientes, ordens de serviço, agenda de manutenções — de forma manual ou dispersa em planilhas, o que dificulta o acompanhamento e gera perda de informação. O SGI centraliza esse controle em um único sistema.

**Como funciona:** o sistema permite cadastrar clientes e equipamentos, abrir e acompanhar ordens de serviço, agendar manutenções preventivas e corretivas, enviar alertas automáticos via WhatsApp e visualizar indicadores de desempenho em um dashboard.

**Público-alvo:** pequenas e médias empresas prestadoras de serviços de manutenção industrial (mecânica, elétrica, hidráulica, entre outras), com foco inicial na região de Mogi Guaçu e RA de Campinas.

**Benefícios:** redução de retrabalho, menos falhas de agendamento, histórico de atendimentos centralizado, comunicação mais ágil com o cliente e decisões apoiadas em dados reais de operação.

## 1.3 Área de Atuação
O projeto atua no segmento **industrial**, especificamente na prestação de serviços de manutenção de máquinas e equipamentos para indústrias de pequeno, médio e grande porte.

Atualmente, boa parte desse mercado ainda opera de maneira reativa: uma pesquisa da ABB (2025) mostra que 21% das empresas industriais ainda utilizam exclusivamente o modelo de manutenção corretiva, agindo somente depois que a falha já ocorreu. Esse cenário se soma a um baixo nível de digitalização entre pequenas empresas brasileiras de modo geral: segundo a "Pesquisa de Maturidade Digital 2024" (Abdi/Sebrae), apenas 27% das pequenas empresas do país possuem sistemas de gestão integrados, mesmo com 86% delas tendo acesso à internet de alta velocidade — o índice médio de maturidade digital das PMEs fica em 35 pontos, numa escala de 0 a 80.

## 1.4 Problema Encontrado
O principal problema identificado é a falta de ferramentas acessíveis de gestão para empresas de manutenção de pequeno e médio porte, o que gera consequências financeiras e operacionais relevantes:

- Uma pesquisa da ABB (2025) aponta que a indústria brasileira perde, em média, mais de R$ 700 mil por hora com paradas não planejadas.
- Em escala mais ampla, um estudo da IndustriALL/Timenow ("Wrench Time: Maturidade e Performance na Manutenção Industrial", 2026) mostra que, no Brasil, apenas 34% da jornada de trabalho da manutenção é convertida em execução técnica direta — os outros 66% se perdem em deslocamentos, esperas, burocracia e falhas de planejamento.
- Esse mesmo estudo indica que uma hora de parada não planejada pode custar, em média, US$ 125 mil, considerando perda de produção, desperdício de insumos e atrasos logísticos.

**Quem sofre com o problema:** as próprias empresas de manutenção (que perdem eficiência, credibilidade e faturamento) e seus clientes — as indústrias contratantes — que enfrentam equipamentos parados por mais tempo que o necessário.

**Dificuldades encontradas hoje:**
- Falta de padronização no registro de ordens de serviço;
- Perda de histórico de manutenções, muitas vezes dependente da memória do técnico ou de anotações em papel;
- Dificuldade em agendar preventivas e identificar clientes inativos a tempo;
- Comunicação informal (telefone/WhatsApp pessoal), sem rastreabilidade;
- Ausência de indicadores para apoiar decisões gerenciais.

## 1.5 Formas de Resolver o Problema
O SGI propõe resolver esse cenário por meio de:

- **Cadastro centralizado** de clientes e equipamentos, eliminando a dependência de planilhas soltas;
- **Ordens de Serviço digitais**, com abertura, acompanhamento e histórico organizados no sistema;
- **Agendamento automático** de manutenções preventivas e corretivas, com alertas antecipados;
- **Notificações automatizadas via WhatsApp** (automação em Python com Selenium) para clientes e técnicos, reduzindo esquecimentos e formalizando a comunicação;
- **Dashboard com indicadores** (OS abertas/fechadas, tempo médio de atendimento, clientes ativos/inativos), apoiando decisões gerenciais;
- **Interface PWA**, acessível pelo navegador sem necessidade de instalação, funcionando tanto em desktop quanto em dispositivos móveis.

Como resultado, o cliente final passa a ter equipamentos parados por menos tempo, atendimento mais ágil e rastreável, histórico sempre disponível e comunicação proativa — recebendo avisos de manutenção preventiva antes que o problema realmente aconteça.

---
### Fontes consultadas
- Pesquisa da ABB, via Jornal Empresas & Negócios (2025), sobre o custo de paradas industriais não planejadas no Brasil.
- IndustriALL/Timenow — Report "Wrench Time: Maturidade e Performance na Manutenção Industrial" (2026).
- Abdi/Sebrae — "Pesquisa de Maturidade Digital 2024".
