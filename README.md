<div align="center">
  <img src="assets/images/morfy-official-brand-poster.png" alt="MORFY — Ideias que ganham forma" width="100%">

  <br>

  <a href="https://morfy3d.com.br/"><img src="https://img.shields.io/badge/MORFY-SITE%20OFICIAL-0b0f14?style=for-the-badge" alt="Site oficial"></a>
  <a href="https://velasmart.github.io/Morfy3D/"><img src="https://img.shields.io/badge/CATÁLOGO-ONLINE-2874a6?style=for-the-badge&logo=githubpages&logoColor=white" alt="Catálogo"></a>
  <img src="https://img.shields.io/badge/WEB-HTML%20%7C%20CSS%20%7C%20JS-355e55?style=for-the-badge" alt="HTML CSS JavaScript">
  <img src="https://img.shields.io/badge/ANDROID-WEBVIEW-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android WebView">

  <h1>MORFY 3D</h1>
  <p><strong>Ideias que ganham forma.</strong></p>
  <p>Design, impressão 3D, produtos e tecnologia maker.</p>

  <a href="https://morfy3d.com.br/"><strong>VISITAR MORFY ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://morfy3d.com.br/deckra">CONHECER DECKRA</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/VelaSmart/Morfy3D/releases">DOWNLOADS</a>
</div>

---

## Sobre o projeto

O **MORFY 3D** reúne a vitrine digital de produtos de impressão 3D e o ecossistema **DECKRA**, voltado a hardware e software maker.

O repositório contém diferentes componentes, com funções e ciclos de publicação próprios:

- **Catálogo MORFY:** site estático com busca, filtros, galerias e redirecionamento aos anúncios dos produtos.
- **Aplicativo Android MORFY:** WebView do site oficial, com integração opcional de notificações Firebase.
- **Página DECKRA:** apresentação dos modelos, software, materiais e histórico de versões.
- **DECKRA Mobile:** aplicativo Android nativo em Kotlin para controlar o DECKRA APP no computador pela rede local.
- **DECKRA Bridge:** implementação Windows em .NET 8, com componentes de interface/painel e serviço para comunicação com o aplicativo mobile.

## Acessos

| Recurso | Endereço |
|---|---|
| Site oficial | [morfy3d.com.br](https://morfy3d.com.br/) |
| Catálogo GitHub Pages | [velasmart.github.io/Morfy3D](https://velasmart.github.io/Morfy3D/) |
| Página DECKRA | [morfy3d.com.br/deckra](https://morfy3d.com.br/deckra) |
| Repositório DECKRA | [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra) |
| Política de privacidade | [privacy.html](https://morfy3d.com.br/privacy.html) |
| Releases | [GitHub Releases](https://github.com/VelaSmart/Morfy3D/releases) |

## Catálogo MORFY

O catálogo é definido em `assets/js/products.js` e renderizado por `assets/js/app.js`.

A configuração atual apresenta **nove produtos**:

1. Eevee e suas evoluções.
2. Gatinho Cavaleiro.
3. Boneco de Neve.
4. Chaveiro TNT.
5. Porta-copos automotivo.
6. Enfeite Canto de Porta de Natal.
7. Goku Super Saiyajin 3.
8. Black Freeza.
9. Gancho de Parede Adesivo.

### Recursos do catálogo

- Busca por nome, descrição e categoria, sem distinção de acentos ou maiúsculas.
- Filtros por categoria: Geek, Decoração e Utilitários.
- Cards com imagem de capa e modal de detalhes.
- Galeria de imagens com miniaturas, indicação de seleção e navegação por teclado.
- Demonstração 3D no desktop, carregada de forma condicional.
- Links individualizados por produto e marketplace.
- Layout responsivo, foco visível, textos alternativos e respeito à preferência por movimento reduzido.

**Vendas:** o site funciona como vitrine. Não possui carrinho, checkout, pagamento, cadastro de compradores ou gestão de pedidos. A compra acontece na plataforma externa indicada em cada produto. Na configuração documentada, oito produtos possuem URL própria da Shopee; o Porta-copos automotivo ainda não possui anúncio próprio. Mercado Livre e TikTok Shop aparecem como indisponíveis quando não há link configurado.

### Categorias

| Identificador | Uso |
|---|---|
| `geek` | Colecionáveis, personagens e itens temáticos |
| `decoracao` | Itens decorativos e sazonais |
| `utilitarios` | Peças funcionais e acessórios |

### Atualizar produtos

Edite `assets/js/products.js`. A configuração fica em `window.MORFY_CONFIG`, incluindo produtos, categorias globais, marketplaces e os dados apresentados na página DECKRA.

Exemplo simplificado:

```javascript
{
  id: "gatinho-cavaleiro",
  name: "Gatinho Cavaleiro",
  category: "geek",
  description: "Escultura em impressão 3D.",
  images: [{
    src: "./assets/images/gatinho-cavaleiro-capa.png",
    alt: "Gatinho Cavaleiro em uma vista de apresentação",
    label: "Apresentação"
  }],
  features: ["Versões branca e laranja."],
  demo: false,
  marketplaces: {
    shopee: "https://br.shp.ee/iUUqJ7XX",
    mercadoLivre: "",
    tiktokShop: ""
  }
}
```

Cada produto deve ter um `id` único. O caminho das imagens deve ser relativo, começando com `./assets/images/`. A primeira imagem é utilizada como capa; as demais compõem a galeria. Não invente medidas, materiais ou características que não tenham sido confirmadas.

Consulte a documentação atual do catálogo no histórico do repositório e valide as configurações com:

```sh
node tools/verify.cjs
```

## DECKRA

A página deckra.html continua no site MORFY 3D. O código-fonte, os manifestos e os binários DECKRA agora têm um repositório próprio: [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra).

As pastas Deckra/, deckra-mobile/ e deckra-bridge/ permanecem neste repositório como cópias de compatibilidade para preservar os downloads, a página e os workflows existentes. Use o repositório dedicado como fonte principal para novas alterações no software.

| Componente | Repositório principal | Tecnologia |
|---|---|---|
| Distribuição Windows 2.0.1 | [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra) | Instalador e manifesto preservados |
| Novo DECKRA App desktop | [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra) | Tauri, React, TypeScript e Rust; scaffold em desenvolvimento |
| DECKRA Mobile e APK | [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra) | Kotlin / Android |
| Bridge e firmware | [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra) | .NET 8, Arduino C++ |
| Página de apresentação | Este repositório | HTML, CSS e JavaScript |

A página DECKRA baixa o instalador Windows do repositório dedicado. Os arquivos locais de changelog e manifesto ficam preservados para compatibilidade com a estrutura atual do site.

**Estado de integração:** a documentação do DECKRA Mobile descreve limitações entre o cliente e a Bridge simples, inclusive o comando set_equalizer ainda não suportado. Consulte o [guia do DECKRA Mobile](https://github.com/Morfy3D/Deckra/blob/main/deckra-mobile/README.md) e o [README do repositório DECKRA](https://github.com/Morfy3D/Deckra#deckra-mobile-e-bridge) antes de compilar ou testar os componentes.

A comunicação Mobile ↔ Bridge usa broadcast UDP na porta 37891, WebSocket em ws://IP-DO-PC:37892/ e pareamento inicial por PIN. O WebSocket não usa TLS; mantenha a Bridge em rede privada confiável e não exponha essas portas à internet.

## Aplicativo Android MORFY

O aplicativo MORFY é um **WebView em tela cheia** que abre o site oficial `https://morfy3d.com.br/`. A navegação interna é restrita ao domínio MORFY e links HTTPS externos são abertos fora do aplicativo.

- Pacote Android: `br.com.morfy3d.app`.
- Código nativo em Kotlin.
- JavaScript e armazenamento web habilitados para o catálogo.
- Firebase Cloud Messaging como integração nativa opcional para notificações de novos produtos.
- Não possui telas paralelas de loja, carrinho ou checkout.

O estado da implementação e as instruções de publicação estão em [ANDROID-PLAY-STORE.md](ANDROID-PLAY-STORE.md) e [app/PLAY-STORE-SETUP.md](app/PLAY-STORE-SETUP.md).

## Notificações de novos produtos

O workflow `.github/workflows/product-notifications.yml` monitora alterações em `assets/js/products.js` na branch `main`. Ele compara os IDs dos produtos antes e depois da alteração e envia notificação apenas quando identifica um ID novo.

A entrega usa Firebase Cloud Messaging e exige os secrets:

- `MORFY_GOOGLE_SERVICES_JSON_BASE64`
- `MORFY_FIREBASE_SERVICE_ACCOUNT_JSON`

Sem essas credenciais e a configuração Firebase correspondente, o código e o workflow existem, mas a entrega remota não está operacional. Alterações em produtos já existentes não são tratadas como novos lançamentos.

## Arquitetura geral

```mermaid
flowchart TD
    PRODUCTS["assets/js/products.js"] --> WEB["Catálogo MORFY<br/>HTML + CSS + JS"]
    WEB --> PAGES["GitHub Pages / domínio próprio"]
    WEB --> SHOP["Marketplaces externos"]
    WEB --> ANDROID["App Android MORFY<br/>WebView"]
    DECKRA["deckra.html"] --> PC["DECKRA APP Windows"]
    MOBILE["DECKRA Mobile<br/>Kotlin"] <-->|"Wi-Fi local<br/>UDP 37891 + WS 37892"| BRIDGE["DECKRA Bridge<br/>.NET 8 / Windows"]
    PRODUCT["Novo ID no catálogo"] --> ACTION["GitHub Actions"]
    ACTION -. "FCM opcional" .-> FIREBASE["Firebase Cloud Messaging"]
    FIREBASE -.-> ANDROID
```

## Tecnologias

| Área | Tecnologias |
|---|---|
| Site | HTML5, CSS3, JavaScript |
| Visualizador 3D | Three.js |
| Tipografia | Montserrat e Sora, com arquivos e licenças OFL no repositório |
| Android MORFY | Kotlin, Android SDK, Firebase Messaging |
| DECKRA Mobile | Kotlin, Android SDK |
| DECKRA Bridge | C# / .NET 8, Windows Forms, NAudio |
| CI/CD | GitHub Actions |
| Hospedagem | GitHub Pages e domínio próprio |

## Estrutura do repositório

```text
Morfy3D/
├── .github/
│   ├── scripts/                    # Notificações de novos produtos
│   └── workflows/                  # Builds Android e DECKRA
├── assets/
│   ├── css/styles.css              # Identidade visual e responsividade
│   ├── fonts/                      # Montserrat, Sora e licenças OFL
│   ├── images/                     # Produtos, logos, referências e interfaces
│   ├── js/products.js              # Catálogo e configuração DECKRA
│   ├── js/app.js                   # Busca, filtros, modais e marketplaces
│   └── models/                     # Modelo 3D usado no site
├── app/                            # App Android MORFY WebView
├── deckra-bridge/                  # Cópia de compatibilidade; fonte principal em Morfy3D/Deckra
│   ├── dashboard/                  # Painel Windows Forms
│   └── service/                    # Serviço Windows
├── deckra-mobile/                  # Cópia de compatibilidade; fonte principal em Morfy3D/Deckra
├── Deckra/                         # Manifesto legado preservado para compatibilidade
├── tools/                          # Prévia e verificação local
├── index.html                      # Catálogo MORFY
├── deckra.html                     # Página DECKRA
├── privacy.html                    # Política de privacidade
├── ANDROID-PLAY-STORE.md           # Estado do app MORFY Android
└── README.md
```

## Executar o site localmente

É necessário Git para clonar e Node.js apenas para usar o servidor de prévia incluído.

```sh
git clone https://github.com/VelaSmart/Morfy3D.git
cd Morfy3D
node tools/serve.cjs
```

Acesse:

- Catálogo: [http://127.0.0.1:4173/](http://127.0.0.1:4173/)
- DECKRA: [http://127.0.0.1:4173/deckra.html](http://127.0.0.1:4173/deckra.html)

Alternativamente, use Python:

```sh
python -m http.server 4173 --bind 127.0.0.1
```

A rota de prévia `/morfy/` é um recurso específico do servidor Node.js. O catálogo publicado não depende do servidor local.

## Publicação e automações

O site principal é estático e pode ser publicado pelo GitHub Pages. Os arquivos HTML, CSS, JavaScript, imagens e dados permanecem na raiz e usam caminhos relativos, permitindo também a hospedagem em subdiretório.

| Workflow | Gatilho | Resultado |
|---|---|---|
| `android-apk.yml` | Alterações no app Android MORFY ou build manual | APK debug; AAB assinado depende dos secrets de assinatura |
| deckra-mobile-apk.yml | Alterações nas cópias de compatibilidade ou build manual | Build legado do APK e da Bridge; fonte principal e releases em [Morfy3D/Deckra](https://github.com/Morfy3D/Deckra/actions) |
| `product-notifications.yml` | Alterações em `assets/js/products.js` | Push de novos produtos, se o Firebase estiver configurado |

Builds e releases são independentes do site estático. Consulte a aba [Actions](https://github.com/VelaSmart/Morfy3D/actions) e [Releases](https://github.com/VelaSmart/Morfy3D/releases).

## Segurança e privacidade

- O catálogo não tem conta de usuário, formulário de cadastro, carrinho ou checkout próprios.
- Links de compra direcionam para serviços externos, sujeitos às políticas de cada plataforma.
- Credenciais Firebase, contas de serviço e keystores devem ficar em GitHub Actions Secrets, nunca no repositório.
- O aplicativo MORFY utiliza HTTPS e limita a navegação interna ao domínio próprio.
- A Bridge DECKRA usa WebSocket sem TLS e deve permanecer em rede privada confiável.
- Não exponha UDP 37891 ou TCP 37892 diretamente à internet.
- Consulte [privacy.html](privacy.html) para a política publicada.

## Licenças

Este repositório não contém um arquivo `LICENSE` geral para o código próprio. Portanto, o código do projeto não declara uma licença aberta de uso, modificação ou redistribuição. As fontes Montserrat e Sora incluem arquivos de licença OFL em `assets/fonts/`; dependências e ferramentas de terceiros mantêm seus próprios termos.

---

<div align="center">
  <strong>MORFY — Ideias que ganham forma.</strong>
  <br>
  <sub>DECKRA — Hardware feito para você.</sub>
</div>
