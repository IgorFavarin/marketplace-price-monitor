# Contexto e registro de decisões

## Origem do projeto
A conversa começou com o programa de afiliados Shopee: divulgação de links e recebimento de comissão por compras elegíveis. O usuário propôs coletar produtos diariamente, comparar alterações de preço e publicar automaticamente quando houver redução, em WhatsApp e Telegram. A discussão evoluiu para histórico próprio, comparação com mediana e mínimo, filtros, ETL Python/SQL e arquitetura modular. O usuário confirmou interesse em desenvolver com ajuda de IA, 15h semanais. Objetivo adicional: aprendizado e portfólio de dados.

## Decisões propostas (não são aprovação definitiva)
| ID | Escolha | Motivo/status |
|---|---|---|
| D01 | Python + SQL | Alinhamento ao aprendizado; proposto |
| D02 | SQLite primeiro | Baixo volume e simplicidade; proposto |
| D03 | Telegram antes do WhatsApp | Menor complexidade; proposto |
| D04 | 100 produtos, coleta diária | Escopo manejável; proposto |
| D05 | Preço histórico, não desconto do vendedor | Objetivo central; confirmado pelo usuário |
| D06 | Mediana 30 dias e limite inicial 10% | Evitar falsas promoções; a aprovar |
| D07 | ChatGPT planejamento, Codex implementação, Git como fonte de contexto | Fluxo sugerido |
| D08 | 15h/semana | Disponibilidade informada pelo usuário |
| D09 | Dry-run e fila persistente | Segurança/reexecução; proposta adicional |

## Pendências
Acesso API, termos, região e pagamentos; categorias prioritárias; definição de preço e variantes; horário de coleta; volume de postagens; filtros e critérios de aceitação comercial; orçamento e hospedagem. Nenhuma receita garantida. Não há código nem credenciais neste pacote.

## Handoff para Codex
Leia README.md, AGENTS.md, ROADMAP e este arquivo. Comece pela T01: apresente entendimento, riscos, dúvidas e plano da primeira sprint. Não crie a aplicação inteira. Ao finalizar cada tarefa, registre decisões novas, evidência de testes e progresso para permitir continuidade em outra sessão.

Referência de contexto persistente Codex: https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex
