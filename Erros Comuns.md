# Erros Comuns

Cada item segue o formato **sintoma → causa → solução**. Os casos marcados com 🔴
já aconteceram neste projeto.

## Índice rápido por sintoma

| Sintoma | Vá para |
|---|---|
| `SessionFailedError … Unknown error parsing property list` no `swift build` | [#1](#1--swift-build-falha-com-sessionfailederror) |
| `external macro implementation type 'SwiftUIMacros.StateMacro' could not be found` | [#2](#2--macro-state-não-encontrado) |
| App roda, mas nada aparece na barra de menus | [#3](#3--o-app-roda-mas-não-aparece-na-barra) |
| Ícones somem do rótulo da barra | [#4](#4--ícones-somem-do-rótulo) |
| Seção Claude mostra "Sem dados" | [#5](#5--claude-mostra-sem-dados) |
| Seção Codex mostra 0% ou "Sem dados" | [#6](#6--codex-mostra-0-ou-sem-dados) |

---

## 1 — 🔴 `swift build` falha com `SessionFailedError`

**Sintoma.**
```
SessionFailedError ... Unknown error parsing property list
```

**Causa.** O build system novo do SwiftPM (swift-build) não inicializa quando só
as Command Line Tools estão instaladas, sem o Xcode.

**Solução.** Usar o build system antigo, como o `build.sh` já faz:
```sh
swift build -c release --build-system native
```

---

## 2 — 🔴 Macro `@State` não encontrado

**Sintoma.**
```
external macro implementation type 'SwiftUIMacros.StateMacro' could not be found for macro 'State()'
```

**Causa.** Os plugins de macro do SwiftUI (`@State`, `@Entry`…) só vêm com o
Xcode. Os macros do framework `Observation` (`@Observable`) funcionam com as
Command Line Tools.

**Solução.** Não usar `@State` no `App`. O modelo é uma classe `@Observable`
guardada como `private let model = StatsModel()`, o que funciona porque o `App` é
criado uma vez só. Mantenha esse padrão ao adicionar estado novo.

---

## 3 — 🔴 O app roda, mas não aparece na barra

**Sintoma.** O processo está rodando (sem ícone no Dock, como esperado), mas o item
não aparece na barra de menus.

**Causa.** Em Mac com notch, o macOS esconde os itens da barra que não cabem. Um
rótulo largo (três métricas com unidades) some.

**Solução.** Manter o rótulo curto (hoje só CPU e memória). Para testar, feche
outros itens da barra ou use um monitor externo.

---

## 4 — 🔴 Ícones somem do rótulo

**Sintoma.** `Image(systemName:)` ao lado de `Text` no `label:` do `MenuBarExtra`
renderiza só o texto.

**Causa.** O `MenuBarExtra` descarta SF Symbols misturados com texto no rótulo.

**Solução.** Desenhar o rótulo inteiro com `ImageRenderer` → `NSImage` com
`isTemplate = true` (ver `MenuBarLabel` em `MenuBarStatsApp.swift`). O template
faz a imagem seguir o tema claro/escuro.

---

## 5 — Claude mostra "Sem dados"

Como o app mantém o último valor bom quando uma consulta falha, "Sem dados"
significa que nenhuma consulta deu certo desde que o app abriu.

**Causas possíveis:**
1. O Claude Code nunca fez login nesta máquina (não há token salvo).
2. O token salvo expirou e o Claude Code ainda não o renovou (usar o Claude Code
   costuma resolver).
3. O endpoint de uso, que não é documentado, mudou de formato ou de endereço.
4. Sem rede no momento da consulta (a próxima tentativa é em 5 min, ou no botão
   "Atualizar Claude").

**Solução.** Abrir o Claude Code e conferir se `/usage` funciona lá. Se funcionar
lá e não no app, a causa provável é a 3: atualizar `ClaudeLimits` em
`UsageLimits.swift`.

---

## 6 — Codex mostra 0% ou "Sem dados"

**Causa.** O app depende do último evento de limites gravado pelo Codex CLI nos
arquivos de sessão. Sem sessão recente, não há dado. Se a janela do último evento
já reiniciou, o uso real voltou a zero e o app mostra 0%.

**Solução.** É o comportamento esperado. Usar o Codex atualiza os números no
minuto seguinte.
