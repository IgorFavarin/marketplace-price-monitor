# Shopee Price Monitor

Versão de planejamento 0.1 — 02/12/2026. Nenhuma implementação iniciada.

## Objetivo
Construir uma aplicação Python que coleta preços diariamente na Shopee Brasil, mantém histórico em SQL, identifica quedas relevantes e publica ofertas com links de afiliado em canais próprios. Objetivo duplo: monetização por comissões e portfólio de engenharia/análise de dados. O desenvolvedor dispõe de 15 h/semana e quer aprender, participando das decisões e implementação.

## Escopo inicial
100 produtos como meta inicial, SQLite, uma coleta diária, Telegram, deduplicação, logs e agendamento. WhatsApp, dashboard, outros marketplaces e coleta horária ficam para etapas posteriores. Acesso à API é dependência externa ainda não validada.

## Documentação
- [AGENTS.md](AGENTS.md): instruções para Codex.
- [Requisitos](docs/REQUIREMENTS.md)
- [Arquitetura](docs/ARCHITECTURE.md)
- [Banco de dados](docs/DATABASE.md)
- [Viabilidade e negócio](docs/FEASIBILITY.md)
- [Roadmap e backlog](docs/ROADMAP.md)
- [Integrações](docs/INTEGRATIONS.md)
- [Testes e operação](docs/OPERATIONS.md)
- [Decisões e contexto](docs/DECISIONS.md)

## Início
Abra esta pasta no VS Code, instale a extensão oficial Codex e autentique-se. Leia AGENTS.md e solicite a preparação da tarefa T01 do roadmap, sem implementar tudo de uma vez. Solicite acesso à API Shopee em paralelo. Não coloque credenciais no Git.
