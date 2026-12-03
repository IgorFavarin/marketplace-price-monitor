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

Em 03/12/2026, o desenvolvedor informou que criou a conta Shopee, configurou a carteira Maree e solicitou acesso à API. A solicitação aguarda aprovação. A configuração da carteira ainda deixa pendente a confirmação de elegibilidade e recebimento.

| Pendência | Responsável e tarefa | Evidência esperada | Efeito enquanto aberta |
|---|---|---|---|
| Acesso e contrato da API | Desenvolvedor com apoio do Codex, T03 | Aprovação, contrato oficial, consulta autorizada com resposta anonimizada, limites e paginação | Coleta apenas com fixtures |
| Identidade e semântica de preço | Desenvolvedor com apoio do Codex, T03 e T04 | Evidência de origem, loja, item, variante, moeda e base de preço comparável | Sem alegação de queda para dados ambíguos |
| Retenção e divulgação automatizada | Desenvolvedor com apoio do Codex, T03 | Termos ou confirmação oficial aplicável à conta e ao uso pretendido | Sem retenção ou divulgação real sem confirmação aplicável |
| Elegibilidade e pagamentos | Desenvolvedor, T03 | Condições de cadastro e recebimento aplicáveis à situação de residência informada | Monetização pendente e piloto condicionado à elegibilidade |
| Link afiliado | Desenvolvedor com apoio do Codex, T03 e T11 | Contrato oficial e link rastreável validado para o canal | Piloto com afiliados pendente |
| Categoria e lista inicial | Desenvolvedor, T04 | Uma categoria candidata e dois exemplos de preços representativos | Fixtures iniciais podem usar exemplos genéricos |
| Cobertura histórica, filtros e repetição entre lotes | Desenvolvedor com apoio do Codex, T09 e T10 | Casos aprovados para lacunas, filtros, cooldown e mudança material | Operação em `dry-run` para casos sem regra aprovada |
| Horários e volume de postagens | Desenvolvedor, T13 | Horário, fuso e limite diário definidos | Sem automação de envios |
| Orçamento, hospedagem e avaliação comercial | Desenvolvedor, antes de T18 para hospedagem e na T20 para o piloto comercial | Teto de custo e métricas do piloto, como conversões validadas quando disponíveis | Sem contratação ou conclusão sobre retorno comercial |

## Escopo aprovado na T01

- Nome oficial `marketplace-price-monitor`, com Shopee Brasil como primeira origem e Telegram como primeiro canal. Os objetivos são aprendizado, portfólio e monetização.
- Dois marcos de entrega: demonstração local com fixtures e `dry-run`, seguida de piloto privado condicionado às validações e à autorização de envio.
- Identidade inclui a origem do marketplace. A observação atual precisa ser válida e comparável antes de avaliar o histórico. Com histórico insuficiente, a oferta fica em `dry-run`.

## Handoff para Codex
Leia README.md, AGENTS.md, ROADMAP e este arquivo. Comece pela T01: apresente entendimento, riscos, dúvidas e plano da primeira sprint. Não crie a aplicação inteira. Ao finalizar cada tarefa, registre decisões novas, evidência de testes e progresso para permitir continuidade em outra sessão.

Referência de contexto persistente Codex: https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex
