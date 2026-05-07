# Installation 📦

## Opção 1: Baixar Release (Recomendado)

1. Vá para [Releases](https://github.com/Fehcorrea1/shieldscan/releases)
2. Baixe o `shieldscan.exe` (Windows) ou compile (Linux/Mac)
3. Pronto!

## Opção 2: Compilar do Zero

### Windows (PowerShell)
```powershell
git clone https://github.com/Fehcorrea1/shieldscan.git
cd shieldscan
go build -o shieldscan.exe cmd/shieldscan/main.go
```

### Linux/Mac
```bash
git clone https://github.com/Fehcorrea1/shieldscan.git
cd shieldscan
go build -o shieldscan cmd/shieldscan/main.go
```

### Scripts Prontos
```powershell
# Windows PowerShell
.\compilar.ps1

# Windows CMD
.\compilar.bat

# Linux/Mac
chmod +x compilar.sh && ./compilar.sh
```

## Verificar Instalação

```bash
./shieldscan --version
```

[← Voltar](Home)