# Modelo de dados proposto

| Tabela | Campos principais |
|---|---|
| products | id PK, shop_id, item_id, variant_key, name, category, image_url, product_url, active; UNIQUE(shop_id,item_id,variant_key) |
| collection_runs | id PK, scheduled_slot UNIQUE, started_at, finished_at, status, error_count |
| price_history | id PK, product_id FK, run_id FK, price_cents, currency, collected_at, availability, commission_rate, rating; UNIQUE(product_id,run_id) |
| affiliate_links | id PK, product_id FK, channel, affiliate_url, created_at, expires_at opcional |
| published_offers | id PK, product_id FK, history_id FK, channel, price_cents, reference_cents, discount_pct, status, message_id, created_at, published_at; UNIQUE(history_id,channel) |

Ativar foreign_keys; índice price_history(product_id,collected_at,id). Usar transações, parâmetros SQL e CHECK para preço positivo. Identidade de variante depende da API; para ofertas sem variante usar identificador explícito de base de preço, não misturar variantes. Guardar somente campos permitidos pelos termos.

## Consulta de referência (SQLite)
```sql
WITH ranked AS (
  SELECT product_id, run_id, collected_at, price_cents,
    LAG(price_cents) OVER (
      PARTITION BY product_id, currency ORDER BY collected_at, id
    ) AS previous_price,
    ROW_NUMBER() OVER (
      PARTITION BY product_id, currency ORDER BY collected_at DESC, id DESC
    ) AS rn
  FROM price_history
  WHERE price_cents > 0 AND availability = 'available'
)
SELECT *, ROUND(100.0 * (previous_price-price_cents)
  / NULLIF(previous_price,0),2) AS discount_pct
FROM ranked
WHERE rn=1 AND run_id=:run_id AND price_cents < previous_price;
```
Consulta ilustrativa: antes de enviar, verificar também se o último registro absoluto é válido e atual, sem ocultar indisponibilidade mais recente. Mediana histórica pode ser calculada em Python; filtrar observações anteriores dentro da janela. Exemplo: R$199,90 para R$139,90 = 30,02%; R$100→150→100 não é desconto frente ao preço habitual de R$100.

## Confiabilidade da publicação
Estados pending, sending, sent, failed, uncertain. Uma falha após envio mas antes de salvar a resposta pode gerar duplicata; em timeout ambíguo marcar uncertain e reconciliar manualmente, sem retry cego. Garantia de exatamente uma entrega não é presumida.
