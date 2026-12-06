# Regras de negócio do marketplace

## Atores e papéis

| Ator ou papel     | Responsabilidade                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------ |
| Visitante         | Pessoa que acessa o marketplace e pode iniciar um cadastro ou enviar uma mensagem de contato.                |
| Cliente           | Pessoa que utiliza o marketplace para comprar, acessar sua conta ou avaliar produtos.                        |
| Administrador     | Usuário do painel com permissões administrativas e de venda.                                                 |
| Vendedor          | Usuário do painel que consulta o catálogo e registra vendas assistidas.                                      |
| Operador          | Termo coletivo para administrador e vendedor quando uma regra se aplica aos dois perfis.                     |
| Comprador         | Pessoa em cujo nome o pedido é registrado. Em uma venda assistida, o operador informa os dados do comprador. |
| Retirante         | Pessoa indicada para retirar o pedido. Pode ser o comprador ou um terceiro.                                  |
| PyxPay            | Provedor externo que processa cobranças Pix e cartão e comunica situações do pagamento.                      |
| Robô de impressão | Serviço que consome a fila da farmácia e confirma a impressão.                                               |
| SIFEN             | Sistema externo de faturamento eletrônico do Paraguai.                                                       |

## Acesso e equipe

RN01: A senha do painel exige pelo menos oito caracteres.

RN02: Com as demais condições de acesso satisfeitas, o operador se autentica no painel com e-mail e senha válidos.

RN03: O operador pode se autenticar no painel com o e-mail ainda não confirmado.

RN04: O painel recusa o acesso do operador inativo.

RN05: Após autenticação bem-sucedida, o sistema registra o instante do login como último acesso do operador.

RN06: Somente o administrador pode cadastrar um operador.

RN07: O cadastro de operador exige nome completo.

RN08: O cadastro de operador exige e-mail.

RN09: O cadastro de operador exige senha.

RN10: O cadastro de operador exige perfil.

RN11: O cadastro de operador exige percentual de comissão.

RN12: O cadastro de operador exige situação da conta.

RN13: O perfil do operador deve ser administrador ou vendedor.

RN14: A situação do operador deve ser ativa ou inativa.

RN15: O visitante pode criar uma conta de cliente no marketplace.

RN16: O cadastro de uma conta de cliente exige confirmação de e-mail.

RN17: O cliente cadastrado pode fazer login no marketplace.

RN18: O cliente cadastrado pode redefinir a própria senha.

## Produtos e catálogo

RN19: Somente o administrador pode criar um produto.

RN20: Somente o administrador pode editar qualquer campo cadastral de um produto.

RN21: Somente o administrador pode excluir definitivamente um produto.

RN22: O cadastro de produto exige nome.

RN23: O cadastro de produto exige preço.

RN24: O cadastro de produto exige categoria de imposto.

RN25: O cadastro de um produto simples exige a quantidade em estoque.

RN26: A categoria de imposto deve ser IVA de 10%, IVA de 5% ou isento.

RN27: O cadastro de produto aceita a ausência de imagem.

RN28: O cadastro de produto aceita a ausência de SKU.

RN29: A situação do produto deve ser ativa ou inativa.

RN30: Um produto cadastrado sem situação explícita começa ativo.

RN31: A visibilidade do produto deve ser pública ou interna.

RN32: Um produto cadastrado sem visibilidade explícita começa público.

RN33: O produto pode ser cadastrado sem categoria.

RN34: O mesmo produto pode pertencer simultaneamente a várias categorias, inclusive de marca, princípio ativo e tipo.

RN35: O catálogo do marketplace inclui um produto somente se ele estiver ativo e for público.

RN36: A listagem do vendedor inclui os produtos ativos independentemente de serem públicos ou internos.

RN37: Para o vendedor, a consulta de produtos retorna somente nome, preço e estoque.

RN38: O vendedor pode filtrar produtos por nome.

RN39: Para o administrador, cada resultado da consulta de produtos contém imagem, SKU, nome, preço, estoque, imposto, situação, visibilidade e categorias.

RN40: O administrador pode filtrar produtos por nome.

RN41: O administrador pode filtrar produtos por SKU.

RN42: Produtos inativos aparecem exclusivamente na listagem administrativa.

RN43: O administrador pode reativar um produto inativo.

RN44: Na consulta ao catálogo do marketplace, o cliente pode buscar por termo.

RN45: Na consulta ao catálogo do marketplace, o cliente pode filtrar por categoria.

RN46: Na consulta ao catálogo do marketplace, o cliente pode ordenar por preço.

RN47: Na consulta ao catálogo do marketplace, o cliente pode ordenar pelos mais vendidos.

RN48: Na consulta ao catálogo do marketplace, o cliente pode ordenar por classificação.

## Bundles e estoque

RN49: O bundle tem cadastro próprio no catálogo.

RN50: O cliente compra o bundle como um único produto.

RN51: A composição do bundle especifica a quantidade necessária de cada componente.

RN52: A quantidade disponível de bundles é o menor quociente inteiro entre o saldo disponível de cada componente e sua quantidade exigida por bundle.

RN53: O sistema recusa o lançamento manual de saldo próprio para um bundle.

RN54: Uma consulta à disponibilidade do bundle deve refletir o saldo atual de seus componentes.

RN55: A primeira transição do pedido para pago gera a baixa de estoque, qualquer que seja a origem da confirmação.

RN56: Para um produto simples, a quantidade baixada é a quantidade vendida.

RN57: Para um bundle, a baixa incide exclusivamente nos componentes.

RN58: A baixa de cada componente corresponde à sua quantidade por bundle multiplicada pelo número de bundles vendidos.

RN59: Quando o saldo do catálogo é insuficiente para um pedido pago, a loja atende a venda com estoque de reserva.

RN60: A insuficiência de estoque causada por pagamentos concorrentes ou tardios não cancela o pedido pago.

RN61: O estorno integral confirmado repõe as quantidades da baixa original.

RN62: No estorno de bundle, a reposição usa a composição registrada na venda.

RN63: Uma segunda confirmação do mesmo estorno não repete a reposição.

RN64: Enquanto o pagamento aguarda estorno, a reposição de estoque permanece pendente.

## Clientes e pedidos

RN65: Somente o administrador pode listar clientes no painel.

RN66: Somente o administrador pode bloquear o CPF de um cliente.

RN67: O marketplace recusa a compra direta com CPF do comprador bloqueado.

RN68: O painel recusa o pedido com CPF do comprador bloqueado para qualquer operador.

RN69: O cliente pode escolher os produtos da compra direta.

RN70: O cliente pode concluir a compra direta sem operador.

RN71: O operador seleciona o produto da venda assistida pelo ID.

RN72: A venda assistida aceita um produto sem SKU.

RN73: No marketplace, a criação do pedido exige nome do comprador.

RN74: No marketplace, a criação do pedido exige CPF do comprador.

RN75: No marketplace, a criação do pedido exige telefone do comprador.

RN76: Na venda assistida, a criação do pedido exige nome completo do comprador.

RN77: Na venda assistida, a criação do pedido exige CPF do comprador.

RN78: Na venda assistida, a criação do pedido exige telefone WhatsApp do comprador.

RN79: O pedido aceita a ausência de e-mail do comprador em ambos os canais.

RN80: O pedido exige a indicação de retirada pelo comprador ou por terceiro.

RN81: Na retirada pelo comprador, o pedido usa os dados do próprio comprador.

RN82: Na compra direta com retirada por terceiro, o pedido exige nome do retirante.

RN83: Na compra direta com retirada por terceiro, o pedido exige CPF do retirante.

RN84: Na venda assistida com retirada por terceiro, o pedido exige o nome completo do retirante.

RN85: Na venda assistida, o pedido aceita um retirante terceiro sem CPF.

RN86: O estado inicial do pedido é em aberto.

RN87: O pedido registra os dados do comprador e do retirante vigentes na compra.

RN88: Cada item do pedido registra os dados comerciais da venda, incluindo identificação, quantidade, preço e descontos.

RN89: O pedido registra os totais acordados na compra.

RN90: O item preserva as condições fiscais da venda.

RN91: O item vendido como bundle registra os componentes e as quantidades da composição vendida.

RN92: Após edição ou exclusão do produto, a consulta do pedido deve usar os dados originais da venda.

RN93: Após edição ou exclusão do produto, a reimpressão do pedido deve usar os dados originais da venda.

RN94: Após edição ou exclusão do produto, o faturamento do pedido deve usar os dados originais da venda.

## Modalidades de venda e mensagens

RN95: O cliente pode pagar a compra direta por Pix pela PyxPay.

RN96: O cliente pode pagar a compra direta por cartão de crédito pela PyxPay.

RN97: O operador pode registrar venda por Pix no painel.

RN98: O operador pode registrar venda por cartão no painel.

RN99: Somente o administrador pode registrar venda balcão.

RN100: O marketplace disponibiliza o QR Code da cobrança Pix.

RN101: O marketplace disponibiliza o código Pix copia e cola.

RN102: Na compra direta por cartão, o marketplace encaminha o cliente ao checkout hospedado da PyxPay.

RN103: O painel disponibiliza ao operador uma mensagem copiável da venda assistida.

RN104: O conteúdo comum da mensagem identifica pedido, comprador, CPF do comprador e retirante.

RN105: O resumo financeiro da mensagem apresenta itens com quantidades e preços, subtotal e total.

RN106: A mensagem da venda assistida por Pix para envio pelo WhatsApp inclui o telefone do cliente.

RN107: A mensagem da venda assistida por Pix para envio pelo WhatsApp inclui o código Pix copia e cola.

RN108: A mensagem da venda assistida por Pix para envio pelo WhatsApp inclui o prazo de pagamento.

RN109: A mensagem da venda assistida por cartão para envio pelo WhatsApp inclui o link do checkout hospedado.

RN110: A mensagem da venda assistida por cartão para envio pelo WhatsApp inclui o prazo de pagamento.

RN111: A mensagem da venda balcão informa a modalidade balcão.

RN112: A mensagem da venda balcão informa o telefone do cliente.

RN113: A mensagem da venda balcão informa o total a pagar.

RN114: A cobrança Pix gerada no painel vence em dez minutos.

RN115: A cobrança por cartão gerada no painel vence em trinta minutos.

RN116: A venda balcão admite confirmação manual do pagamento.

RN117: Na venda por Pix ou cartão, a confirmação de pagamento vem da PyxPay.

## Cupons, descontos e promoções

RN118: Somente o administrador pode gerenciar promoções.

RN119: Somente o administrador pode criar cupons.

RN120: Somente o administrador pode listar cupons no painel.

RN121: Somente o administrador pode editar cupons.

RN122: Somente o administrador pode excluir cupons.

RN123: O administrador pode definir o código do cupom.

RN124: O administrador pode solicitar um código aleatório para o cupom.

RN125: O administrador pode definir o limite de usos do cupom.

RN126: O administrador pode definir a data inicial do cupom.

RN127: O administrador pode definir a data final do cupom.

RN128: O cliente pode aplicar cupom válido antes da cobrança no marketplace.

RN129: O operador pode aplicar cupom válido antes da cobrança no painel.

RN130: Um cupom fora da vigência é inelegível para nova aplicação.

RN131: Um cupom cujo limite de usos contabilizados foi atingido é inelegível para nova aplicação.

RN132: Um carrinho que não atende às condições da oferta é inelegível para o cupom correspondente.

RN133: Um cupom de valor fixo reduz o total do carrinho pelo desconto aplicável.

RN134: Uma oferta condicionada aplica o preço especial de um produto quando a compra do outro produto atinge a quantidade exigida.

RN135: O desconto por múltiplos corresponde ao desconto unitário da oferta multiplicado pelo número de grupos completos adquiridos.

RN136: Uma promoção programada aplica automaticamente o preço promocional durante sua vigência.

RN137: A promoção preserva o preço anterior do produto.

RN138: Durante a promoção, o marketplace exibe o preço anterior e o promocional.

RN139: Itens em promoção são inelegíveis para desconto por cupom.

RN140: Somente o administrador pode conceder desconto manual em reais.

RN141: Um item em promoção aceita desconto manual do administrador.

RN142: Em um mesmo item fora de promoção, cupom e desconto manual são mutuamente exclusivos.

RN143: O valor da cobrança incorpora o desconto validado.

RN144: O uso do cupom é contabilizado quando o pedido é pago.

RN145: Pedidos concorrentes mantêm o desconto obtido enquanto o cupom estava disponível.

RN146: O contador inclui cada pedido pago com o cupom, mesmo que o total ultrapasse o limite por concorrência.

## Pagamentos e ciclo do pedido

RN147: O estado financeiro do pagamento é mantido separadamente do estado de atendimento do pedido.

RN148: A situação fiscal da fatura é mantida separadamente do estado do pedido e do pagamento.

RN149: O estado do pedido deve ser em aberto, pago, impresso, cancelado, entregue ou não retirado.

RN150: Ao vencer a cobrança sem confirmação de pagamento, o pedido em aberto passa automaticamente para cancelado.

RN151: O adaptador classifica no grupo PAGO os códigos 2 PAGO, 18 FINALIZADO, 19 CONFIRMADO, 16 TRANSFERIDO e 6 AUTORIZADO.

RN152: Um código do grupo PAGO reconhece o pagamento da venda.

RN153: O adaptador classifica no grupo CANCELADO os códigos 4 CANCELADO, 10 RECUSADO, 20 REJEITADO, 8 ESTORNADO, 9 AGUARDANDO_ESTORNO, 11 DEVOLVIDO e 14 SUSPENSO.

RN154: Ao registrar uma ocorrência do grupo CANCELADO, o sistema preserva o motivo específico.

RN155: O adaptador classifica no grupo EM PROCESSO os códigos 5 EM_PROCESSO, 15 EM_DISPUTA, 7 AGUARDANDO_PAGAMENTO, 12 ANALISE, 13 REVISAO_PAGAMENTO e 17 NAO_PAGO.

RN156: Um código do grupo EM PROCESSO não confirma pagamento.

RN157: Um código do grupo EM PROCESSO não libera impressão.

RN158: Um pedido em aberto passa a cancelado ao receber cancelamento, recusa ou rejeição da cobrança.

RN159: Uma notificação de cancelamento, recusa ou rejeição preserva uma entrega já registrada.

RN160: A confirmação do pagamento muda o pedido de em aberto para pago.

RN161: A confirmação tardia do pagamento muda o mesmo pedido de cancelado para pago.

RN162: Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a baixa de estoque.

RN163: Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a solicitação inicial de impressão.

RN164: Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a solicitação de emissão fiscal.

RN165: Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a comissão.

RN166: Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam o uso do cupom.

RN167: Ao confirmar o estorno, o sistema registra o pagamento como estornado.

RN168: O estorno preserva o histórico de atendimento do pedido, inclusive a entrega já registrada.

RN169: Somente o administrador pode consultar todas as transações da PyxPay no painel.

RN170: Cada transação apresentada contém identificador de pagamento, status, valor, modalidade e data.

## Impressão, retirada e avisos

RN171: O pedido pago entra automaticamente na fila de impressão da farmácia, inclusive na modalidade balcão.

RN172: O comprovante de retirada tem duas vias, uma para o cliente e outra para a farmácia.

RN173: Cada via do comprovante contém o QR Code de retirada.

RN174: A confirmação da impressão muda o pedido para impresso.

RN175: O prazo de retirada é de dez dias contados da confirmação da impressão.

RN176: O pedido impresso passa para não retirado ao completar dez dias sem retirada.

RN177: A leitura do QR Code de um pedido impresso registra sua entrega.

RN178: A leitura do QR Code de um pedido não retirado registra sua entrega mesmo após o prazo.

RN179: Cada mudança de status do pedido gera um aviso ao e-mail informado na compra.

RN180: Sem e-mail no pedido, o sistema dispensa o aviso de mudança de status.

RN181: O aviso de mudança de status identifica o pedido.

RN182: O aviso informa o novo status do pedido.

## Comissões

RN183: O beneficiário da comissão de uma venda assistida é o operador que a registrou.

RN184: O direito à comissão nasce na confirmação do pagamento.

RN185: O valor da comissão corresponde ao percentual cadastrado do operador aplicado ao valor efetivamente recebido após descontos.

RN186: Uma compra direta no marketplace não gera comissão.

RN187: A comissão nasce com situação a pagar.

RN188: O acerto com o operador é mensal.

RN189: O pagamento da comissão ao operador é manual.

RN190: A baixa manual registra a comissão como paga.

RN191: O estorno anterior ao acerto mantém a comissão integral devida no fechamento.

RN192: O estorno posterior ao acerto preserva a comissão paga.

RN193: O estorno posterior ao acerto não gera desconto em fechamento futuro.

## Faturamento fiscal

RN194: A elegibilidade para emissão automática pelo SIFEN depende da modalidade e da composição do pedido pago.

RN195: A venda balcão dispensa fatura fiscal.

RN196: A venda balcão paga gera comprovante de retirada.

RN197: A presença de qualquer item interno dispensa a emissão fiscal para o pedido inteiro.

RN198: Um pedido pago por Pix ou cartão contendo somente produtos públicos gera fatura automaticamente em qualquer canal.

RN199: Na fatura, um bundle é discriminado pelos componentes e respectivas quantidades vendidas.

RN200: A ausência de e-mail do comprador permite a emissão de fatura para pedido elegível.

RN201: Após a emissão pelo SIFEN, o sistema envia a fatura ao e-mail informado no pedido.

RN202: Na ausência de e-mail no pedido, o sistema dispensa o envio da fatura.

RN203: Somente o administrador pode listar faturas.

RN204: Somente o administrador pode gerar o PDF da fatura.

RN205: Somente o administrador pode emitir nova fatura manualmente.

RN206: Somente o administrador pode corrigir fatura.

RN207: Somente o administrador pode cancelar fatura.

RN208: Somente o administrador pode consultar a fatura no e-Kuatia.

RN209: Cada resultado da listagem fiscal apresenta número da fatura, data do pedido, cliente, CPF, telefone, valor e status fiscal.

## Avaliações e contato

RN210: Cada cliente pode avaliar cada produto uma única vez.

RN211: A nota da avaliação deve estar entre 1 e 5.

RN212: O cliente pode incluir comentário na avaliação.

RN213: Uma avaliação só pode ser publicada após aprovação do administrador.

RN214: O visitante pode enviar uma solicitação de contato pela página inicial do marketplace.

RN215: A solicitação de contato inclui nome, e-mail, telefone e mensagem.

RN216: O sistema registra cada solicitação de contato.

RN217: O sistema encaminha cada solicitação ao e-mail de contato da loja.

RN218: Somente o administrador pode consultar mensagens de contato no painel.

## Administração de categorias

RN219: Somente o administrador pode listar categorias no painel.

RN220: Somente o administrador pode adicionar categorias no painel.

RN221: Somente o administrador pode editar categorias no painel.

RN222: Somente o administrador pode excluir categorias no painel.

RN223: O administrador pode excluir uma categoria em uso.

RN224: A exclusão de categoria remove seus vínculos com todos os produtos.

RN225: Os produtos vinculados continuam cadastrados após a exclusão da categoria.

RN226: A exclusão de uma categoria preserva as demais associações de cada produto.

RN227: O produto permanece válido se a categoria excluída era sua única categoria.
