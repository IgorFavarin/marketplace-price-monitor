# Testes, execução e operação

## Casos mínimos
| Caso | Esperado |
|---|---|
| 19990 → 13990 centavos | Queda 30,02% |
| 10000 → 15000 → 10000 | Sem promoção relevante frente à mediana habitual |
| Primeiro registro | Sem comparação |
| Ausente/zero/indisponível | Não publicar |
| Variante ou moeda diferente | Não comparar |
| Mesmo lote reexecutado | Sem nova observação/publicação |
| HTTP 429/5xx | Backoff limitado conforme contrato |
| GraphQL errors com HTTP 200 | Falha tratada |
| Timeout Telegram após envio possível | Estado uncertain; sem retry cego |
| Falha parcial da coleta | Registrar e não usar dados antigos como novos |

Testes unitários de cálculo e regras; integração com SQLite temporário e HTTP mock; smoke real somente com autorização. Dry-run padrão. Verificar logs sem segredos, contadores e retorno não zero em falhas fatais. Timezone UTC para armazenamento e horário comercial do Brasil explicitamente configurado para publicação.

## Operação
Executar localmente primeiro; computador desligado não executa tarefas. Depois VPS com cron/systemd timer, bloqueio de concorrência, backups SQLite consistentes, testes de restauração e alertas de falha. Definir retenção conforme termos. Controlar volume de mensagens por dia e espaçamento para evitar spam. Pausar bot por configuração sem perda de histórico. Nunca divulgar credenciais.
