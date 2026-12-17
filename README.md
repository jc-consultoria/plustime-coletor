# PlusTime Coletor

Instalador do **PlusTime Coletor** para Windows: o programa que busca as marcações dos relógios de ponto da loja
(Control iD iDClass) e entrega ao +Time, da JC Consultoria.

Este repositório guarda **só os instaladores** (em [Releases](../../releases)). Não há código nem segredo aqui.

## Como instalar

Baixe o instalador pelo próprio +Time, em **Relógios de ponto → Instalar o coletor**, ou a versão mais recente em
[Releases](../../releases/latest). Abra o `.msi` e siga o assistente.

O programa confere sozinho se há versão nova e só instala a que o +Time aprovou, comparando o código SHA-256 do
arquivo.

## Conferir o arquivo

Cada versão traz o código SHA-256 na descrição. No PowerShell:

```powershell
Get-FileHash .\PlusTime-Coletor-<versão>.msi -Algorithm SHA256
```
