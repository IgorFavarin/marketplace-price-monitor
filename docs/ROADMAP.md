# Roadmap e backlog

Disponibilidade: 15h/semana. MVP estimado 45–60h (3–4 semanas); operação mais robusta 90–120h (6–8 semanas). Cronograma abaixo usa teto de 120h; aprovação externa e formação de histórico são tempo calendário adicional. Um histórico real de 30 dias só existe depois de 30 dias de coleta adequada.

| Semana | Tarefas | Horas | Entrega |
|---|---|---:|---|
| 1 | T01 validar escopo/documentos 3h; T02 ambiente/Git 3h; T03 pesquisa e acesso API 5h; T04 fixtures/contrato 4h | 15 | Viabilidade e primeira consulta ou mock |
| 2 | T05 extrator/paginação 5h; T06 schema/repositório 5h; T07 transformação/ETL 5h | 15 | Coleta persistida e reproduzível |
| 3 | T08 comparação SQL 5h; T09 regras/mediana 5h; T10 deduplicação/outbox 5h | 15 | Candidatos válidos no dry-run |
| 4 | T11 links 4h; T12 Telegram 4h; T13 integração/agendamento local 4h; T14 smoke tests 3h | 15 | Demonstração local e piloto privado se as condições estiverem atendidas |
| 5 | T15 testes de falhas 6h; T16 logs/segurança 5h; T17 revisão 4h | 15 | Pipeline robusto |
| 6 | T18 deploy 6h; T19 backup/monitoramento 5h; T20 piloto 4h | 15 | Operação contínua |
| 7 | T21 dashboard 10h; T22 métricas 5h | 15 | Visibilidade operacional |
| 8 | T23 conversões 6h; T24 otimização 5h; T25 documentação final 4h | 15 | Versão revisada |

## Critérios de conclusão
- T01–04: decisões aprovadas, ambiente reproduzível, API documentada ou bloqueio explícito e fixtures.
- T05–07: lote válido persistido duas vezes sem duplicação; falhas registradas.
- T08–10: queda real detectada, preço inflado/variante divergente rejeitados, fila persistida.
- T11–14: link oficial validado quando houver acesso; mensagem em canal privado autorizado; reexecução sem duplicata; agendamento testado.
- T15–20: testes de timeout, rate limit, falha parcial, reinício e restauração de backup; piloto supervisionado.
- T21–25: dashboard e conversões apenas se APIs permitirem; custos e métricas documentados.

## Marcos do MVP

- **Demonstração local.** Executar o fluxo com fixtures, persistir histórico no SQLite, reproduzir os casos de aceitação, gerar prévia em `dry-run` e reexecutar o lote sem duplicar observações ou candidatos.
- **Piloto privado.** Confirmar acesso e contrato da Shopee, permissões de retenção e divulgação, elegibilidade e link rastreável. Verificar os critérios de preço e histórico com dados reais e enviar uma mensagem ao canal privado somente com autorização explícita.

## Estado
- [x] T01 — Escopo e critérios documentados
- [x] T02 — Ambiente local e Git verificados. O terminal do VS Code usa a `.venv` com Python 3.13.7. SQLite 3.50.4 retornou `1` em uma consulta em memória. O Git ignora `.venv` e `.env`, e `main` acompanha `origin/main`.
- [ ] T03 — A solicitação de acesso à API Shopee está em análise. A consulta real e a confirmação do contrato dependem da aprovação.
- [x] T04 — Formato interno e resultados esperados documentados em [Requisitos](REQUIREMENTS.md). Quatro fixtures sintéticas verificadas com `python -m json.tool`: preço válido, preço ausente, variante divergente e timeout de coleta.
- [ ] T05 a T07 — Sprint 2
- [ ] T08 a T10 — Sprint 3
- [ ] T11 a T14 — Sprint 4
- [ ] T15 a T25 — Evolução

Nenhuma tarefa de implementação concluída. Ao iniciar cada tarefa detalhar critérios, estimativa, dependências e testes. Revisar semanalmente horas reais e prioridade.
