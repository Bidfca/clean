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
