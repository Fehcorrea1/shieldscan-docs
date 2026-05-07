# Usage 🛠️

## Comandos Básicos

### Scan Padrão
```bash
./shieldscan scan --path ./projeto
```

### Com Saída JSON (para CI/CD)
```bash
./shieldscan scan --path ./projeto --format json
```

### Modo Verbose
```bash
./shieldscan scan --path ./projeto --verbose
```

## Flags Disponíveis

| Flag | Descrição | Exemplo |
|------|-----------|---------|
| `--path` | Caminho para escanear | `--path ./src` |
| `--format` | Formato de saída (text/json) | `--format json` |
| `--verbose` | Log detalhado | `--verbose` |
| `--help` | Ajuda | `--help` |

## Exemplos

### Escaneamento Completo
```powershell
.\shieldscan.exe scan --path C:\meu-projeto --verbose
```

### Integrar com CI/CD (GitHub Actions)
```yaml
- name: Run ShieldScan
  run: |
    go build -o shieldscan ./cmd/shieldscan
    ./shieldscan scan --path . --format json > results.json
```

### Ignore Certains Diretórios
O ShieldScan ignora automaticamente: `node_modules`, `.git`, `vendor`, etc.

[← Voltar](Home)