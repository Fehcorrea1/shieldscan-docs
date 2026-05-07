# Configuration ⚙️

## GitHub Actions Integration

Adicione ShieldScan ao seu workflow:

```yaml
name: Security Scan

on: [push, pull_request]

jobs:
  shieldscan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.20'
      
      - name: Build ShieldScan
        run: go build -o shieldscan ./cmd/shieldscan
      
      - name: Run Scan
        run: ./shieldscan scan --path . --format json
      
      - name: Upload Results
        uses: actions/upload-artifact@v4
        with:
          name: security-scan
          path: results.json
```

## CI/CD com GitLab

```yaml
security:
  script:
    - go build -o shieldscan ./cmd/shieldscan
    - ./shieldscan scan --path . --format json > gl-sbom.json
  artifacts:
    reports:
      sbom: gl-sbom.json
```

## Ambiente

ShieldScan não requer variáveis de ambiente. Tudo roda localmente.

[← Voltar](Home)