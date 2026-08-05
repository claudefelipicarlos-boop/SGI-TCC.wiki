# 4. Prototipagem

## 4.1 Requisitos Funcionais
| Código | Requisito | Descrição |
|---|---|---|
| RF01 | Cadastrar clientes | Registrar empresas contratantes dos serviços de manutenção, com dados de contato. |
| RF02 | Cadastrar equipamentos | Vincular máquinas/equipamentos a cada cliente cadastrado. |
| RF03 | Abrir Ordem de Serviço (OS) | Criar uma OS vinculada a um cliente e equipamento específicos. |
| RF04 | Acompanhar status da OS | Exibir e atualizar o status (aberta, em andamento, concluída). |
| RF05 | Agendar manutenção preventiva | Definir data e periodicidade de manutenções futuras. |
| RF06 | Registrar manutenção corretiva | Documentar motivo da falha e solução aplicada. |
| RF07 | Enviar alertas via WhatsApp | Notificar clientes/técnicos automaticamente (agendamento, conclusão de OS). |
| RF08 | Exibir dashboard | Mostrar indicadores: OS abertas/fechadas, clientes ativos/inativos, tempo médio de atendimento. |
| RF09 | Autenticar usuários | Controlar login e acesso ao sistema. |
| RF10 | Consultar histórico | Exibir histórico completo de atendimentos por cliente/equipamento. |
| RF11 | Gerar relatórios | Exportar relatórios de manutenção por período. |

## 4.2 Requisitos Não Funcionais
| Código | Categoria | Descrição |
|---|---|---|
| RNF01 | Desempenho | Ações principais (abrir OS, consultar histórico) respondem em até 2s em uso normal. |
| RNF02 | Segurança | Senhas armazenadas com hash; dados de clientes acessíveis só a usuários autenticados. |
| RNF03 | Disponibilidade | Sistema acessível durante horário comercial, com mínimo de interrupções. |
| RNF04 | Usabilidade | No máximo 3 cliques para acessar as funções mais usadas. |
| RNF05 | Compatibilidade | Funciona nos principais navegadores (Chrome, Edge, Firefox) e resoluções de tela. |
| RNF06 | Escalabilidade | Banco de dados suporta crescimento da carteira de clientes sem perda de desempenho perceptível. |
| RNF07 | Responsividade | Interface adaptável a dispositivos móveis e desktop (PWA). |

## 4.3 Personas

### Persona 1 — Carlos Mendes
- **Idade:** 42 anos
- **Profissão:** Dono de empresa de manutenção industrial de pequeno porte (8 funcionários)
- **Objetivos:** organizar a carteira de clientes, reduzir esquecimentos de manutenções preventivas, crescer a base de clientes ativos
- **Dificuldades:** perde controle das OS quando a demanda aumenta; depende de anotações e WhatsApp pessoal
- **Conhecimento tecnológico:** básico a intermediário — usa celular e planilhas, nunca usou um sistema de gestão dedicado
- **Necessidades:** sistema simples, rápido de aprender, que funcione bem no celular durante visitas técnicas

### Persona 2 — Renata Alves
- **Idade:** 29 anos
- **Profissão:** Técnica de manutenção, responsável por agendamentos numa empresa de médio porte
- **Objetivos:** visão clara da agenda semanal, evitar conflitos de horário entre técnicos, registrar rapidamente cada visita
- **Dificuldades:** informações espalhadas entre papel, WhatsApp e planilha compartilhada; retrabalho ao repassar dados pro financeiro
- **Conhecimento tecnológico:** intermediário — confortável com apps e sistemas web
- **Necessidades:** dashboard visual da agenda, notificações automáticas pros clientes, histórico centralizado

## 4.4 Fluxo de Interação de Dados

```mermaid
flowchart TD
    A[Cliente solicita manutenção] --> B[Atendente cadastra/consulta cliente no SGI]
    B --> C[Sistema verifica equipamento vinculado]
    C --> D[Abertura da Ordem de Servico OS]
    D --> E{Tipo de manutencao}
    E -->|Preventiva| F[Sistema agenda data conforme periodicidade]
    E -->|Corretiva| G[Tecnico registra diagnostico e execucao]
    F --> H[Alerta automatico via WhatsApp]
    G --> I[OS marcada como concluida]
    H --> I
    I --> J[Dados atualizados no Dashboard]
    J --> K[Historico do cliente atualizado]
```

**Explicação das etapas:** o fluxo começa no contato do cliente e passa pelo cadastro/consulta no sistema, abertura da OS, execução (preventiva ou corretiva), notificação automática via WhatsApp e, por fim, atualização do dashboard e do histórico — fechando o ciclo de rastreabilidade que hoje não existe no processo manual.

## 4.5 Heurísticas de Nielsen
> Aplicação planejada com base no design do sistema. Recomenda-se revalidar cada item diretamente nas telas finais do Figma antes da apresentação.

1. **Visibilidade do status do sistema** — status da OS (aberta/andamento/concluída) e dashboard sempre visíveis.
2. **Compatibilidade com o mundo real** — uso de termos já familiares ao setor (OS, preventiva, corretiva).
3. **Controle e liberdade do usuário** — possibilidade de editar/cancelar uma OS antes de finalizá-la.
4. **Consistência e padrões** — mesmo padrão visual de botões e navegação em todas as telas.
5. **Prevenção de erros** — confirmação antes de excluir um cadastro ou cancelar uma OS.
6. **Reconhecimento em vez de memorização** — menus e listas visíveis, sem exigir comandos decorados.
7. **Flexibilidade e eficiência de uso** — atalhos para ações recorrentes (ex: duplicar última OS de um cliente).
8. **Estética e design minimalista** — dashboard com apenas os indicadores essenciais.
9. **Ajuda a reconhecer, diagnosticar e corrigir erros** — mensagens de erro claras com sugestão do que fazer.
10. **Ajuda e documentação** — tooltips ou seção de ajuda para novos usuários.

## 4.6 Protótipo
🕓 **Pendente:** anexar aqui o link do Figma e, para cada tela, descrever objetivo, funcionalidades, componentes utilizados, fluxo de navegação e decisões de design. Me manda o link do Figma (ou prints das telas) que eu preencho essa parte tela por tela.

## 4.7 UI / UX
> Proposta inicial — ajustar conforme o que já foi decidido no Figma, se houver algo definido.

- **Identidade visual:** transmitir confiabilidade e organização, com uma base tecnológica/industrial.
- **Paleta de cores (proposta):** azul petróleo `#1B3A4B` (base), azul claro `#4A90A4` (secundária), verde `#4CAF83` (sucesso/confirmação), laranja `#F2994A` (alertas), cinza claro `#F5F5F5` (fundo).
- **Tipografia:** fonte sem serifa (ex: Inter ou Roboto), priorizando legibilidade em telas pequenas.
- **Ícones:** biblioteca outline consistente (ex: Lucide ou Feather Icons).
- **Acessibilidade:** contraste mínimo AA (WCAG), textos redimensionáveis, texto alternativo em ícones.
- **Responsividade:** layout mobile-first, já que boa parte do uso acontece em campo, pelo celular.
- **Experiência do usuário:** fluxo enxuto para abrir uma OS, priorizando poucos cliques — o técnico costuma estar com pressa ou em campo.
