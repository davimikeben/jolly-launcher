<p align="center">
  <img src="./src/renderer/src/assets/jolly-logo.svg" alt="Jolly Launcher — J verde com sorriso" width="160" />
</p>

<h1 align="center">Jolly Launcher</h1>

<p align="center">
  <strong>Launcher de jogos para Windows, com interface própria, segurança reforçada e cliente VPN WireGuard + OpenVPN embutido.</strong>
</p>

<p align="center">
  <a href="https://github.com/davimikeben/jolly-launcher/releases"><img src="https://img.shields.io/badge/version-1.2.0-A3E635?style=flat-square" alt="Versão 1.2.0" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-FB923C?style=flat-square" alt="Licença MIT" /></a>
  <a href="https://github.com/davimikeben/jolly-launcher/releases"><img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows" alt="Windows" /></a>
  <img src="https://img.shields.io/badge/Electron-41-47848F?style=flat-square&logo=electron" alt="Electron 41" />
  <a href="https://github.com/hydralauncher/hydra"><img src="https://img.shields.io/badge/fork-Hydra%20v4.4.3-0D1117?style=flat-square" alt="Fork do Hydra v4.4.3" /></a>
</p>

<p align="center">
  <a href="https://github.com/davimikeben/jolly-launcher/releases"><strong>⬇️ Baixar o instalador (v1.2.0)</strong></a>
  &nbsp;·&nbsp;
  <a href="#-como-instalar-no-windows">Como instalar</a>
  &nbsp;·&nbsp;
  <a href="./docs/vpn/VPN-GUIDE.md">Guia da VPN</a>
  &nbsp;·&nbsp;
  <a href="#-limites-honestos--leia-antes-de-instalar">Limites honestos</a>
</p>

<p align="center">
  Fork do <a href="https://github.com/hydralauncher/hydra">Hydra Launcher</a> v4.4.3 (licença MIT) · Versão atual: <strong>v1.2.0</strong> — a "Mega Atualização" · Os instaladores (<code>.exe</code>) são sempre publicados nas <strong><a href="https://github.com/davimikeben/jolly-launcher/releases">Releases</a></strong> deste repositório.
</p>

<p align="center">
  <img src="./src/renderer/src/assets/jolly-hero.svg" alt="Banner Jolly — fundo escuro com brilhos verde-limão e laranja" width="100%" />
</p>

---

## 📸 Veja o Jolly

<p align="center">
  <img src="./docs/images/screenshot-home-v1.2.0.png" alt="Jolly Launcher v1.2.0 — Home com catálogo carregado, Phantom Blade Zero em destaque e seção Hot now" width="100%" />
</p>

> **Home da v1.2.0** — catálogo carregado da API real do Hydra (Phantom Blade Zero em destaque, Hot now com RDR2, Elden Ring e Cyberpunk 2077), versão **v1.2.0** na barra da janela, na sidebar e no hero. Print tirado na VM de testes: a imagem do hero e as capas aparecem pretas aí porque o proxy da VM intercepta o TLS — no PC, com internet normal, elas carregam.

## ✨ Destaques

| | Recurso | O que faz |
|---|---|---|
| 🎮 | **Catálogo + biblioteca unificada** | Descubra jogos no catálogo e organize Steam, Epic, GOG e executáveis próprios num só lugar |
| ⬇️ | **Downloads espertos** | Torrent, hoster e debrid com fila, prioridade, pausa/retomada, limite de velocidade e agendamento |
| 🔗 | **Download manual** | Cole um magnet ou link e baixe sem conta Hydra nem catálogo |
| 🛡️ | **Cliente VPN embutido** | WireGuard + OpenVPN, kill-switch, proteção de DNS e guarda de torrent |
| 🔒 | **Segurança melhor** | Tokens cifrados (DPAPI), SHA-256 antes de extrair, confirmação de instalador, telemetria off |
| 🎨 | **Interface própria Jolly** | Temas (Ocean, Forest, Midnight, Sunset), modo claro, glassmorphism e Big Picture |
| 🧩 | **Mods, saves e emuladores** | Gerenciador de mods, backups locais de saves e atalhos para DuckStation, PCSX2, RPCS3 e mais |

## 📑 Sumário

- [🎮 O que é o Jolly Launcher?](#-o-que-é-o-jolly-launcher)
- [👥 Para quem é?](#-para-quem-é)
- [🌱 Origem: fork do Hydra Launcher v4.4.3 (MIT)](#-origem-fork-do-hydra-launcher-v443-mit)
- [✨ Funcionalidades](#-funcionalidades)
- [🔎 Catálogo e API do Hydra](#-catálogo-e-api-do-hydra)
- [🔒 Segurança — resumo](#-segurança--resumo)
- [💾 Como instalar no Windows](#-como-instalar-no-windows)
- [🕹️ Como usar](#-como-usar)
- [🏗️ Arquitetura](#-arquitetura)
- [🛠️ Desenvolvimento](#-desenvolvimento)
- [✅ Status da validação](#-status-da-validação)
- [⚠️ Limites honestos — leia antes de instalar](#-limites-honestos--leia-antes-de-instalar)
- [🗺️ Roadmap](#-roadmap)
- [📄 Licença e créditos](#-licença-e-créditos)
- [📚 Documentos relacionados](#-documentos-relacionados)

---

## 🎮 O que é o Jolly Launcher?

O Jolly Launcher é um aplicativo de desktop para Windows que organiza os seus jogos em um só lugar: ele mostra um catálogo de jogos, baixa, extrai, instala e lança jogos, rastreia tempo de jogo e conquistas, e guarda a sua biblioteca — incluindo jogos da Steam, da Epic Games e do GOG Galaxy importados, além de jogos instalados por você.

Ele faz o que o Hydra faz, mas com três diferenças principais:

1. **Interface própria Jolly** — tema escuro com verde-limão `#A3E635` e laranja `#FB923C` sobre `#0D1117`, logo própria (um "J" com sorriso), home, sidebar, catálogo, biblioteca e downloads redesenhados, com glassmorphism, animações e vários temas.
2. **Segurança melhor** — tokens de login cifrados pelo Windows (DPAPI, via `safeStorage`), verificação SHA-256 do download antes de extrair, confirmação antes de rodar qualquer instalador de terceiros, checagem de assinatura digital do instalador e telemetria desligada por padrão.
3. **Cliente VPN embutido (WireGuard + OpenVPN, no Windows)** — importe um arquivo `.conf` (WireGuard) ou `.ovpn` (OpenVPN) do seu provedor e conecte dentro do próprio launcher, com kill-switch no Firewall do Windows, proteção contra vazamento de DNS e guarda de torrent (o torrent só começa com a VPN ligada e pausa se ela cair).

## 👥 Para quem é?

- Para quem quer **uma biblioteca de jogos unificada**: catálogo para descobrir jogos, biblioteca com os jogos já instalados (Steam, Epic, GOG e executáveis próprios), tempo de jogo e conquistas.
- Para quem baixa jogos por **torrent, hoster ou debrid** e quer fila com prioridade, pausa/retomada de verdade, limite de velocidade, agendamento e download seletivo de arquivos.
- Para quem quer **proteger o download**: usar a VPN embutida enquanto baixa, verificar o hash do arquivo e confirmar antes de rodar um instalador de terceiros.
- Para quem joga no PC com **Windows** e quer atalhos na área de trabalho, emuladores, mods e backups de saves — tudo dentro do launcher.

O Jolly **não** é uma loja de jogos e **não** vende jogos. Ele não inclui nenhum jogo: o catálogo serve para descobrir jogos e o download depende de fontes cadastradas na conta Hydra (ver ["Catálogo e API"](#catálogo-e-api-do-hydra)) ou de magnets/links adicionados manualmente por você.

---

## 🌱 Origem: fork do Hydra Launcher v4.4.3 (MIT)

O Jolly Launcher nasceu como um fork do **Hydra Launcher v4.4.3** (publicado em 2026-12-02, repositório oficial `hydralauncher/hydra`, licença MIT). A análise completa do Hydra original está em `~/workspace/reverse/hydra-launcher/ANALYSIS.md` (fora deste repositório).

A licença MIT do Hydra foi mantida intacta em [`LICENSE`](./LICENSE), incluindo o aviso de copyright original — **Copyright (c) 2024 Los Broxas** — conforme a licença exige. Os detalhes do que mudou neste fork estão em [`NOTICE.md`](./NOTICE.md).

O Jolly é um projeto **independente, sem vínculo com o Hydra Launcher ou com seus mantenedores**. "Hydra" e a marca original pertencem aos seus respectivos detentores. O servidor (API, login, cloud e matching de repacks) continua sendo o do Hydra — ver ["Catálogo e API"](#catálogo-e-api-do-hydra).

### O que mudou de nome e de identidade

| Item | Hydra v4.4.3 | Jolly Launcher v1.2.0 |
|---|---|---|
| Nome do pacote / versão | `hydralauncher` / 4.4.3 | `jolly-launcher` / **1.2.0** |
| Nome do produto | Hydra | **Jolly Launcher** |
| App ID | `gg.hydralauncher.hydra` | `gg.jollylauncher.jolly` |
| Executável / instalador | `Hydra.exe` / `hydralauncher-*-setup.exe` | `JollyLauncher.exe` / `JollyLauncher-1.2.0-setup.exe` |
| Pasta de dados (Windows) | `%APPDATA%/Hydra` | `%APPDATA%/Jolly Launcher` |
| Banco local | `hydra-db` | `jolly-db` |
| Deep link | `hydralauncher://` | `jollylauncher://` |
| User-Agent | `Hydra Launcher v4.4.3` | `Jolly Launcher v1.2.0` |
| Tema / paleta | Roxo/azul escuro | Verde-limão `#A3E635` + laranja `#FB923C` sobre `#0D1117` |
| Repositório | `hydralauncher/hydra` | `davimikeben/jolly-launcher` |

O que restou dizendo "Hydra" na interface em pt-BR é **intencional**: "Hydra Cloud" e "Hydra Classics" são recursos do servidor Hydra, e o nome "Hydra" aparece na atribuição MIT e nas mensagens sobre a API/servidor. Todo o resto da UI visível foi renomeado para Jolly (71 chaves de Configurações em pt-BR, sidebar, detalhes do jogo, downloads, chat/perfil/conquistas e Big Picture — ver `REBRANDING-SWEEP-v1.2.md`).

---

## ✨ Funcionalidades

### v1.2.0 — "Mega Atualização" (2026-12-09)

A maior atualização até aqui. Detalhes em [`CHANGELOG.md`](./CHANGELOG.md) e [`RELEASE-v1.2.0.md`](./RELEASE-v1.2.0.md).

**Correção da API (a entrega principal)**
- O catálogo agora usa a **API real do Hydra** (ver ["Catálogo e API"](#catálogo-e-api-do-hydra)). Antes, o `.env` apontava para um domínio placeholder que não existe (`api.jollylauncher.dev`) e a Home mostrava "No results found". Depois da correção, a Home mostra jogos reais (Phantom Blade Zero em destaque, Red Dead Redemption 2, Cyberpunk 2077 e outros no "Hot now").
- O app ficou null-safe sem `.env` (não quebra mais no arranque).

**Download manual (novo)**
- Botão **"Adicionar download"** na página Downloads: cole um **magnet ou link de hoster** e baixe sem precisar de conta Hydra nem de catálogo. O modal valida o magnet/link e o download vai pelo IPC que já existia. Sem login/catálogo, o jogo entra na biblioteca como `custom`, com o nome do magnet/arquivo — sem capa nem metadados da Steam. Debrid (Real-Debrid, Premiumize, AllDebrid, TorBox) exige o token configurado em Configurações.

**Busca avançada com fallback**
- Quando a API do Hydra falha, o Jolly tenta uma cascata **CheapShark → Hydra Library → Steam `appdetails`**, com banner e selo "Fallback" claros na tela. O fallback **não inventa botão de download**: as fontes de download vêm vazias (`downloadSources: []`), porque nenhuma dessas fontes entrega magnet/link de repack.

**Home reescrita**
- As 3 categorias do catálogo (Hot, Weekly, Achievements) carregam em paralelo, cada uma com seu próprio loading. Seções novas: **Continuando** (jogos instalados, com tempo de jogo), **Hot now**, **Top games of the week**, **Games to beat** (conquistas pendentes), **Surprise me** (jogo sorteado + botão "Ver jogo"), **Jogos grátis da Epic** e **Recentes**.
- Busca na Home com sugestões (capa, título, loja, origem) e navegação por teclado (↑/↓/Enter/Esc). Filtros rápidos por loja (Todas/Steam/Epic) e por gênero. Carrossel de destaques com contador (`1 de 5`), pausa/play manual, barra de progresso (6 s) e setas do teclado. Estados vazios amigáveis em todas as seções.

**Catálogo e biblioteca mais completos**
- Catálogo: filtro por loja (Steam/Epic), estado vazio com botão "Limpar filtros". Grade, busca, filtro de gênero, ordenação e paginação (30/página) mantidos. Filtro por preço **não** existe — a API não devolve preço.
- Biblioteca: barra de estatísticas (total, instalados, horas jogadas, espaço usado), botão **Jogar/Instalar** em todos os cards, filtro instalado/não instalado em 3 estados (Todos / Somente instalados / Somente não instalados) e histórico de jogos jogados agora visível (antes era gravado e nunca exibido). Selo ★ com a nota do jogo nos cards.

**Downloads e detalhes do jogo**
- Cada item da fila mostra posição (`#N na fila`), prioridade, limite de velocidade, agendamento e histórico de concluídos. Erro com mensagem clara. Ficha rica na página do jogo (`GameOverview`): loja, preço, capturas, status do download e fontes de download.

**Settings em abas + temas novos**
- Configurações em abas de verdade (WAI-ARIA, teclado, roving tabindex) e aba **Sobre** (versão, links e atribuição MIT).
- **2 temas novos: Jolly Ocean** (`#071426`, acento `#38BDF8`) e **Jolly Forest** (`#0B1F14`, acento `#4ADE80`), ambos com limão `#A3E635` como segundo acento. Modo claro com contraste corrigido (selos `#65A30D` → `#4D7C0F`). Animações globais com toggle **"Reduzir animações"** persistido. `:focus-visible` global e `aria-live` ao aplicar tema.

**Notificações, atalhos e Big Picture**
- Centro de notificações dentro do app com tipos novos (download concluído, jogo atualizado, VPN caiu, oferta de jogo grátis), cada um com liga/desliga próprio em Configurações → Notificações, notificação nativa do Electron quando suportada e fallback in-app.
- Atalhos: **Ctrl+K** (focar a busca), **Ctrl+1..6**, **Ctrl+/**, **Ctrl+B**, **Esc** — documentados no modal "Atalhos de teclado".
- Big Picture com anel de foco visível de 3 px na navegação por teclado e cards maiores (`LargeGameCard`).

**VPN melhorada**
- Painel de status sempre visível: país/servidor atual, IP e tempo conectado ao vivo; a sidebar mostra país + tempo (`BR · 04:32`).
- **Teste de vazamento de IP/DNS** no painel (só com VPN conectada): compara o IP sem/com VPN e verifica se o DNS vazou. É um teste simples — não detecta WebRTC, IPv6 fora do túnel nem DNS fixo por aplicativo.
- Reconexão automática ganhou toggle na UI (antes ficava sempre no padrão) e mostra tentativa e próxima retry no painel; ao cair, os torrents continuam sendo pausados automaticamente.
- Troca rápida de país em 1 clique (painel de troca rápida na sidebar, com país, servidor, protocolo, IP público e tempo conectado ao vivo).

**Bugs corrigidos na v1.2.0 (18 em Configurações/Auth/VPN/interface + catálogo e biblioteca)**
- Busca do catálogo dava **HTTP 400** — o Jolly enviava `shops: []` em todo `POST /catalogue/search` e a API rejeita array vazio. Corrigido (testado ao vivo: 200, `count: 220666`).
- **WireGuard (crítico): o túnel subia com o nome errado** — conectar sempre falhava e desconectar nunca removia o túnel. Corrigido: o nome do túnel passa a ser o `id` da config, e o DNS do túnel passa a ser aplicado.
- Handshake de "1 hour ago" lido como 0 s; kill-switch com a preferência presa no LIGADO quando a ativação falhava; país errado por falso positivo ("my-vpn" virava Malásia); overlay de desempenho com status errado; login no navegador externo silenciosamente perdido; **janela de login não aparecia no Windows** (agora com fallback de 20 s); toggle que "não persistia" (race em read-modify-write, agora com fila seriada); texto da telemetria corrigido (o padrão é `false`).
- Texto do destaque duplicado na Home (o `alt` da imagem era a descrição); chip "Epic" esvaziando as seções Hot/Top/Games to beat; tempo de jogo do GOG nunca era lido (agora lê `GameTimes` do `galaxy-2.0.db`, 10 testes novos); biblioteca não atualizava quando só o playtime era sincronizado; título da janela ainda "Hydra Launcher" e título do Big Picture ainda "Hydra Big Picture" — corrigidos para Jolly, com a versão unificada via `useAppVersion()` (fonte única: `package.json` = 1.2.0).
- Detalhes, causas e como testar em `BUGFIXES-v1.2.md`, `BUGFIXES-v1.2-settings.md`, `BUGFIXES-v1.2-catalogo.md` e `BUGFIXES-v1.2-biblioteca.md`.

**O que NÃO foi corrigido na v1.2.0:** os 6 bugs de downloads **B1–B6** têm patches prontos mas **não foram aplicados** — vão para a v1.3 (ver `BUGFIXES-v1.2-downloads.md` e [`ROADMAP.md`](./ROADMAP.md)): retomar a fila pausada não inicia o próximo download (B1), download agendado dispara mesmo com a fila pausada (B2), limite de upload só persistido, nunca aplicado (B3), entrada inválida no limite de velocidade apaga o limite (B4), SHA-256 com arquivo ausente virando `no-hash` (B5) e normalização do limite de download inconsistente (B6).

### v1.1.0 (2026-12-07)

**Interface premium**
- Design system com glassmorphism (cards com blur, bordas translúcidas), gradientes limão→laranja, animações suaves e escala tipográfica nova.
- **Modo claro + modo escuro**: tema Jolly Light (fundo `#F6F7F9`) além do escuro padrão. **Mais temas**: Jolly Midnight (azul-escuro) e Jolly Sunset (laranja/rosa). Seletor em Configurações → Aparência.
- Home com **carrossel de destaques** (até 5 jogos, autoplay de 6 s, setas e dots), sidebar em glass com item ativo em pill gradiente, downloads com barra de progresso em gradiente animado, porcentagem, velocidade e ETA. Assets novos: `jolly-hero.svg` e `jolly-pattern.svg`.

**VPN melhor**
- **OpenVPN**: importar `.ovpn`, conectar/desconectar, detecção de `openvpn.exe`. Sem OpenVPN instalado, erro claro com link oficial — nunca finge conexão.
- **Lista de servidores por país** a partir dos `.conf`/`.ovpn` importados e **troca de país em 1 clique**.

**Download mais esperto**
- Fila com **prioridade** (alta/normal/baixa), reordenação e pausa da fila inteira, persistida.
- **Pausa/retomada de verdade** com estado persistido (bytes, ranges, `fileIndices`); torrent retoma por peças, HTTP por `Range`.
- **Limite de velocidade** de download configurável (KB/s). O limite de upload é só persistido — o addon nativo v4.4.3 só expõe limite de download, e a UI avisa isso.
- **Agendamento**: começar em horário marcado ou "de madrugada" (próximas 02:00); precisa do launcher aberto no horário.
- **Download seletivo**: escolher quais arquivos do torrent baixar (modal na página Downloads).

**Biblioteca e jogos**
- **Importação GOG** (Galaxy): detecta jogos instalados pelos manifestos locais, importa sem duplicar, capa best-effort. O tempo de jogo do Galaxy não era lido na v1.1 (foi corrigido na v1.2.0, ver acima).
- **Gerenciador de mods**: pasta `<jogo>/mods/`, ativar/desativar renomeando com `.disabled`; não injeta mods nem descompacta `.zip`.
- **Backups locais de saves** ("Jolly Cloud" local, via Ludusavi): backup manual, listar, restaurar e apagar. É backup **local** — nada sai do PC; o servidor de nuvem próprio só chega na v2.0.
- **Emuladores**: atalhos para DuckStation, PCSX2, RPCS3, shadPS4, PPSSPP e Dolphin, com detecção do executável e atalho na área de trabalho.
- **Overlay de desempenho**: CPU e RAM reais, GPU via `nvidia-smi` (só NVIDIA), toggle em Configurações e na página do jogo. **FPS sempre nulo** — sem injeção no jogo, nenhum número é inventado.

**Segurança (v1.1)**
- **Checagem de assinatura digital** do instalador no Windows (PowerShell `Get-AuthenticodeSignature`); "assinado" não prova que é seguro.
- **Modo restrito**: nunca executa instalador automaticamente — abre a pasta do jogo.
- Documentado em [`SECURITY.md`](./SECURITY.md): o Jolly **NÃO tem sandbox/VM** para instaladores.

### v1.0.0 (2026-12-07)

- Fork do Hydra v4.4.3 com identidade própria: tema Jolly (limão + laranja), tokens JWT no `safeStorage` (DPAPI), SHA-256 antes de extrair, confirmação de instalador de terceiros, telemetria desligada por padrão e cliente VPN WireGuard embutido.
- Cliente VPN WireGuard (Windows): importar `.conf`, conectar/desconectar, kill-switch no Firewall, proteção de DNS, guarda de torrent (bloqueia início sem VPN + pausa se cair), painel em Configurações e indicador na sidebar.

---

## 🔎 Catálogo e API do Hydra

### A API nunca esteve bloqueada

Durante a v1.0/v1.1, o catálogo aparecia vazio ("No results found") e parecia que a API do Hydra estava bloqueada. **Não estava.** A investigação completa está em [`API-BLOQUEADA.md`](./API-BLOQUEADA.md).

A causa real: o `.env` do Jolly apontava para `https://api.jollylauncher.dev`, um domínio **placeholder que não existe** (criado em 2026-12-07 só porque o build quebrava sem `.env`). O app nunca chegou a falar com o Hydra — nenhuma chamada saía do PC.

As URLs reais foram descobertas decodificando as strings ofuscadas do **binário oficial do Hydra v4.4.3** (18.449 strings decodificadas) e testadas com HTTP 200 e dados reais, sem login e sem token:

| Uso | URL |
|---|---|
| **API (catálogo, busca, downloads, perfil, cloud)** | `https://hydra-api-us-east-1.losbroxas.org` |
| **Auth (login)** | `https://auth.hydra.losbroxas.org` |
| Checkout | `https://checkout.hydralauncher.gg` |
| CDN de capas | `https://cdn.losbroxas.org` |

Testes (todos HTTP 200, da VM, 2026-12-09): `GET /catalogue/featured` devolveu Phantom Blade Zero em pt-BR; `GET /catalogue/search/suggestions?query=elden` sugeriu ELDEN RING; `POST /catalogue/search` devolveu `count: 220666` (a busca é POST — o GET nesse endpoint dá 404). **Não há Cloudflare bot, bloqueio por IP de datacenter, geo-bloqueio nem filtragem de User-Agent** — a API responde a qualquer um, sem login, para o catálogo.

O `.env` e o `.env.example` foram corrigidos na v1.2.0 com essas URLs. **Atenção:** o exe da v1.1.0 tem o `.env` antigo embutido — é preciso recompilar (`yarn build:win`) para o catálogo funcionar. Sem essas URLs no `.env`, o catálogo volta a ficar vazio.

### O que funciona sem login — e o que não funciona

- **Funciona sem login:** catálogo, busca, destaques e sugestões.
- **Não funciona sem login:** o **download com 1 clique** de repack. `GET /games/{shop}/{id}/download-sources` sem autenticação devolve lista vazia (`[]`) — testado em 2026-12-09. Para baixar um repack pelo catálogo com 1 clique é preciso **conta Hydra + fontes de download cadastradas** na conta. Isso é comportamento do servidor do Hydra, não do Jolly — e usar a conta Hydra no fork é decisão do usuário.
- **Sem conta Hydra, o Jolly funciona com:** biblioteca local, jogos da Steam/Epic importados, executáveis próprios e **magnets/links adicionados manualmente** (botão "Adicionar download" na página Downloads).
- O matching jogo ↔ repack é feito no **servidor fechado do Hydra**, não no cliente: o usuário cadastra fontes de download (URLs de sites de repack) e o servidor faz o matching. Um fork só do cliente não resolve isso — criar o backend próprio é o objetivo da **v2.0** (ver [`ROADMAP.md`](./ROADMAP.md) e [`BACKEND-PROPRIO.md`](./BACKEND-PROPRIO.md), com design e protótipo mínimo).

---

## 🔒 Segurança — resumo

O documento completo é [`SECURITY.md`](./SECURITY.md). Em linguagem simples:

**O que É protegido:**
- **Tokens de login (JWT):** cifrados pelo sistema operacional (DPAPI no Windows, via `safeStorage` do Electron), nunca em texto no banco local. O `getAuth` (IPC para o renderer) nunca devolve tokens — só a expiração. Na primeira leitura, tokens legados em texto são migrados para o armazenamento seguro e apagados do LevelDB.
- **Download corrompido:** se a fonte informar o hash SHA-256 e o arquivo vier diferente, a extração é bloqueada. **Na prática, quase nenhum download traz hash** — então quase sempre só aparece um aviso no log, sem bloqueio.
- **Instalador de repack:** antes de rodar qualquer `setup.exe`, o app mostra nome, origem, tamanho, SHA-256 e assinatura, e pede confirmação. Dá para ligar o **modo restrito** e nunca executar instalador pelo app.
- **Telemetria:** desligada por padrão (`telemetryEnabled: false`); o Sentry só inicializa se houver DSN configurado — e não há DSN no `.env`. Nada de erro/relato sai do PC sem você ligar.

**O que NÃO É protegido — leia com atenção:**
- **Repack malicioso:** depois que você clica em "Executar instalador", o `setup.exe` roda solto no Windows, **sem sandbox**. Assinatura digital só diz quem assinou — não diz que é seguro. A segurança real depende da fonte do jogo.
- **Seu IP no torrent:** baixar por torrent mostra seu IP para os outros participantes (porta 5881). A VPN existe no app, mas é **opt-in** e precisa de uma configuração sua — sem ela, o torrent roda exposto.
- **O servidor do Hydra:** catálogo, login e downloads dependem da API do Hydra, que é fechada e não dá para auditar aqui.
- **O instalador do próprio Jolly não é assinado digitalmente:** o Windows (SmartScreen) vai avisar que o editor é desconhecido na instalação ("O Windows protegeu o seu PC" → "Mais informações" → "Executar mesmo assim"). Isso não significa que o instalador é malicioso — significa só que o Windows não consegue confirmar a origem. **Baixe o instalador somente da release oficial** em `davimikeben/jolly-launcher`. A release ainda não publica o hash SHA-256 do instalador junto com os arquivos — isso é um pendente (ver `SECURITY.md` §3.4 e §8).

**Tokens de debrid e sessões:** tokens (AllDebrid, Real-Debrid, TorBox, Premiumize) e sessões Epic ficam no perfil em LevelDB — proteja o diretório `%APPDATA%/Jolly Launcher`. Os tokens JWT do Hydra ficam no armazenamento seguro (ver acima).

**VPN é só cliente:** o Jolly é um **cliente** WireGuard/OpenVPN — o usuário traz o servidor/config. Não há servidor VPN próprio nem VPN grátis do Jolly.

---

## 💾 Como instalar no Windows

### Pelo instalador (recomendado)

1. Abra a página de **Releases** deste repositório: https://github.com/davimikeben/jolly-launcher/releases
2. Baixe o instalador da versão mais recente, por exemplo `JollyLauncher-1.2.0-setup.exe` (e, se disponível, confira o SHA-256 publicado junto com a release).
3. Execute o instalador. Como o instalador **não é assinado digitalmente**, o SmartScreen vai avisar que o editor é desconhecido — clique em **"Mais informações"** e depois em **"Executar mesmo assim"**.
4. O Jolly Launcher abre com o tema Jolly aplicado. O catálogo carrega da API real do Hydra (a partir da v1.2.0, com o `.env` corrigido embutido no build).

> Os exes são **sempre** publicados nas Releases deste repositório (`davimikeben/jolly-launcher`). Não baixe o Jolly de nenhum outro link. Enquanto não houver release publicada, o auto-update não oferece versão nova (o link `/releases/latest` dá 404) — nesse caso, compile a partir do código-fonte (abaixo).

### A partir do código-fonte (compilar no Windows)

O build **precisa** ser feito no Windows. Na VM Linux só foi possível validar testes unitários, typecheck parcial e `electron-vite build` — o `yarn build:win` travou no Linux (parado pelo usuário após ~48 min) e não deve ser tentado lá de novo.

**Requisitos:** Node.js LTS + Yarn 1.x, toolchain Rust, Visual Studio Build Tools (C++).

```powershell
git clone https://github.com/davimikeben/jolly-launcher
cd jolly-launcher
yarn install
yarn build:win
# Instalador em: release/JollyLauncher-1.2.0-setup.exe
```

**Antes do `yarn build:win`, confira o `.env` na raiz** — ele precisa ter as URLs reais da API (ver `.env.example`):

```
MAIN_VITE_API_URL=https://hydra-api-us-east-1.losbroxas.org
MAIN_VITE_AUTH_URL=https://auth.hydra.losbroxas.org
```

Sem essas URLs, o catálogo fica vazio. **Nunca** use domínio placeholder (`api.jollylauncher.dev` não existe — foi isso que "bloqueou" a API na v1.0/v1.1). O arquivo `.env` **não** vai para o repositório (está no `.gitignore`); o `.env.example`, sem segredos, está incluído.

> Nota: o `yarn install` travou numa VM Linux (o `yarn` 1.22 ficou preso em "Fetching packages" por 10+ min); o `bun install --ignore-scripts` instalou as mesmas dependências do `yarn.lock` em ~95 s e foi o que permitiu validar o projeto lá. No Windows, use o `yarn install` normal.

### Instalar o WireGuard (para a VPN)

```powershell
# Como administrador:
.\scripts\windows\install-wireguard.ps1
```

Ou baixe o instalador oficial em https://www.wireguard.com/install/.

### Configurar a VPN

1. Gere um arquivo `.conf` WireGuard no seu provedor (ProtonVPN, Mullvad) ou no seu servidor próprio — guia passo a passo em [`docs/vpn/VPN-GUIDE.md`](./docs/vpn/VPN-GUIDE.md), incluindo como conseguir config grátis limitada de um provedor externo (ex.: ProtonVPN Free; o Cloudflare WARP não é importável). Um exemplo comentado (com chaves falsas) está em [`docs/vpn/EXEMPLO-wireguard.conf`](./docs/vpn/EXEMPLO-wireguard.conf).
2. No Jolly: **Configurações → VPN → Importar arquivo .conf** (ou `.ovpn` para OpenVPN).
3. Ligue **kill-switch** (bloqueia o tráfego fora do túnel) e **"Exigir VPN para torrent"** (o torrent só começa com a VPN conectada e pausa se ela cair).
4. Clique **Conectar**. O indicador na sidebar mostra Conectado + IP (e, na v1.2.0, país + tempo conectado).

---

## 🕹️ Como usar

- **Home:** destaques do catálogo, seções Continuando / Hot now / Top da semana / Games to beat / Surprise me / Jogos grátis da Epic / Recentes, busca com sugestões e filtros por loja e gênero.
- **Catalogue:** descubra jogos, filtre por loja (Steam/Epic) e gênero, abra a ficha do jogo para ver descrição, requisitos, conquistas e fontes de download.
- **Library:** seus jogos — Steam/Epic importados, GOG importado, executáveis próprios e downloads manuais. Estatísticas no topo, filtro instalado/não instalado, botão Jogar/Instalar em todos os cards.
- **Downloads:** fila com prioridade, pausa/retomada, limite de velocidade, agendamento (inclusive "de madrugada") e download seletivo de arquivos do torrent. Botão **"Adicionar download"** para magnet/link manual.
- **Configurações → VPN:** importar configs, conectar, kill-switch, teste de vazamento de IP/DNS, troca de país em 1 clique.
- **Configurações → Geral → Privacidade e segurança:** telemetria, "não executar instaladores automaticamente" e modo restrito.
- **Atalhos:** Ctrl+K (buscar), Ctrl+1..6 (navegar), Ctrl+/ (atalhos), Ctrl+B, Esc.

---

## 🏗️ Arquitetura

Ver [`ARCHITECTURE.md`](./ARCHITECTURE.md) — stack, diagrama, módulos novos e onde ficam os dados.

| Camada | Tecnologia |
|---|---|
| App desktop | Electron 41 + React/TypeScript + Redux, `electron-vite` |
| Banco local | LevelDB via `classic-level` — no Jolly, o banco chama-se **`jolly-db`** |
| Torrent | libtorrent via ponte C++ (`native/torrent-bridge`) + addon Rust |
| Nativo | Rust (`native/hydra-native`, NAPI): extração, screenshots, cloud save |
| Epic | Legendary embutido; cloud saves: Ludusavi embutido; extração: 7-Zip |
| Auth/API | Axios + JWT, refresh automático, deep link de login `jollylauncher://` |
| Update | `electron-updater` (GitHub — `davimikeben/jolly-launcher`) |
| Dados locais (Windows) | `%APPDATA%/Jolly Launcher/jolly-db/`, `secure-storage.json` (cifrado, `0600`), `vpn/configs/`, `Backups/jolly-local/`, `logs/` |

Fluxo de download: origem (API ou magnet/link manual) → guarda de VPN → download (libtorrent porta 5881 / HTTP / hoster / debrid) → **verificação SHA-256** antes de extrair → extração → detecção de executável/instalador → **confirmação do instalador** antes de rodar `setup.exe` → jogo na biblioteca, com playtime e achievements.

## 🛠️ Desenvolvimento

```bash
yarn install     # postinstall compila o addon Rust + prepara o Legendary
yarn dev         # modo desenvolvimento
yarn typecheck   # typecheck node + web
yarn test        # testes unitários (node --test)
yarn build       # typecheck + electron-vite build
yarn build:win   # build Windows (NSIS + portable)
```

## ✅ Status da validação

### v1.2.0 — Mega Atualização

- **Testes: 371 rodados, 371 passando, 0 falhando** (frente 4, [`TESTES-v1.2.md`](./TESTES-v1.2.md)): 253/253 em VPN e downloads e 118/118 de integração. A frente 3 rodou ainda 116 testes nos seus módulos (download manual 22, biblioteca 19, fallback 17, VPN 12, notificações/atalhos/Big Picture 46), com sobreposição parcial com os 118 de integração. A área B (catálogo/busca/biblioteca/temas) ficou bloqueada sem rodar nada — precisa de aprovação nomeando o passo.
- **Typecheck node + web: 0 erros** (fechamento de 2026-12-10, [`FECHAMENTO-v1.2.md`](./FECHAMENTO-v1.2.md) — antes eram 3 erros no node e 5 no web).
- **Lint: 0 erros, 78 warnings** (era 650 problemas na rodada da frente 4; os warnings restantes são `any` e `exhaustive-deps` pré-existentes).
- **Build final verificado:** `electron-vite build` exit 0 em 41 s, com a URL real da API embutida (`hydra-api-us-east-1.losbroxas.org` presente em `out/main/index.js`; `api.jollylauncher.dev` ausente) e título `Jolly Launcher`.
- **Runtime sob Xvfb:** o app abre e o catálogo carrega (Hot now com RDR2, Elden Ring, Cyberpunk 2077; hero Phantom Blade Zero), com a versão **v1.2.0** na barra da janela, na sidebar e no hero — ver o print no topo deste README. O crash do renderer ao navegar para a VPN **não reproduziu** no build novo (navegado 2×, renderer vivo). A imagem do hero e as capas ficam pretas na VM por causa do proxy TLS — no Windows, com internet normal, devem carregar.
- **Pendente no Windows:** `yarn build:win` (instalador `JollyLauncher-1.2.0-setup.exe` com o `.env` corrigido), testes de runtime (instalador, DPAPI, VPN real, login real com deep link `jollylauncher://`, download manual com magnet real).

### v1.1.0

- Typecheck node + web: **0 erros**. Testes dos módulos novos: **118/118 passando**. `electron-vite build`: **OK**. Sem `build:win` na VM Linux.

### v1.0.0

- Typecheck node + web: **0 erros**. Testes unitários dos módulos novos: **52/52 passando**. `electron-vite build`: **OK**.

---

## ⚠️ Limites honestos — leia antes de instalar

Só está listado aqui o que consta nos documentos do projeto:

- **Sem login, o download de 1 clique não funciona.** Catálogo, busca e sugestões funcionam sem login, mas `/games/{shop}/{id}/download-sources` sem autenticação devolve lista vazia (`[]`). Para magnets/links, é preciso conta Hydra + fontes de download cadastradas.
- **Login ainda precisa ser testado no Windows.** O login abre `https://auth.hydra.losbroxas.org` e volta por deep link `jollylauncher://` — o retorno por deep link no Windows não foi testado.
- **O Jolly NÃO tem servidor VPN próprio grátis.** A lista de servidores só mostra as configs (`.conf`/`.ovpn`) importadas pelo usuário.
- **FPS sempre nulo no overlay.** O overlay mostra CPU e RAM reais e GPU via `nvidia-smi` (só NVIDIA) — sem injeção no jogo, nenhum número de FPS é inventado. Sem GPU NVIDIA, não há leitura de GPU.
- **Backups de saves são locais.** O "Jolly Cloud" é backup **local** (via Ludusavi) — nada sai do PC. O servidor de nuvem próprio só chega na v2.0.
- **Sem sandbox para instaladores.** Um repack malicioso ainda pode rodar se você confirmar a execução. "Assinado" na checagem de assinatura digital não prova que é seguro.
- **Sem assinatura digital do instalador do Jolly.** O SmartScreen vai avisar ("editor desconhecido"). Baixe somente da release oficial.
- **Bugs B1–B6 de downloads não corrigidos na v1.2.0** (patches prontos, vão para a v1.3).
- **Tema claro:** o CSS do tema claro cobre o shell e as páginas principais; componentes com estilos de variáveis SCSS compiladas mantêm o visual escuro.
- **Traduções:** só pt-BR e EN estão completas. As chaves novas da v1.2.0 faltam em 31 idiomas (11 chaves do app principal) e 4 do Big Picture faltam em el, fr e vi. Relatório em `I18N-FALTAS-v1.2.md`.
- **Seção "Jogos grátis da Epic":** a API não expõe preço nem flag "grátis" — a seção mostra os destaques da loja Epic por popularidade, não uma lista comprovadamente gratuita.

---

## 🗺️ Roadmap

Ver [`ROADMAP.md`](./ROADMAP.md) — o resumo:

- **v1.3 (polimento, curto prazo):** aplicar os patches B1–B6 de downloads; renomear "Hydra Cloud" na UI; ícones próprios (`build/icon.icns`, `build/installerSidebar.bmp` — ainda são do Hydra); completar traduções nos 36 idiomas; mostrar o `sha256Status` na tela de Downloads; publicar o SHA-256 do instalador junto com a release.
- **v2.0 (independência do backend — o trabalho grande):** backend próprio (API) compatível com o cliente — catálogo, busca, `GET /games/{shop}/{objectId}/download-sources`, `POST /download-sources`, auth JWT — mais scraper/matching de repacks no servidor, cloud saves / perfil / social próprios, e apontar `MAIN_VITE_API_URL` / `MAIN_VITE_AUTH_URL` para o backend Jolly. Design + protótipo mínimo em [`BACKEND-PROPRIO.md`](./BACKEND-PROPRIO.md) (mock local na porta 3001, sem JWT real). Decisão de hospedagem e custos (servidor 24h, não é grátis como o cliente).
- **Fora do escopo (não fazer):** servidor VPN grátis próprio; sandbox de instaladores de repack; burlar assinatura/paywall do Hydra ou de qualquer serviço; baixar jogos piratas para teste.

---

## 📄 Licença e créditos

**Licença MIT** — ver [`LICENSE`](./LICENSE). O código original é do **Hydra Launcher (Los Broxas, 2024)**; as mudanças do Jolly estão em [`NOTICE.md`](./NOTICE.md).

O Jolly Launcher é um projeto independente, **sem vínculo com o Hydra Launcher ou com seus mantenedores**. "Hydra" e a marca original pertencem aos seus respectivos detentores. Projeto original: https://github.com/hydralauncher/hydra

---

## 📚 Documentos relacionados

- [`CHANGELOG.md`](./CHANGELOG.md) — histórico de versões (v1.0.0, v1.1.0, v1.2.0)
- [`RELEASE-v1.2.0.md`](./RELEASE-v1.2.0.md) — notas de lançamento da v1.2.0
- [`API-BLOQUEADA.md`](./API-BLOQUEADA.md) — investigação completa e evidências da correção da API
- [`API-URL-FINDINGS.md`](./API-URL-FINDINGS.md) — como as URLs reais foram descobertas
- [`API-NETWORK-TEST.md`](./API-NETWORK-TEST.md) — testes de rede da API
- [`API-ALTERNATIVAS.md`](./API-ALTERNATIVAS.md) — fontes alternativas de catálogo
- [`BACKEND-PROPRIO.md`](./BACKEND-PROPRIO.md) — design e protótipo do backend próprio (v2.0)
- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — arquitetura, stack e módulos
- [`SECURITY.md`](./SECURITY.md) — modelo de segurança e limites honestos
- [`ROADMAP.md`](./ROADMAP.md) — o que vem na v1.3 e na v2.0
- [`TESTES-v1.2.md`](./TESTES-v1.2.md) — plano e resultado dos testes da v1.2.0
- [`BUGFIXES-v1.2.md`](./BUGFIXES-v1.2.md) — bugs corrigidos na v1.2.0 (e `BUGFIXES-v1.2-downloads.md` — B1–B6, não aplicados)
- [`docs/UI-CHANGES.md`](./docs/UI-CHANGES.md) — mudanças de interface (v1.0/v1.1)
- [`docs/UI-CHANGES-v1.2.md`](./docs/UI-CHANGES-v1.2.md) — mudanças de interface da v1.2.0
- [`docs/vpn/VPN-GUIDE.md`](./docs/vpn/VPN-GUIDE.md) — guia da VPN (WireGuard/OpenVPN, ProtonVPN Free)
- [`NOTICE.md`](./NOTICE.md) — atribuição ao Hydra (MIT)
