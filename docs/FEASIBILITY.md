# Viabilidade técnica e comercial

## Avaliação inicial
Tecnicamente plausível, mas integração real ainda não testada. Dependências críticas: aprovação de afiliado e API oficial Shopee Brasil, permissão para coletar e manter histórico, geração de links e divulgação automatizada; elegibilidade fiscal e pagamento para quem reside na Irlanda devem ser confirmados. Não assumir acesso a todo catálogo nem recorrer a scraping como substituto automático.

Telegram é a primeira integração proposta por simplicidade. WhatsApp fica fora do MVP: verificar API oficial, requisitos comerciais e suporte efetivo a grupos; bibliotecas não oficiais podem provocar bloqueios e não são recomendadas como base de produção.

## Monetização
Comissões dependem de pedidos elegíveis, atribuição, taxas, limites, cancelamentos e validação. Regras atuais, prazos, percentuais e pagamentos precisam ser conferidos no portal, não são garantidos.

Exemplo hipotético: 10 vendas/dia x R$100 x 5% x 30 dias = R$1.500 brutos/mês. Com 2 vendas/dia seriam R$300. Não é previsão de receita; tráfego, conversão e aprovação são os principais fatores. Medir cliques quando permitido e conversões validadas; divulgar relação de afiliado claramente.

## Custos estimados
Ferramentas locais, SQLite, Git e Bot API sem mensalidade inicial típica. VPS estimada em €4–10/mês, não cotada. Considerar eventual custo de API, tráfego, impostos, backups e manutenção; validar antes de contratar. Sem necessidade de API OpenAI na aplicação inicial.

## Gate de viabilidade
Confirmar acesso, obter resposta real de uma consulta, verificar limites/paginação, identidade de produto/variante, semântica de preço, direitos de retenção e divulgação, link rastreável, requisitos fiscais e termos. Se algum requisito impedir o modelo, interromper integração real e reavaliar. Desenvolver com fixtures em paralelo.
