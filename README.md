# api-santa-rita-salud

## Desenvolvimento com Docker Compose

```bash
docker compose up -d --build
```

Acompanhar os logs da aplicação:

```bash
docker compose logs -f app
```

Rodar os testes no container em execução:

```bash
docker compose exec app npm test
```

Instalar um pacote:

```bash
docker compose run --rm app npm install <pacote>
```

Abrir um shell no container em execução:

```bash
docker compose exec app sh
```

## Testes em container descartável (Docker)

### Windows (PowerShell)

```powershell
docker run --rm -e HOME=/tmp -v "${PWD}:/app" -w /app node:26-alpine npm test
```

## Validar workflow do GitHub Actions (actionlint)

### Windows (PowerShell)

```powershell
docker run --rm -v "${PWD}:/repo" -w /repo rhysd/actionlint:latest .github/workflows/ci.yml
```

### Windows (Git Bash)

```bash
MSYS_NO_PATHCONV=1 docker run --rm -v "$PWD:/repo" -w /repo rhysd/actionlint:latest .github/workflows/ci.yml
```

## Acompanhar execuções do GitHub Actions (GitHub CLI)

Ver a última execução do workflow:

```bash
gh run list --limit 1
```

Acompanhar uma execução em tempo real:

```bash
gh run watch
```

Configurar o repositório (apenas squash merge e apagar branch após merge):

```bash
gh repo edit --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false --delete-branch-on-merge
```

## Uso do Antigravity neste projeto

O projeto conta com as regras de domínio documentadas em [docs/regras-de-negocio.md](docs/regras-de-negocio.md) (`RN01` a `RN288`) e skills específicas de NestJS em `.agents/skills/`. Você pode combinar menções `@docs/regras-de-negocio.md` com os slash commands do Antigravity conforme o tipo de tarefa:

### Estratégia de modelos

- **Neon:** usado para **planejar** (ex.: `/grill-me`, `/plan`, desenho de arquitetura e modelagem) e **revisar** código, contratos e regras críticas.
- **Hydrogen:** usado para **executar** a implementação e tarefas do dia a dia, por ter custo menor.

### Referência rápida de comandos

| Comando | Quando usar |
| --- | --- |
| `/grill-me` | Alinhar decisões de arquitetura, modelagem de dados, contratos de API e casos de borda por meio de uma entrevista interativa antes de codar. |
| `/plan` | Gerar um plano estruturado passo a passo antes de implementar módulos com muitas regras acopladas. |
| `/swarm` / `/teamwork` | Orquestrar múltiplos agentes em paralelo (com workspaces isolados) para desenvolver módulos independentes ou auditar regras simultaneamente. |
| `/boost` | Ativar raciocínio profundo, múltiplas perspectivas e verificação rigorosa para fluxos críticos (concorrência, idempotência, cálculos financeiros e fiscais). |
| `/goal` | Executar tarefas longas de ponta a ponta de forma autônoma (implementação + lint + testes unitários e e2e) até atingir 100% do objetivo. |
| `/learn` | Persistir convenções, correções ou padrões arquiteturais decididos na conversa como regras/skills reutilizáveis do projeto. |
| `/browser` | Testar interfaces web, documentação OpenAPI/Swagger local ou fluxos de redirecionamento de checkout. |
| `/compact` | Compactar o histórico da conversa para liberar janela de contexto durante sessões longas. |
| `/schedule` | Agendar verificações recorrentes ou timers (ex.: auditoria periódica de testes/CI ou cobertura de RNs). |

### Possibilidades práticas aplicadas às Regras de Negócio

#### 1. `/grill-me` — Desenho de domínio, banco e integrações externas
Ideal para fechar decisões em aberto antes de criar tabelas ou contratos:
- **Modelagem e imutabilidade do pedido (`RN103`–`RN111`, `RN180`–`RN182`):** definir como separar o estado de atendimento do pedido, o estado financeiro do pagamento e a situação fiscal da fatura, além do snapshot dos itens, impostos e composição de bundles na venda.
- **Integrações externas (`PyxPay`, `SIFEN` e `Robô de impressão`):** fechar contratos de webhook, fila de impressão com QR Code (`RN207`–`RN214`) e emissão fiscal paraguaia (`RN241`–`RN256`).

```text
/grill-me Baseado em @docs/regras-de-negocio.md, me entreviste para definirmos o schema do banco de dados para Produtos, Bundles (RN58-RN63) e Pedidos com snapshot imutável (RN104-RN111).
```

#### 2. `/plan` — Planejamento de módulos com regras densas
Útil quando os requisitos já estão claros, mas exigem ordem cuidadosa de implementação:
- **Autenticação, perfis e visibilidade do catálogo (`RN01`–`RN18`, `RN26`–`RN55`):** guardas de acesso para Visitante, Cliente, Vendedor e Administrador, e projeções distintas de produto por perfil (`RN42`–`RN50`).
- **Motor de promoções, cupons e descontos (`RN145`–`RN173`):** cupons de valor fixo, oferta condicionada e múltiplos, promoções programadas e exclusividade mútua com desconto manual do administrador (`RN166`–`RN169`).

```text
/plan Planeje a implementação do módulo de cupons, promoções e desconto manual seguindo RN145 a RN173 de @docs/regras-de-negocio.md.
```

#### 3. `/swarm` — Paralelismo entre módulos ou auditoria completa das RNs
Permite dividir trabalho independente entre vários agentes ao mesmo tempo:
- **Desenvolvimento paralelo de domínios desacoplados:** um agente implementa **Administração de Categorias** (`RN278`–`RN286`), outro **Avaliações e Contato** (`RN266`–`RN274`), outro **Comissões** (`RN225`–`RN235`), cada um em seu workspace isolado.
- **Auditoria de conformidade (`RN01`–`RN288`):** dividir os 11 capítulos de `docs/regras-de-negocio.md` entre agentes revisores para verificar quais regras já possuem implementação e testes e2e correspondentes.

```text
/swarm Divida agentes em paralelo para implementar com testes: (1) Categorias RN278-RN286, (2) Avaliações e Contato RN266-RN274 e (3) Comissões RN225-RN235 conforme @docs/regras-de-negocio.md.
```

#### 4. `/boost` — Concorrência, estoque de bundles e idempotência de webhooks
Recomendado para os trechos onde bugs sutis causam prejuízo financeiro ou inconsistência de saldo:
- **Idempotência nos webhooks da PyxPay (`RN184`–`RN201`):** garantir que confirmações repetidas ou tardias (transição `cancelado -> pago` na `RN194`) nunca dupliquem baixa de estoque, fila de impressão, emissão no SIFEN, comissão ou uso de cupom (`RN195`–`RN199`).
- **Estoque de bundles, reserva e estorno (`RN58`–`RN73`) + limite de cupom sob concorrência (`RN171`–`RN173`):** validar transações concorrentes no banco de dados.

```text
/boost Implemente e verifique sob concorrência o processamento de webhooks da PyxPay e baixa/estorno de estoque de produtos simples e bundles (RN58-RN73 e RN180-RN201 de @docs/regras-de-negocio.md).
```

#### 5. `/goal` — Entrega autônoma de fatias verticais completas
Indicado para deixar o agente trabalhando até que código, validações, lint e testes (`unit` + `e2e`) estejam todos verdes:
- **Fluxo completo de Checkout e Venda Assistida (`RN82`–`RN111`, `RN119`–`RN141`):** bloqueio de CPF, regras de comprador/retirante por canal, prazos de vencimento Pix (10 min) e cartão (30 min), venda balcão restrita ao admin e geração das mensagens copiáveis para WhatsApp (`RN127`–`RN137`).
- **Elegibilidade e faturamento fiscal SIFEN (`RN241`–`RN256`):** dispensa em venda balcão ou presença de item interno, discriminação de componentes de bundle na fatura e operações administrativas.

```text
/goal Implemente de ponta a ponta a criação de pedidos para compra direta e venda assistida com geração de mensagens para WhatsApp (RN82-RN111, RN119-RN141 de @docs/regras-de-negocio.md), incluindo testes unitários e e2e passando.
```

#### 6. `/learn` — Padronização contínua do time
Após fechar convenções importantes (ex.: representação monetária sem ponto flutuante, formato padrão de erros HTTP, estrutura de módulos/repositórios ou mocks da PyxPay/SIFEN), use `/learn` para gravar esse padrão nas customizações do projeto e reaproveitá-lo automaticamente nas próximas tarefas.
