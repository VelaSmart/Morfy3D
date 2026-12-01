<div align="center">
  <img src="https://raw.githubusercontent.com/VelaSmart/Morfy3D/Deckra/../main/assets/images/deckra-logo-transparent.png" alt="DECKRA" width="260">

  <br>

  <img src="https://img.shields.io/badge/DECKRA-DISTRIBUTION-7157d9?style=for-the-badge" alt="DECKRA Distribution">
  <img src="https://img.shields.io/badge/WINDOWS-2.0.1-315b91?style=for-the-badge&logo=windows" alt="Windows 2.0.1">
  <img src="https://img.shields.io/badge/ANDROID-1.0.1-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android 1.0.1">
  <img src="https://img.shields.io/badge/SOURCE-TAURI%20%7C%20REACT%20%7C%20RUST-24202c?style=for-the-badge" alt="Tauri React Rust">

  <h1>DECKRA</h1>
  <p><strong>Hardware feito para você.</strong></p>
  <p>Controladores, software desktop, aplicativo mobile e firmware.</p>

  <a href="https://raw.githubusercontent.com/VelaSmart/Morfy3D/Deckra/instalador/DECKRA-Setup.exe"><strong>BAIXAR DECKRA PARA WINDOWS ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://raw.githubusercontent.com/VelaSmart/Morfy3D/Deckra/mobile/DECKRA-Mobile.apk">BAIXAR DECKRA MOBILE</a>
</div>

---

## Sobre esta branch

A branch `Deckra` é a área de distribuição e desenvolvimento do ecossistema DECKRA no repositório MORFY 3D. Ela é separada da branch `main`, que contém o site comercial MORFY, o catálogo e a página institucional do DECKRA.

Nesta branch existem duas frentes que devem ser entendidas separadamente:

1. **Distribuição do DECKRA atual:** instalador Windows e APK Android, acompanhados de manifestos de versão usados pelo mecanismo de atualização.
2. **Novo DECKRA App:** código-fonte em Tauri 2, React, TypeScript e Rust, com firmware inicial para Arduino Leonardo/Micro e documentação de produto, hardware e protocolo.

O código-fonte em desenvolvimento não deve ser confundido com o software estável distribuído nos instaladores.

## Downloads

| Plataforma | Versão informada | Arquivo | Download |
|---|---:|---|---|
| Windows | **2.0.1** | `instalador/DECKRA-Setup.exe` | [Baixar instalador](https://raw.githubusercontent.com/VelaSmart/Morfy3D/Deckra/instalador/DECKRA-Setup.exe) |
| Android | **1.0.1** | `mobile/DECKRA-Mobile.apk` | [Baixar APK](https://raw.githubusercontent.com/VelaSmart/Morfy3D/Deckra/mobile/DECKRA-Mobile.apk) |

As versões, URLs, tamanhos e hashes SHA-256 são definidos nos arquivos `instalador/versao.json` e `mobile/versao.json`. O aplicativo mobile consulta seu manifesto para verificar atualizações e validar o arquivo baixado antes de iniciar a instalação.

### Manifestos de versão

**Windows — `instalador/versao.json`**

- Versão declarada: `2.0.1`.
- URL de download do instalador.
- SHA-256 do arquivo.
- Tamanho em bytes.
- Notas da versão.

**Android — `mobile/versao.json`**

- Versão declarada: `1.0.1`.
- `versionCode`: `35`.
- URL do APK.
- SHA-256 do arquivo.
- Tamanho em bytes.
- Notas da versão.

Não altere os hashes manualmente. Quando um binário for substituído, gere novamente o SHA-256 e o tamanho a partir do arquivo final, e atualize o manifesto correspondente.

## Novo DECKRA App

O código-fonte do novo aplicativo fica em `deckra-app/`. O alvo inicial é Windows 10/11, com Arduino Leonardo ou Arduino Micro conectado por USB Serial.

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Interface | React + TypeScript | Telas, controles e visualização de estado |
| Tooling web | Vite | Desenvolvimento e build do frontend |
| Desktop | Tauri 2 | Janela nativa, empacotamento e integração com o sistema |
| Backend | Rust | Acesso nativo à porta serial |
| Hardware | Arduino C++ | Firmware para ATmega32U4 |
| Protocolo | JSON Lines | Mensagens entre o app e o controlador |
| Bridge Mobile | .NET 8 / ASP.NET Core / NAudio | Serviço auxiliar para comunicação local com DECKRA Mobile |

**Estado do código-fonte:** protótipo 0.1.0, com scaffold visual, backend inicial, firmware inicial e documentação. A integração serial ponta a ponta e testes em hardware real ainda estão pendentes. O modo de demonstração não comprova conexão física com Arduino.

Consulte o [README do novo DECKRA App](deckra-app/README.md) para requisitos, execução, tarefas pendentes e limitações.

## Comunicação com hardware

A decisão inicial documentada é usar USB Serial/CDC, com mensagens JSON UTF-8 separadas por LF (JSON Lines). O protocolo é uma proposta inicial ainda a validar em hardware.

O firmware atual:

- anuncia a identificação do dispositivo e a versão do protocolo;
- reporta leituras de dois potenciômetros e dois botões;
- aceita o comando inicial `ping` e responde com ACK;
- responde com erro para comandos ainda não habilitados;
- mantém as saídas RGB desabilitadas até a definição elétrica e da pinagem final.

A velocidade configurada no firmware atual é **115200 baud**, com intervalo de relatório de **50 ms**. Esses valores pertencem ao scaffold atual e ainda devem ser validados em conjunto com o backend.

A pinagem indicada no firmware é provisória. Confirme placa, componentes, resistores e drivers antes de ligar qualquer hardware. Consulte [decisões de hardware](deckra-app/docs/HARDWARE_DECISIONS.md) e [protocolo](deckra-app/docs/PROTOCOL.md).

## DECKRA Mobile e Bridge

O APK Android é uma frente mobile separada do novo DECKRA App desktop. O cliente usa descoberta local por broadcast UDP na porta `37891` e WebSocket em `37892`, com pareamento por PIN.

A Bridge incluída em `deckra-app/bridge/` é um serviço Windows em .NET 8 que integra o DECKRA App desktop à conexão local com o DECKRA Mobile. A comunicação atual não usa TLS e deve ficar restrita a uma rede privada confiável. Não exponha as portas diretamente à internet.

## Estrutura da branch

```text
Deckra/
├── README.md
├── instalador/
│   ├── DECKRA-Setup.exe
│   └── versao.json
├── mobile/
│   ├── DECKRA-Mobile.apk
│   └── versao.json
└── deckra-app/
    ├── README.md
    ├── app/
    │   ├── src/                  # React + TypeScript
    │   └── src-tauri/            # Tauri 2 + Rust
    ├── bridge/                   # Serviço auxiliar .NET 8
    ├── firmware/
    │   └── deckra_controller/    # Firmware Arduino
    └── docs/
        ├── PRODUCT_SCOPE.md
        ├── HARDWARE_DECISIONS.md
        └── PROTOCOL.md
```

## Desenvolver o novo DECKRA App

Requisitos previstos:

- Node.js e npm.
- Rust toolchain.
- Pré-requisitos de desenvolvimento do Tauri 2 para Windows.
- .NET 8 SDK para compilar a Bridge auxiliar.
- Arduino IDE ou ferramenta equivalente para compilar o firmware.

Na pasta `deckra-app/app/`:

```powershell
npm install
npm run dev
```

Para iniciar o desktop Tauri:

```powershell
npm run tauri dev
```

O comando de build do pacote também publica a Bridge Windows:

```powershell
npm run build
```

O build e a execução ainda precisam ser validados no ambiente Windows de desenvolvimento. Consulte o README específico antes de distribuir qualquer build.

## Segurança

- Não grave tokens, senhas ou credenciais no repositório.
- Não execute comandos arbitrários recebidos pela USB Serial.
- Valide tipos, IDs, tamanhos e valores das mensagens.
- Confirme o esquema elétrico e a faixa de tensão antes de conectar componentes.
- Use resistores limitadores de corrente e drivers apropriados para LEDs RGB.
- Mantenha a Bridge WebSocket em rede privada confiável enquanto não houver TLS e autenticação robusta.
- Verifique SHA-256 dos binários distribuídos conforme os manifestos.

## Licença

Esta branch não declara uma licença geral para o código próprio. Não há concessão implícita de direitos de redistribuição ou modificação. Bibliotecas, frameworks, ferramentas e fontes de terceiros mantêm seus próprios termos.

---

<div align="center">
  <strong>DECKRA — Hardware feito para você.</strong>
  <br>
  <sub>Uma iniciativa do ecossistema MORFY.</sub>
</div>
