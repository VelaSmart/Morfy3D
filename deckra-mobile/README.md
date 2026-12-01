# DECKRA Mobile

Aplicativo **Android nativo em Kotlin** para acessar o DECKRA APP do PC pelo Wi-Fi. É um protótipo de acesso antecipado e não é o mesmo aplicativo WebView da loja MORFY.

O cliente apresenta as telas Início, Aplicativos, Microfone, Equalizador e Configurações; em paisagem, também oferece o modo DECKRA com os canais do controlador. O estado é consultado pelo PC enquanto há conexão ativa. A interface inclui controles de volume, mudo, seleção de aplicativos, controles de mídia e ajustes de equalizador, mas a disponibilidade de cada comando depende do protocolo implementado no PC.

## Comunicação e pareamento

- Descoberta de PCs por broadcast UDP na porta **37891**, com a mensagem `DECKRA_DISCOVER_V2`.
- Conexão WebSocket em `ws://IP-DO-PC:37892/`.
- A primeira conexão usa PIN de seis dígitos exibido no PC.
- O aplicativo gera um identificador local para o dispositivo e guarda credenciais de pareamento nas preferências Android. O cliente tenta reconectar sem pedir PIN novamente quando o PC fornece e reconhece um token.
- O celular e o PC precisam estar na mesma rede local. O isolamento de clientes Wi-Fi pode bloquear o broadcast.

**Segurança:** o WebSocket atual é `ws://`, sem TLS. Use somente em uma rede privada confiável. Não exponha as portas 37891/UDP e 37892/TCP à internet.

## Compatibilidade do Bridge

O cliente atual usa o protocolo mais completo do DECKRA APP (estado `get_deckra`, opções de aplicativos, canais, microfone e equalizador). O servidor simples presente em `deckra-bridge/Program.cs` ainda é uma implementação menor: ele valida o PIN de cada conexão, não emite nem valida o token persistente que o cliente espera e não implementa todo o conjunto de comandos do aplicativo. O comando `set_equalizer` do servidor retorna explicitamente `NotSupportedException`.

Por isso, o APK e a Bridge são componentes em desenvolvimento e precisam estar alinhados com uma versão compatível do DECKRA APP no PC. Não considere que todas as telas do aplicativo já funcionam com o serviço de demonstração incluído no repositório.

## Atualizações pelo próprio aplicativo

O cliente consulta o manifesto `Deckra/mobile/versao.json` na branch `Deckra`:

`https://raw.githubusercontent.com/VelaSmart/Morfy3D/Deckra/mobile/versao.json`

O manifesto informa a versão, o versionCode, a URL do APK, o tamanho, o SHA-256 e as notas. Antes de abrir o instalador do Android, o app verifica o tamanho e o SHA-256 do arquivo baixado. A instalação ainda exige autorização do usuário para instalar apps de fontes externas.

## Build e distribuição

O workflow `.github/workflows/deckra-mobile-apk.yml` é acionado por alterações em `deckra-mobile/**`, `deckra-bridge/**` ou no próprio workflow, na branch `main`.

**Ambiente usado pelo workflow:**
- Android: JDK 17, Gradle 8.9 e Android SDK 35.
- Bridge Windows: .NET 8, publicação `win-x64`, self-contained e single-file.
- A Bridge é empacotada em `DeckraBridge-Windows.zip`, com painel, serviço e `Install-Bridge.ps1`.

Para gerar um APK de release que possa atualizar a instalação assinada existente, configure estes secrets no repositório:

- `DECKRA_ANDROID_KEYSTORE_BASE64`
- `DECKRA_ANDROID_KEYSTORE_PASSWORD`
- `DECKRA_ANDROID_KEY_ALIAS`
- `DECKRA_ANDROID_KEY_PASSWORD`

Com os quatro secrets válidos, o workflow gera APK assinado e publica os arquivos na release de pré-lançamento [`deckra-mobile-latest`](https://github.com/VelaSmart/Morfy3D/releases/tag/deckra-mobile-latest). Sem a chave estável, gera APK debug e publica uma prévia em [`deckra-mobile-preview`](https://github.com/VelaSmart/Morfy3D/releases/tag/deckra-mobile-preview). APK debug não substitui uma instalação assinada com outra chave.

## Instalação inicial e Bridge Windows

1. Baixe o APK e o arquivo `DeckraBridge-Windows.zip` da release de prévia ou da release assinada.
2. Extraia o ZIP Windows e mantenha os executáveis na mesma pasta.
3. Execute `Install-Bridge.ps1` em PowerShell como Administrador na primeira configuração, se necessário. O script registra a URL ACL e libera TCP 37892 e UDP 37891 para rede privada.
4. Inicie a Bridge no PC e confira se o firewall permite a comunicação na rede privada.
5. Abra o DECKRA Mobile no celular conectado à mesma rede Wi-Fi, toque em Procurar e informe o PIN apresentado pelo PC quando solicitado.

## Limitações atuais

- Protótipo de acesso antecipado; a compatibilidade completa depende do protocolo disponível na versão do DECKRA APP no PC.
- O servidor simples da Bridge não implementa ainda todos os comandos solicitados pela interface Android.
- O equalizador existe na interface, mas o comando `set_equalizer` do servidor simples não possui driver de processamento instalado.
- Não há túnel externo, conta na nuvem ou relay pela internet.
- A comunicação WebSocket não usa TLS; mantenha a Bridge em rede privada confiável.
- O mapeamento direto de potenciômetros/teclas físicas e a integração completa com perfis do DECKRA Desktop dependem da aplicação compatível no PC.

Consulte também o [README principal da MORFY 3D](../README.md) para a documentação do catálogo, do aplicativo MORFY WebView e dos demais componentes DECKRA.
