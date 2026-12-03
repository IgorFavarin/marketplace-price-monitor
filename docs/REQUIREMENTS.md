# Requisitos

## Funcionais
| ID | Requisito | Aceitação |
|---|---|---|
| RF01 | Coletar diariamente produtos monitorados | Meta de 100 anúncios; paginação e falhas registradas |
| RF02 | Normalizar JSON | Identidade, preço, moeda, data, origem e dados opcionais validados |
| RF03 | Persistir histórico | Observações anteriores preservadas; reexecução do mesmo lote não duplica |
| RF04 | Detectar queda | Última observação comparada com anterior válida e histórico disponível |
| RF05 | Filtrar ofertas | Limiares configuráveis; estoque e comparabilidade verificados quando disponíveis |
| RF06 | Gerar link afiliado | Link oficial vinculado ao produto e canal, quando elegível |
| RF07 | Publicar Telegram | Mensagem com preço, referência temporal, link e aviso de comissão |
| RF08 | Deduplicar | Não repetir mesma oferta no mesmo canal após reexecução |
| RF09 | Agendar | Execução diária, horário configurável, sem concorrência de lotes |
| RF10 | Registrar execução | Contadores de coleta, falhas, candidatos e publicações |

## Não funcionais
Segredos protegidos; testes reproduzíveis offline; logs sem dados sensíveis; falhas isoladas; custos baixos; respeito aos termos e limites das plataformas; canais próprios com adesão voluntária. Sem promessa de disponibilidade ou preço no momento da compra.

## Regras de negócio iniciais
- Comparar observações da mesma origem, loja, oferta, variante, moeda e base de preço. Uma faixa de preços, sem preço comparável de uma variante, não sustenta uma alegação de desconto específico.
- Inicialmente detectar qualquer queda válida; para publicação usar mínimo configurável de 10% sobre mediana dos 30 dias anteriores, excluindo a observação atual. Exigir também queda frente à última observação.
- Durante histórico insuficiente, permanecer em `dry-run` para a oferta. Uma comparação com o preço anterior pode aparecer na prévia com sua referência explícita. Novo produto sem referência não é queda.
- Comissão mínima 3%, avaliação 4,5 e mínimo de vendas são filtros candidatos, sujeitos aos campos disponíveis. Não confundir ausência de informação com zero.
- A reexecução do mesmo lote é idempotente. Uma oferta equivalente em outro lote exige uma regra por produto e canal. O cooldown de 24 horas e o que constitui mudança material serão decididos na T10.
- Não publicar preço indisponível, inválido ou desatualizado. Revalidar antes de envio quando permitido.
- Métricas: produtos coletados/esperados, taxa de sucesso, ofertas detectadas/publicadas, duplicatas evitadas, conversões e comissões validadas quando disponíveis.

Os limiares de desconto e os filtros de comissão, avaliação e vendas continuam sujeitos à validação do contrato na T03 e à revisão das regras na T09. A T09 também define a cobertura mínima do histórico e o tratamento de lacunas.

## Exemplos de aceitação para a demonstração local

| Cenário | Resultado esperado |
|---|---|
| Primeira observação válida | Sem queda detectada |
| Mesma oferta passa de 19990 para 13990 centavos | Queda de 30,02% frente ao preço anterior na prévia |
| Histórico habitual de 10000 centavos, alta a 15000 e retorno a 10000 | Queda frente ao preço anterior, sem oferta elegível pela mediana habitual |
| Diferença de variante, moeda ou base de preço | Comparação rejeitada |
| Registro mais recente indisponível, com observação anterior disponível | Sem candidato baseado na observação antiga |
| Reexecução do mesmo lote | Sem duplicar observações ou candidatos do mesmo canal |

## Formato interno e fixtures da T04

Os JSONs em `tests/fixtures/` usam dados sintéticos e descrevem o formato interno do projeto. O mapeamento da resposta oficial da Shopee para esse formato depende da validação do contrato na T03.

- A observação identifica a oferta com `marketplace`, `shop_id`, `item_id`, `variant_key` e `price_basis`. A comparação também exige a mesma `currency`.
- `price_cents` usa centavos inteiros e positivos para um preço válido. O valor `null` representa preço ausente e impede que o registro seja usado como observação válida de preço. `collected_at` registra o instante em UTC e `availability` registra a disponibilidade observada.
- A tentativa que falhou usa `marketplace`, `shop_id`, `item_id`, `attempted_at` em UTC, `status` e `error_type`. Uma falha de coleta não gera observação de preço.

| Fixture | Resultado esperado |
|---|---|
| `valid_price_observation.json` | Aceitar o preço de 13990 centavos para a variante `black`. Sem referência anterior, não detectar queda. |
| `missing_price_observation.json` | Excluir o registro da comparação de preços porque `price_cents` é `null`. |
| `different_variant_observation.json` | Aceitar o preço de 13590 centavos para a variante `white` e rejeitar a comparação com a variante `black`. |
| `collection_timeout.json` | Registrar o timeout sem criar uma observação nem reutilizar um preço anterior como novo. |
