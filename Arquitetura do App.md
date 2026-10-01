# Arquitetura do App

## Arquivos

```
Package.swift                 ← um executableTarget, macOS 14+, sem dependências
Sources/MenuBarStats/
├── MenuBarStatsApp.swift     ← @main, MenuBarExtra, painel e rótulo da barra
├── StatsModel.swift          ← estado @Observable e agendamento das leituras
├── SystemReaders.swift       ← CPU, RAM, disco e rede via APIs do sistema
└── UsageLimits.swift         ← limites do Claude e do Codex
build.sh                      ← build + empacotamento do .app
install-login-item.sh         ← build + LaunchAgent
```

## Modelo de estado

`StatsModel` é uma classe `@MainActor @Observable` criada uma única vez como
`private let` no `App` (sem `@State`; ver [[Erros Comuns]]). No `init` ela dispara
três laços de `Task` independentes:

| Leitura | Intervalo | Onde roda |
|---|---|---|
| Sistema (CPU, RAM, disco, rede) | 2 s | main actor (leituras baratas do kernel) |
| Codex | 60 s | `Task.detached` de prioridade utility (lê arquivos) |
| Claude | 300 s, ou no botão "Atualizar Claude" | chamada de rede assíncrona |

Uma leitura que falha não zera o valor anterior: o modelo só atualiza o campo
quando a leitura devolve algo.

## De onde vem cada número

| Métrica | Fonte |
|---|---|
| CPU | Ticks por núcleo de `host_processor_info`; o uso é a diferença entre duas amostras |
| Memória | `host_statistics64`, no critério do Monitor de Atividade (apps + residente + comprimida) sobre a memória física |
| Disco | Capacidade disponível "para uso importante" do volume de inicialização, como o Finder mostra |
| Rede | Contadores de bytes das interfaces `en*` via `getifaddrs`; a taxa é a diferença entre amostras dividida pelo tempo |
| Claude | Token OAuth que o Claude Code já guarda no Keychain do usuário, usado para consultar o uso da conta na API da Anthropic (o mesmo dado do `/usage` do Claude Code) |
| Codex | Evento de limites mais recente que o Codex CLI grava nos arquivos de sessão locais |

Detalhes que valem saber:

- **Claude:** o token é lido pela ferramenta `security` do próprio macOS, que já
  tem acesso ao item, para evitar o pedido de senha do Keychain. O token só é
  enviado para a API da Anthropic. O endpoint de uso **não é documentado** e pode
  mudar sem aviso.
- **Codex:** o app olha os 5 arquivos de sessão modificados mais recentemente e lê
  só os últimos ~500 KB de cada um (sessões podem ter dezenas de MB). Se a janela
  do evento já reiniciou, mostra 0%. Os números só mudam quando o Codex é usado.

## Interface

- `MenuBarExtra` com estilo `.window` (painel de 300 pt de largura).
- O rótulo da barra é desenhado com `ImageRenderer` como **uma única imagem
  template** (`isTemplate = true`). Assim os SF Symbols aparecem junto com o texto
  e a cor acompanha o tema da barra.
- O rótulo é curto de propósito (só CPU e memória): em Mac com notch, o macOS
  esconde itens largos.
