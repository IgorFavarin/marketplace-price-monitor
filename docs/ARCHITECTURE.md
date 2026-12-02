# Arquitetura técnica

```mermaid
flowchart TD
 A[Shopee GraphQL] --> B[Extract Python]
 B --> C[Validate and transform]
 C --> D[(SQLite)]
 D --> E[Analytics SQL and Python]
 E --> F[Offer rules]
 F --> G[Affiliate link]
 G --> H[Publication outbox]
 H --> I[Telegram bot]
 I --> H
 J[Scheduler] --> B
```

## Organização proposta (código ainda não criado)
```
shopee-price-monitor/
  README.md
  AGENTS.md
  docs/
  src/price_monitor/
    main.py
    config.py
    api/shopee.py
    etl/extract.py
    etl/transform.py
    etl/load.py
    database/connection.py
    database/schema.sql
    database/repository.py
    analytics/price_comparison.sql
    analytics/offer_classifier.py
    notifications/telegram.py
  tests/fixtures/
  tests/
  .env.example
  .gitignore
  pyproject.toml
```

## Pipeline
1. Criar identificador do lote, registrar início e carregar lista monitorada.
2. Consultar API em páginas permitidas, com timeout, limite de tentativas e backoff. Não interpretar falha como preço zero.
3. Validar contrato, normalizar campos e registrar observações com timestamp UTC e centavos inteiros.
4. Calcular quedas apenas para observações recentes e válidas do lote; mediana e mínimo histórico sem incluir preço atual.
5. Aplicar regras, obter link afiliado e inserir candidato na fila persistente.
6. Em dry-run gerar prévia; em modo autorizado enviar ao Telegram, registrar resposta e identificador da mensagem.
7. Finalizar lote com contadores e erros. Reexecução deve retomar sem duplicar registros.

## Stack
Python 3.13 se compatível com dependências, requests, sqlite3, Pandas opcional para normalização e análise, pytest, Git/GitHub, VS Code/Codex. Agendamento Windows Task Scheduler local; cron em Linux/VPS. PostgreSQL, Docker e Streamlit futuros, não exigidos no MVP.

SQLite é adequado para um processo único e volume inicial de ~36.500 observações/ano (100 produtos x 365). Não é necessário microserviços ou interface web inicialmente.
