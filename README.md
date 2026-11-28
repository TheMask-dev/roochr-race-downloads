# Roochr Race — transferências

Este repositório serve **apenas para transferir** versões de teste do Roochr Race. Não contém o código-fonte do jogo.

**[Ver todas as versões](../../releases)**

## Que ficheiro escolher
| Plataforma | Ficheiro |
|---|---|
| Android (arm64) | `RoochrRace-<versão>-android-arm64-debug.apk` |
| Windows (x64) | `RoochrRace-<versão>-windows-x64-debug.zip` |

São versões **alpha de teste** (compilações de depuração). Não são versões finais.

## Atenção: nova assinatura a partir da 0.3.4-alpha
Se tens a **0.3.3-alpha ou anterior** instalada no Android, o Android **não deixa instalar a 0.3.4 por cima**. Tens de **desinstalar primeiro**, e isso **apaga os recordes e as definições** desse telemóvel.

## Instalar
- **Android:** abre o APK e autoriza a instalação quando o Android pedir. Da 0.3.4-alpha em diante, as versões instalam-se por cima e mantêm recordes e definições: não desinstales. A partir da 0.3.4-alpha, o jogo procura atualizações sozinho (Definições → Atualizações) e pede sempre a tua confirmação antes de instalar.
- **Windows:** fecha o jogo, extrai o ZIP para uma pasta nova e abre `RoochrRace.exe`. Os recordes e as definições ficam no teu perfil do Windows.

## Verificar o ficheiro
Cada versão inclui `SHA256SUMS`.
- Windows (PowerShell): `Get-FileHash .\<ficheiro> -Algorithm SHA256`
- Linux e macOS: `sha256sum -c SHA256SUMS --ignore-missing`

Certificado de assinatura dos APK (SHA-256):
`86d36f9926973ce508af87af688e8af2bb2bfe8c5e63e2c0dc10dd69229d2965`

`roochr-update.json` descreve cada versão para o atualizador do jogo.
