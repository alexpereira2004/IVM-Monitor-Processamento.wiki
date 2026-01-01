# Descrição da regra:
Ativos que já foram comprados e vendidos (swing trade) geralmente serão possíveis alvos de novos movimentos.

## Objetivo:
Receber sugestão de compra para ativos que já comprei anteriormente.

## Detalhes:
Cruzar o preço atual do ativo com preços de aquisição já pagos anteriormente.

## Resultado do processamento:
Indicar a Compra ou Neutro.

Porém, o resultado depende da amostragem. A amostragem pode ser uma única venda ou N vendas.

### Sugestão para 1 venda:

* Compra

> * 10: Quando o preço atual estiver 10% abaixo da última compra
> * 9: Quando o preço atual estiver 5% abaixo da última compra
> * 8: Quando o preço atual estiver abaixo da última compra
> * 7: Quando o preço atual estiver 5% acima da última compra
> * 6: Quando o preço atual estiver 10% acima da última compra
> * Neutro:
Usar escala sempre 1: Para as demais condições que não se enquadrem.

### * Sugestão para N vendas:
Como tenho 5 graduações de escala, essas ajudam a determinar a lógica aplicada aqui. Com base nos históricos de venda que já possuo hoje (outubro de 2025) verifiquei que as maiores posições eram:
* TAEE3
* ITSA4
* BMGB4

Elas possuem cotações de diferentes anos. Não é possível atribuir um filtro para selecionar quais vendas são mais relevantes. Dessa forma, o sistema irá considerar as últimas 5 aquisições. Depois ordenas elas pelo preço pago na compra.

* Compra

> * 10: Quando o preço atual estiver abaixo de 5 movimentos de venda (preço de aquisição).
> * 9: Quando o preço atual estiver abaixo de 4 movimentos de venda (preço de aquisição).
> * 8: Quando o preço atual estiver abaixo de 3 movimentos de venda (preço de aquisição).
> * 7: Quando o preço atual estiver abaixo de 2 movimentos de venda (preço de aquisição).
> * 6: Quando o preço atual estiver abaixo de 1 movimento de venda (preço de aquisição).
> * Neutro:
> Usar escala sempre 1: Para as demais condições que não se enquadrem.

### Como fazer nos casos de 2, 3 ou 4 movimentos?

**Com 2:**
* Escala 10 para quando atingir 2 movimentos.
* Escala 6 para quando atingir 1 movimento.

** Com 3:**
* Escala 10 para quando atingir 3 movimentos.
* Escala 9 para quando atingir 2 movimentos.
* Escala 6 para quando atingir 1 movimento.

**Com 4:**
* Escala 10 para quando atingir 4 movimentos.
* Escala 9 para quando atingir 3 movimentos.
* Escala 8 para quando atingir 2 movimentos.
* Escala 6 para quando atingir 1 movimento.