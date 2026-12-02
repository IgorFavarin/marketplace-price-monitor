# Instruções para Codex

- Projeto de aprendizado e monetização: monitor de preços Shopee Brasil, Python/SQL, Telegram primeiro. 15 horas semanais.
- Explique o raciocínio técnico e proponha pequenas tarefas. O usuário quer participar, não receber um sistema inteiro pronto.
- Na primeira sessão leia README.md, docs/ROADMAP.md e docs/DECISIONS.md; consulte os demais documentos conforme a tarefa.
- Para cada tarefa, apresente plano, arquivos afetados, critérios de aceitação e estimativa antes de alterações substanciais. Não avance automaticamente para a próxima tarefa.
- Use nomes de código em inglês, documentação em português, funções pequenas, type hints quando úteis, SQL parametrizado e valores monetários em centavos inteiros.
- Execute testes locais com fixtures; não envie mensagens reais, publique ofertas, faça deploy, commits ou pushes sem autorização explícita. Não acesse segredos desnecessariamente.
- Nunca invente contratos de API. Verifique a documentação oficial e use mocks enquanto não houver credenciais. Não contorne limites ou termos de serviço.
- Mantenha .env fora do Git; use .env.example apenas com placeholders. Não registre tokens em logs.
- Ao fechar cada tarefa informe mudanças, testes realmente executados, limitações e próxima tarefa. Atualize roadmap e decisões quando autorizado.
