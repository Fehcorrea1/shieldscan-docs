# Getting Started 🚀

## Pré-requisitos

- **Go 1.20+** instalado
- Git instalado
- (Opcional) GitHub CLI para releases

## Instalação Rápida

### 1. Clone o projeto
```bash
git clone https://github.com/Fehcorrea1/shieldscan.git
cd shieldscan
```

### 2. Compile
```powershell
# Windows
go build -o shieldscan.exe cmd/shieldscan/main.go

# Linux/Mac
go build -o shieldscan cmd/shieldscan/main.go
```

### 3. Execute
```bash
./shieldscan scan --path ./seu-projeto
```

## Primeiro Scan

```powershell
# Escaneie o diretório atual
.\shieldscan.exe scan --path .

# Escaneie um projeto específico
.\shieldscan.exe scan --path ./meu-projeto

# Saída verbose
.\shieldscan.exe scan --path . --verbose
```

## Próximos Passos

- Leia a [documentação de Usage](Usage) para opções avançadas
- Configure no seu [CI/CD](Configuration)
- Contribua com o projeto!

[← Voltar](Home)