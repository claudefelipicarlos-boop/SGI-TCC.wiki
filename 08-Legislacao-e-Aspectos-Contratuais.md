# 8. Legislação e Aspectos Contratuais

## 8.1 Legislação Relacionada

| Norma | O que trata | Impacto no SGI |
|---|---|---|
| **LGPD — Lei 13.709/2018** | Proteção de dados pessoais | O sistema armazena dados de clientes e contatos; exige finalidade definida para a coleta, segurança no armazenamento e possibilidade de exclusão de dados a pedido do titular. |
| **Lei 9.250/1995 e Lei 9.430/1996** | Obrigações fiscais federais | Determinam retenção de dados fiscais/contábeis por **5 anos** — único prazo de retenção do sistema com base legal direta. |
| **Marco Civil da Internet — Lei 12.965/2014** | Uso da internet no Brasil | Como o SGI é uma aplicação web (PWA), precisa respeitar princípios de neutralidade, privacidade e guarda de registros de acesso. |
| **Código de Defesa do Consumidor — Lei 8.078/1990** | Relação de consumo | Aplica-se à relação comercial entre o SGI (fornecedor) e as empresas assinantes dos planos pagos (consumidoras do serviço). |
| **NR-12** | Segurança em máquinas e equipamentos | Já referenciada no Tópico 3 — orienta quais informações de segurança podem ser registradas em cada Ordem de Serviço. |
| **ABNT NBR 5462** | Terminologia de confiabilidade e manutenção | Referência para padronizar os termos técnicos usados dentro do sistema. |

> **Nota de transparência:** os prazos de retenção de dados de **30 dias** e **2 anos** usados no documento de Termos de Uso são baseados em prática de mercado para produtos SaaS, não em uma lei brasileira específica. Só o prazo de **5 anos** para dados fiscais tem base legal direta (leis acima). Isso está registrado aqui pra ninguém apresentar esses prazos como "exigência legal" na banca sem essa ressalva.

## 8.2 Documentos Contratuais

| Documento | Finalidade | Status |
|---|---|---|
| **Termos de Uso** | Estabelece as regras de uso do sistema: cadastro, licença de uso, restrições, pagamento, cancelamento, encerramento de conta. | ✅ Feito (`Termos_Completo_SGI.docx`) |
| **Política de Privacidade (LGPD)** | Explica quais dados são coletados, com qual finalidade, por quanto tempo são guardados e quais direitos o titular tem sobre eles. | ✅ Feito — integrado ao mesmo documento de Termos de Uso |
| **Contrato de Prestação de Serviços** | Formaliza a relação comercial entre o SGI e a empresa assinante de um plano pago (Básico/Pro), incluindo SLA de suporte. | 🕓 Não desenvolvido ainda |
| **Contrato Cliente-Fornecedor** | Define obrigações entre o SGI e fornecedores de infraestrutura (ex: hospedagem), caso o sistema seja hospedado em nuvem paga no futuro. | 🕓 Não desenvolvido ainda |
| **Contrato de Suporte** | Detalha o nível de suporte técnico incluído em cada plano (ex: visitas presenciais do Plano Pro). | 🕓 Não desenvolvido ainda |
| **Acordo de Confidencialidade (NDA)** | Protegeria informações sensíveis trocadas com parceiros ou clientes-piloto durante testes do sistema. | 🕓 Não desenvolvido ainda |

O documento de Termos de Uso já cobre 16 seções: Definições, Aceitação dos Termos, Descrição do Sistema, Registro e Conta, Licença de Uso e Restrições, Privacidade/LGPD, Propriedade Intelectual, Garantias e Limitação de Responsabilidade, Indenização, Pagamento e Renovação, Interrupção/Encerramento, Cancelamento/Reembolso, Modificação dos Termos, Legislação e Resolução de Disputas, Contatos e Disposições Gerais.

> **Atenção antes de usar em produção:** os e-mails de contato usados no documento (ex: `privacidade@sgimanutencao.com.br`) são fictícios e precisam ser trocados por endereços reais antes de qualquer publicação oficial.

---
### Fontes consultadas
Planalto (LGPD, Marco Civil, CDC, leis fiscais), ABNT, normas regulamentadoras do Ministério do Trabalho — documentos de domínio público já usados na elaboração dos Termos de Uso do projeto.
