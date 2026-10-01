# Como Compilar e Rodar

## Requisitos

- macOS 14 ou superior
- Swift 6. As **Command Line Tools** bastam (`xcode-select --install`); o Xcode
  não é necessário.
- Para as seções de limites: Claude Code e/ou Codex CLI instalados e já usados
  nesta máquina. Sem eles o app funciona, mas mostra "Sem dados" nessas seções.

## Só compilar

```sh
./build.sh
open ~/Applications/MenuBarStats.app
```

O `build.sh`:

1. Roda `swift build -c release --build-system native`.
2. Cria `~/Applications/MenuBarStats.app` do zero, copia o binário e escreve o
   `Info.plist` (com `LSUIElement`, para não aparecer no Dock).
3. Assina com assinatura ad-hoc (`codesign --sign -`).
4. Se o LaunchAgent estiver carregado, reinicia o app com a versão nova.

## Instalar e abrir no login

```sh
./install-login-item.sh
```

Compila (chama o `build.sh`), cria um LaunchAgent do usuário em
`~/Library/LaunchAgents/local.menubarstats.plist` com `RunAtLoad` e o carrega.
Depois disso, rodar `./build.sh` de novo já reinicia o app instalado.

## Desinstalar

```sh
launchctl bootout gui/$(id -u)/local.menubarstats
rm ~/Library/LaunchAgents/local.menubarstats.plist
rm -rf ~/Applications/MenuBarStats.app
```

## Distribuição

Não há release assinado nem notarizado: cada pessoa compila na própria máquina.
A assinatura ad-hoc só serve para o macOS aceitar rodar o binário local.
