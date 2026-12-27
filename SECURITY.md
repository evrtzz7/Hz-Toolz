# Política de Segurança — Hz-Toolz

## Versões suportadas

| Versão | Suporte a correções de segurança |
| :--- | :--- |
| `0.0.1` (branch `main` / release mais recente) | Sim |
| Builds antigos não publicados | Não |

## Como relatar uma vulnerabilidade

Não abra uma Issue pública para falhas de segurança, execução indevida de comandos via Shizuku/root ou exposição de dados.

Reporte em privado pelo **GitHub Security Advisories** do repositório:
https://github.com/evrtzz7/Hz-Toolz/security/advisories/new

Inclua, se possível:
- Descrição clara do problema e impacto.
- Passos para reproduzir.
- Versão do APK (`versionName` / `versionCode`), versão do Android e se o uso foi via Shizuku ou root.
- Prova de conceito mínima, sem incluir dados pessoais ou segredos.

## Escopo de segurança do projeto

O Hz-Toolz executa comandos de sistema (como `settings`, `cmd game`, `setprop`, `am force-stop`, `wm` e controle de Não Perturbe) somente mediante autorização explícita do usuário via Shizuku (Depuração Sem Fio) ou root (`su`).

Pontos prioritários:
- Injeção de comandos em parâmetros de pacotes, resolução, DPI ou sensibilidade.
- Vazamento ou uso indevido de permissões do serviço de overlay/Mini HUD.
- Segurança do pipeline de build e assinatura (nenhuma keystore, senha ou token deve ser commitado no repositório).
