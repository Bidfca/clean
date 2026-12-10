# Regras de Negócio do Marketplace

Documento consolidado de regras de negócio (`RN01`–`RN288`) para especificação e desenvolvimento orientado a testes (TDD).

- **Moeda de domínio:** Real Brasileiro (`BRL`), representado internamente em **centavos inteiros**.
- **Fuso horário oficial:** `America/Asuncion` (`RN288`).

---

## Atores e Papéis

| Ator ou papel     | Responsabilidade                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------ |
| Visitante         | Pessoa que acessa o marketplace e pode iniciar um cadastro ou enviar uma mensagem de contato.                |
| Cliente           | Pessoa autenticada que utiliza o marketplace para comprar, acessar sua conta ou avaliar produtos.            |
| Administrador     | Usuário do painel com permissões administrativas e de venda.                                                 |
| Vendedor          | Usuário do painel que consulta o catálogo, registra vendas assistidas e acompanha suas vendas e comissões.   |
| Operador          | Termo coletivo para administrador e vendedor quando uma regra se aplica aos dois perfis.                     |
| Comprador         | Pessoa em cujo nome o pedido é registrado. Em uma venda assistida, o operador informa os dados do comprador. |
| Retirante         | Pessoa indicada para retirar o pedido. Pode ser o comprador ou um terceiro.                                  |
| PyxPay            | Provedor externo que processa cobranças Pix e cartão e comunica situações do pagamento.                      |
| Robô de impressão | Serviço que consome a fila da farmácia e confirma a impressão.                                               |
| SIFEN             | Sistema externo de faturamento eletrônico do Paraguai.                                                       |

---

## Acesso e Equipe

- **RN01:** A senha do painel exige pelo menos oito caracteres.
- **RN02:** Com as demais condições de acesso satisfeitas, o operador se autentica no painel com e-mail e senha válidos.
- **RN03:** O operador pode se autenticar no painel com o e-mail ainda não confirmado.
- **RN04:** O painel recusa o acesso do operador inativo.
- **RN05:** Após autenticação bem-sucedida, o sistema registra o instante do login como último acesso do operador.
- **RN06:** Somente o administrador pode cadastrar um operador.
- **RN07:** O cadastro de operador exige nome completo.
- **RN08:** O cadastro de operador exige e-mail.
- **RN09:** O cadastro de operador exige senha.
- **RN10:** O cadastro de operador exige perfil.
- **RN11:** O cadastro de operador exige percentual de comissão.
- **RN12:** O cadastro de operador exige situação da conta.
- **RN13:** O perfil do operador deve ser administrador ou vendedor.
- **RN14:** A situação do operador deve ser ativa ou inativa.
- **RN15:** O visitante pode criar uma conta de cliente no marketplace.
- **RN16:** O cadastro de uma conta de cliente exige confirmação de e-mail.
- **RN17:** O cliente cadastrado pode fazer login no marketplace.
- **RN18:** O cliente cadastrado pode redefinir a própria senha.
- **RN19:** O e-mail do operador deve ser único no painel.
- **RN20:** Somente o administrador pode editar perfil, percentual de comissão e situação de um operador.
- **RN21:** O sistema recusa a inativação do último administrador ativo.
- **RN22:** O e-mail da conta de cliente deve ser único no marketplace.
- **RN23:** A senha da conta de cliente no marketplace exige pelo menos oito caracteres.
- **RN24:** O marketplace recusa o login de cliente cujo e-mail ainda não foi confirmado.
- **RN25:** Um visitante não autenticado não pode concluir compra no marketplace.

---

## Produtos e Catálogo

- **RN26:** Somente o administrador pode criar um produto.
- **RN27:** Somente o administrador pode editar qualquer campo cadastral de um produto.
- **RN28:** Somente o administrador pode excluir definitivamente um produto.
- **RN29:** O cadastro de produto exige nome.
- **RN30:** O cadastro de produto exige preço.
- **RN31:** O cadastro de produto exige categoria de imposto.
- **RN32:** O cadastro de um produto simples exige a quantidade em estoque.
- **RN33:** A categoria de imposto deve ser IVA de 10%, IVA de 5% ou isento.
- **RN34:** O cadastro de produto aceita a ausência de imagem.
- **RN35:** O cadastro de produto aceita a ausência de SKU.
- **RN36:** A situação do produto deve ser ativa ou inativa.
- **RN37:** Um produto cadastrado sem situação explícita começa ativo.
- **RN38:** A visibilidade do produto deve ser pública ou interna.
- **RN39:** Um produto cadastrado sem visibilidade explícita começa público.
- **RN40:** O produto pode ser cadastrado sem categoria.
- **RN41:** O mesmo produto pode pertencer simultaneamente a várias categorias, inclusive de marca, princípio ativo e tipo.
- **RN42:** O catálogo do marketplace inclui um produto somente se ele estiver ativo e for público.
- **RN43:** A listagem do vendedor inclui os produtos ativos independentemente de serem públicos ou internos.
- **RN44:** Para o vendedor, a consulta de produtos retorna somente nome, preço e estoque.
- **RN45:** O vendedor pode filtrar produtos por nome.
- **RN46:** Para o administrador, cada resultado da consulta de produtos contém imagem, SKU, nome, preço, estoque, imposto, situação, visibilidade e categorias.
- **RN47:** O administrador pode filtrar produtos por nome.
- **RN48:** O administrador pode filtrar produtos por SKU.
- **RN49:** Produtos inativos aparecem exclusivamente na listagem administrativa.
- **RN50:** O administrador pode reativar um produto inativo.
- **RN51:** Na consulta ao catálogo do marketplace, o cliente pode buscar por termo.
- **RN52:** Na consulta ao catálogo do marketplace, o cliente pode filtrar por categoria.
- **RN53:** Na consulta ao catálogo do marketplace, o cliente pode ordenar por preço.
- **RN54:** Na consulta ao catálogo do marketplace, o cliente pode ordenar pelos mais vendidos.
- **RN55:** Na consulta ao catálogo do marketplace, o cliente pode ordenar por classificação.
- **RN56:** Um produto simples deve ter preço maior que zero e saldo inicial de estoque maior ou igual a zero.
- **RN57:** Quando informado, o SKU deve ser único entre os produtos.

---

## Bundles e Estoque

- **RN58:** O bundle tem cadastro próprio no catálogo.
- **RN59:** O cliente compra o bundle como um único produto.
- **RN60:** A composição do bundle especifica a quantidade necessária de cada componente.
- **RN61:** A quantidade disponível de bundles é o menor quociente inteiro entre o saldo disponível de cada componente e sua quantidade exigida por bundle.
- **RN62:** O sistema recusa o lançamento manual de saldo próprio para um bundle.
- **RN63:** Uma consulta à disponibilidade do bundle deve refletir o saldo atual de seus componentes.
- **RN64:** A primeira transição do pedido para pago gera a baixa de estoque, qualquer que seja a origem da confirmação.
- **RN65:** Para um produto simples, a quantidade baixada é a quantidade vendida.
- **RN66:** Para um bundle, a baixa incide exclusivamente nos componentes.
- **RN67:** A baixa de cada componente corresponde à sua quantidade por bundle multiplicada pelo número de bundles vendidos.
- **RN68:** Quando o saldo do catálogo é insuficiente para um pedido pago, a loja atende a venda com estoque de reserva.
- **RN69:** A insuficiência de estoque causada por pagamentos concorrentes ou tardios não cancela o pedido pago.
- **RN70:** O estorno integral confirmado repõe as quantidades da baixa original.
- **RN71:** No estorno de bundle, a reposição usa a composição registrada na venda.
- **RN72:** Uma segunda confirmação do mesmo estorno não repete a reposição.
- **RN73:** Enquanto o pagamento aguarda estorno, a reposição de estoque permanece pendente.
- **RN74:** Um bundle só pode ser composto por produtos simples, sendo proibido incluir outro bundle como componente.
- **RN75:** Um bundle deve possuir pelo menos um componente com quantidade inteira maior ou igual a um.
- **RN76:** O sistema recusa a exclusão definitiva de um produto que seja componente de qualquer bundle cadastrado.
- **RN77:** A criação do pedido exige saldo disponível no catálogo maior ou igual à quantidade total demandada de cada produto simples, somando itens simples e componentes de bundles presentes no mesmo pedido.
- **RN78:** A criação de um pedido em aberto não reserva nem reduz o saldo de estoque do catálogo.
- **RN79:** Na baixa de estoque gerada pela confirmação de pagamento, o saldo do catálogo pode ficar negativo, sinalizando o uso de estoque de reserva.
- **RN80:** Quando o saldo do catálogo de um produto ou componente estiver negativo, a disponibilidade informada para consulta do produto ou bundle é zero.
- **RN81:** A reposição de estoque por estorno soma integralmente a quantidade baixada na venda ao saldo atual do catálogo.

---

## Clientes e Pedidos

- **RN82:** Somente o administrador pode listar clientes no painel.
- **RN83:** Somente o administrador pode bloquear o CPF de um cliente.
- **RN84:** O marketplace recusa a compra direta com CPF do comprador bloqueado.
- **RN85:** O painel recusa o pedido com CPF do comprador bloqueado para qualquer operador.
- **RN86:** O cliente pode escolher os produtos da compra direta.
- **RN87:** O cliente pode concluir a compra direta sem operador.
- **RN88:** O operador seleciona o produto da venda assistida pelo ID.
- **RN89:** A venda assistida aceita um produto sem SKU.
- **RN90:** No marketplace, a criação do pedido exige nome do comprador.
- **RN91:** No marketplace, a criação do pedido exige CPF do comprador.
- **RN92:** No marketplace, a criação do pedido exige telefone do comprador.
- **RN93:** Na venda assistida, a criação do pedido exige nome completo do comprador.
- **RN94:** Na venda assistida, a criação do pedido exige CPF do comprador.
- **RN95:** Na venda assistida, a criação do pedido exige telefone WhatsApp do comprador.
- **RN96:** Na venda assistida, o pedido aceita a ausência de e-mail do comprador.
- **RN97:** O pedido exige a indicação de retirada pelo comprador ou por terceiro.
- **RN98:** Na retirada pelo comprador, o pedido usa os dados do próprio comprador.
- **RN99:** Na compra direta com retirada por terceiro, o pedido exige nome do retirante.
- **RN100:** Na compra direta com retirada por terceiro, o pedido exige CPF do retirante.
- **RN101:** Na venda assistida com retirada por terceiro, o pedido exige o nome completo do retirante.
- **RN102:** Na venda assistida, o pedido aceita um retirante terceiro sem CPF.
- **RN103:** O estado inicial do pedido é em aberto.
- **RN104:** O pedido registra os dados do comprador e do retirante vigentes na compra.
- **RN105:** Cada item do pedido registra os dados comerciais da venda, incluindo identificação, quantidade, preço e descontos.
- **RN106:** O pedido registra os totais acordados na compra.
- **RN107:** O item preserva as condições fiscais da venda.
- **RN108:** O item vendido como bundle registra os componentes e as quantidades da composição vendida.
- **RN109:** Após edição ou exclusão do produto, a consulta do pedido deve usar os dados originais da venda.
- **RN110:** Após edição ou exclusão do produto, a reimpressão do pedido deve usar os dados originais da venda.
- **RN111:** Após edição ou exclusão do produto, o faturamento do pedido deve usar os dados originais da venda.
- **RN112:** Somente o administrador pode desbloquear um CPF bloqueado.
- **RN113:** No painel, o vendedor consulta somente os pedidos registrados por ele mesmo.
- **RN114:** No painel, o administrador pode consultar todos os pedidos de ambos os canais.
- **RN115:** No marketplace, o cliente autenticado pode consultar o histórico dos próprios pedidos.
- **RN116:** O sistema recusa a inclusão de produto inativo em novos pedidos de qualquer canal.
- **RN117:** O marketplace recusa a inclusão de produto interno em novos pedidos.
- **RN118:** Todo pedido deve conter pelo menos um item, com quantidade inteira maior ou igual a um.

---

## Modalidades de Venda e Mensagens

- **RN119:** O cliente pode pagar a compra direta por Pix pela PyxPay.
- **RN120:** O cliente pode pagar a compra direta por cartão de crédito pela PyxPay.
- **RN121:** O operador pode registrar venda por Pix no painel.
- **RN122:** O operador pode registrar venda por cartão no painel.
- **RN123:** Somente o administrador pode registrar venda balcão.
- **RN124:** O marketplace disponibiliza o QR Code da cobrança Pix.
- **RN125:** O marketplace disponibiliza o código Pix copia e cola.
- **RN126:** Na compra direta por cartão, o marketplace encaminha o cliente ao checkout hospedado da PyxPay.
- **RN127:** O painel disponibiliza ao operador uma mensagem copiável da venda assistida.
- **RN128:** O conteúdo comum da mensagem identifica pedido, comprador, CPF do comprador e retirante.
- **RN129:** O resumo financeiro da mensagem apresenta itens com quantidades e preços, subtotal e total.
- **RN130:** A mensagem da venda assistida por Pix para envio pelo WhatsApp inclui o telefone do cliente.
- **RN131:** A mensagem da venda assistida por Pix para envio pelo WhatsApp inclui o código Pix copia e cola.
- **RN132:** A mensagem da venda assistida por Pix para envio pelo WhatsApp inclui o prazo de pagamento.
- **RN133:** A mensagem da venda assistida por cartão para envio pelo WhatsApp inclui o link do checkout hospedado.
- **RN134:** A mensagem da venda assistida por cartão para envio pelo WhatsApp inclui o prazo de pagamento.
- **RN135:** A mensagem da venda balcão informa a modalidade balcão.
- **RN136:** A mensagem da venda balcão informa o telefone do cliente.
- **RN137:** A mensagem da venda balcão informa o total a pagar.
- **RN138:** A cobrança Pix gerada no painel vence em dez minutos.
- **RN139:** A cobrança por cartão gerada no painel vence em trinta minutos.
- **RN140:** A venda balcão admite confirmação manual do pagamento.
- **RN141:** Na venda por Pix ou cartão, a confirmação de pagamento vem da PyxPay.
- **RN142:** Na compra direta pelo marketplace, a cobrança Pix vence em dez minutos e a cobrança por cartão vence em trinta minutos.
- **RN143:** A venda balcão em aberto não vence automaticamente e só passa a cancelado por ação manual do administrador.
- **RN144:** Somente o administrador pode confirmar manualmente o pagamento de uma venda balcão.

---

## Cupons, Descontos e Promoções

- **RN145:** Somente o administrador pode gerenciar promoções.
- **RN146:** Somente o administrador pode criar cupons.
- **RN147:** Somente o administrador pode listar cupons no painel.
- **RN148:** Somente o administrador pode editar cupons.
- **RN149:** Somente o administrador pode excluir cupons.
- **RN150:** O administrador pode definir o código do cupom.
- **RN151:** O administrador pode solicitar um código aleatório para o cupom.
- **RN152:** O administrador pode definir o limite de usos do cupom.
- **RN153:** O administrador pode definir a data inicial do cupom.
- **RN154:** O administrador pode definir a data final do cupom.
- **RN155:** O cliente pode aplicar cupom válido antes da cobrança no marketplace.
- **RN156:** O operador pode aplicar cupom válido antes da cobrança no painel.
- **RN157:** Um cupom fora da vigência é inelegível para nova aplicação.
- **RN158:** Um cupom cujo limite de usos contabilizados foi atingido é inelegível para nova aplicação.
- **RN159:** Um carrinho que não atende às condições da oferta é inelegível para o cupom correspondente.
- **RN160:** Um cupom de valor fixo reduz o total do carrinho pelo desconto aplicável.
- **RN161:** Uma oferta condicionada aplica o preço especial de um produto quando a compra do outro produto atinge a quantidade exigida.
- **RN162:** O desconto por múltiplos corresponde ao desconto unitário da oferta multiplicado pelo número de grupos completos adquiridos.
- **RN163:** Uma promoção programada aplica automaticamente o preço promocional durante sua vigência.
- **RN164:** A promoção preserva o preço anterior do produto.
- **RN165:** Durante a promoção, o marketplace exibe o preço anterior e o promocional.
- **RN166:** Itens em promoção são inelegíveis para desconto por cupom.
- **RN167:** Somente o administrador pode conceder desconto manual em reais.
- **RN168:** Um pedido contendo itens em preço promocional, oferta condicionada ou desconto por múltiplos aceita desconto manual do administrador no total do pedido.
- **RN169:** Em um mesmo pedido, cupom e desconto manual são mutuamente exclusivos.
- **RN170:** O valor da cobrança incorpora o desconto validado.
- **RN171:** O uso do cupom é contabilizado quando o pedido é pago.
- **RN172:** Pedidos concorrentes mantêm o desconto obtido enquanto o cupom estava disponível.
- **RN173:** O contador inclui cada pedido pago com o cupom, mesmo que o total ultrapasse o limite por concorrência.
- **RN174:** Cada pedido aceita no máximo um cupom.
- **RN175:** Em um carrinho misto contendo itens em promoção e itens fora de promoção, o cupom de valor fixo aplica-se exclusivamente sobre o subtotal dos itens elegíveis fora de promoção.
- **RN176:** O desconto manual do administrador é aplicado sobre o total do pedido.
- **RN177:** Ofertas condicionadas e descontos por múltiplos são aplicados automaticamente no carrinho, sem necessidade de código de cupom, e podem coexistir com itens em preço promocional.
- **RN178:** Após a aplicação de todos os descontos, o valor total final do pedido deve ser maior ou igual a R$ 0,01; valores iguais ou inferiores a zero impedem a criação do pedido.
- **RN179:** O código do cupom é único e comparado sem distinção entre maiúsculas e minúsculas.

---

## Pagamentos e Ciclo do Pedido

- **RN180:** O estado financeiro do pagamento é mantido separadamente do estado de atendimento do pedido.
- **RN181:** A situação fiscal da fatura é mantida separadamente do estado do pedido e do pagamento.
- **RN182:** O estado do pedido deve ser em aberto, pago, impresso, cancelado, entregue ou não retirado.
- **RN183:** Ao vencer a cobrança sem confirmação de pagamento, o pedido em aberto passa automaticamente para cancelado.
- **RN184:** O adaptador classifica no grupo PAGO os códigos `2 PAGO`, `18 FINALIZADO`, `19 CONFIRMADO`, `16 TRANSFERIDO` e `6 AUTORIZADO`.
- **RN185:** Um código do grupo PAGO reconhece o pagamento da venda.
- **RN186:** O adaptador classifica no grupo CANCELADO os códigos `4 CANCELADO`, `10 RECUSADO`, `20 REJEITADO`, `8 ESTORNADO`, `9 AGUARDANDO_ESTORNO`, `11 DEVOLVIDO` e `14 SUSPENSO`.
- **RN187:** Ao registrar uma ocorrência do grupo CANCELADO, o sistema preserva o motivo específico.
- **RN188:** O adaptador classifica no grupo EM PROCESSO os códigos `5 EM_PROCESSO`, `15 EM_DISPUTA`, `7 AGUARDANDO_PAGAMENTO`, `12 ANALISE`, `13 REVISAO_PAGAMENTO` e `17 NAO_PAGO`.
- **RN189:** Um código do grupo EM PROCESSO não confirma pagamento.
- **RN190:** Um código do grupo EM PROCESSO não libera impressão.
- **RN191:** Um pedido em aberto passa a cancelado ao receber cancelamento, recusa ou rejeição da cobrança.
- **RN192:** Uma notificação de cancelamento, recusa ou rejeição preserva uma entrega já registrada.
- **RN193:** A confirmação do pagamento muda o pedido de em aberto para pago.
- **RN194:** A confirmação tardia do pagamento muda o mesmo pedido de cancelado para pago.
- **RN195:** Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a baixa de estoque.
- **RN196:** Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a solicitação inicial de impressão.
- **RN197:** Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a solicitação de emissão fiscal.
- **RN198:** Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam a comissão.
- **RN199:** Novas confirmações da mesma venda, mesmo com outro código do grupo PAGO, não duplicam o uso do cupom.
- **RN200:** Ao confirmar o estorno, o sistema registra o pagamento como estornado.
- **RN201:** O estorno preserva o histórico de atendimento do pedido, inclusive a entrega já registrada.
- **RN202:** Somente o administrador pode consultar todas as transações da PyxPay no painel.
- **RN203:** Cada transação apresentada contém identificador de pagamento, status, valor, modalidade e data.
- **RN204:** Notificações da PyxPay com código de status não mapeado não alteram o estado do pagamento nem do pedido.
- **RN205:** O estorno confirmado de um pedido já pago ou impresso altera somente o estado financeiro do pagamento para estornado, preservando o estado atual de atendimento do pedido.
- **RN206:** Se um pedido pago ainda estiver na fila de impressão no momento em que o pagamento for estornado, o pedido é removido da fila de impressão.

---

## Impressão, Retirada e Avisos

- **RN207:** O pedido pago entra automaticamente na fila de impressão da farmácia, inclusive na modalidade balcão.
- **RN208:** O comprovante de retirada tem duas vias, uma para o cliente e outra para a farmácia.
- **RN209:** Somente a via da farmácia do comprovante contém o QR Code de retirada.
- **RN210:** A confirmação da impressão muda o pedido para impresso.
- **RN211:** O prazo de retirada é de dez dias contados da confirmação da impressão.
- **RN212:** O pedido impresso passa para não retirado ao completar dez dias sem retirada.
- **RN213:** A leitura do QR Code de um pedido impresso registra sua entrega.
- **RN214:** A leitura do QR Code de um pedido não retirado registra sua entrega mesmo após o prazo.
- **RN215:** Cada mudança de status do pedido gera um aviso ao e-mail informado na compra.
- **RN216:** Sem e-mail no pedido, o sistema dispensa o aviso de mudança de status.
- **RN217:** O aviso de mudança de status identifica o pedido.
- **RN218:** O aviso informa o novo status do pedido.
- **RN219:** No comprovante de retirada, a via do cliente omite o nome da farmácia e o CPF do comprador.
- **RN220:** No comprovante de retirada, um item vendido como bundle é impresso expandido em seus componentes com as respectivas quantidades totais multiplicadas.
- **RN221:** Somente o administrador pode solicitar a reimpressão de um pedido, que retorna à fila do robô e sai identificado com a marca de reimpressão.
- **RN222:** Uma segunda confirmação de impressão pelo robô para um pedido já impresso é idempotente, não reinicia o prazo de dez dias de retirada e não dispara novo aviso por e-mail.
- **RN223:** A confirmação de entrega pela leitura do QR Code exige um administrador autenticado.
- **RN224:** O sistema recusa a confirmação de entrega pela leitura do QR Code quando o pedido estiver cancelado, em aberto, pago ainda não impresso, já entregue ou com pagamento estornado.

---

## Comissões

- **RN225:** O beneficiário da comissão de uma venda assistida é o operador que a registrou.
- **RN226:** O direito à comissão nasce na confirmação do pagamento.
- **RN227:** O valor da comissão corresponde ao percentual cadastrado do operador aplicado ao valor efetivamente recebido após descontos.
- **RN228:** Uma compra direta no marketplace não gera comissão.
- **RN229:** A comissão nasce com situação a pagar.
- **RN230:** O acerto com o operador é mensal.
- **RN231:** O pagamento da comissão ao operador é manual.
- **RN232:** A baixa manual registra a comissão como paga.
- **RN233:** O estorno anterior ao acerto mantém a comissão integral devida no fechamento.
- **RN234:** O estorno posterior ao acerto preserva a comissão paga.
- **RN235:** O estorno posterior ao acerto não gera desconto em fechamento futuro.
- **RN236:** A comissão gerada congela o percentual vigente do operador no momento da confirmação do pagamento; alterações posteriores no cadastro do operador não alteram comissões já registradas.
- **RN237:** O vendedor pode consultar exclusivamente as próprias comissões no painel.
- **RN238:** Somente o administrador pode consultar todas as comissões e registrar a baixa manual como paga.
- **RN239:** A consulta e o fechamento de comissões filtram por período (`from`/`to`, com padrão do mês corrente) utilizando a data de confirmação do pagamento, independentemente de o pedido estar pago, impresso, entregue, não retirado ou estornado.
- **RN240:** O cálculo do valor monetário da comissão e dos descontos utiliza valores inteiros em centavos de Real (BRL).

---

## Faturamento Fiscal (SIFEN)

- **RN241:** A elegibilidade para emissão automática pelo SIFEN depende da modalidade e da composição do pedido pago.
- **RN242:** A venda balcão dispensa fatura fiscal.
- **RN243:** A venda balcão paga gera comprovante de retirada.
- **RN244:** A presença de qualquer item interno dispensa a emissão fiscal para o pedido inteiro.
- **RN245:** Um pedido pago por Pix ou cartão contendo somente produtos públicos gera fatura automaticamente em qualquer canal.
- **RN246:** Na fatura, um bundle é discriminado pelos componentes e respectivas quantidades vendidas.
- **RN247:** A ausência de e-mail do comprador permite a emissão de fatura para pedido elegível.
- **RN248:** Após a emissão pelo SIFEN, o sistema envia a fatura ao e-mail informado no pedido.
- **RN249:** Na ausência de e-mail no pedido, o sistema dispensa o envio da fatura.
- **RN250:** Somente o administrador pode listar faturas.
- **RN251:** Somente o administrador pode gerar o PDF da fatura.
- **RN252:** Somente o administrador pode emitir nova fatura manualmente.
- **RN253:** Somente o administrador pode corrigir fatura.
- **RN254:** Somente o administrador pode cancelar fatura.
- **RN255:** Somente o administrador pode consultar a fatura no e-Kuatia.
- **RN256:** Cada resultado da listagem fiscal apresenta número da fatura, data do pedido, cliente, CPF, telefone, valor e status fiscal.
- **RN257:** A fatura no SIFEN é emitida em Reais (BRL) acompanhada da taxa de câmbio BRL → PYG vigente e do total equivalente em Guaranis, utilizando o fuso horário `America/Asuncion`.
- **RN258:** Ao discriminar os componentes de um bundle e ratear descontos do pedido na fatura, o valor líquido pago é distribuído proporcionalmente ao preço unitário de catálogo vezes a quantidade de cada componente, ajustando eventuais centavos residuais pelo método do maior resto de forma que a soma dos itens da fatura seja exatamente igual ao total pago do pedido.
- **RN259:** A emissão manual de fatura pelo administrador é permitida para qualquer pedido pago (inclusive venda balcão ou pedido com item interno), desde que não possua fatura ativa já emitida.
- **RN260:** O sistema recusa a emissão de fatura para pedido não pago (em aberto ou cancelado).
- **RN261:** A correção de fatura pelo administrador consiste em editar os dados fiscais de uma fatura rejeitada ou com erro e reenviá-la ao SIFEN.
- **RN262:** O estorno do pagamento não cancela automaticamente uma fatura já emitida; eventual cancelamento fiscal é sempre manual pelo administrador.
- **RN263:** Os estados fiscais da fatura são: não elegível, pendente, emitida, rejeitada e cancelada.
- **RN264:** O PDF da fatura (KuDE) disponibilizado ao administrador e enviado por e-mail ao comprador é gerado pelo próprio sistema em layout próprio a partir dos dados fiscais da emissão SIFEN (logo e dados do emissor, RUC, timbrado e início de vigência, número da fatura, data/hora de emissão, moeda, taxa de câmbio, condição de venda, dados do receptor, itens discriminados com colunas Exentas / 5% / 10%, subtotais, total da operação, liquidação de IVA, comentário com número do pedido, CDC e QR Code do e-Kuatia).
- **RN265:** O sistema mantém configuráveis os dados cadastrais do emissor necessários para geração do KuDE PDF (logo, razão social, RUC, endereço, cidade, telefone, atividade econômica, timbrado e data de início de vigência).

---

## Avaliações e Contato

- **RN266:** Cada cliente pode avaliar cada produto uma única vez.
- **RN267:** A nota da avaliação deve estar entre 1 e 5.
- **RN268:** O cliente pode incluir comentário na avaliação.
- **RN269:** Uma avaliação só pode ser publicada após aprovação do administrador.
- **RN270:** O visitante pode enviar uma solicitação de contato pela página inicial do marketplace.
- **RN271:** A solicitação de contato inclui nome, e-mail, telefone e mensagem.
- **RN272:** O sistema registra cada solicitação de contato.
- **RN273:** O sistema encaminha cada solicitação ao e-mail de contato da loja.
- **RN274:** Somente o administrador pode consultar mensagens de contato no painel.
- **RN275:** Qualquer cliente autenticado pode avaliar qualquer produto do catálogo, independentemente de histórico de compra.
- **RN276:** Somente o administrador pode aprovar, rejeitar ou excluir avaliações.
- **RN277:** O cliente autenticado pode editar a própria avaliação (nota e comentário) somente enquanto ela estiver com situação pendente; após aprovação ou rejeição pelo administrador, a edição é recusada.

---

## Administração de Categorias e Regras Globais

- **RN278:** Somente o administrador pode listar categorias no painel.
- **RN279:** Somente o administrador pode adicionar categorias no painel.
- **RN280:** Somente o administrador pode editar categorias no painel.
- **RN281:** Somente o administrador pode excluir categorias no painel.
- **RN282:** O administrador pode excluir uma categoria em uso.
- **RN283:** A exclusão de categoria remove seus vínculos com todos os produtos.
- **RN284:** Os produtos vinculados continuam cadastrados após a exclusão da categoria.
- **RN285:** A exclusão de uma categoria preserva as demais associações de cada produto.
- **RN286:** O produto permanece válido se a categoria excluída era sua única categoria.
- **RN287:** O cadastro de categoria exige nome único.
- **RN288:** O fuso horário oficial para vigência de cupons e promoções, prazo de dez dias de retirada, fechamento mensal de comissões e emissão fiscal é `America/Asuncion`.
