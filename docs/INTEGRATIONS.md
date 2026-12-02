# Integrações externas

## Shopee
Referências iniciais a validar no portal oficial:
- https://affiliate.shopee.com.br/
- https://affiliate.shopee.com.br/open_api
- https://open-api.affiliate.shopee.com.br/explorer/v2
- Endpoint candidato: https://open-api.affiliate.shopee.com.br/graphql

Operações mencionadas na discussão: productOfferV2, shopOfferV2, shopeeOfferV2, listItemFeeds, getItemFeedData, generateShortLink, conversionReport, validatedReport. Nomes, campos, autenticação (App ID/Secret), permissão e disponibilidade ainda precisam ser comprovados. Não implementar assinatura por suposição. Registrar exemplo de resposta anonimizado e versão do contrato. Tratar HTTP e erros GraphQL mesmo com HTTP 200; respeitar rate limits.

## Telegram
https://core.telegram.org/bots/api — criar bot via @BotFather e conceder permissão de publicação em canal de teste próprio. Usar sendMessage; sendPhoto e botões opcionais. Token e chat ID em configuração privada. Não enviar a grupos sem consentimento.

Exemplo de mensagem (fictício):
> Oferta detectada: Fone Bluetooth
> Preço anterior observado: R$199,90
> Preço atual observado: R$139,90 (−30,02%)
> Link de afiliado: [link]
> Posso receber comissão. Preço e disponibilidade sujeitos a alteração.

## WhatsApp
Fase futura. Consultar https://developers.facebook.com/docs/whatsapp/ e confirmar suporte a grupos comuns, elegibilidade e regras de mensagens comerciais; não assumir equivalência com Telegram.

## Configuração futura
SHOPEE_APP_ID, SHOPEE_SECRET, TELEGRAM_TOKEN, TELEGRAM_CHAT_ID, DATABASE_PATH, DRY_RUN, MIN_DISCOUNT_PCT, MIN_COMMISSION_PCT, COOLDOWN_HOURS, SCHEDULE_TIMEZONE. Não são valores reais nem contrato da API.
