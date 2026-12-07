# DeckRyo: downloads

Gerenciador leve de jogos idle de navegador em janelas flutuantes (para OBS, Twitch e Kick).

Este repositório contém **apenas os arquivos de download** do DeckRyo. O código-fonte não é público.
**Todos os direitos reservados.**

## Baixar

Abra a aba **[Releases](../../releases)** e baixe a versão mais recente. Cada versão tem três arquivos:

- `DeckRyo-<versão>-Portatil.zip`: o programa (portátil, sem instalador e sem precisar de administrador);
- `SHA256SUMS.txt`: a "impressão digital" (SHA-256) de cada arquivo, para conferir o download;
- `LEIA-ME.txt`: as instruções completas.

## Confira o download (recomendado)

No PowerShell, na pasta do download:

```powershell
Get-FileHash .\DeckRyo-<versão>-Portatil.zip -Algorithm SHA256
```

O resultado precisa ser **igual** ao que aparece na página da versão e no `SHA256SUMS.txt`. Se for diferente, não abra o arquivo.

## Avisos do Windows

As versões de teste **ainda não têm assinatura digital paga**. Por isso o Windows pode avisar.
**Nunca desative o antivírus, o SmartScreen ou o Controle Inteligente de Aplicativos para usar o DeckRyo.**

- **"O Windows protegeu o computador" (SmartScreen):** é um aviso, não uma detecção de vírus. Depois de conferir o SHA-256, clique em **Mais informações** e depois em **Executar assim mesmo**.
- **"O Controle Inteligente de Aplicativos bloqueou um app":** esse bloqueio não tem como ser liberado com segurança. Neste PC, o DeckRyo só vai abrir quando houver uma versão assinada. Não desligue a proteção; avise o desenvolvedor.
- **O antivírus bloqueou ou apagou o arquivo:** não restaure e não crie exceção. Avise o desenvolvedor com o nome do alerta, para que o caso seja analisado como possível falso positivo.

## Requisitos

- Windows 10 (1809 ou mais novo) ou Windows 11, 64 bits.
- Microsoft Edge WebView2 Runtime (já vem no Windows 11 e na maioria dos Windows 10).
