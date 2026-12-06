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

### Linux / macOS

```bash
docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp \
  -v "$PWD":/app -w /app node:26-alpine npm test
```
