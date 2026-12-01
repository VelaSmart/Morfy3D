# DECKRA App

Aplicativo desktop para configurar e monitorar o controlador físico DECKRA. O alvo inicial é **Windows 10/11**, com Arduino Leonardo ou Arduino Micro conectado por USB Serial.

<div align="center">
  <img src="https://img.shields.io/badge/DECKRA-APP-7157d9?style=for-the-badge" alt="DECKRA App">
  <img src="https://img.shields.io/badge/TAURI-2-24202c?style=for-the-badge&logo=tauri" alt="Tauri 2">
  <img src="https://img.shields.io/badge/REACT-TYPESCRIPT-3178c6?style=for-the-badge&logo=typescript" alt="React TypeScript">
  <img src="https://img.shields.io/badge/RUST-BACKEND-b7410e?style=for-the-badge&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/PROTOTYPE-0.1.0-c28b31?style=for-the-badge" alt="Protótipo 0.1.0">
</div>

**Branch de desenvolvimento:** `Deckra`  
**Versão de protótipo:** `0.1.0`  
**Estado real:** scaffold visual e firmware inicial; integração ponta a ponta e testes em hardware ainda pendentes.

> Este README descreve somente o novo DECKRA App em `deckra-app/`. A branch também contém binários de distribuição do DECKRA Windows e Android. O README da raiz explica essa divisão.

## O que é o produto

O produto planejado é um aplicativo desktop para instalar e executar no PC. A tecnologia escolhida é Tauri 2, com interface React/TypeScript e backend Rust.

- **No navegador, durante o desenvolvimento:** `npm run dev` abre o frontend Vite para revisar a interface e o modo de demonstração. Isso não significa que a conexão real com Arduino esteja funcionando no navegador.
- **Como aplicativo no Windows:** `npm run tauri dev` inicia a janela desktop do Tauri. Esse é o caminho planejado para acessar portas COM pelo backend Rust e gerar um instalador para o usuário final.

A interface atual ainda não está conectada aos comandos de hardware. Portanto, **a conexão serial real ainda não está integrada à interface**.

## Instalação para o usuário final

A versão pública deve oferecer instalação simples, sem exigir Node.js, Rust, Git ou Arduino IDE no computador de quem utiliza o produto.

A experiência desejada é baixar um instalador Windows pronto, executar o assistente e abrir o DECKRA pelo menu Iniciar ou atalho.

A configuração do Tauri prevê empacotamento NSIS (`.exe`) e MSI (`.msi`). Isso define os formatos pretendidos, mas não significa que exista um pipeline de build e publicação validado. O fluxo de distribuição automática ainda precisa ser implementado e testado.

## Tecnologias e arquitetura

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Interface | React + TypeScript | Telas, estados e controles |
| Ferramentas web | Vite | Servidor local e build do frontend |
| Desktop | Tauri 2 | Janela nativa e comandos do sistema |
| Backend | Rust | Gerência da porta serial |
| Serial | `serialport` | Acesso USB Serial/CDC |
| Firmware | Arduino C++ | Comunicação com Leonardo/Micro |
| Protocolo | JSON Lines | Mensagens de uma linha JSON terminada em LF |
| Bridge auxiliar | .NET 8 + ASP.NET Core + NAudio | Serviço local para integração com DECKRA Mobile |

## O que já existe

### Estrutura e interface

- [x] Pasta `deckra-app/` independente do site MORFY.
- [x] Scaffold do frontend React/TypeScript/Vite.
- [x] Configuração inicial do Tauri 2.
- [x] Alvos de empacotamento Windows MSI e NSIS.
- [x] Interface visual com visão geral, estado demonstrativo, lista de controles, prévia RGB e console de atividade.
- [x] Modo de demonstração com mensagens simuladas.
- [x] Função inicial de formatação de comandos RGB em JSON.
- [x] Parser inicial com validação de tipos de mensagem e campos básicos.

### Backend e firmware

- [x] Comando Rust para listar portas seriais.
- [x] Comando de teste que tenta abrir e fechar uma porta serial.
- [x] Ponto inicial de envio serial, ainda explicitamente desabilitado.
- [x] Firmware inicial para Arduino Leonardo/Micro.
- [x] Identificação do dispositivo e envio de eventos de dois potenciômetros e dois botões em JSON.
- [x] Comando `ping` com resposta ACK.
- [x] Documentação de escopo, hardware e protocolo.

Itens marcados como feitos indicam que existe código inicial no repositório ou uma decisão documentada, não que tenham sido validados com hardware real.

## O que falta

- Integrar a interface aos comandos Tauri com `@tauri-apps/api/core`.
- Exibir portas seriais detectadas dinamicamente.
- Implementar sessão serial persistente com abertura, leitura, escrita e encerramento.
- Encaminhar eventos do Arduino à interface em tempo real.
- Tratar desconexão, porta ocupada, timeout, reconexão e erros de protocolo.
- Validar o dispositivo e a versão do protocolo.
- Implementar `set_rgb` no firmware e no backend.
- Confirmar placa definitiva, quantidade de controles, pinagem e circuito RGB.
- Implementar perfis, mapeamentos, persistência e atalhos.
- Criar pipeline Windows para instalador NSIS/MSI e testar em máquina limpa.
- Adicionar testes automatizados e validar com placa física.

## Como executar

Requisitos previstos: Node.js LTS, npm, Rust toolchain e os pré-requisitos do Tauri para Windows. Para compilar a Bridge auxiliar, é necessário .NET 8 SDK.

Na pasta do app:

```powershell
cd deckra-app/app
npm install
npm run dev
```

Esse comando abre o frontend para desenvolvimento no navegador. Para iniciar a janela desktop:

```powershell
npm run tauri dev
```

O modo de demonstração não requer Arduino. As instruções estão configuradas no projeto, mas ainda precisam ser executadas e validadas em ambiente Windows.

Para compilar frontend, Tauri e Bridge:

```powershell
npm run build
```

O script `build` executa TypeScript, Vite e publicação self-contained da Bridge Windows `win-x64`. O pacote final Tauri ainda depende da configuração e validação do ambiente de build.

## Protocolo USB Serial

- Transporte: USB Serial/CDC.
- Framing: JSON Lines, UTF-8, uma mensagem por linha terminada em LF.
- Firmware atual: 115200 baud e relatório periódico de 50 ms.
- Tipos iniciais: `hello`, `control`, `ack` e `error`.
- Entradas de exemplo: `pot_1`, `pot_2`, `button_1`, `button_2`.
- Comando de teste habilitado no firmware: `ping`.
- Controle RGB ainda não implementado no firmware.

A velocidade serial e os intervalos são valores do scaffold e precisam ser validados com o hardware real. O firmware responde a comandos desconhecidos com erro; não envie comandos não documentados.

Consulte [PROTOCOL.md](docs/PROTOCOL.md) para exemplos de mensagens e evolução do contrato.

## Segurança e hardware

- Confirmar a placa e o pinout antes de conectar qualquer componente.
- Não ligar LEDs de corrente elevada diretamente aos GPIOs.
- Dimensionar resistores limitadores e drivers/transistores conforme o circuito real.
- Manter a tensão dos potenciômetros dentro da faixa permitida pelas entradas ADC.
- Validar tamanhos, IDs, tipos e valores recebidos pela serial.
- Aceitar apenas comandos explicitamente permitidos.
- Não executar payloads ou comandos arbitrários recebidos pelo USB.

Veja [HARDWARE_DECISIONS.md](docs/HARDWARE_DECISIONS.md) e [PRODUCT_SCOPE.md](docs/PRODUCT_SCOPE.md).

## Estrutura

```text
deckra-app/
├── README.md
├── docs/
│   ├── PRODUCT_SCOPE.md
│   ├── HARDWARE_DECISIONS.md
│   └── PROTOCOL.md
├── app/
│   ├── src/                 # React, TypeScript e protocolo
│   └── src-tauri/           # Tauri 2 e backend Rust
├── bridge/                  # Serviço auxiliar Windows .NET 8
└── firmware/
    └── deckra_controller/   # Firmware Arduino Leonardo/Micro
```

## Estado resumido

| Área | Situação |
|---|---|
| Interface visual | Scaffold criado com dados demonstrativos |
| Navegador | Desenvolvimento visual, sem serial real integrada |
| Aplicativo desktop | Configuração Tauri criada, execução ainda não validada |
| Backend serial | Listagem/teste inicial; sessão persistente pendente |
| Firmware Arduino | Esqueleto criado, não testado em placa |
| Entradas | Exemplo para dois potenciômetros e dois botões |
| LEDs RGB | Prévia visual; controle físico não implementado |
| Perfis | Ainda não implementados |
| Instalador novo | Alvos NSIS/MSI configurados; pipeline pendente |
| Testes | Ainda não validados em hardware |

## Licenças

Não há licença geral declarada para o código próprio nesta pasta. Dependências e componentes de terceiros mantêm seus próprios termos.
