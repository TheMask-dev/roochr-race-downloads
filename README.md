# Roochr Race — transferências

Este repositório serve **apenas para transferir** versões de teste do Roochr Race. Não contém o código-fonte do jogo.

**[Ver todas as versões](../../releases)**

## Que ficheiro escolher
| Plataforma | Ficheiro |
|---|---|
| Android (arm64) | `RoochrRace-<versão>-android-arm64-debug.apk` |
| Windows (x64) | `RoochrRace-<versão>-windows-x64-debug.zip` |

São versões **alpha de teste**, assinadas com uma chave de depuração persistente. Não são versões finais.

## Instalar
- **Android:** abre o APK e autoriza a instalação quando o Android pedir. Instala por cima da versão anterior. Não desinstales o jogo, para não perderes recordes e definições. A partir da 0.3.4-alpha, o jogo procura atualizações sozinho (Definições → Atualizações) e pede sempre a tua confirmação antes de instalar.
- **Windows:** fecha o jogo, extrai o ZIP para uma pasta nova e abre `RoochrRace.exe`. Os recordes e as definições ficam no teu perfil do Windows.

## Verificar o ficheiro
Cada versão inclui `SHA256SUMS`.
- Windows (PowerShell): `Get-FileHash .\<ficheiro> -Algorithm SHA256`
- Linux e macOS: `sha256sum -c SHA256SUMS --ignore-missing`

Certificado de assinatura dos APK (SHA-256):
`93e0533e9fcaa2938c0f7e705a35383c93204115fc310836892eb96549ce3165`

`roochr-update.json` descreve cada versão para o atualizador do jogo.
