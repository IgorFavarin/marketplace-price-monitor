# marketplace-price-monitor

Versão de planejamento 0.1 — 02/12/2026. Nenhuma implementação iniciada.

## Objetivo
Construir uma aplicação Python que coleta preços diariamente, mantém histórico em SQL e identifica quedas relevantes com base nos preços observados. A Shopee Brasil é a primeira origem e o Telegram é o primeiro canal. O projeto tem três objetivos: aprender Python e SQL, construir um portfólio profissional na área de dados e avaliar a monetização por comissões de afiliado. O desenvolvedor participa das decisões e da implementação com 15 h/semana.

## Escopo inicial
100 anúncios como meta inicial, SQLite, uma coleta diária, Telegram, deduplicação, logs e agendamento. A demonstração local usa fixtures e gera prévias em `dry-run`. O piloto privado depende de acesso oficial à Shopee, permissões verificadas, link rastreável e autorização explícita de envio. WhatsApp, dashboard, outros marketplaces e coleta horária ficam para etapas posteriores.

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
Leia AGENTS.md e acompanhe o estado das tarefas no roadmap. A solicitação de acesso à API Shopee já foi enviada e aguarda aprovação. Mantenha credenciais fora do Git.
