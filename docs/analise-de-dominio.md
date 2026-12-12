# Análise de Domínio (DDD Strategic Design) — Nova Aplicação

Análise estratégica de subdomínios, linguagem ubíqua, coesão e _Bounded Contexts_ para a nova aplicação em **TypeScript**, elaborada a partir de:

- [regras-de-negocio.md](./regras-de-negocio.md)
- [especificacoes-sistema.md](./especificacoes-sistema.md) (`UC01`–`UC28`, Máquinas de Estado e Contratos de API)
- [agente-impressao-usb-escpos.md](./agente-impressao-usb-escpos.md)

---

## 1. Extração de Conceitos e Fronteiras Linguísticas (Fases 1 e 2)

### Conceitos-Chave Extraídos

- **Entidades:** `Operator`, `Customer`, `Category`, `SimpleProduct`, `Bundle`, `BundleComponent`, `StockBalance`, `ScheduledPromotion`, `ConditionalOffer`, `MultiplesDiscount`, `Coupon`, `BlockedCpf`, `Order`, `OrderItem`, `Payment`, `PrintJob`, `Commission`, `Invoice`, `FiscalIssuerConfig`, `Review`, `ContactMessage`.
- **Serviços / Motores de Domínio:** `PricingEngine`, `BundleAvailabilityCalculator`, `StockLedgerService`, `PyxPayStatusTranslator`, `SifenAllocationService` (rateio pelo Maior Resto), `KudePdfGenerator`, `OrderMessageFormatter`.
- **Workflows / Casos de Uso:** `UC01`–`UC28` (checkout direto, venda assistida, confirmação de pagamento idempotente, baixa/reposição de estoque, fila de impressão com _lease_, baixa por QR Code, fechamento de comissões, emissão/correção/cancelamento SIFEN).

### Fronteiras Linguísticas Detectadas _(mesmo termo, significados distintos → contextos distintos)_

| Termo                | Contexto A                                                                                         | Contexto B                                                                                                        | Contexto C                                                                                                                          |
| -------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Cliente / Pessoa** | `Identity`: `Customer` (conta com e-mail confirmado, senha, login)                                 | `Sales`: `Buyer` & `PickupPerson` (snapshot na venda, CPF bloqueável, pode não ter conta na venda assistida)      | `Fiscal`: `Receptor` (não contribuinte B2C, `codPais=BRA`, `tipoDocumento=3`, endereço fiscal)                                      |
| **Produto / Bundle** | `CatalogInventory`: `SimpleProduct` / `Bundle` editável com `visibility`, `status`, `stockBalance` | `Sales`: `OrderItem` (snapshot comercial imutável com composição de bundle congelada)                             | `Fulfillment`: linhas expandidas para separação física / `Fiscal`: componentes rateados em centavos com IVA (`10%`, `5%`, `isento`) |
| **Estado do Pedido** | `Sales`: `OrderStatus` (`em_aberto`, `pago`, `impresso`, `cancelado`, `entregue`, `nao_retirado`)  | `Payments`: `PaymentStatus` (`aguardando`, `em_processo`, `pago`, `cancelado`, `aguardando_estorno`, `estornado`) | `Fiscal`: `InvoiceStatus` (`nao_elegivel`, `pendente`, `emitida`, `rejeitada`, `cancelada`)                                         |
| **Desconto**         | `Pricing`: regras de cupom, promoção programada, oferta condicionada, múltiplos e desconto manual  | `Sales`: `MoneyBreakdown` congelado no pedido                                                                     | `Fiscal`: valor rateado proporcionalmente entre itens avulsos/componentes no SIFEN                                                  |

---

## 2. Mapa de Domínios e Subdomínios (Fases 3 e 4)

### Resumo de Classificação

| #   | Subdomínio                        | Classificação                                    | Bounded Context Sugerido  | Coesão      |
| --- | --------------------------------- | ------------------------------------------------ | ------------------------- | ----------- |
| 1   | Vendas Omnichannel & Pedidos      | **Core Domain**                                  | `SalesContext`            | **9/10** ✅ |
| 2   | Precificação, Promoções & Cupons  | **Core Domain**                                  | `PricingContext`          | **9/10** ✅ |
| 3   | Catálogo, Bundles & Estoque       | **Supporting Subdomain** _(alta especificidade)_ | `CatalogInventoryContext` | **9/10** ✅ |
| 4   | Atendimento, Impressão & Retirada | **Supporting Subdomain**                         | `FulfillmentContext`      | **9/10** ✅ |
| 5   | Faturamento Fiscal (SIFEN / KuDE) | **Supporting Subdomain**                         | `FiscalContext`           | **9/10** ✅ |
| 6   | Comissões de Operadores           | **Supporting Subdomain**                         | `CommissionContext`       | **9/10** ✅ |
| 7   | Avaliações de Produtos            | **Supporting Subdomain**                         | `ReviewContext`           | **8/10** ✅ |
| 8   | Pagamentos (PyxPay)               | **Generic Subdomain**                            | `PaymentContext`          | **8/10** ✅ |
| 9   | Identidade & Acesso               | **Generic Subdomain**                            | `IdentityContext`         | **8/10** ✅ |
| 10  | Notificações & Contato            | **Generic Subdomain**                            | `NotificationContext`     | **8/10** ✅ |

---

## Domain: Vendas Omnichannel & Pedidos

**Type**: Core Domain _(diferencial operacional do negócio: unifica Marketplace self-service, Venda Assistida WhatsApp e Balcão com snapshots imutáveis, bloqueio transversal por CPF e coordenação do ciclo de vida do pedido)_

**Ubiquitous Language**: `Pedido`, `Canal (Marketplace / Painel)`, `Compra Direta`, `Venda Assistida`, `Venda Balcão`, `Comprador`, `Retirante`, `CPF Bloqueado`, `Snapshot Comercial`, `Mensagem Copiável`, `Em Aberto`, `Pago`, `Cancelado`, `Expiração de Cobrança`.

**Business Capability**: Orquestrar a criação, consulta, expiração, cancelamento e evolução do ciclo de atendimento dos pedidos nos dois canais, garantindo imutabilidade histórica e bloqueio de risco por CPF.

**Key Concepts**:

- `Order` (Entity / Aggregate Root) — ciclo de atendimento (`OrderStatus`), snapshots de comprador/retirante/totais e canal.
- `OrderItem` (Entity) — snapshot comercial, fiscal e de composição de bundle no instante da venda.
- `BlockedCpf` (Entity) — lista de CPFs bloqueados válida para ambos os canais.
- `OrderMessageFormatter` (Service) — monta a mensagem copiável de WhatsApp por modalidade.
- `PlaceMarketplaceOrderUseCase` / `PlaceAssistedOrderUseCase` (UseCases — `UC13`, `UC14`).
- `ConfirmCounterPaymentUseCase` / `ExpireOpenOrdersUseCase` (UseCases — `UC17`, `UC18`).

**Suggested Bounded Context**: `SalesContext`

- **Linguistic boundary**: Aqui "Cliente" é um `BuyerSnapshot` (pode não ter conta); "Produto" é um `OrderItem` congelado; "Status" é exclusivamente o estado de atendimento (`OrderStatus`).
- **Integration**: Consulta `CatalogInventoryContext` (disponibilidade e dados atuais na criação) e `PricingContext` (cálculo de carrinho/descontos) via interfaces síncronas; solicita cobrança a `PaymentContext`; publica eventos `OrderPlaced`, `OrderPaid`, `OrderCanceled`, `OrderStatusChanged`.

**Dependencies**:

- → `CatalogInventoryContext` via interface `ICatalogAvailabilityQuery`
- → `PricingContext` via interface `IPricingCalculator`
- → `PaymentContext` via interface `IPaymentChargeGateway`
- ← `PaymentContext` via Domain Events (`PaymentConfirmed`, `PaymentFailed`, `PaymentRefunded`)
- ← `FulfillmentContext` via Domain Events (`OrderPrinted`, `OrderDelivered`, `OrderExpiredForPickup`)

**Cohesion Score**: **9/10** ✅ _(Linguistic: 3/3, Usage: 3/3, Data: 2/2, Change: 1/2)_

---

## Domain: Precificação, Promoções & Cupons

**Type**: Core Domain _(regras comerciais proprietárias que protegem margem e impulsionam ticket médio: promoções programadas, ofertas condicionadas, descontos por múltiplos, cupons de valor fixo em carrinhos mistos, exclusividade com desconto manual e concorrência de usos)_

**Ubiquitous Language**: `Preço Anterior`, `Preço Promocional`, `Promoção Programada`, `Oferta Condicionada`, `Desconto por Múltiplos`, `Cupom de Valor Fixo`, `Subtotal Elegível`, `Carrinho Misto`, `Desconto Manual`, `Vigência`, `Limite de Usos`, `Piso R$ 0,01`.

**Business Capability**: Calcular de forma determinística (em centavos inteiros) o preço final de qualquer carrinho, validar elegibilidade de cupons/descontos e contabilizar usos de cupom na confirmação de pagamento.

**Key Concepts**:

- `Coupon` (Entity / Aggregate Root) — código único case-insensitive, valor fixo, vigência em `America/Asuncion`, limite e contador de usos.
- `ScheduledPromotion` (Entity) — preço promocional com vigência e preservação do preço anterior.
- `ConditionalOffer` (Entity) — preço especial em produto B ao atingir quantidade de produto A.
- `MultiplesDiscount` (Entity) — desconto unitário × grupos completos adquiridos.
- `PricingEngine` (Service) — aplica regras de combinação de descontos e gera `MoneyBreakdown`.
- `PreviewCheckoutUseCase` (UseCase — `UC11`).

**Suggested Bounded Context**: `PricingContext`

- **Linguistic boundary**: Todos os termos giram em torno de cálculo comercial, elegibilidade promocional e contabilidade de cupons.
- **Integration**: Expõe `IPricingCalculator` (Customer/Supplier) para `SalesContext` e consome `OrderPaid` (Domain Event) para incrementar o contador de uso do cupom de forma idempotente.

**Dependencies**:

- ← `SalesContext` via interface `IPricingCalculator` e evento `OrderPaid`
- → `CatalogInventoryContext` via `ProductId` + snapshot de preços base (Value Objects)

**Cohesion Score**: **9/10** ✅ _(Linguistic: 3/3, Usage: 3/3, Data: 2/2, Change: 1/2)_

---

## Domain: Catálogo, Bundles & Estoque

**Type**: Supporting Subdomain _(essencial e altamente específico ao negócio da farmácia — bundles calculados dinamicamente sem saldo próprio, dupla visibilidade pública/interna, ausência de reserva em aberto e saldo negativo indicando uso de estoque de reserva — mas dá suporte à venda em vez de ser o motor comercial)_

**Ubiquitous Language**: `Produto Simples`, `Bundle`, `Componente`, `Visibilidade (Pública / Interna)`, `Situação (Ativo / Inativo)`, `Categoria`, `SKU`, `Categoria de Imposto`, `Saldo do Catálogo`, `Estoque de Reserva`, `Disponibilidade Derivada`, `Baixa de Estoque`, `Reposição por Estorno`.

**Business Capability**: Gerenciar o catálogo de produtos simples, categorias e bundles, controlar a disponibilidade por canal/perfil e executar baixas e reposições idempotentes de estoque.

**Key Concepts**:

- `SimpleProduct` (Entity / Aggregate Root) — nome, preço `> 0`, imposto (`IVA_10|IVA_5|ISENTO`), SKU único opcional, situação, visibilidade e saldo de estoque.
- `Bundle` (Entity / Aggregate Root) — cadastro próprio composto apenas por `SimpleProduct`s.
- `Category` (Entity) — nome único, associação N:N com exclusão segura.
- `BundleAvailabilityCalculator` (Service) — `max(0, min(floor(saldo_i / qtd_i)))`.
- `StockLedgerService` (Service) — valida demanda agregada na criação, efetua baixa idempotente no pagamento permitindo saldo negativo e reposição idempotente no estorno usando a composição da venda.

**Suggested Bounded Context**: `CatalogInventoryContext`

- **Linguistic boundary**: "Produto" é o item vivo e editável do catálogo; "Disponibilidade" nunca é negativa na consulta, mesmo quando "Saldo do Catálogo" está negativo internamente.
- **Integration**: Expõe consultas segmentadas por perfil (Marketplace/Vendedor/Admin) e `ICatalogAvailabilityQuery` para `SalesContext`; consome eventos `OrderPaid` (baixa) e `PaymentRefunded` (reposição usando snapshot da venda).

**Dependencies**:

- ← `SalesContext` via `ICatalogAvailabilityQuery` e evento `OrderPaid`
- ← `PaymentContext` via evento `PaymentRefunded`
- ← `ReviewContext` via `ProductId` (read-model de classificação para ordenação)

**Cohesion Score**: **9/10** ✅ _(Linguistic: 3/3, Usage: 3/3, Data: 2/2, Change: 1/2)_

---

## Domain: Atendimento, Impressão & Retirada

**Type**: Supporting Subdomain _(fluxo físico específico da farmácia: fila de impressão com lease, comprovante térmico em 2 vias com regras de privacidade e expansão de bundles, agente USB ESC/POS bidirecional, prazo de 10 dias e baixa por QR Code exclusiva do admin)_

**Ubiquitous Language**: `Fila de Impressão`, `Lease`, `Comprovante de Retirada`, `Via do Cliente`, `Via da Farmácia`, `Reimpressão`, `Marca de Reimpressão`, `QR Code de Retirada`, `Prazo de 10 Dias`, `Não Retirado`, `Entregue`.

**Business Capability**: Garantir que todo pedido pago seja impresso na farmácia com fidelidade ao snapshot da venda, controlado contra estornos antes da impressão e entregue somente após validação do QR Code por um administrador.

**Key Concepts**:

- `PrintJob` (Entity / Aggregate Root) — fila com `status` (`aguardando|impresso|removido_por_estorno`), `isReprint` e `leaseExpiresAt`.
- `ReceiptAssembler` (Service) — gera o JSON das 2 vias a partir do snapshot do pedido, omitindo nome da farmácia/CPF/QR na Via Cliente e expandindo bundles em componentes multiplicados.
- `ConfirmPrintUseCase` (UseCase — `UC20`, idempotente).
- `RequestReprintUseCase` (UseCase — `UC21`, somente admin).
- `ConfirmDeliveryByQrUseCase` (UseCase — `UC23`, somente admin, bloqueia estornado).
- `MarkUnclaimedOrdersUseCase` (UseCase — `UC22`, 10 dias em `America/Asuncion`).

**Suggested Bounded Context**: `FulfillmentContext`

- **Linguistic boundary**: Foca exclusivamente na separação física, impressão térmica e entrega presencial; não conhece regras de preço, desconto ou IVA.
- **Integration**: Consome `OrderPaid` (cria `PrintJob`), `PaymentRefunded` (remove da fila se ainda não impresso e marca bloqueio de entrega); expõe **Open Host Service** (`/api/v1/print-queue/*`) para o **Agente Local USB ESC/POS**; publica `OrderPrinted`, `OrderMarkedUnclaimed`, `OrderDelivered`.

**Dependencies**:

- ← `SalesContext` via evento `OrderPaid` (com snapshot de itens/retirante)
- ← `PaymentContext` via evento `PaymentRefunded`
- → `SalesContext` via eventos `OrderPrinted`, `OrderMarkedUnclaimed`, `OrderDelivered`
- ← `Agente Local (Elgin i9 USB)` via Open Host Service / Published Language (JSON 2 vias)

**Cohesion Score**: **9/10** ✅ _(Linguistic: 3/3, Usage: 3/3, Data: 2/2, Change: 1/2)_

---

## Domain: Faturamento Fiscal (SIFEN / KuDE)

**Type**: Supporting Subdomain _(exigência regulatória específica do Paraguai com regras próprias de elegibilidade, desdobramento de bundles, rateio em centavos e KuDE PDF customizado — essencial, mas não diferencial competitivo)_

**Ubiquitous Language**: `Fatura Eletrônica`, `SIFEN`, `CDC`, `Timbrado`, `KuDE PDF`, `e-Kuatia`, `IVA 10%`, `IVA 5%`, `Exenta (Isento)`, `Base Gravada`, `Liquidação de IVA`, `Taxa de Câmbio BRL→PYG`, `Rateio (Maior Resto)`, `Elegibilidade Fiscal`, `Correção de Fatura`, `Cancelamento Fiscal`.

**Business Capability**: Emitir (automática ou manualmente), consultar, corrigir, cancelar faturas eletrônicas no SIFEN e gerar o KuDE em PDF próprio para o administrador e envio por e-mail ao comprador.

**Key Concepts**:

- `Invoice` (Entity / Aggregate Root) — estado fiscal independente (`nao_elegivel|pendente|emitida|rejeitada|cancelada`), `cdc`, `invoiceNumber`, `ekuatiaUrl`, câmbio congelado e snapshot fiscal.
- `FiscalIssuerConfig` (Entity) — dados do emissor para o KuDE PDF.
- `FiscalExchangeRate` (Entity) — cache local e override manual da cotação `BRL → PYG` (mantido dentro do próprio app, com fallback seguro para a última taxa válida).
- `ExchangeRateService` (Service / Port `IExchangeRateProvider`) — busca e atualiza a cotação `BRL → PYG` (fonte oficial BCP / API de câmbio) sem depender de microserviço externo próprio.
- `FiscalEligibilityPolicy` (Service) — avalia elegibilidade automática (Pix/Cartão + somente itens públicos) vs. emissão manual (qualquer pedido pago sem fatura ativa).
- `BundleInvoiceAllocationService` (Service) — expande bundles em componentes e rateia descontos proporcionalmente em centavos pelo método do Maior Resto.
- `SifenAdapter` (Anti-Corruption Layer) — comunica diretamente com a API externa Billpy/SIFEN (formato v150) no fuso `America/Asuncion`.
- `KudePdfGenerator` (Service) — renderiza o KuDE PDF próprio.

**Suggested Bounded Context**: `FiscalContext`

- **Linguistic boundary**: "Item" é sempre um item fiscal avulso (bundle já desdobrado) com `baseGravada` e `liquidacion`; "Status" é exclusivamente `InvoiceStatus`; estorno financeiro **não** altera automaticamente `InvoiceStatus`.
- **Integration**: Consome `OrderPaid` (emite automaticamente se elegível); publica `InvoiceIssued` (com PDF/dados para `NotificationContext` enviar o e-mail da fatura ao comprador); isola a API externa Billpy/SIFEN (`SifenAdapter`) e a fonte de câmbio (`IExchangeRateProvider`) via **Anti-Corruption Layer**.

**Dependencies**:

- ← `SalesContext` via evento `OrderPaid` (snapshot fiscal/comercial)
- → `Billpy / SIFEN (API Externa)` via Anti-Corruption Layer (`SifenAdapter`)
- → `Fonte de Câmbio BRL→PYG (BCP / API Pública)` via Adapter (`IExchangeRateProvider`)
- → `NotificationContext` via evento `InvoiceIssued`

**Cohesion Score**: **9/10** ✅ _(Linguistic: 3/3, Usage: 3/3, Data: 2/2, Change: 1/2)_

---

## Domain: Comissões

**Type**: Supporting Subdomain _(regra interna específica de remuneração da equipe de vendas assistidas com congelamento de percentual e preservação pós-estorno)_

**Ubiquitous Language**: `Comissão`, `Beneficiário (Operador)`, `Percentual Congelado`, `Base Líquida Recebida`, `A Pagar`, `Paga`, `Fechamento por Período`, `Baixa Manual`.

**Business Capability**: Calcular, registrar, consultar por período e dar baixa manual nas comissões geradas por vendas assistidas pagas, garantindo imutabilidade perante alterações futuras do operador ou estornos.

**Key Concepts**:

- `Commission` (Entity / Aggregate Root) — `orderId`, `operatorId`, `appliedPercent`, `orderTotalCents`, `commissionCents`, `status` (`a_pagar|paga`), `paymentConfirmedAt`, `paidAt`.
- `RegisterCommissionOnOrderPaidHandler` (UseCase — idempotente, ignora compras diretas).
- `ListCommissionsByPeriodUseCase` / `SettleCommissionsUseCase` (UseCases — `UC24`).

**Suggested Bounded Context**: `CommissionContext`

- **Linguistic boundary**: "Pago" aqui significa comissão liquidada ao vendedor (`paga`), completamente distinto de pedido pago ou pagamento PyxPay.
- **Integration**: Consome `OrderPaid` (somente se `channel === 'panel'`), lê `commissionPercent` atual do operador via interface `IOperatorCommissionQuery` de `IdentityContext` e congela o valor no ato. Ignora `PaymentRefunded`.

**Dependencies**:

- ← `SalesContext` via evento `OrderPaid`
- → `IdentityContext` via interface `IOperatorCommissionQuery`

**Cohesion Score**: **9/10** ✅ _(Linguistic: 3/3, Usage: 3/3, Data: 2/2, Change: 1/2)_

---

## Domain: Avaliações de Produtos

**Type**: Supporting Subdomain _(funcionalidade própria do marketplace que alimenta a classificação do catálogo com fluxo de moderação e edição restrita ao estado pendente)_

**Ubiquitous Language**: `Avaliação`, `Nota (1 a 5)`, `Comentário`, `Pendente`, `Aprovada`, `Rejeitada`, `Moderação`, `Classificação Média`.

**Business Capability**: Permitir que clientes autenticados avaliem produtos uma única vez, editem enquanto pendente e que o administrador modere publicações.

**Key Concepts**:

- `ProductReview` (Entity / Aggregate Root) — unicidade `(customerId, productId)`, `rating` (1..5), `comment?`, `status` (`pending|approved|rejected`).
- `SubmitReviewUseCase`, `EditPendingReviewUseCase`, `ModerateReviewUseCase` (UseCases — `UC27`).

**Suggested Bounded Context**: `ReviewContext`

- **Linguistic boundary**: Vocabulário de reputação e moderação; desacoplado de histórico de compras e de mensagens institucionais de contato.
- **Integration**: Referencia apenas `ProductId` e `CustomerId` (Value Objects); publica `ReviewApproved` / `ReviewRemoved` para atualizar a média de classificação consultada por `CatalogInventoryContext`.

**Dependencies**:

- → `CatalogInventoryContext` via evento `ProductRatingUpdated` (ou query de projeção)

**Cohesion Score**: **8/10** ✅ _(Linguistic: 3/3, Usage: 2/3, Data: 2/2, Change: 1/2)_

---

## Domain: Pagamentos (PyxPay)

**Type**: Generic Subdomain _(processamento de cobranças Pix/Cartão terceirizado via gateway externo, protegido por uma Anti-Corruption Layer)_

**Ubiquitous Language**: `Cobrança`, `Transação`, `Pix (QR Code / Copia e Cola)`, `Checkout Hospedado (Cartão)`, `Webhook`, `Grupo PAGO / CANCELADO / EM_PROCESSO`, `Motivo de Cancelamento`, `Aguardando Estorno`, `Estornado`.

**Business Capability**: Criar cobranças Pix/Cartão na PyxPay, receber e traduzir webhooks de forma idempotente, preservar motivos específicos de cancelamento e listar transações para o administrador.

**Key Concepts**:

- `PaymentTransaction` (Entity / Aggregate Root) — `PaymentStatus` independente, `providerTransactionId`, `method`, `amountCents`, `cancelReason`, `rawEvents`.
- `PyxPayAdapter` (Anti-Corruption Layer) — valida IP allowlist, extrai `order_id` de `metaData` e traduz códigos numéricos (`statusAtual`) para grupos normalizados.
- `ProcessPyxPayWebhookUseCase` (UseCase — `UC16`, idempotente).
- `ListTransactionsUseCase` (UseCase — `UC19`).

**Suggested Bounded Context**: `PaymentContext`

- **Linguistic boundary**: Mantém `PaymentStatus` desacoplado do ciclo de entrega; absorve toda a peculiaridade do protocolo PyxPay dentro da ACL.
- **Integration**: Expõe `IPaymentChargeGateway` para `SalesContext`; publica Domain Events normalizados (`PaymentConfirmed`, `PaymentCanceled`, `PaymentRefundRequested`, `PaymentRefunded`).

**Dependencies**:

- → `PyxPay (Externo)` via Anti-Corruption Layer (`PyxPayAdapter`)
- ← `SalesContext` via `IPaymentChargeGateway`
- → `SalesContext`, `CatalogInventoryContext`, `FulfillmentContext` via Domain Events

**Cohesion Score**: **8/10** ✅ _(Linguistic: 3/3, Usage: 2/3, Data: 2/2, Change: 1/2)_

---

## Domain: Identidade & Acesso

**Type**: Generic Subdomain _(autenticação, autorização por papel e gestão de credenciais — problema padrão de mercado)_

**Ubiquitous Language**: `Operador`, `Administrador`, `Vendedor`, `Cliente`, `Login`, `Último Acesso`, `Confirmação de E-mail`, `Redefinição de Senha`, `Conta Ativa / Inativa`.

**Business Capability**: Autenticar operadores do painel e clientes do marketplace com regras distintas de confirmação de e-mail, emitir tokens JWT com escopos isolados e gerenciar o ciclo de vida da equipe.

**Key Concepts**:

- `Operator` (Entity / Aggregate Root) — tabela própria com `role` (`admin|seller`), `commissionPercent`, `status`, `lastLoginAt`; bloqueio de inativação do último admin ativo.
- `CustomerAccount` (Entity / Aggregate Root) — tabela própria com confirmação de e-mail obrigatória e fluxo de reset de senha.
- `AuthenticateOperatorUseCase`, `RegisterCustomerUseCase`, `ManageOperatorsUseCase` (`UC01`–`UC04`).

**Suggested Bounded Context**: `IdentityContext`

- **Linguistic boundary**: Conhece apenas credenciais, papéis e contas — não sabe o que é pedido, CPF bloqueado de compra ou comissão calculada.
- **Integration**: Fornece middleware/validação de JWT (Open Host Service interno) e `IOperatorCommissionQuery` para `CommissionContext`; publica `CustomerRegistered` e `PasswordResetRequested` para `NotificationContext`.

**Dependencies**:

- → `NotificationContext` via eventos `CustomerRegistered`, `PasswordResetRequested`
- ← Todos os contextos autenticados via `AuthTokenVerifier` (Value Objects `OperatorId`, `CustomerId`, `OperatorRole`)

**Cohesion Score**: **8/10** ✅ _(Linguistic: 3/3, Usage: 2/3, Data: 2/2, Change: 1/2)_

---

## Domain: Notificações & Contato

**Type**: Generic Subdomain _(envio de e-mails transacionais e caixa de entrada de mensagens institucionais — infraestrutura/comunicação padrão)_

**Ubiquitous Language**: `Aviso de Status`, `Envio de Fatura`, `E-mail de Confirmação`, `Solicitação de Contato`, `Encaminhamento à Loja`.

**Business Capability**: Enviar e-mails transacionais de forma assíncrona e tolerante a falhas e registrar/encaminhar solicitações de contato da página inicial.

**Key Concepts**:

- `ContactMessage` (Entity) — `name`, `email`, `phone`, `message`, `createdAt`.
- `EmailDispatcher` (Service / Port) — envio SMTP/API com dispensa silenciosa quando o pedido não possui e-mail.
- `OrderStatusEmailHandler`, `InvoiceEmailHandler`, `SubmitContactUseCase` (`UC28`).

**Suggested Bounded Context**: `NotificationContext`

- **Linguistic boundary**: Trata exclusivamente de entrega de comunicações; não contém regras de negócio sobre quando um pedido muda de status ou quando uma fatura é elegível.
- **Integration**: Consome eventos (`OrderStatusChanged`, `InvoiceIssued`, `CustomerRegistered`, `PasswordResetRequested`); isola o provedor de e-mail atrás de uma porta `IEmailProvider`.

**Dependencies**:

- ← `SalesContext`, `FiscalContext`, `IdentityContext` via Domain Events
- → `Provedor de E-mail (SMTP / Resend / SES)` via Adapter

**Cohesion Score**: **8/10** ✅ _(Linguistic: 2/3, Usage: 3/3, Data: 1/2, Change: 2/2)_

---

## 3. Matriz de Coesão entre Domínios (Cross-Domain Cohesion)

| Domain A           | Domain B                 | Cohesion | Status / Relação                                   | Recomendação de Integração                                                                   |
| ------------------ | ------------------------ | -------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `Sales`            | `Pricing`                | 7/10     | ✅ Colaboração direta no checkout                  | Interface síncrona `IPricingCalculator` + evento `OrderPaid` (contabilizar cupom)            |
| `Sales`            | `CatalogInventory`       | 6/10     | ⚠️ Consulta na criação + baixa no pagamento        | `ICatalogAvailabilityQuery` na criação + evento `OrderPaid` para baixa                       |
| `Sales`            | `Payment`                | 6/10     | ⚠️ Geração de cobrança + retorno assíncrono        | `IPaymentChargeGateway` na criação + eventos PyxPay (`PaymentConfirmed`, `PaymentRefunded`)  |
| `Sales`            | `Fulfillment`            | 6/10     | ⚠️ Fila após pagamento + retorno de entrega        | Domain Events bidirecionais (`OrderPaid` → fila; `OrderPrinted`/`OrderDelivered` → pedido)   |
| `Sales`            | `Fiscal`                 | 4/10     | ⚠️ Faturamento assíncrono desacoplado              | Domain Event `OrderPaid` com snapshot fiscal; **nunca** chamar SIFEN síncrono no webhook     |
| `Sales`            | `Commission`             | 5/10     | ⚠️ Gatilho unilateral em venda assistida paga      | Domain Event `OrderPaid` (somente `channel = panel`)                                         |
| `Sales`            | `Identity`               | 2/10     | ❌ Vocabulários diferentes (`Buyer` vs `Customer`) | Apenas Value Objects (`customerId?`, `operatorId?`) — **nunca** importar entidade `Customer` |
| `Sales` / `Fiscal` | `Notification`           | 2/10     | ❌ Genérico no Core/Supporting                     | Domain Events (`OrderStatusChanged`, `InvoiceIssued`) — nunca acoplar SMTP no domínio        |
| `Review`           | `Notification (Contato)` | 2/10     | ❌ Baixa coesão se mantidos juntos                 | Manter `ReviewContext` separado de `ContactMessage` (`NotificationContext`)                  |
| `Payment`          | `Fiscal`                 | 1/10     | ✅ Independência explícita                         | Sem acoplamento direto (estorno não cancela fatura automaticamente)                          |

---

## 4. Relatório de Baixa Coesão e Riscos Detectados (Fase 5)

### Priority: High

**Issue 1**: Efeito cascata síncrono na confirmação de pagamento _(Regra 2 & Regra 3 — Cross-Domain Dependencies / Mixed Responsibilities)_

- **Problem**: Quando chega confirmação da PyxPay, 6 contextos precisam reagir (`Sales`, `CatalogInventory`, `Pricing`, `Fulfillment`, `Commission`, `Fiscal`, `Notification`). Se um único serviço executar tudo de forma síncrona (especialmente a chamada HTTP de até 60s ao SIFEN ou SMTP), uma lentidão fiscal derruba o webhook e causa reenvios/inconsistências.
- **Concepts**: `PaymentTransaction`, `Order`, `StockBalance`, `Coupon`, `PrintJob`, `Commission`, `Invoice`, `Email`.
- **Cohesion**: 2/10 (se agrupado em um único handler monolítico).
- **Recommendation**: Usar **Domain Events** (idealmente com **Transactional Outbox** no banco). Na transação do webhook, persiste `PaymentConfirmed` + atualiza `Order` e grava eventos na tabela outbox; cada contexto consome seu evento de forma **idempotente**.

**Issue 2**: Vazamento da entidade viva `Product` para `Order`, `Receipt` e `Invoice` _(Regra 1 & Regra 5 — Linguistic Mismatch / Unclear Boundaries)_

- **Location**: Interseção entre `CatalogInventoryContext`, `SalesContext`, `FulfillmentContext` e `FiscalContext`.
- **Problem**: Se `OrderItem`, comprovante ou fatura consultarem `Product`/`Bundle` atuais por FK para exibir nome, preço, imposto ou componentes, qualquer edição ou exclusão futura viola a imutabilidade histórica do pedido, da reimpressão e do faturamento (e quebra a reposição de bundle no estorno).
- **Concepts**: `SimpleProduct`, `Bundle`, `OrderItem`, `Receipt`, `Invoice`.
- **Cohesion**: 3/10 (ciclos de vida incompatíveis: catálogo mutável vs. venda imutável).
- **Recommendation**: Gravar **snapshots imutáveis** completos em `OrderItem` (incluindo `componentsSnapshot` com preço de catálogo unitário e `taxCategory` de cada componente) no momento da criação do pedido.

**Issue 3**: Acoplamento de `Customer` (`Identity`) com `Order` (`Sales`) e `BlockedCpf` _(Regra 1 — Linguistic Mismatch)_

- **Location**: Criação de pedidos em ambos os canais (`UC13`, `UC14`) e gestão de bloqueio (`UC12`).
- **Problem**: Misturar conta de autenticação (`CustomerAccount`) com comprador (`Buyer`) impede venda assistida sem conta e abre brecha para burlar bloqueio criando novo cadastro.
- **Concepts**: `CustomerAccount`, `Buyer`, `BlockedCpf`, `Order`.
- **Cohesion**: 2/10.
- **Recommendation**: Manter `customers` e `operators` isolados em `IdentityContext`; em `SalesContext`, armazenar `customerId?: CustomerId` (nullable), `buyerSnapshot` e a tabela `blocked_cpfs` indexada pelo CPF normalizado (11 dígitos).

### Priority: Medium

**Issue 4**: Agrupamento artificial de `Avaliações` e `Contato` _(Regra 3 — Mixed Responsibilities)_

- **Location**: Seção "Avaliações e Contato" de `regras-de-negocio.md`.
- **Problem**: `ProductReview` faz parte da experiência de catálogo/reputação e moderação; `ContactMessage` é um canal de atendimento institucional vinculado a envio de e-mail. Não compartilham vocabulário, dados nem ritmo de mudança.
- **Concepts**: `ProductReview`, `ContactMessage`.
- **Cohesion**: 2/10.
- **Recommendation**: Separar em `ReviewContext` (Supporting) e `NotificationContext` (Generic).

**Issue 5**: Dependência de protocolos externos (PyxPay / SIFEN) e hardware (ESC/POS) vazando para o domínio _(Regra 4 — Generic in Core)_

- **Location**: Adaptadores de pagamento (`UC16`), faturamento (`UC25`) e fila de impressão (`UC20`).
- **Problem**: Códigos numéricos da PyxPay (`2, 18, 19, 8...`), `metaData` em query string, estrutura v150 da Billpy/SIFEN, cotação `BRL→PYG` e comandos binários `ESC/POS` (`DLE EOT`) poluem regras de negócio e dificultam TDD.
- **Concepts**: `PyxPayWebhook`, `SifenLote`, `EscPosBuffer`.
- **Cohesion**: 3/10 (se misturado aos casos de uso).
- **Recommendation**: Isolar PyxPay e SIFEN em **Anti-Corruption Layers** (`PaymentContext` e `FiscalContext`) e manter a renderização ESC/POS 100% no **Agente Local USB** consumindo JSON do Open Host Service de `FulfillmentContext`.

---

## 5. Mapa de Bounded Contexts e Integrações (Fase 6)

```mermaid
flowchart LR
    subgraph Core["Core Domain"]
        SALES["SalesContext<br/>(Pedidos & Bloqueio CPF)"]
        PRICING["PricingContext<br/>(Promoções & Cupons)"]
    end

    subgraph Supporting["Supporting Subdomains"]
        CATALOG["CatalogInventoryContext<br/>(Produtos, Bundles & Estoque)"]
        FULFILL["FulfillmentContext<br/>(Fila Impressão & Retirada)"]
        FISCAL["FiscalContext<br/>(SIFEN & KuDE PDF)"]
        COMM["CommissionContext<br/>(Comissões)"]
        REVIEW["ReviewContext<br/>(Avaliações)"]
    end

    subgraph Generic["Generic Subdomains"]
        IDENTITY["IdentityContext<br/>(Operadores & Clientes)"]
        PAYMENT["PaymentContext<br/>(PyxPay ACL)"]
        NOTIF["NotificationContext<br/>(E-mails & Contato)"]
    end

    subgraph External["Sistemas Externos / Hardware"]
        PYXPAY(["PyxPay"])
        SIFEN(["Billpy / SIFEN"])
        FX(["Fonte de Câmbio<br/>(BCP / BRL→PYG)"])
        AGENT(["Agente Local USB<br/>Elgin i9 ESC/POS"])
        SMTP(["Provedor E-mail"])
    end

    SALES -- "Customer/Supplier (Sync)" --> PRICING
    SALES -- "Customer/Supplier (Sync)" --> CATALOG
    SALES -- "Customer/Supplier (Sync)" --> PAYMENT

    PAYMENT -- "ACL" --> PYXPAY
    PAYMENT -. "Events: PaymentConfirmed,<br/>PaymentRefunded" .-> SALES
    PAYMENT -. "Event: PaymentRefunded" .-> CATALOG
    PAYMENT -. "Event: PaymentRefunded" .-> FULFILL

    SALES -. "Event: OrderPaid" .-> CATALOG
    SALES -. "Event: OrderPaid" .-> PRICING
    SALES -. "Event: OrderPaid" .-> FULFILL
    SALES -. "Event: OrderPaid" .-> FISCAL
    SALES -. "Event: OrderPaid" .-> COMM
    SALES -. "Event: OrderStatusChanged" .-> NOTIF

    FULFILL -. "Events: OrderPrinted,<br/>OrderDelivered, Unclaimed" .-> SALES
    FULFILL -- "Open Host Service (JSON)" --> AGENT

    FISCAL -- "ACL" --> SIFEN
    FISCAL -- "Adapter" --> FX
    FISCAL -. "Event: InvoiceIssued" .-> NOTIF

    COMM -- "Query (Sync)" --> IDENTITY
    REVIEW -. "Event: ProductRatingUpdated" .-> CATALOG
    IDENTITY -. "Events: Auth Emails" .-> NOTIF
    NOTIF -- "Adapter" --> SMTP
```

### Shared Kernel Mínimo _(Value Objects puros, sem entidades)_

Compartilhado entre todos os contextos para manter consistência absoluta de tipos em TypeScript:

- `MoneyCents` (inteiro em centavos BRL, operações seguras sem float + função de rateio Maior Resto)
- `Cpf` (normalização para 11 dígitos e validação)
- `StoreClock` (abstração de relógio no fuso oficial `America/Asuncion` — essencial para TDD de prazos de 10 min, 30 min, 10 dias e fechamentos mensais!)
- IDs tipados (`OrderId`, `ProductId`, `CustomerId`, `OperatorId`)

---

## 6. Tradução Prática para a Arquitetura em TypeScript (Monólito Modular)

Não é necessário (nem recomendado) começar com 10 microserviços. A estrutura ideal para começar em **TDD** é um **Monólito Modular TypeScript** (1 deploy principal na nuvem + o **Agente Local USB** na farmácia):

```text
src/
├── shared/                     # Shared Kernel (MoneyCents, Cpf, StoreClock, EventBus, Outbox)
├── modules/
│   ├── identity/               # IdentityContext      (tabelas: operators, customers, auth_tokens)
│   ├── catalog-inventory/      # CatalogInventory     (tabelas: categories, products, bundle_components, stock_movements)
│   ├── pricing/                # PricingContext       (tabelas: promotions, conditional_offers, multiples_discounts, coupons)
│   ├── sales/                  # SalesContext         (tabelas: orders, order_items, blocked_cpfs)
│   ├── payments/               # PaymentContext       (tabelas: payment_transactions, payment_webhook_logs + PyxPayAdapter)
│   ├── fulfillment/            # FulfillmentContext   (tabelas: print_jobs + ReceiptAssembler)
│   ├── fiscal/                 # FiscalContext        (tabelas: invoices, fiscal_issuer_config, fiscal_exchange_rates + SifenAdapter + ExchangeRateService + KudePdfGenerator)
│   ├── commissions/            # CommissionContext    (tabelas: commissions)
│   ├── reviews/                # ReviewContext        (tabelas: product_reviews)
│   └── notifications/          # NotificationContext  (tabelas: contact_messages, email_logs)
└── apps/
    ├── api/                    # HTTP Server (Fastify / NestJS / Express) + Jobs agendados
    └── print-agent/            # Serviço Windows separado (serialport COMx + ESC/POS + DLE EOT)
```

### Regras de Ouro de Fronteira (fáceis de validar com ESLint / Dependency Cruiser)

1. **Nenhum módulo importa entidades ou repositórios internos de outro módulo** — comunicação somente via `public/` (interfaces de consulta) ou **Domain Events**.
2. **Sem `FOREIGN KEY` cruzando contextos onde existe requisito de snapshot** (`orders` → `products`, `invoices` → `products`), garantindo a imutabilidade histórica dos pedidos e faturas por construção.
3. **Ordem sugerida de implementação em TDD:**
   1. `shared` (`MoneyCents`, `StoreClock`, `Cpf`)
   2. `catalog-inventory` (bundles, disponibilidade derivada, baixa negativa, reposição)
   3. `pricing` (promoções, ofertas condicionadas, múltiplos, cupom em carrinho misto, desconto manual)
   4. `sales` + `payments` (criação de pedido, snapshots, bloqueio CPF, PyxPay ACL idempotente)
   5. `fulfillment` + `print-agent` (fila com _lease_, comprovante 2 vias, QR Code)
   6. `fiscal` (rateio Maior Resto, SIFEN ACL, KuDE PDF) + `commissions`
   7. `identity`, `reviews`, `notifications`
