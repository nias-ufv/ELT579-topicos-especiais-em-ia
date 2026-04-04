# Desafio da Rossman Store

Prever o faturamento de vendas de diferentes lojas da rede de farmácia Rossman.

## Dados do problema
A maior parte dos dados é auto-explicatória. As que não são, são descritas abaixo:

- Id - ID que representa a loja representado pela tupla (Store, Date), sendo Date a data para ser prevista (somente no dataset de teste)
- Store - ID único de cada loja
- Sales - faturamento para um dado dia (variável a ser predita) 
- Customers - número de clientes em um dado dia 
- Open - indicador para se a loja está aberta ou não naquele dia: 0 = fechado, 1 = aberto
- StateHoliday - indica se há um feriado estadual naquele dia. Normalmente todas as lojas estão fechadas nos feriados, exceto por algumas. Nota que todas as escolas estão fechadas em feriados públicos e finais de semanas. a = feriado público, b = feriado de Páscoa, c = Natal, 0 = None.
- SchoolHoliday - indica se (Store, Date) foi afetada pelo fechamento de escolas públicas.
- StoreType - diferentes modelos de loja: a, b, c, d
- Assortment - descreve o nível de variedade de itens na loja: a = básico, b = extra, c = extendido
- CompetitionDistance - distância em metros da loja da concorrência mais próxima.
- CompetitionOpenSince[Month/Year] - ano e mês aproximado que a loja da concorrência mais próxima foi aberta. 
- Promo - indica se a loja está fazendo campanha de promoções naquele dia
- Promo2 - Promo2 é a continuidade e campanha de promoção consecutiva para as mesmas lojas: 0 = a loja não participa, 1 = loja está participando
- Promo2Since[Year/Week] - descreve o ano e a semana do calendário em que a loja iniciou a participação na Promo2.
- PromoInterval - descreve os intervalos consecutivos que a Promo2 foi iniciada, indica o mês que a promoção recomeça. E.g. "Feb,May,Aug,Nov" significa que cada rodada de promoção inicia em February, May, August, November para aquele ano daquela loja. 