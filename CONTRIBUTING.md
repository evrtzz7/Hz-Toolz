# Guia de Contribuição — Hz-Toolz

Obrigado pelo interesse em contribuir com o Hz-Toolz.

## Como contribuir

1. Faça um fork do repositório `evrtzz7/Hz-Toolz`.
2. Crie uma branch descritiva a partir de `main` (ex.: `fix/botao-jogar` ou `feat/nova-opcao`).
3. Faça alterações pequenas, diretas e testáveis.
4. Abra um Pull Request explicando o que mudou, por que mudou e como você testou no aparelho.

## Padrões do projeto

- **Linguagem e UI:** Kotlin, seguindo a paleta roxa/obsidiana (`#9D6BFF`, `#C0A2FF`, `#0A0A0D`, `#14131E`, `#2D293D`, `#F5F5FA`) e mantendo o layout limpo e fiel às telas atuais.
- **Versionamento:** mantenha o `versionName` acordado (`"0.0.1"`) e incremente sempre o `versionCode` em `app/build.gradle.kts` para permitir atualização por cima sem desinstalar.
- **Build e assinatura:** nunca commite arquivos `.jks`, `.keystore`, senhas ou tokens. O workflow `.github/workflows/build.yml` exige os 4 secrets fixos (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`) e não deve voltar para assinatura `debug`.
- **Comandos privilegiados:** valide sempre entradas passadas para `ShizukuShell.sh(...)` / root e documente quando um ajuste é persistente (`settings put global`) ou temporário até reiniciar (`setprop debug.*`).

## Licença das contribuições

Este repositório disponibiliza os arquivos `LICENSE` (GNU GPL v3.0) e `LICENSE-MIT` (MIT). Ao enviar um Pull Request, você concorda que sua contribuição pode ser distribuída sob os mesmos termos de licenciamento do projeto.

## Relato de bugs

Ao abrir uma Issue de bug, informe:
- Versão do Hz-Toolz (`versionName` e `versionCode`).
- Modelo do aparelho, versão do Android e método de privilégio (Shizuku ou root).
- Passos para reproduzir e captura de tela ou log, se houver.
