# Guia de Implementação — Agente de Impressão Local (Elgin i9 USB + ESC/POS)

Referência técnica para implementar o **Robô / Agente de Impressão** em **Node.js + TypeScript**, conectando o servidor na nuvem à impressora térmica **Elgin i9 Full 2** ligada via **USB** no PC da farmácia, com confirmação real de hardware via **ESC/POS bidirecional (`DLE EOT`)**.

Relacionado a:
- [regras-de-negocio.md](./regras-de-negocio.md) (`RN110`, `RN207`–`RN211`, `RN206`, `RN219`–`RN222`)
- [especificacoes-sistema.md](./especificacoes-sistema.md) (Seção `4.8`)

---

## 1. Arquitetura

```text
┌─────────────────────────┐          HTTPS (Polling 3–5s)          ┌──────────────────────────────┐     USB (Virtual COM)     ┌──────────────────────┐
│   API na Nuvem          │ ◀────────────────────────────────────▶ │  Agente Local (Node.js / TS) │ ◀───────────────────────▶ │  Elgin i9 Full 2     │
│   /api/v1/print-queue   │   Header: X-Printer-Token              │  Serviço Windows (COMx)      │    ESC/POS + DLE EOT      │  (80mm Térmica)      │
└─────────────────────────┘                                        └──────────────────────────────┘                           └──────────────────────┘
```

- **Sem abrir portas na farmácia:** toda requisição parte do agente local para a nuvem via HTTPS.
- **Recuperação automática:** se a internet cair e voltar, o polling retoma sozinho sem gerenciar reconexão de WebSocket.
- **Sem spooler gráfico do Windows:** o agente conversa direto na porta serial virtual (`COMx`) em ESC/POS puro — mais rápido, nítido e **bidirecional** (permite consultar se tem papel e se a tampa está fechada antes e depois de imprimir).

---

## 2. Configuração da Elgin i9 no Windows (USB → Virtual COM)

1. Baixe e instale o **Driver Virtual COM (VCOM)** e o utilitário **Elgin Utility** no site oficial da Elgin (modelo *i9 / i9 Full*).
2. Conecte a Elgin i9 via cabo USB ao PC da farmácia.
3. Abra o **Elgin Utility**, selecione a impressora e altere o modo USB para **Virtual COM (VCOM)**.
4. Abra o **Gerenciador de Dispositivos** do Windows → **Portas (COM e LPT)** e anote a porta atribuída (ex.: `COM3`).
5. **Fixe a porta COM** (Propriedades da porta → Configurações de Porta → Avançado) e sempre use a mesma entrada USB física para evitar troca de número de porta.
6. Configure no `.env` do agente:
   ```env
   API_BASE_URL=https://api.seudominio.com
   PRINTER_TOKEN=seu_token_secreto
   SERIAL_PORT=COM3
   SERIAL_BAUD_RATE=115200
   POLL_INTERVAL_MS=4000
   ```

---

## 3. Protocolo Bidirecional ESC/POS (`DLE EOT n`)

O comando **`DLE EOT n`** (`0x10 0x04 n`) retorna **1 byte** em tempo real mesmo quando a impressora está em estado de erro ou sem papel.

### Comandos de consulta

| Consulta | Bytes (Hex) | Finalidade |
| --- | --- | --- |
| Status da impressora | `0x10 0x04 0x01` | Verifica se está **online** ou **offline** |
| Status de erro / tampa | `0x10 0x04 0x02` | Verifica **tampa aberta** e erro geral |
| Sensor de papel | `0x10 0x04 0x04` | Verifica **pouco papel** e **sem papel** |

### Interpretação dos bits retornados (padrão ESC/POS / Elgin i9)

- **Resposta de `DLE EOT 1` (`0x10 0x04 0x01`):**
  - Bit 3 (`byte & 0x08`): `1` = **Offline** | `0` = **Online**
- **Resposta de `DLE EOT 2` (`0x10 0x04 0x02`):**
  - Bit 2 (`byte & 0x04`): `1` = **Tampa aberta**
  - Bit 5 (`byte & 0x20`): `1` = **Parada por falta de papel**
  - Bit 6 (`byte & 0x40`): `1` = **Erro ocorrido**
- **Resposta de `DLE EOT 4` (`0x10 0x04 0x04`):**
  - Bits 2 e 3 (`(byte & 0x0c) === 0x0c`): **Papel quase acabando** *(aviso preventivo)*
  - Bits 5 e 6 (`(byte & 0x60) === 0x60`): **Sem papel** *(bloqueante)*

```ts
export interface PrinterStatus {
  online: boolean;
  coverOpen: boolean;
  paperEmpty: boolean;
  paperNearEnd: boolean;
  hasError: boolean;
}

export function isPrinterReady(status: PrinterStatus): boolean {
  return status.online && !status.coverOpen && !status.paperEmpty && !status.hasError;
}
```

---

## 4. Comandos ESC/POS Essenciais (Cupom 80mm)

| Ação | Bytes (Hex) | Observação |
| --- | --- | --- |
| Inicializar impressora | `1B 40` (`ESC @`) | Sempre no início do buffer |
| Tabela de caracteres (acentos PT-BR) | `1B 74 02` ou `1B 74 03` (`ESC t n`) | `CP850` / `CP860` (converter strings com `iconv-lite`) |
| Alinhar Esquerda / Centro / Direita | `1B 61 00` / `01` / `02` | `ESC a n` |
| Negrito ON / OFF | `1B 45 01` / `1B 45 00` | `ESC E n` |
| Tamanho normal / Dupla altura+largura | `1D 21 00` / `1D 21 11` | `GS ! n` (títulos e `⚠ REIMPRESSÃO ⚠`) |
| Avançar N linhas | `1B 64 n` | `ESC d n` (ex.: `n = 4` antes de cortar) |
| Corte parcial / total | `1D 56 42 00` / `1D 56 41 00` | `GS V m n` (separar Via Cliente da Via Farmácia) |
| QR Code nativo | `1D 28 6B ...` (`GS ( k`) | Model 2, tamanho módulo 6–8, correção `M` (usado só na Via Farmácia — `RN209`) |

> **Dica de largura 80mm:** na fonte padrão (`Font A`), uma linha tem **48 colunas**. Monte as colunas de itens (`QTD`, `PRODUTO`, `VALOR`) com padding fixo de 48 caracteres para alinhamento perfeito.

---

## 5. Ciclo Completo do Agente (Passo a Passo)

1. **Polling (`GET /api/v1/print-queue`):**
   - Servidor retorna até `N` jobs elegíveis (`status = aguardando`, excluindo pedidos pagos já estornados — `RN206`) e grava `lease_expires_at = NOW() + 60s`.
2. **Para cada job retornado:**
   - **Passo A — Pré-checagem de hardware:** chama `transport.queryStatus()`.
     - Se `!isPrinterReady(status)` (offline, tampa aberta ou sem papel), **aborta o ciclo**, registra log de alerta e **não chama `/confirm`**. Após 60s o *lease* expira e o job volta à fila.
   - **Passo B — Buscar dados do comprovante:** `GET /api/v1/print-queue/:jobId/receipt`.
     - Monta o buffer ESC/POS respeitando:
       - **Via do Cliente:** sem nome da farmácia (`RN219`), sem CPF (`RN219`), sem QR Code (`RN209`), com bundles expandidos nos componentes multiplicados (`RN220`).
       - Corte de papel (`GS V`).
       - **Via da Farmácia:** com nome da farmácia, CPF do comprador, retirante, assinatura, QR Code nativo (`RN209`), bundles expandidos (`RN220`) e destaque `REIMPRESSÃO` se `isReprint = true` (`RN221`).
       - Corte de papel.
   - **Passo C — Enviar bytes:** `await transport.write(escposBuffer)` + `drain()` na porta serial.
   - **Passo D — Pós-checagem de hardware:** aguarda ~200ms e chama `transport.queryStatus()` novamente.
     - Se `!isPrinterReady(status)` (ex.: acabou o papel durante a impressão), **não chama `/confirm`** e loga erro para atenção da equipe.
   - **Passo E — Confirmar na nuvem:** `POST /api/v1/print-queue/:jobId/confirm`.
     - Se a requisição falhar por queda momentânea de rede, retenta com backoff curto (a rota é **idempotente** por `RN222`).

---

## 6. Arquitetura TypeScript Pronta para TDD

Separe o transporte físico (`serialport`) da lógica do agente para testar tudo sem precisar da impressora conectada:

```ts
export interface PrinterTransport {
  queryStatus(): Promise<PrinterStatus>;
  write(data: Buffer): Promise<void>;
}

export interface PrintQueueApiClient {
  fetchPendingJobs(): Promise<PrintJobSummary[]>;
  fetchReceipt(jobId: string): Promise<ReceiptDTO>;
  confirmPrinted(jobId: string): Promise<void>;
}

export interface EscPosRenderer {
  render(receipt: ReceiptDTO): Buffer;
}
```

### Bibliotecas recomendadas (Node.js / TypeScript)
- `serialport` — comunicação bidirecional na porta `COMx` no Windows.
- `iconv-lite` — conversão de UTF-8 para `cp850` / `cp860` (acentos e `ç` perfeitos na Elgin i9).

### Checklist de testes unitários (TDD do Agente)
- [ ] Não envia bytes nem chama `confirmPrinted` quando `paperEmpty === true`.
- [ ] Não envia bytes nem chama `confirmPrinted` quando `coverOpen === true` ou `online === false`.
- [ ] Não chama `confirmPrinted` se o papel acabar **durante** a impressão (pós-checagem falha).
- [ ] Chama `confirmPrinted` exatamente uma vez quando pré-checagem, escrita e pós-checagem passam.
- [ ] Retenta `confirmPrinted` em falha transitória de rede (idempotência garantida por `RN222`).
- [ ] `EscPosRenderer` omite nome da farmácia, CPF e QR Code na Via do Cliente (`RN209`, `RN219`).
- [ ] `EscPosRenderer` inclui nome da farmácia, CPF, QR Code e marca `REIMPRESSÃO` (quando `isReprint = true`) na Via da Farmácia (`RN209`, `RN221`).
- [ ] `EscPosRenderer` imprime componentes expandidos e multiplicados para itens de bundle (`RN220`).

---

## 7. Rodando como Serviço no Windows da Farmácia

Para o agente iniciar automaticamente junto com o Windows e reiniciar sozinho em caso de falha:

- **Opção mais simples e estável:** **NSSM** (*Non-Sucking Service Manager*):
  ```powershell
  nssm install SrsPrintAgent "C:\Program Files\nodejs\node.exe" "C:\srs-print-agent\dist\index.js"
  nssm set SrsPrintAgent AppDirectory "C:\srs-print-agent"
  nssm set SrsPrintAgent AppStdout "C:\srs-print-agent\logs\stdout.log"
  nssm set SrsPrintAgent AppStderr "C:\srs-print-agent\logs\stderr.log"
  nssm start SrsPrintAgent
  ```
- **Alternativa:** `pm2` + `pm2-windows-startup`.
- **Healthcheck opcional:** fazer o agente enviar um `POST /api/v1/print-queue/heartbeat` (ou registrar o último `GET /print-queue` no servidor) para o painel mostrar um indicador verde/vermelho de **"Impressora Online / Offline / Sem Papel"**.
