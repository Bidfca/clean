# Regras de negócio do marketplace

## Acesso e equipe

RN01: A senha do usuário do painel deve conter no mínimo 8 caracteres.

RN02: Administradores e vendedores acessam o painel com e-mail e senha. A confirmação de e-mail é dispensada nesse canal.

RN03: Somente usuários ativos podem acessar o painel.

RN04: O sistema deve registrar o último acesso bem-sucedido de cada usuário do painel.

RN05: Somente administradores podem cadastrar usuários do painel.

RN06: O cadastro de um usuário do painel exige nome completo, e-mail, senha, perfil, percentual de comissão e situação.

RN07: Os perfis do painel são administrador e vendedor. As situações da conta são ativa e inativa.

RN08: O cliente pode criar uma conta no marketplace com confirmação de e-mail, fazer login e redefinir a senha.

## Produtos e catálogo

RN09: Somente administradores podem criar produtos, editar qualquer campo cadastral e excluir produtos definitivamente.

RN10: O cadastro de um produto exige nome, preço e categoria de imposto. Para um produto simples, exige também a quantidade em estoque.

RN11: O imposto de cada produto deve ser IVA de 10%, IVA de 5% ou isento.

RN12: Imagem e SKU são opcionais.

RN13: O produto pode estar ativo ou inativo. O padrão no cadastro é ativo.

RN14: O produto pode ser público ou interno. O padrão no cadastro é público.

RN15: A categoria do produto é opcional. Um produto pode ser cadastrado sem categoria ou associado a uma ou mais categorias, como marca, princípio ativo e tipo de produto.

RN16: O marketplace exibe apenas produtos ativos e públicos.

RN17: O vendedor pode consultar produtos ativos, públicos ou internos. Sua listagem exibe somente nome, preço e quantidade em estoque e permite busca por nome.

RN18: A listagem do administrador exibe imagem, SKU, nome, preço, estoque, imposto, situação, classificação público/interno e categorias cadastradas. Permite filtrar por nome e SKU.

RN19: Produtos inativos ficam visíveis exclusivamente na listagem do administrador, que pode reativá-los.

RN20: No marketplace, o cliente pode buscar por termo, filtrar por categoria e ordenar por preço, mais vendidos ou classificação.

## Bundles e estoque

RN21: Um bundle tem cadastro próprio e é vendido como um único produto, com quantidades definidas de cada componente.

RN22: O estoque do bundle é calculado automaticamente. Para cada componente, divide-se o saldo disponível pela quantidade necessária para montar um bundle. O menor resultado, arredondado para baixo, é a quantidade de bundles disponíveis.

RN23: O estoque do bundle não admite lançamento manual de saldo próprio. Uma alteração no saldo de qualquer componente deve se refletir na disponibilidade do bundle.

RN24: A baixa de estoque ocorre quando o pedido passa para pago, inclusive na venda balcão e na aprovação tardia.

RN25: Na venda de produto simples, a baixa corresponde à quantidade vendida. Na venda de bundle, a baixa ocorre exclusivamente nos componentes, multiplicando a quantidade de cada componente pela quantidade de bundles vendidos.

RN26: Se pagamentos concorrentes ou tardios excederem o estoque disponível no catálogo, a loja atende os pedidos com o estoque de reserva. Essa situação não cancela o pedido.

RN27: O estorno integral confirmado deve repor, uma única vez, as quantidades efetivamente baixadas na venda original. Para bundles, a reposição usa os componentes e as quantidades registrados na venda.

RN28: Um pagamento aguardando estorno ainda não gera reposição de estoque.

## Clientes, pedidos e retirada indicada na compra

RN29: Somente o administrador pode listar os clientes no painel e bloquear um CPF.

RN30: O bloqueio do CPF do comprador impede a compra direta e a criação de pedido no painel, inclusive por administrador.

RN31: Na compra direta, o cliente escolhe os produtos e conclui o pedido no marketplace sem participação de um operador.

RN32: Na venda assistida, o administrador ou vendedor seleciona os produtos pelo ID. Produtos sem SKU também podem ser selecionados.

RN33: A compra direta exige nome, CPF e telefone do comprador. A venda assistida exige nome completo, CPF e telefone WhatsApp do comprador.

RN34: O e-mail do pedido é opcional nos dois canais.

RN35: O comprador deve indicar se a retirada será feita por ele ou por um terceiro. Na retirada pelo comprador, usam-se os dados informados no pedido.

RN36: Na compra direta com retirada por terceiro, o nome e o CPF do retirante são obrigatórios.

RN37: Na venda assistida com retirada por terceiro, o nome completo do retirante é obrigatório e seu CPF é opcional.

RN38: Todo pedido começa em aberto.

RN39: O pedido deve preservar um snapshot dos dados da compra, incluindo comprador, retirante, itens, quantidades, preços, descontos, totais e condições fiscais. Para bundles, o snapshot inclui os componentes e suas quantidades.

RN40: Alterar ou excluir um produto depois da venda deve preservar os dados originais usados na consulta, na reimpressão e no faturamento do pedido.

## Modalidades de venda e instruções ao cliente

RN41: No marketplace, o cliente pode pagar por Pix ou cartão de crédito pela PyxPay.

RN42: No painel, vendedores e administradores podem registrar vendas por Pix ou cartão. A venda balcão é exclusiva do administrador.

RN43: No Pix da compra direta, o marketplace exibe o QR Code e o código Pix copia e cola.

RN44: No cartão da compra direta, o cliente é direcionado ao checkout hospedado da PyxPay para informar os dados do cartão.

RN45: Na venda assistida, o painel disponibiliza uma mensagem copiável que identifica pedido, comprador e retirante e informa CPF do comprador, itens, quantidades, preços, subtotal e total.

RN46: Na venda assistida por Pix, a mensagem para envio pelo WhatsApp inclui telefone do cliente, código Pix copia e cola e prazo para pagamento.

RN47: Na venda assistida por cartão, a mensagem para envio pelo WhatsApp inclui o link do checkout hospedado e o prazo para pagamento.

RN48: Na venda balcão, a mensagem identifica a modalidade e informa telefone do cliente e total a pagar.

RN49: No painel, a cobrança Pix vence em 10 minutos e a cobrança por cartão vence em 30 minutos.

RN50: Na venda balcão, a confirmação do pagamento é manual. No Pix e no cartão, o reconhecimento ocorre pela confirmação da PyxPay.

## Cupons, descontos e promoções

RN51: Somente administradores podem gerenciar promoções e criar, listar, editar e excluir cupons.

RN52: O administrador pode escolher o código do cupom ou usar um código gerado aleatoriamente.

RN53: O administrador pode definir o limite de usos e as datas de início e fim do cupom.

RN54: O cliente no marketplace e o vendedor ou administrador no painel podem aplicar um cupom válido antes de gerar a cobrança.

RN55: Ao aplicar o cupom, o sistema deve verificar a vigência, o limite de usos já contabilizados e as condições da oferta.

RN56: O cupom pode conceder desconto de valor fixo no carrinho.

RN57: Uma oferta pode condicionar o preço de um produto à quantidade comprada de outro produto.

RN58: Uma oferta por múltiplos de quantidade concede o desconto para cada grupo completo. Se a oferta dá R$ 10 a cada três unidades, seis unidades dão R$ 20.

RN59: Uma promoção pode aplicar preço programado durante um período, independentemente de cupom. O marketplace deve registrar e exibir os preços anterior e promocional.

RN60: Cupons não concedem desconto sobre itens em promoção.

RN61: Somente o administrador pode conceder desconto manual em reais, inclusive sobre o preço promocional. Para um mesmo item fora de promoção, cupom e desconto manual são mutuamente exclusivos.

RN62: O desconto validado integra o total da cobrança. O uso do cupom é contabilizado uma vez por pedido, quando o pagamento é reconhecido.

RN63: Pedidos concorrentes que obtiveram o desconto enquanto o cupom estava disponível mantêm o benefício. Se seis desses pedidos forem pagos para um limite de três, os seis usos devem ser registrados.

## Pagamento e transições do pedido

RN64: Pedido, pagamento e fatura devem ter estados independentes.

RN65: Os estados do pedido são em aberto, pago, impresso, cancelado, entregue e não retirado.

RN66: Uma cobrança que vence sem confirmação de pagamento cancela automaticamente o pedido em aberto.

RN67: A PyxPay classifica como PAGO os códigos 2 PAGO, 18 FINALIZADO, 19 CONFIRMADO, 16 TRANSFERIDO e 6 AUTORIZADO. Qualquer um deles reconhece o pagamento da venda.

RN68: A PyxPay classifica como CANCELADO os códigos 4 CANCELADO, 10 RECUSADO, 20 REJEITADO, 8 ESTORNADO, 9 AGUARDANDO_ESTORNO, 11 DEVOLVIDO e 14 SUSPENSO. O motivo específico deve ser preservado.

RN69: A PyxPay classifica como EM PROCESSO os códigos 5 EM_PROCESSO, 15 EM_DISPUTA, 7 AGUARDANDO_PAGAMENTO, 12 ANALISE, 13 REVISAO_PAGAMENTO e 17 NAO_PAGO. Esses códigos, por si só, não confirmam a venda nem liberam impressão.

RN70: Cancelamento, recusa ou rejeição da cobrança enquanto o pedido está em aberto cancelam o pedido. Esses avisos não desfazem uma entrega já registrada.

RN71: A confirmação de pagamento transforma um pedido em aberto em pago. Se a confirmação chegar depois do cancelamento, o mesmo pedido passa de cancelado para pago.

RN72: O primeiro reconhecimento do pagamento gera baixa de estoque, solicitação de impressão e, quando aplicáveis, emissão fiscal, comissão e contabilização do cupom.

RN73: Confirmações repetidas da mesma venda, inclusive com códigos diferentes do grupo PAGO, devem produzir cada efeito comercial uma única vez.

RN74: O estorno confirmado registra a situação financeira do pagamento e preserva o histórico de atendimento e de eventual entrega.

RN75: Somente o administrador pode consultar no painel todas as transações da PyxPay, com identificador do pagamento, status, valor, modalidade e data.

## Impressão, retirada e notificações

RN76: Todo pedido pago entra automaticamente na fila de impressão da farmácia, inclusive a venda balcão.

RN77: O comprovante deve ser impresso em duas vias, uma para o cliente e outra para a farmácia. Ambas contêm o QR Code para registrar a retirada.

RN78: O pedido passa para impresso quando a impressão é confirmada. A partir dessa confirmação, o cliente tem dez dias para retirá-lo.

RN79: Ao terminar o prazo de dez dias sem retirada, o pedido passa para não retirado.

RN80: A leitura do QR Code registra a retirada e muda o pedido para entregue, inclusive após o prazo de dez dias.

RN81: Quando o pedido contém e-mail, cada mudança de status do pedido gera um aviso automático ao cliente, com a identificação do pedido e o novo status. Isso inclui cancelamento, pagamento tardio, prazo de retirada vencido e entrega posterior.

## Comissão

RN82: O vendedor ou administrador que registra uma venda no painel ganha o direito à comissão quando o pedido é pago.

RN83: A comissão é calculada aplicando o percentual cadastrado para o operador sobre o valor efetivamente recebido após descontos. Uma venda de R$ 80 a 10% gera R$ 8.

RN84: A compra direta pelo cliente no marketplace não gera comissão.

RN85: A comissão gerada fica a pagar até o acerto mensal. O pagamento ao operador e a baixa da comissão no sistema são manuais.

RN86: Se o estorno ocorrer antes do acerto, o valor integral da comissão continua devido e entra normalmente no fechamento.

RN87: Se o estorno ocorrer depois do acerto, o operador conserva a comissão paga, sem devolução ou desconto em fechamento posterior.

## Faturamento fiscal

RN88: Ao reconhecer o pagamento, o sistema determina a emissão pelo SIFEN a partir da modalidade e da composição do pedido. O produto não tem um campo independente para autorizar ou impedir a emissão.

RN89: A venda balcão dispensa fatura fiscal e gera o comprovante de retirada.

RN90: Qualquer produto interno dispensa a emissão da fatura do pedido inteiro, inclusive quando o pedido também contém produtos públicos.

RN91: Pedidos pagos por Pix ou cartão compostos apenas por produtos públicos geram fatura automaticamente, tanto no marketplace quanto no painel.

RN92: Quando um pedido faturado contém bundle, a fatura discrimina os componentes vendidos e suas quantidades.

RN93: A emissão de fatura elegível ocorre mesmo quando o comprador não informa e-mail.

RN94: Quando o SIFEN emitir a fatura e houver e-mail no pedido, o sistema deve enviá-la automaticamente ao cliente.

RN95: Somente o administrador pode listar faturas, gerar PDF, emitir nova fatura manualmente, corrigir ou cancelar fatura e consultá-la no e-Kuatia.

RN96: A listagem de faturas deve apresentar número da fatura, data do pedido, cliente, CPF, telefone, valor e status fiscal.

## Avaliações e contato

RN97: Cada cliente pode avaliar o mesmo produto uma única vez, com nota de 1 a 5 e comentário.

RN98: A publicação de uma avaliação depende da aprovação de um administrador.

RN99: O visitante pode entrar em contato pela página inicial do marketplace, informando nome, e-mail, telefone e mensagem.

RN100: Cada solicitação de contato deve ser registrada e encaminhada ao e-mail de contato da loja.

RN101: Somente o administrador pode consultar as mensagens de contato no painel.

## Gestão de categorias no painel de vendas

RN102: A gestão de categorias no painel de vendas é exclusiva do administrador, que pode listar, adicionar, editar e excluir categorias.

RN103: O administrador pode excluir uma categoria em uso. A exclusão desassocia a categoria de todos os produtos vinculados e preserva os produtos e suas demais categorias. Se for a única categoria de um produto, ele continua cadastrado sem categoria.
