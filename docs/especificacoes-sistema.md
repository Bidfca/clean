# Especificações do Sistema — Casos de Uso, Máquinas de Estado e Contratos de API

Documento técnico derivado de [regras-de-negocio.md](./regras-de-negocio.md) (`RN01`–`RN288`), estruturado para guiar a escrita de testes (TDD) e implementação em **TypeScript**.

---

## 1. Convenções Globais de Domínio e API

- **Valores monetários:** sempre inteiros em **centavos de BRL** (ex.: `R$ 539,00` → `53900`, campo com sufixo `Cents`). Nunca usar ponto flutuante para aritmética de preços, descontos, rateios ou comissões (`RN240`).
- **Fuso horário:** todas as regras de vigência, expiração de cobranças, prazo de 10 dias de retirada, fechamento mensal e emissão fiscal operam em **`America/Asuncion`** (`RN288`). APIs serializam timestamps em ISO 8601 com offset (ex.: `2026-12-09T11:00:00-03:00`).
- **Autenticação:**
  - `Customer` (Marketplace): `Authorization: Bearer <customer_jwt>`
  - `Operator` (`admin` | `seller` no Painel): `Authorization: Bearer <operator_jwt>`
  - `Robô de impressão`: `X-Printer-Token: <token>`
  - `PyxPay Webhook`: validação de assinatura/segredo do provedor
- **Formato padrão de erro:**
  ```json
  {
    "error": {
      "code": "INSUFFICIENT_STOCK",
      "message": "Estoque insuficiente para concluir o pedido.",
      "details": {}
    }
  }
  ```
- **Códigos HTTP padronizados:** `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`.

---

## 2. Casos de Uso (Rastreabilidade para TDD)

### 2.1. Acesso e Equipe

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC01** | Cadastrar cliente e confirmar e-mail | Visitante | Cria conta com nome, e-mail único e senha (`>= 8` chars); gera token de confirmação de e-mail. Login fica bloqueado até confirmação. | RN15, RN16, RN22, RN23, RN24 |
| **UC02** | Autenticar e redefinir senha de cliente | Cliente | Login com e-mail confirmado e senha válida retorna JWT. Redefinição gera token de uso único e exige nova senha `>= 8` chars. | RN17, RN18, RN23, RN24 |
| **UC03** | Autenticar operador no painel | Operador | Valida e-mail e senha (mesmo sem e-mail confirmado); recusa se `status = inactive`; registra `lastLoginAt`. | RN01–RN05 |
| **UC04** | Gerenciar operadores | Administrador | Criar operador (nome, e-mail único, senha `>= 8`, perfil `admin\|seller`, comissão `%`, status `active\|inactive`), editar e inativar. Bloqueia inativação do último admin ativo. | RN06–RN14, RN19–RN21 |

### 2.2. Catálogo, Categorias, Produtos e Bundles

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC05** | Gerenciar categorias | Administrador | Listar, criar (nome único), editar e excluir categoria. Exclusão remove vínculos N:N sem excluir produtos nem afetar outras categorias do produto. | RN40, RN41, RN278–RN286, RN287 |
| **UC06** | Gerenciar produtos simples | Administrador | Criar (nome, `priceCents > 0`, imposto `IVA_10\|IVA_5\|ISENTO`, `stock >= 0`; defaults: `active`, `public`; imagem/SKU/categorias opcionais; SKU único), editar, inativar/reativar e excluir definitivamente (bloqueado se for componente de bundle). | RN26–RN41, RN50, RN56, RN57, RN76 |
| **UC07** | Gerenciar bundles | Administrador | Criar/editar bundle com cadastro próprio e `>= 1` componente simples (`qty >= 1`, sem bundle aninhado). Recusa saldo manual próprio. Disponibilidade calculada dinamicamente como `max(0, min(floor(stock_i / qty_i)))`. | RN58–RN63, RN74, RN75, RN80 |
| **UC08** | Consultar catálogo por perfil | Cliente / Vendedor / Admin | **Marketplace (Cliente):** só `active + public`; busca por termo, filtro por categoria, ordenação por preço, mais vendidos e classificação; exibe preço anterior + promocional se em promoção. **Vendedor:** todos `active` (público ou interno), retorna apenas `id, name, priceCents, availableStock`, filtro por nome. **Admin:** inclui inativos, retorna todos os campos, filtro por nome ou SKU. | RN42–RN49, RN51–RN55, RN165, RN80 |

### 2.3. Promoções, Cupons e Cálculo de Carrinho

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC09** | Gerenciar promoções e ofertas | Administrador | Cadastrar/editar promoções programadas (preço promocional preservando preço anterior na vigência), ofertas condicionadas (compra X de A → preço especial em B) e descontos por múltiplos (grupos completos × desconto unitário). | RN145, RN161–RN165, RN177, RN288 |
| **UC10** | Gerenciar cupons | Administrador | Listar, criar (código único case-insensitive ou aleatório, valor fixo, limite de usos, vigência inicial/final), editar e excluir cupons. | RN146–RN154, RN179, RN288 |
| **UC11** | Simular / calcular carrinho (Checkout Preview) | Cliente / Operador | Aplica automaticamente promoções programadas, ofertas condicionadas e descontos por múltiplos. Se houver cupom (máx. 1): valida vigência, limite de usos e condições; aplica somente sobre subtotal de itens fora de promoção. Se admin informar desconto manual (no total do pedido): recusa se houver cupom; permite coexistência com promoções/ofertas. Valida `totalCents >= 1`. | RN155–RN170, RN174–RN179, RN240 |

### 2.4. Clientes, Pedidos e Modalidades de Venda

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC12** | Listar clientes e bloquear/desbloquear CPF | Administrador | Lista clientes cadastrados; bloqueia ou desbloqueia CPF. CPF bloqueado impede novos pedidos em ambos os canais. | RN82–RN85, RN112 |
| **UC13** | Criar pedido — Compra direta (Marketplace) | Cliente | Exige cliente autenticado e CPF não bloqueado. Valida produtos ativos e públicos, `qty >= 1` e estoque agregado suficiente (sem reservar). Exige comprador (nome, CPF, telefone; e-mail da conta) e retirante (`self` ou `third_party` com nome + CPF). Cria pedido `em_aberto` com snapshots completos (cliente, retirante, preços, impostos, componentes de bundle). Gera cobrança Pix (10 min, QR + copia e cola) ou Cartão (30 min, link checkout) na PyxPay. | RN84, RN86, RN87, RN90–RN92, RN97–RN100, RN103–RN108, RN119, RN120, RN124–RN126, RN25, RN77–RN78, RN116–RN118, RN142 |
| **UC14** | Criar pedido — Venda assistida (Painel) | Operador | Seleciona produtos ativos por ID (aceita sem SKU, públicos ou internos). Valida CPF não bloqueado e estoque agregado suficiente (sem reservar). Exige comprador (nome completo, CPF, WhatsApp; e-mail opcional) e retirante (`self` ou `third_party` com nome completo, CPF opcional). Modalidades: `pix` (10 min), `card` (30 min) ou `counter` (balcão — somente admin). Gera mensagem copiável específica da modalidade. | RN85, RN88, RN89, RN93–RN98, RN101–RN108, RN121–RN123, RN127–RN139, RN116, RN77–RN78, RN118, RN143 |
| **UC15** | Consultar pedidos | Cliente / Operador | **Cliente:** apenas próprios pedidos. **Vendedor:** apenas pedidos registrados por ele. **Admin:** todos os pedidos. Consulta usa sempre o snapshot gravado na venda. | RN109, RN113–RN115 |

### 2.5. Pagamentos, Webhooks, Estoque e Cancelamento

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC16** | Processar webhook / atualização da PyxPay | PyxPay | Mapeia código para grupo (`PAGO`, `CANCELADO`, `EM_PROCESSO`; desconhece/ignora códigos fora do mapa). **Grupo `PAGO`:** se `em_aberto` ou `cancelado`, muda pedido para `pago` e dispara efeitos idempotentes na primeira confirmação (baixa estoque podendo ficar negativo, entra fila impressão, contabiliza cupom, cria comissão se venda assistida, agenda/emite SIFEN se elegível, envia e-mail). **Grupo `CANCELADO`:** salva motivo específico; se recusa/cancelamento em `em_aberto`, muda pedido para `cancelado`; se `ESTORNADO` confirmado, marca pagamento `estornado`, repõe estoque (idempotente, usando composição da venda), remove da fila se ainda não impresso e preserva estado de atendimento + comissão. **Grupo `EM_PROCESSO`:** atualiza estado financeiro sem confirmar pagamento nem liberar impressão. | RN64–RN73, RN171–RN173, RN180–RN201, RN207, RN215–RN218, RN225–RN228, RN233–RN235, RN241–RN245, RN79, RN81, RN204–RN206, RN236 |
| **UC17** | Confirmar ou cancelar venda balcão | Administrador | Confirmação manual em pedido balcão `em_aberto` executa exatamente os mesmos efeitos de pagamento (exceto emissão automática SIFEN). Cancelamento manual muda pedido balcão `em_aberto` para `cancelado`. | RN64, RN140, RN207, RN242, RN243, RN143, RN144 |
| **UC18** | Expirar cobranças vencidas (Job) | Sistema | Job periódico busca pedidos `em_aberto` de Pix (`> 10 min`) ou Cartão (`> 30 min`) sem confirmação e transiciona para `cancelado` (+ e-mail se houver). Ignora venda balcão. | RN138, RN139, RN183, RN215–RN218, RN142, RN143 |
| **UC19** | Consultar transações PyxPay | Administrador | Lista todas as transações da PyxPay com `paymentId`, `status`, `amountCents`, `method` e `createdAt`. | RN202, RN203 |

### 2.6. Impressão, Reimpressão e Retirada

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC20** | Consumir fila e confirmar impressão | Robô de impressão | Busca pedidos elegíveis na fila (`pago` não estornado ou marcado para reimpressão). Obtém dados do comprovante (2 vias; via cliente sem nome da farmácia, sem CPF e sem QR Code; via farmácia com QR Code; bundles expandidos em componentes multiplicados; marca `REIMPRESSÃO` quando aplicável). Confirma impressão: na 1ª vez muda pedido `pago → impresso`, grava `printedAt` e inicia prazo de 10 dias (+ e-mail); confirmações repetidas são idempotentes. | RN110, RN207–RN211, RN215–RN218, RN206, RN219–RN222 |
| **UC21** | Solicitar reimpressão | Administrador | Recoloca pedido já impresso (ou entregue/não retirado, usando snapshot original) na fila de impressão com flag `isReprint = true`. | RN110, RN221 |
| **UC22** | Marcar pedidos não retirados (Job) | Sistema | Job periódico marca pedidos `impresso` com `>= 10 dias` desde `printedAt` (fuso `America/Asuncion`) como `nao_retirado` (+ e-mail). | RN211, RN212, RN215–RN218, RN288 |
| **UC23** | Confirmar entrega via QR Code | Administrador | Administrador autenticado lê QR Code da via da farmácia. Aceita somente pedidos em `impresso` ou `nao_retirado` cujo pagamento **não** esteja `estornado`. Muda pedido para `entregue`, grava `deliveredAt` e envia e-mail. | RN213–RN218, RN223, RN224 |

### 2.7. Comissões

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC24** | Consultar e dar baixa em comissões | Operador | **Vendedor:** lista somente próprias comissões filtradas por período (`from`/`to`, padrão mês corrente, pela data de confirmação do pagamento). **Admin:** lista todas as comissões (por período, operador e status) e efetua baixa manual (`a_pagar → paga`, gravando `paidAt`). Estornos anteriores ou posteriores ao acerto não reduzem nem estornam comissões. | RN225–RN235, RN236–RN240, RN288 |

### 2.8. Faturamento Fiscal (SIFEN)

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC25** | Emitir fatura automática ou manual | Sistema / Administrador | **Automática:** ao pagar pedido Pix/Cartão contendo apenas itens públicos, expande bundles em componentes, rateia descontos proporcionalmente em centavos (Maior Resto), envia em BRL + câmbio BRL→PYG ao SIFEN, gera o **KuDE PDF próprio** (`RN264`) e o envia ao e-mail do pedido se informado. **Manual (Admin):** permitida para qualquer pedido pago (mesmo balcão ou com item interno) sem fatura ativa. Recusa se pedido não pago. | RN107, RN108, RN111, RN241–RN249, RN252, RN257–RN260, RN263, RN264 |
| **UC26** | Listar, consultar, corrigir, cancelar e baixar PDF de fatura | Administrador | Lista faturas com número, data, cliente, CPF, telefone, valor e status fiscal (filtros por `orderId`, `orderNumber`, `customerName`, `cpf`, `status`, `from`, `to`); gera o **KuDE PDF próprio**; consulta link e-Kuatia; edita dados fiscais de fatura `rejeitada` e reenvia; cancela fatura manualmente no SIFEN informando motivo. | RN250, RN251, RN253–RN256, RN261–RN263, RN264, RN265 |

### 2.9. Avaliações e Contato

| ID | Caso de Uso | Ator | Fluxo Principal e Invariantes | RNs |
| --- | --- | --- | --- | --- |
| **UC27** | Avaliar produto e moderar avaliações | Cliente / Administrador | Qualquer cliente autenticado envia avaliação única por produto (`rating` 1..5 + comentário opcional), criada como `pending`, podendo editá-la somente enquanto estiver `pending`. Somente admin aprova (torna pública), rejeita ou exclui. | RN266–RN269, RN275, RN276, RN277 |
| **UC28** | Enviar e consultar mensagens de contato | Visitante / Administrador | Visitante envia nome, e-mail, telefone e mensagem pela página inicial; sistema persiste e encaminha ao e-mail da loja. Somente admin consulta mensagens no painel. | RN270–RN274 |

---

## 3. Máquinas de Estado

Conforme `RN180` e `RN181`, o sistema mantém **três máquinas de estado independentes** por pedido (Atendimento, Pagamento e Fiscal), além das máquinas auxiliares de Fila de Impressão e Comissão.

### 3.1. Estado de Atendimento do Pedido (`OrderStatus`)

```mermaid
stateDiagram-v2
    [*] --> em_aberto: Criar pedido (UC13 / UC14)

    em_aberto --> pago: Pagamento confirmado (PyxPay / Balcão)
    em_aberto --> cancelado: Vencimento (10m/30m), recusa PyxPay ou cancel. manual balcão

    cancelado --> pago: Pagamento tardio confirmado (PyxPay)

    pago --> impresso: 1ª confirmação do robô de impressão

    impresso --> entregue: QR Code lido por admin (se pagamento != estornado)
    impresso --> nao_retirado: 10 dias corridos após impressão

    nao_retirado --> entregue: QR Code lido por admin (se pagamento != estornado)

    entregue --> [*]
```

#### Regras de transição e bloqueios (para TDD)
- `cancelado → pago` dispara todos os efeitos de pagamento **uma única vez** (controlado por flag `stockDeductedAt` / `paidAt` — RN194–RN199`).
- Estorno confirmado em `pago`, `impresso`, `nao_retirado` ou `entregue` **não muda** `OrderStatus` (`RN201`, `RN205`); apenas remove da fila de impressão se `OrderStatus === 'pago'` (`RN206`) e bloqueia leitura de QR Code (`RN224`).
- Transições proibidas retornam `409 Conflict` / `422 Unprocessable Entity` (ex.: `em_aberto → entregue`, `pago → entregue`, `entregue → cancelado`, `impresso → entregue` com `paymentStatus === 'estornado'`).

---

### 3.2. Estado Financeiro do Pagamento (`PaymentStatus`)

```mermaid
stateDiagram-v2
    [*] --> aguardando: Cobrança criada / Balcão em aberto

    aguardando --> em_processo: Código grupo EM_PROCESSO
    aguardando --> pago: Código grupo PAGO ou confirmação balcão
    aguardando --> cancelado: Vencimento, cancel. manual ou códigos 4/10/20/14

    em_processo --> pago: Código grupo PAGO
    em_processo --> cancelado: Códigos 4/10/20/14

    cancelado --> pago: Código grupo PAGO (confirmação tardia)

    pago --> aguardando_estorno: Código 9 AGUARDANDO_ESTORNO
    pago --> estornado: Códigos 8 ESTORNADO / 11 DEVOLVIDO

    aguardando_estorno --> estornado: Códigos 8 ESTORNADO / 11 DEVOLVIDO

    estornado --> [*]
```

#### Tabela de mapeamento do Adaptador PyxPay (`RN184`–`RN190`, `RN204`)

| Grupo | Códigos PyxPay | Efeito no `PaymentStatus` | Efeito no Pedido / Estoque |
| --- | --- | --- | --- |
| `PAGO` | `2` PAGO, `6` AUTORIZADO, `16` TRANSFERIDO, `18` FINALIZADO, `19` CONFIRMADO | `→ pago` | Se 1ª vez: `OrderStatus → pago`, baixa estoque, fila impressão, cupom, comissão, SIFEN |
| `CANCELADO` (recusa/cancelamento) | `4` CANCELADO, `10` RECUSADO, `14` SUSPENSO, `20` REJEITADO | `→ cancelado` (salva motivo) | Se `em_aberto`: `OrderStatus → cancelado`; preserva se já `entregue` |
| `CANCELADO` (estorno pendente) | `9` AGUARDANDO_ESTORNO | `→ aguardando_estorno` (salva motivo) | Não repõe estoque ainda (`RN73`) |
| `CANCELADO` (estorno confirmado) | `8` ESTORNADO, `11` DEVOLVIDO | `→ estornado` (salva motivo) | Repõe estoque 1x (`RN70–63`), remove fila se `pago` (`RN206`), mantém `OrderStatus` (`RN205`) |
| `EM_PROCESSO` | `5` EM_PROCESSO, `7` AGUARDANDO_PAGAMENTO, `12` ANALISE, `13` REVISAO_PAGAMENTO, `15` EM_DISPUTA, `17` NAO_PAGO | `→ em_processo` | Não confirma pagamento nem libera impressão (`RN189–157`) |
| *Não mapeado* | Qualquer outro código | *Nenhuma alteração* | Loga evento e ignora (`RN204`) |

---

### 3.3. Estado Fiscal da Fatura (`InvoiceStatus`)

```mermaid
stateDiagram-v2
    [*] --> nao_elegivel: Pedido pago balcão ou com item interno
    [*] --> pendente: Pedido pago Pix/Cartão só com itens públicos

    nao_elegivel --> pendente: Emissão manual pelo admin (RN259)

    pendente --> emitida: SIFEN retorna CDC aprovado/emitido
    pendente --> rejeitada: Erro ou rejeição do SIFEN

    rejeitada --> pendente: Admin corrige dados e reenvia (RN261)
    emitida --> cancelada: Admin cancela manualmente no SIFEN (RN254 / RN262)

    cancelada --> pendente: Admin solicita nova emissão manual (RN252)
```

---

### 3.4. Estado da Fila de Impressão (`PrintJobStatus`) e Comissão (`CommissionStatus`)

```mermaid
stateDiagram-v2
    state "Fila de Impressão" as PrintQueue {
        [*] --> aguardando: Pedido pago ou reimpressão solicitada
        aguardando --> impresso: Robô confirma impressão
        aguardando --> removido_por_estorno: Pagamento estornado antes de imprimir
    }

    state "Comissão" as Commission {
        [*] --> a_pagar: Venda assistida paga (RN226 / RN229)
        a_pagar --> paga: Baixa manual pelo admin (RN232 / RN238)
    }
```

---

## 4. Contratos de API (REST / JSON + Tipos TypeScript)

### 4.1. Tipos Compartilhados (Domain DTOs em TypeScript)

```ts
export type OperatorRole = 'admin' | 'seller';
export type AccountStatus = 'active' | 'inactive';

export type TaxCategory = 'IVA_10' | 'IVA_5' | 'ISENTO';
export type ProductVisibility = 'public' | 'internal';
export type ProductType = 'simple' | 'bundle';

export type SalesChannel = 'marketplace' | 'panel';
export type PaymentMethod = 'pix' | 'card' | 'counter';
export type PickupType = 'buyer' | 'third_party';

export type OrderStatus =
  | 'em_aberto'
  | 'pago'
  | 'impresso'
  | 'cancelado'
  | 'entregue'
  | 'nao_retirado';

export type PaymentStatus =
  | 'aguardando'
  | 'em_processo'
  | 'pago'
  | 'cancelado'
  | 'aguardando_estorno'
  | 'estornado';

export type InvoiceStatus =
  | 'nao_elegivel'
  | 'pendente'
  | 'emitida'
  | 'rejeitada'
  | 'cancelada';

export type CommissionStatus = 'a_pagar' | 'paga';
export type ReviewStatus = 'pending' | 'approved' | 'rejected';

export interface MoneyBreakdownDTO {
  subtotalCents: number;
  automaticDiscountCents: number;
  couponDiscountCents: number;
  manualDiscountCents: number;
  totalCents: number; // sempre >= 1 (RN178)
}
```

---

### 4.2. Autenticação e Equipe

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `POST /api/v1/auth/customers/register` | Pública | `{ name, email, password }` | `201 { customerId, emailConfirmed: false }` | RN15, RN16, RN22, RN23 |
| `POST /api/v1/auth/customers/confirm-email` | Pública | `{ token }` | `200 { confirmed: true }` | RN16 |
| `POST /api/v1/auth/customers/login` | Pública | `{ email, password }` | `200 { accessToken, customer }` (`403` se e-mail não confirmado) | RN17, RN24 |
| `POST /api/v1/auth/customers/password-reset/request` | Pública | `{ email }` | `204` | RN18 |
| `POST /api/v1/auth/customers/password-reset/confirm` | Pública | `{ token, newPassword }` | `204` | RN18, RN23 |
| `POST /api/v1/auth/panel/login` | Pública | `{ email, password }` | `200 { accessToken, operator }` (atualiza `lastLoginAt`; `403` se inativo) | RN01–RN05 |
| `GET /api/v1/admin/operators` | Admin | `?status=active\|inactive` | `200 { items: OperatorDTO[] }` | RN06 |
| `POST /api/v1/admin/operators` | Admin | `{ fullName, email, password, role, commissionPercent, status }` | `201 OperatorDTO` | RN06–RN14, RN19 |
| `PATCH /api/v1/admin/operators/:id` | Admin | `{ fullName?, role?, commissionPercent?, status? }` | `200 OperatorDTO` (`422` se último admin ativo) | RN20, RN21 |

---

### 4.3. Categorias, Produtos e Bundles

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `GET /api/v1/categories` | Pública | — | `200 { items: CategoryDTO[] }` | RN41 |
| `GET /api/v1/admin/categories` | Admin | — | `200 { items: CategoryDTO[] }` | RN278 |
| `POST /api/v1/admin/categories` | Admin | `{ name, kind? }` | `201 CategoryDTO` (`409` se nome duplicado) | RN279, RN287 |
| `PATCH /api/v1/admin/categories/:id` | Admin | `{ name?, kind? }` | `200 CategoryDTO` | RN280, RN287 |
| `DELETE /api/v1/admin/categories/:id` | Admin | — | `204` (remove vínculos sem excluir produtos) | RN281–RN286 |
| `GET /api/v1/catalog/products` | Pública | `?q=&categoryId=&sort=price_asc\|price_desc\|best_sellers\|rating` | `200 { items: CatalogProductDTO[] }` (só `active + public`; inclui `previousPriceCents` e `promoPriceCents` quando em promoção) | RN42, RN51–RN55, RN165, RN80 |
| `GET /api/v1/panel/products` | Vendedor | `?name=` | `200 { items: Array<{ id, name, priceCents, availableStock }> }` (todos `active`) | RN43–RN45, RN63, RN80 |
| `GET /api/v1/admin/products` | Admin | `?name=&sku=&status=` | `200 { items: AdminProductDTO[] }` (todos campos + inativos) | RN46–RN49, RN63, RN80 |
| `POST /api/v1/admin/products` | Admin | `{ name, priceCents, taxCategory, stock, sku?, imageUrl?, status?, visibility?, categoryIds? }` | `201 AdminProductDTO` | RN26, RN29–RN41, RN56, RN57 |
| `POST /api/v1/admin/bundles` | Admin | `{ name, priceCents, taxCategory, components: [{ productId, quantity }], sku?, imageUrl?, status?, visibility?, categoryIds? }` | `201 AdminProductDTO` (`422` se informar `stock` manual ou componente bundle) | RN58–RN62, RN74, RN75 |
| `PATCH /api/v1/admin/products/:id` | Admin | Campos cadastrais (inclui reativar `status: 'active'` e atualizar `components` em bundles; recusa `stock` em bundle) | `200 AdminProductDTO` | RN27, RN50, RN62 |
| `DELETE /api/v1/admin/products/:id` | Admin | — | `204` (`409` se for componente de bundle) | RN28, RN76 |

---

### 4.4. Promoções, Cupons e Simulação de Carrinho

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `GET/POST/PATCH/DELETE /api/v1/admin/promotions` | Admin | CRUD de promoções programadas, ofertas condicionadas e descontos por múltiplos | `200` / `201` / `204` | RN145, RN161–RN165, RN177 |
| `GET /api/v1/admin/coupons` | Admin | — | `200 { items: CouponDTO[] }` | RN147 |
| `POST /api/v1/admin/coupons` | Admin | `{ code?, generateRandomCode?, fixedDiscountCents, maxUses?, startsAt?, endsAt?, conditions? }` | `201 CouponDTO` | RN146, RN150–RN154, RN179 |
| `PATCH /api/v1/admin/coupons/:id` | Admin | Campos editáveis do cupom | `200 CouponDTO` | RN148 |
| `DELETE /api/v1/admin/coupons/:id` | Admin | — | `204` | RN149 |
| `POST /api/v1/checkout/preview` | Cliente ou Operador | `{ channel, items: [{ productId, quantity }], couponCode?, manualDiscountCents? }` | `200 { items: PricedItemDTO[], breakdown: MoneyBreakdownDTO }` (`403` se vendedor enviar `manualDiscountCents`; `422` se cupom + desconto manual ou `totalCents < 1`) | RN155–RN170, RN174–RN179 |

---

### 4.5. Clientes e Bloqueio de CPF

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `GET /api/v1/admin/customers` | Admin | `?q=&cpf=&blocked=` | `200 { items: CustomerAdminDTO[] }` | RN82 |
| `POST /api/v1/admin/customers/blocked-cpfs` | Admin | `{ cpf, reason? }` | `201 { cpf, blockedAt }` | RN83 |
| `DELETE /api/v1/admin/customers/blocked-cpfs/:cpf` | Admin | — | `204` | RN112 |

---

### 4.6. Pedidos (Marketplace e Painel)

#### Criar pedido no Marketplace — `POST /api/v1/orders` *(Auth: Cliente)*
**Request:**
```json
{
  "items": [{ "productId": "prod_1", "quantity": 3 }],
  "buyer": { "name": "Maria Souza", "cpf": "12345678901", "phone": "5511999999999" },
  "pickup": {
    "type": "third_party",
    "name": "João Souza",
    "cpf": "98765432100"
  },
  "paymentMethod": "pix",
  "couponCode": "BEMVINDO10"
}
```
**Response `201 Created`:**
```json
{
  "id": "ord_1042",
  "orderNumber": "001042",
  "status": "em_aberto",
  "paymentStatus": "aguardando",
  "invoiceStatus": "nao_elegivel",
  "breakdown": {
    "subtotalCents": 161700,
    "automaticDiscountCents": 0,
    "couponDiscountCents": 1000,
    "manualDiscountCents": 0,
    "totalCents": 160700
  },
  "payment": {
    "method": "pix",
    "expiresAt": "2026-12-09T11:20:00-03:00",
    "pixQrCode": "data:image/png;base64,...",
    "pixCopyPaste": "00020126..."
  }
}
```
*(Para `paymentMethod: "card"`, retorna `payment.checkoutUrl` e `expiresAt` de +30 min).*

#### Criar pedido no Painel — `POST /api/v1/panel/orders` *(Auth: Operador)*
**Request:**
```json
{
  "items": [{ "productId": "prod_bundle_2tg", "quantity": 3 }],
  "buyer": {
    "fullName": "Maria Souza",
    "cpf": "12345678901",
    "whatsapp": "5511999999999",
    "email": null
  },
  "pickup": {
    "type": "third_party",
    "fullName": "João Souza",
    "cpf": null
  },
  "paymentMethod": "pix",
  "couponCode": null,
  "manualDiscountCents": 0
}
```
**Response `201 Created`:** mesmo corpo do pedido + `shareableMessage: string` formatada conforme `RN127`–`RN137`.
- `paymentMethod: "counter"` ou `manualDiscountCents > 0` exige perfil `admin` (`403` para vendedor).

#### Demais endpoints de Pedidos

| Método e Rota | Auth | Ação / Regras | RNs |
| --- | --- | --- | --- |
| `GET /api/v1/orders` | Cliente | Lista apenas pedidos do cliente autenticado (com snapshots). | RN109, RN115 |
| `GET /api/v1/orders/:id` | Cliente | Detalhe do próprio pedido (`404`/`403` para pedidos de terceiros). | RN109, RN115 |
| `GET /api/v1/panel/orders` | Operador | Vendedor vê só os próprios pedidos; Admin vê todos. Filtros: `status`, `paymentStatus`, `channel`, `from`, `to`. | RN109, RN113, RN114 |
| `GET /api/v1/panel/orders/:id` | Operador | Detalhe completo com snapshot dos itens/componentes (`403` se vendedor acessar pedido de outro). | RN109, RN113, RN114 |
| `POST /api/v1/admin/orders/:id/confirm-counter-payment` | Admin | Confirma manualmente venda balcão `em_aberto` → `pago` (dispara baixa de estoque, fila impressão e comissão). | RN64, RN140, RN207, RN144 |
| `POST /api/v1/admin/orders/:id/cancel` | Admin | Cancela manualmente pedido balcão `em_aberto` → `cancelado`. | RN143 |
| `POST /api/v1/admin/orders/:id/reprint` | Admin | Recoloca pedido na fila do robô com `isReprint = true`. | RN110, RN221 |

---

### 4.7. Pagamentos, Webhooks PyxPay e Transações

| Método e Rota | Auth | Request / Response | RNs |
| --- | --- | --- | --- |
| `POST /api/v1/webhooks/pyxpay` | Allowlist de IP PyxPay (`177.93.128.*`, `177.93.129.*`) | Recebe o payload bruto da PyxPay (ex.: `{ metaData: "order_id=123", statusAtual: 19, ... }`), extrai `order_id` de `metaData` e delega ao **Adaptador PyxPay** a tradução para o evento normalizado de domínio. Processamento 100% idempotente. Retorna `200 { processed: true }`. | RN64–RN73, RN184–RN201, RN204–RN206 |
| `GET /api/v1/admin/transactions` | Admin | Query: `?status=&method=&from=&to=`. Retorna `{ items: Array<{ paymentId, orderId, status, amountCents, method, createdAt }> }`. | RN202, RN203 |

**Evento normalizado entregue pelo Adaptador PyxPay ao domínio (para TDD):**
```ts
export interface PyxPayNormalizedEvent {
  orderId: string;        // extraído de metaData ("order_id=...")
  statusCode: number;     // extraído de statusAtual (fallback: status)
  group: 'PAGO' | 'CANCELADO' | 'EM_PROCESSO' | 'DESCONHECIDO';
  reason?: string;        // motivo específico em ocorrências do grupo CANCELADO (RN187)
  rawPayload: unknown;    // payload bruto preservado para auditoria/log
}
```

---

### 4.8. Fila de Impressão e Retirada via QR Code

| Método e Rota | Auth | Request / Response | RNs |
| --- | --- | --- | --- |
| `GET /api/v1/print-queue` | `X-Printer-Token` | Retorna `{ jobs: Array<{ jobId, orderId, orderNumber, isReprint, leaseExpiresAt }> }` com pedidos elegíveis (exclui pagos já estornados) e aplica trava temporária (*lease* de 60s) para evitar duplicidade. | RN207, RN206, RN221 |
| `GET /api/v1/print-queue/:jobId/receipt` | `X-Printer-Token` | Retorna payload estruturado em JSON das 2 vias para o agente converter em ESC/POS: **Via Cliente** (sem nome da farmácia, sem CPF, sem QR Code) e **Via Farmácia** (com nome da farmácia, CPF, QR Code e assinatura), com bundles expandidos nos componentes multiplicados e marca `REIMPRESSÃO` se `isReprint = true`. | RN110, RN208, RN209, RN219–RN221 |
| `POST /api/v1/print-queue/:jobId/confirm` | `X-Printer-Token` | Marca job impresso; se 1ª impressão do pedido, muda `pago → impresso` e grava `printedAt` (+ prazo 10 dias e e-mail). Idempotente em confirmações repetidas. | RN210, RN211, RN222 |
| `POST /api/v1/admin/orders/:id/deliver` | Admin | Confirma entrega após leitura do QR Code. Aceita apenas `impresso` ou `nao_retirado` com `paymentStatus !== 'estornado'`. Retorna `200 { orderId, status: 'entregue', deliveredAt }`. | RN213, RN214, RN223, RN224 |

#### Protocolo do Agente Local (Elgin i9 via USB / Virtual COM + ESC/POS)
1. **Conexão física:** Elgin i9 ligada via **USB** em modo **Serial Virtual (porta COM, ex.: `COM3`)** no Windows (usando o driver Virtual COM da Elgin + biblioteca `serialport` em Node.js/TypeScript). Isso evita o spooler gráfico do Windows e habilita comunicação **bidirecional**.
2. **Polling:** o agente consulta `GET /api/v1/print-queue` a cada 3–5s.
3. **Pré-checagem (`DLE EOT`):** antes de enviar os bytes ESC/POS, envia `0x10 0x04 0x01` (online), `0x10 0x04 0x02` (tampa/erro) e `0x10 0x04 0x04` (sensor de papel). Se offline, tampa aberta ou sem papel, **aborta o envio e não chama `/confirm`** (o *lease* expira e o job volta à fila).
4. **Impressão ESC/POS:** envia Via do Cliente + corte (`GS V`) + Via da Farmácia com QR Code nativo (`GS ( k`) + corte.
5. **Pós-checagem + Confirmação:** após o envio, valida novamente `DLE EOT 1, 2, 4`; estando OK, chama `POST /api/v1/print-queue/:jobId/confirm`.

---

### 4.9. Comissões

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `GET /api/v1/panel/commissions` | Operador | `?from=YYYY-MM-DD&to=YYYY-MM-DD&operatorId=&status=` (intervalo inclusivo no fuso `America/Asuncion`, padrão: 1º dia do mês corrente até hoje; para vendedor, ignora `operatorId` e filtra sempre pelo próprio ID; filtra pela data de `paymentConfirmedAt`) | `200 { summary: { totalSalesCents, totalCommissionCents, pendingCents, paidCents }, items: CommissionDTO[] }` | RN225–RN230, RN233–RN235, RN236, RN237, RN239, RN240 |
| `POST /api/v1/admin/commissions/pay` | Admin | `{ commissionIds: string[] }` | `200 { paidCount, paidAt }` | RN231, RN232, RN238 |

---

### 4.10. Faturamento Fiscal (SIFEN)

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `GET /api/v1/admin/invoices` | Admin | `?orderId=&orderNumber=&customerName=&cpf=&status=&from=&to=` *(busca parcial case-insensitive em `customerName`)* | `200 { items: Array<{ id, invoiceNumber, orderId, orderNumber, orderDate, customerName, customerCpf, customerPhone, totalCents, status, cdc, ekuatiaUrl }> }` | RN250, RN255, RN256, RN263 |
| `POST /api/v1/admin/orders/:id/invoice/emit` | Admin | `{}` (emissão manual para qualquer pedido pago sem fatura ativa; `422` se não pago ou já emitida) | `201 InvoiceDTO` | RN246, RN252, RN257–RN260 |
| `PUT /api/v1/admin/invoices/:id/correct` | Admin | `{ customerName?, customerCpf?, customerEmail?, customerPhone?, customerAddress? }` (somente se `status === 'rejeitada'`; reenvia ao SIFEN) | `200 InvoiceDTO` | RN253, RN261 |
| `POST /api/v1/admin/invoices/:id/cancel` | Admin | `{ reason }` (envia evento de cancelamento ao SIFEN) | `200 InvoiceDTO` | RN254, RN262 |
| `GET /api/v1/admin/invoices/:id/pdf` | Admin | — | `200 application/pdf` — **KuDE PDF próprio** gerado pelo sistema (mesmo PDF anexado no e-mail da `RN248`), não o PDF bruto do e-Kuatia. | RN251, RN264, RN265 |

#### Estrutura do KuDE PDF Próprio (`RN264`–`RN265`)
Gerado a partir do snapshot fiscal da fatura emitida + configuração do emissor:
- **Cabeçalho (3 colunas):** Logo da farmácia \| *KuDE de Factura electrónica*, Razão Social, Endereço, Cidade, Telefone, Atividade Econômica \| RUC, Timbrado N°, Início de Vigência, *FACTURA ELECTRÓNICA* e N° (`001-001-XXXXXXX`).
- **Operação e Receptor (2 colunas):** Data/hora de emissão, Tipo de transação (*Venta de mercadería*), Moeda (*Brazilian Real*), Tipo de câmbio, Condição de venda (*Contado*) \| Documento/CPF, Nome/Razão Social, Endereço.
- **Tabela de Itens:** `Cód`, `Descripción`, `Cant`, `P. Unit.`, `Desc.`, `Exentas`, `5%`, `10%` + linha de `SUBTOTAL` por alíquota.
- **Totais e IVA:** `TOTAL DE LA OPERACIÓN`, `TOTAL EN BRL`, `LIQUIDACIÓN IVA` (`5%`, `10%`, `TOTAL IVA`).
- **Rodapé:** `COMENTARIO: Pedido #<numero>` + QR Code de consulta no e-Kuatia e CDC (44 dígitos).

---

### 4.11. Avaliações e Contato

| Método e Rota | Auth | Request / Query | Response Principal | RNs |
| --- | --- | --- | --- | --- |
| `GET /api/v1/products/:id/reviews` | Pública | — | `200 { averageRating, totalApproved, items: PublicReviewDTO[] }` | RN55, RN269 |
| `POST /api/v1/products/:id/reviews` | Cliente | `{ rating: 1\|2\|3\|4\|5, comment? }` | `201 ReviewDTO` (`409` se já avaliou o produto) | RN266–RN268, RN275 |
| `PATCH /api/v1/reviews/:id` | Cliente | `{ rating?: 1\|2\|3\|4\|5, comment? }` *(somente o autor, enquanto `status === 'pending'`; `403` se de outro cliente; `409` se já aprovada ou rejeitada)* | `200 ReviewDTO` | RN267, RN268, RN277 |
| `GET /api/v1/admin/reviews` | Admin | `?status=pending\|approved\|rejected` | `200 { items: AdminReviewDTO[] }` | RN269, RN276 |
| `PATCH /api/v1/admin/reviews/:id` | Admin | `{ status: 'approved' \| 'rejected' }` | `200 AdminReviewDTO` | RN269, RN276 |
| `DELETE /api/v1/admin/reviews/:id` | Admin | — | `204` | RN276 |
| `POST /api/v1/contact` | Pública | `{ name, email, phone, message }` | `201 { id }` (persiste e envia ao e-mail da loja) | RN270–RN273 |
| `GET /api/v1/admin/contact-messages` | Admin | `?from=&to=` | `200 { items: ContactMessageDTO[] }` | RN274 |

---

## 5. Checklist de Testes Críticos para Iniciar o TDD

1. **Estoque & Bundles:**
   - Carrinho com `1 TG 10mg` + `1 bundle (2 TG 10mg)` com estoque `2` → deve **bloquear** criação (`RN77`).
   - Dois pagamentos simultâneos da última unidade → saldo vai para `-1`, consulta exibe disponibilidade `0`, estorno de 1 deles devolve para `0` (RN79–RN81`).
   - Tentativa de excluir produto vinculado a bundle → `409 Conflict` (`RN76`).
2. **Descontos & Cupons:**
   - Carrinho misto (item em promoção + item normal) com cupom fixo → desconto só sobre item normal (`RN175`).
   - Desconto manual + promoção/oferta condicionada → permitido para admin (`RN168`); desconto manual + cupom → recusado (`RN169`).
   - Total final `<= 0` → recusado (`RN178`).
   - Dois pedidos simultâneos usando último uso de cupom → ambos mantêm desconto ao pagar e contador registra `2` (RN171–RN173`).
3. **Webhooks & Idempotência:**
   - Receber código `2 PAGO` e depois `18 FINALIZADO` para o mesmo pedido → apenas **1** baixa de estoque, **1** job de impressão, **1** comissão, **1** contagem de cupom e **1** emissão fiscal (RN195–RN199`).
   - Receber `8 ESTORNADO` em pedido `pago` ainda na fila → repõe estoque 1x, remove da fila, mantém `OrderStatus = pago`, mantém comissão `a_pagar`, não cancela SIFEN (RN70–RN72`, `RN233`, `RN205`, `RN206`, `RN262`).
   - Ler QR Code de pedido `impresso` com `paymentStatus = estornado` → recusado (`RN224`).
4. **Rateio SIFEN (centavos):**
   - Bundle `1 TG 15mg (isento)` + `1 Retinal Shot (5%)` vendido com desconto de cupom → soma dos componentes na fatura igual ao `totalCents` pago, sem perda de centavo (`RN246`, `RN258`).
