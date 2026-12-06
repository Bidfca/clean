# api-santa-rita-salud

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
