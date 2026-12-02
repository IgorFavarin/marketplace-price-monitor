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

## Regras de negócio propostas (a aprovar)
- Comparar a mesma oferta, loja, variante, moeda e base de preço; não comparar preço mínimo de uma variante com outra. Se API fornecer somente faixa, tratar como faixa e evitar alegar desconto específico.
- Inicialmente detectar qualquer queda válida; para publicação usar mínimo configurável de 10% sobre mediana dos 30 dias anteriores, excluindo a observação atual. Exigir também queda frente à última observação.
- Durante histórico insuficiente, operar em modo simulado ou usar regra explícita de comparação anterior, sem alegar menor preço de 30 dias. Novo produto sem referência não é queda.
- Comissão mínima 3%, avaliação 4,5 e mínimo de vendas são filtros candidatos, sujeitos aos campos disponíveis. Não confundir ausência de informação com zero.
- Cooldown inicial de 24 horas por produto/canal; nova oferta deve ser materialmente diferente da última publicada.
- Não publicar preço indisponível, inválido ou desatualizado. Revalidar antes de envio quando permitido.
- Métricas: produtos coletados/esperados, taxa de sucesso, ofertas detectadas/publicadas, duplicatas evitadas, conversões e comissões validadas quando disponíveis.
