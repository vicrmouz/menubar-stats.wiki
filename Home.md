# MenuBarStats — Wiki

App nativo de barra de menus do macOS, em **SwiftUI**, que mostra CPU, memória,
disco e rede da máquina e quanto ainda resta dos limites de uso do **Claude** e do
**Codex**. Não tem servidor, não tem dependências externas e não pede login: só lê
o que já existe no Mac.

Licença MIT.

## Páginas

| Página | Conteúdo |
|---|---|
| [[Como Compilar e Rodar]] | Requisitos, build com SwiftPM sem Xcode, instalação, abrir no login, desinstalar |
| [[Arquitetura do App]] | Arquivos, modelo de estado, frequência das leituras e de onde vem cada número |
| [[Erros Comuns]] | Problemas de build e de execução já vistos, com a solução |

## Resumo

| | |
|---|---|
| Plataforma | macOS 14 (Sonoma) ou superior |
| Linguagem | Swift 6, SwiftUI + `Observation` |
| Build | Swift Package Manager (`Package.swift`), Command Line Tools bastam |
| Empacotamento | `build.sh` monta o `.app` à mão em `~/Applications/MenuBarStats.app` |
| Ícone no Dock | Nenhum (`LSUIElement`), o app vive só na barra de menus |
| Início automático | Opcional, via LaunchAgent do usuário (`install-login-item.sh`) |
| Rede | Só para consultar o uso do Claude na própria API da Anthropic |

## O que aparece

- **Na barra:** CPU e memória em %, com ícones que seguem o tema claro/escuro.
- **Ao clicar:** painel com Sistema (CPU, memória, disco livre, download/upload),
  Claude (sessão de 5 h e semana) e Codex (sessão de 5 h e semana), com o horário em
  que cada janela reinicia. Barras ficam laranja acima de 60% e vermelhas acima de
  85%. Botões "Atualizar Claude" e "Sair" (⌘Q).
