# Documentação de Campos e Fluxo SIFEN

Referência técnica de como o faturamento eletrônico (SIFEN — Paraguai) funciona na aplicação atual, detalhando os payloads, campos, cálculos de IVA, moeda/câmbio e operações suportadas.

Baseado nos arquivos:

- `vendas/includes/sifen_helper.php`
- `sifen-api/index.php`
- `sifen-api/src/InvoiceService.php`
- `sifen-api/src/ExchangeRate.php`

---

## 1. Visão Geral da Arquitetura

A emissão fiscal opera em **2 camadas**:

```text
Painel / Marketplace  ──(BRL)──▶  sifen-api  ──(SIFEN v150)──▶  Billpy / LaPlata  ──▶  SIFEN (SET Paraguai)
```

1. **Painel / Marketplace** envia os dados do pedido e dos itens em **BRL** para `POST /v1/invoices` na `sifen-api`.
2. **`sifen-api`** busca a cotação `BRL → PYG`, gera o número sequencial do documento, calcula bases/IVAs por item e envia o lote no padrão **SIFEN v150** para a API intermediária da Billpy (`https://billpy.lpsoft.com.py/api` em produção ou `https://apidigital.laplata.com.py/BillpyTest/api` em homologação).
3. **SIFEN** valida o documento e devolve o **CDC** (Código de Controle de 44 dígitos), número formatado do documento, link do QR Code (e-Kuatia) e estado.

---

## 2. Entrada da `sifen-api` (`POST /v1/invoices`)

Headers exigidos:

- `Authorization: Bearer <api_key_do_tenant>` (ou `X-API-Key`)
- `Content-Type: application/json`

### Campos raiz

| Campo             | Tipo             | Obrigatório | Descrição                                                                                                                 |
| ----------------- | ---------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------- |
| `idempotency_key` | `string`         | Recomendado | Chave única por tentativa de emissão (ex.: `pdv-pedido-123`). Impede duplicação de fatura se reenviada sem `force: true`. |
| `order_id`        | `string`         | Recomendado | Número/ID do pedido exibido no campo `infoEmisor` da fatura.                                                              |
| `source`          | `string`         | Não         | Origem do pedido (`pdv`, `woocommerce`, `painel`, etc.).                                                                  |
| `customer`        | `object`         | Sim         | Dados do comprador/receptor.                                                                                              |
| `items`           | `array`          | Sim         | Lista de itens vendidos (mínimo 1 item).                                                                                  |
| `total_brl`       | `number`         | Sim         | Total líquido pago pelo pedido em Reais (2 casas decimais).                                                               |
| `payment_method`  | `string`         | Não         | Método de pagamento (`pix`, `cartao`, etc.) apenas para registro.                                                         |
| `transaction_id`  | `string \| null` | Não         | ID da transação no gateway (ex.: PyxPay); quando presente, vai para `infoEmisor`.                                         |
| `force`           | `boolean`        | Não         | Se `true`, ignora a verificação de idempotência e força nova emissão mesmo já existindo CDC.                              |

### Objeto `customer`

| Campo     | Tipo     | Descrição                                                       |
| --------- | -------- | --------------------------------------------------------------- |
| `name`    | `string` | Nome do cliente (fallback: `Consumidor Final`).                 |
| `cpf`     | `string` | Apenas dígitos. Se vazio, a `sifen-api` preenche `00000000000`. |
| `email`   | `string` | E-mail do cliente (opcional, pode ser `""`).                    |
| `phone`   | `string` | Telefone (fallback: `"0"`).                                     |
| `address` | `string` | Endereço (truncado em 255 caracteres; fallback: `"N/A"`).       |

### Itens de `items[]`

| Campo            | Tipo     | Descrição                                                                          |
| ---------------- | -------- | ---------------------------------------------------------------------------------- |
| `product_id`     | `string` | Código/ID do produto.                                                              |
| `description`    | `string` | Nome/descrição impressa na fatura.                                                 |
| `quantity`       | `number` | Quantidade vendida.                                                                |
| `unit_price_brl` | `number` | Preço unitário em BRL (já considerando eventuais descontos rateados).              |
| `total_brl`      | `number` | Total do item em BRL (`unit_price_brl * quantity`, 2 casas).                       |
| `tax_class`      | `string` | Alíquota de IVA: `standard` (10%), `iva-5` (5%), `exento` ou `zero-rate` (isento). |

---

## 3. Payload Oficial Enviado ao SIFEN (`POST /Sifen/EnviarLote`)

Headers enviados pela `sifen-api` para a Billpy:

- `Authorization: ApiKey <sifen_api_key>`
- `X-Tenant: <sifen_tenant>`
- `Content-Type: application/json`

### 3.1. Raiz do documento (`lote[0]`)

| Campo        | Valor / Tipo | Significado                                                             |
| ------------ | ------------ | ----------------------------------------------------------------------- |
| `version`    | `150`        | Versão do formato técnico SIFEN.                                        |
| `infoEmisor` | `string`     | Informação complementar do emissor (ex.: `Pedido #123 \| PIX ID: abc`). |

### 3.2. `timbrado` (Identificação Fiscal e Numeração)

| Campo             | Exemplo        | Significado                                                  |
| ----------------- | -------------- | ------------------------------------------------------------ |
| `tipoDE`          | `1`            | Tipo de Documento Eletrônico: **`1` = Factura Electrónica**. |
| `timbradoNumero`  | `"12345678"`   | Número do timbrado fiscal autorizado pela SET (Paraguai).    |
| `establecimiento` | `"001"`        | Código do estabelecimento/filial (3 dígitos).                |
| `puntoExpedicion` | `"001"`        | Código do ponto de expedição/caixa (3 dígitos).              |
| `numeroDocumento` | `123`          | Número sequencial da fatura (incrementado por tenant).       |
| `serie`           | `"AA"`         | Série do documento (maiúsculas).                             |
| `fechaInicio`     | `"2025-01-01"` | Data de início de vigência do timbrado.                      |

### 3.3. `camposGenerales` (Dados Gerais da Operação)

| Campo          | Valor / Tipo          | Significado                                            |
| -------------- | --------------------- | ------------------------------------------------------ |
| `tipoEmision`  | `1`                   | **`1` = Emissão Normal** (online).                     |
| `fechaEmision` | `YYYY-MM-DDTHH:mm:ss` | Data e hora da emissão no fuso **`America/Asuncion`**. |

#### `camposGenerales.operacionComercial` (Moeda e Câmbio)

| Campo             | Valor / Tipo       | Significado                                                                                                    |
| ----------------- | ------------------ | -------------------------------------------------------------------------------------------------------------- |
| `tipoTransaccion` | `1`                | **`1` = Venda de mercadoria**.                                                                                 |
| `tipoImpuesto`    | `1`                | **`1` = IVA**.                                                                                                 |
| `codMoneda`       | `"BRL"`            | Código ISO da moeda da fatura (**Real Brasileiro**).                                                           |
| `descMoneda`      | `"Brazilian Real"` | Descrição textual da moeda.                                                                                    |
| `condicionCambio` | `1`                | **`1` = Global** — a mesma taxa de câmbio vale para todo o documento (não por item).                           |
| `tipoCambio`      | `number` (4 casas) | Taxa de conversão **`1 BRL → PYG`** (ex.: `1238.5000`). Obrigatório no SIFEN sempre que `codMoneda !== "PYG"`. |

#### `camposGenerales.receptor` (Dados do Comprador)

| Campo                  | Valor / Tipo | Significado                                                                                   |
| ---------------------- | ------------ | --------------------------------------------------------------------------------------------- |
| `contribuyente`        | `false`      | Indica se o comprador é contribuinte de RUC no Paraguai (`false` para consumidor brasileiro). |
| `tipoOperacion`        | `4`          | **`4` = B2C** (venda a consumidor final).                                                     |
| `codPais`              | `"BRA"`      | Código ISO-3 do país do comprador (**Brasil**).                                               |
| `descPais`             | `"Brasil"`   | Nome do país do comprador.                                                                    |
| `tipoDocumento`        | `3`          | **`3` = Documento de identidade estrangeiro** (CPF).                                          |
| `numeroDocumento`      | `string`     | CPF (apenas dígitos; fallback `00000000000`).                                                 |
| `nombreRazonSocial`    | `string`     | Nome completo do cliente.                                                                     |
| `direccion`            | `string`     | Endereço (até 255 caracteres; fallback `"N/A"`).                                              |
| `telefono` / `celular` | `string`     | Telefone do cliente (fallback `"0"`).                                                         |
| `email`                | `string`     | E-mail do cliente (pode ser vazio `""`).                                                      |

### 3.4. `camposDE` (Corpo da Fatura)

#### `camposDE.factura`

| Campo                | Valor | Significado                                                                             |
| -------------------- | ----- | --------------------------------------------------------------------------------------- |
| `indicadorPresencia` | `3`   | Indicador de presença do comprador na operação (configurado como `3` no sistema atual). |

#### `camposDE.condicionOperacion` (Condição de Pagamento)

| Campo                         | Valor / Tipo       | Significado                                                                         |
| ----------------------------- | ------------------ | ----------------------------------------------------------------------------------- |
| `contado`                     | `true`             | Venda **à vista** (não parcelada/crédito).                                          |
| `contadoEntrega[].tipoPago`   | `1`                | Forma de pagamento na tabela SIFEN (`1` = Efectivo; no sistema atual vai fixo `1`). |
| `contadoEntrega[].monto`      | `number`           | Valor pago em BRL (`totalBRL`).                                                     |
| `contadoEntrega[].codMoneda`  | `"BRL"`            | Moeda do pagamento.                                                                 |
| `contadoEntrega[].descMoneda` | `"Brazilian Real"` | Descrição da moeda do pagamento.                                                    |
| `contadoEntrega[].tipoCambio` | `number` (4 casas) | Mesma cotação BRL → PYG do cabeçalho.                                               |

#### `camposDE.items[]` (Itens da Fatura)

| Campo                                         | Valor / Tipo       | Significado                                                                   |
| --------------------------------------------- | ------------------ | ----------------------------------------------------------------------------- |
| `codigo`                                      | `string`           | Código/ID do produto.                                                         |
| `descripcion`                                 | `string`           | Descrição do produto.                                                         |
| `codUnidadMedida`                             | `77`               | Código SIFEN para **Unidade**.                                                |
| `descUnidadMedida`                            | `"UNI"`            | Sigla da unidade de medida.                                                   |
| `cantidad`                                    | `number`           | Quantidade vendida.                                                           |
| `valorItem.precioUnitario`                    | `number` (2 casas) | Preço unitário em BRL.                                                        |
| `valorItem.totalBruto`                        | `number` (2 casas) | Valor total bruto do item em BRL.                                             |
| `valorItem.descuentoItem.descuento`           | `0`                | Desconto por item (hoje vai `0` pois o desconto já é rateado antes no preço). |
| `valorItem.descuentoItem.porcentajeDescuento` | `0`                | Percentual de desconto do item.                                               |
| `valorItem.descuentoItem.totalItem`           | `number` (2 casas) | Valor líquido final do item em BRL.                                           |
| `ivaItem.afectacion`                          | `1` ou `3`         | **`1` = Gravado IVA** (5% ou 10%) \| **`3` = Exento** (isento).               |
| `ivaItem.proporcion`                          | `100` ou `0`       | Percentual da base sujeita ao IVA (`100` se tributado, `0` se isento).        |
| `ivaItem.tasa`                                | `10`, `5` ou `0`   | Alíquota de IVA aplicada ao item.                                             |
| `ivaItem.baseGravada`                         | `number` (8 casas) | Base tributável do item (valor sem o IVA embutido).                           |
| `ivaItem.baseExenta`                          | `0`                | Parcela isenta em itens de tributação mista (não usado; sempre `0`).          |
| `ivaItem.liquidacion`                         | `number` (8 casas) | Valor do IVA calculado para o item.                                           |

### 3.5. `totalDocumento` (Totalizadores da Fatura)

| Campo                | Tipo / Precisão    | Significado                                                             |
| -------------------- | ------------------ | ----------------------------------------------------------------------- |
| `totalBruto`         | `number` (2 casas) | Soma bruta em BRL.                                                      |
| `totalGeneral`       | `number` (2 casas) | Total geral da fatura em BRL.                                           |
| `totalGeneralGS`     | `integer`          | Total geral convertido em **Guaranis**: `round(totalBRL * tipoCambio)`. |
| `subtotalExenta`     | `number` (2 casas) | Soma dos itens isentos em BRL _(omitido se 0)_.                         |
| `subtotalIva5`       | `number` (2 casas) | Soma dos itens com IVA 5% em BRL _(omitido se 0)_.                      |
| `subtotalIva10`      | `number` (2 casas) | Soma dos itens com IVA 10% em BRL _(omitido se 0)_.                     |
| `totalBaseGravada5`  | `number` (8 casas) | Soma das bases gravadas de 5% _(omitido se 0)_.                         |
| `totalBaseGravada10` | `number` (8 casas) | Soma das bases gravadas de 10% _(omitido se 0)_.                        |
| `totalBaseGravada`   | `number` (8 casas) | Soma de `totalBaseGravada5 + totalBaseGravada10` _(omitido se 0)_.      |
| `totalIva5`          | `number` (8 casas) | Soma do IVA 5% _(omitido se 0)_.                                        |
| `totalIva10`         | `number` (8 casas) | Soma do IVA 10% _(omitido se 0)_.                                       |
| `totalIva`           | `number` (8 casas) | Soma de `totalIva5 + totalIva10` _(omitido se 0)_.                      |

---

## 4. Regras de Cálculo

### 4.1. IVA "por dentro" (padrão Paraguai)

O preço de venda já inclui o imposto. Para um item de valor total $T$:

- **IVA 10% (`tasa = 10`, `afectacion = 1`, `proporcion = 100`):**
  - `baseGravada = round(T / 1.1, 8)`
  - `liquidacion = round(T - baseGravada, 8)`
- **IVA 5% (`tasa = 5`, `afectacion = 1`, `proporcion = 100`):**
  - `baseGravada = round(T / 1.05, 8)`
  - `liquidacion = round(T - baseGravada, 8)`
- **Isento (`tasa = 0`, `afectacion = 3`, `proporcion = 0`):**
  - `baseGravada = 0`
  - `liquidacion = 0`
  - Soma integralmente em `subtotalExenta`.

### 4.2. Cotação `BRL → PYG`

Gerenciada em `sifen-api/src/ExchangeRate.php`:

- Fonte automática: `GET https://cotacao.santaritasalud.com/api/cotacao` (campo `valor`).
- Cache local de **4 horas** (`CACHE_TTL_SEC = 14400`), atualizável via endpoint ou definível manualmente.
- Fallback caso nunca tenha sido buscada: `1238`.
- Conversão do total: `totalGS = round(totalBRL * taxaCambio)` (inteiro, pois Guarani não usa centavos).

### 4.3. Rateio de descontos e bundles (recomendação para reescrita em TypeScript)

- Trabalhe todo o domínio financeiro em **centavos inteiros** (`number` inteiro, ex.: `R$ 539,00 = 53900`).
- Ao desdobrar bundles em itens avulsos na fatura ou ratear descontos do carrinho:
  1. Distribua proporcionalmente ao peso de cada item (`precoCatalogo * quantidade`) usando `Math.floor`.
  2. Distribua os centavos residuais (`totalCentavos - somaAlocada`, entre `0` e `N - 1` centavos) dando `+1` centavo aos itens com maior resto fracionário (_Largest Remainder Method_).
  3. Garanta sempre a invariante: `soma(itensFatura.totalCentavos) === pedido.totalPagoCentavos`.

---

## 5. Exemplo Completo de Payload Enviado ao SIFEN

```json
{
  "lote": [
    {
      "version": 150,
      "infoEmisor": "Pedido #1042 | PIX ID: PYX987654",
      "timbrado": {
        "tipoDE": 1,
        "timbradoNumero": "12345678",
        "establecimiento": "001",
        "puntoExpedicion": "001",
        "numeroDocumento": 45,
        "serie": "AA",
        "fechaInicio": "2025-01-01"
      },
      "camposGenerales": {
        "tipoEmision": 1,
        "fechaEmision": "2026-12-09T10:30:00",
        "operacionComercial": {
          "tipoTransaccion": 1,
          "tipoImpuesto": 1,
          "codMoneda": "BRL",
          "descMoneda": "Brazilian Real",
          "condicionCambio": 1,
          "tipoCambio": 1238.5
        },
        "receptor": {
          "contribuyente": false,
          "tipoOperacion": 4,
          "codPais": "BRA",
          "descPais": "Brasil",
          "tipoDocumento": 3,
          "numeroDocumento": "12345678901",
          "nombreRazonSocial": "João Silva",
          "direccion": "N/A",
          "telefono": "5511999999999",
          "celular": "5511999999999",
          "email": "joao@email.com"
        }
      },
      "camposDE": {
        "factura": {
          "indicadorPresencia": 3
        },
        "condicionOperacion": {
          "contado": true,
          "contadoEntrega": [
            {
              "tipoPago": 1,
              "monto": 600,
              "codMoneda": "BRL",
              "descMoneda": "Brazilian Real",
              "tipoCambio": 1238.5
            }
          ]
        },
        "items": [
          {
            "codigo": "101",
            "descripcion": "TG 15mg",
            "codUnidadMedida": 77,
            "descUnidadMedida": "UNI",
            "cantidad": 1,
            "valorItem": {
              "precioUnitario": 490.91,
              "totalBruto": 490.91,
              "descuentoItem": {
                "descuento": 0,
                "porcentajeDescuento": 0,
                "totalItem": 490.91
              }
            },
            "ivaItem": {
              "afectacion": 3,
              "proporcion": 0,
              "tasa": 0,
              "baseGravada": 0,
              "baseExenta": 0,
              "liquidacion": 0
            }
          },
          {
            "codigo": "202",
            "descripcion": "Vita-A Retinal Shot Booster",
            "codUnidadMedida": 77,
            "descUnidadMedida": "UNI",
            "cantidad": 1,
            "valorItem": {
              "precioUnitario": 109.09,
              "totalBruto": 109.09,
              "descuentoItem": {
                "descuento": 0,
                "porcentajeDescuento": 0,
                "totalItem": 109.09
              }
            },
            "ivaItem": {
              "afectacion": 1,
              "proporcion": 100,
              "tasa": 5,
              "baseGravada": 103.8952381,
              "baseExenta": 0,
              "liquidacion": 5.1947619
            }
          }
        ]
      },
      "totalDocumento": {
        "totalBruto": 600,
        "totalGeneral": 600,
        "totalGeneralGS": 743100,
        "subtotalExenta": 490.91,
        "subtotalIva5": 109.09,
        "totalIva5": 5.1947619,
        "totalBaseGravada5": 103.8952381,
        "totalIva": 5.1947619,
        "totalBaseGravada": 103.8952381
      }
    }
  ]
}
```

---

## 6. Retorno e Demais Operações da `sifen-api`

### Campos salvos no retorno da emissão

| Campo                                    | Descrição                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------------------- |
| `cdc`                                    | Código de Controle único do Documento Eletrônico no SIFEN (44 dígitos).                     |
| `id_documento`                           | ID interno do documento na Billpy (usado no evento de cancelamento).                        |
| `numero_documento`                       | Número formatado da fatura (ex.: `001-001-0000045`).                                        |
| `link_qr`                                | URL pública de consulta da fatura no portal **e-Kuatia**.                                   |
| `estado`                                 | Estado atual retornado pelo SIFEN (ex.: `Aprobado`, `Pendiente`, `Rechazado`, `Cancelado`). |
| `total_brl` / `total_gs` / `taxa_cambio` | Valores e câmbio congelados no momento da emissão.                                          |

### Endpoints disponíveis na `sifen-api`

| Método e Rota                           | Operação na Billpy/SIFEN                      | Finalidade                                                      |
| --------------------------------------- | --------------------------------------------- | --------------------------------------------------------------- |
| `POST /v1/invoices`                     | `POST /Sifen/EnviarLote`                      | Emite nova fatura (respeita `idempotency_key`).                 |
| `GET /v1/invoices`                      | _(consulta SQLite local)_                     | Lista faturas emitidas do tenant (paginado).                    |
| `GET /v1/invoices/{cdc}`                | `GET /Sifen/DocumentosElectronicos?CDC={cdc}` | Consulta status atualizado e eventos de cancelamento no SIFEN.  |
| `DELETE /v1/invoices/{cdc}`             | `POST /Sifen/Eventos` (`cancelacion`)         | Cancela uma fatura emitida informando `motivo` (até 500 chars). |
| `GET /v1/invoices/{cdc}/pdf`            | `GET /Sifen/{cdc}/KuDE/A4`                    | Baixa o PDF oficial (KuDE) da fatura.                           |
| `GET /v1/cotacao`                       | _(cache local)_                               | Consulta cotação BRL → PYG em cache.                            |
| `POST /v1/cotacao/refresh`              | `GET cotacao.santaritasalud.com/api/cotacao`  | Atualiza cotação imediatamente.                                 |
| `PUT /v1/cotacao`                       | _(cache local)_                               | Define cotação manual (`{ "rate": 1240 }`).                     |
| `GET /v1/counter` / `PATCH /v1/counter` | _(SQLite local)_                              | Consulta ou ajusta o contador sequencial de `numeroDocumento`.  |

---

## 7. Pontos de Atenção para a Reescrita em TypeScript

1. **Bug do app atual (`exenta` vs `exento`):** em `vendas/includes/sifen_helper.php`, o fallback de imposto estava escrito `'exenta'`, enquanto `InvoiceService.php` compara com `'exento'` ou `'zero-rate'` — fazendo itens sem classe caírem no default de **IVA 10%**. Na nova aplicação, use um tipo fechado (`'IVA_10' | 'IVA_5' | 'ISENTO'`) com mapeamento explícito no adaptador SIFEN.
2. **Desconto no item vs. preço unitário:** hoje o desconto já entra embutido em `precioUnitario` e `descuentoItem.descuento` vai `0`. Se precisar destacar o desconto na fatura ou se `totalItem / quantity` não dividir exato em 2 casas decimais, avalie enviar `precioUnitario` com maior precisão ou usar o campo `descuentoItem.descuento`.
3. **Mapeamento de `tipoPago`:** hoje `contadoEntrega[].tipoPago` vai fixo como `1` (`Efectivo`) mesmo para Pix/Cartão. Confirme com a contabilidade se pode permanecer `1` ou se deve mapear cartão/transferência conforme a tabela oficial do SIFEN.
4. **Fuso horário:** `fechaEmision` deve sempre ser gerada em **`America/Asuncion`**.
