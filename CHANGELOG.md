# Changelog — Jolly Launcher

## v1.2.0 — Mega Atualização — 2026-12-09

> Mega atualização de integração: reúne as correções e novidades das
> frentes 1–4. Os detalhes de cada frente estão (ou estarão) nas notas
> da frente correspondente — esta seção descreve a v1.2.0 em termos
> gerais e não inventa funcionalidade específica.

### Correção da API (a correção principal)

- **A API do Hydra nunca esteve bloqueada.** O `.env` apontava para
  `https://api.jollylauncher.dev`, um domínio placeholder que não
  existe — por isso o catálogo ficava vazio ("No results found").
- **URLs reais descobertas no binário oficial do Hydra v4.4.3**
  (strings ofuscadas decodificadas) e testadas com HTTP 200 e dados
  reais: API `https://hydra-api-us-east-1.losbroxas.org`, auth
  `https://auth.hydra.losbroxas.org`, checkout
  `https://checkout.hydralauncher.gg`.
- `.env` e `.env.example` corrigidos; o app ficou null-safe sem `.env`
  (não quebra mais no arranque).
- **Prova:** Jolly rebuildado e rodado sob Xvfb — a Home agora mostra
  Phantom Blade Zero, Red Dead Redemption 2 e Cyberpunk no "Hot now"
  (antes: "No results found"). Print:
  `screenshot-catalogo-funcionando.png`.
- **Atenção:** o exe v1.1.0 já compilado tem o `.env` antigo embutido —
  é preciso recompilar (`yarn build:win`) para o catálogo funcionar no
  PC. Detalhes em `API-BLOQUEADA.md`.
- **Limite honesto:** o catálogo (busca, destaques, sugestões)
  funciona sem login, mas o download com 1 clique de repack exige
  **conta Hydra + fontes de download cadastradas** — sem autenticação,
  `/games/{shop}/{id}/download-sources` devolve lista vazia. O backend
  próprio do Jolly continua sendo o objetivo da v2.0 (ver ROADMAP).

### VPN Melhorada (frente NOVIDADES)

- **Painel de status sempre visível**: Configurações → VPN mostra
  país/servidor atual, IP e tempo conectado ao vivo; a sidebar mostra
  país + tempo (`BR · 04:32`).
- **Teste de vazamento de IP/DNS** no painel (só com VPN conectada):
  compara o IP sem/com VPN e verifica se o DNS vazou — teste simples,
  não auditoria (não detecta WebRTC, IPv6 fora do túnel nem DNS fixo
  por aplicativo).
- **Reconexão automática** ganhou toggle na UI (antes ficava sempre no
  default) e mostra tentativa e próxima retry no painel; ao cair, os
  torrents continuam sendo pausados automaticamente.
- **Troca rápida de país em 1 clique** já existia e continua igual.
- **Limite honesto:** sem `.conf`/`.ovpn` importado do seu provedor
  não há o que conectar — o Jolly não tem servidor VPN próprio nem
  VPN grátis. Tudo acima requer teste real no Windows.

### Download manual (novo)

- **Adicionar download por magnet/link na página Downloads** (frente
  NOVIDADES): botão "Adicionar download" (também com a lista vazia)
  abre um modal onde o usuário cola um magnet ou link de hoster; a
  validação é feita por `validateManualUri`
  (`src/shared/manual-download.ts`) e o download vai pelo IPC que já
  existia (`startGameDownload` / `addGameToQueue`) — nenhum IPC novo.
  Sem login/catálogo, o jogo entra na biblioteca como `custom`, com o
  nome do magnet/arquivo — sem capa nem metadados da Steam. Debrid
  (Real-Debrid, Premiumize, AllDebrid, TorBox) exige o token
  configurado em Configurações; sem ele, o botão é bloqueado. O
  conteúdo do magnet (arquivos, tamanho) só aparece depois que o main
  baixa os metadados — o modal só valida a sintaxe. Isso é o que o
  Jolly oferece **sem** conta Hydra: magnets/links adicionados
  manualmente, além da biblioteca local e dos jogos Steam/Epic
  importados. Verificado no código
  (`src/renderer/src/pages/downloads/manual-download-modal.tsx`,
  ligado em `downloads.tsx`).

### Bugs corrigidos — Configurações, Auth, VPN e interface (frente 1, aplicados no código)

Detalhes, causas e como testar em `BUGFIXES-v1.2-settings.md`
e na consolidação `BUGFIXES-v1.2.md` (18 correções):

- **WireGuard (crítico): o túnel subia com o nome errado** — conectar
  sempre falhava ("O túnel não subiu após a instalação") e desconectar
  nunca removia o túnel (ficava roteando órfão). Causa: o
  `wireguard.exe /installtunnel` cria o túnel com o nome do arquivo
  `.conf`, mas o Jolly procurava um túnel `"JollyVPN"` que nunca
  existiu. Correção: o nome do túnel passa a ser o `id` da config
  (stem do arquivo guardado), o temporário com as chaves foi para
  `vpn/tmp/<id>.conf`, e `normalizeConfig()` migra configs antigas
  com `interfaceName` vazio ou `"JollyVPN"` — sem precisar reimportar.
  O DNS do túnel também passa a ser aplicado (antes o `netsh` mirava
  uma interface inexistente).
- **WireGuard: handshake de "1 hour ago" lido como 0 s** — túnel morto
  tratado como saudável.
- **WireGuard/OpenVPN: instalar o cliente com o app aberto não era
  detectado até reiniciar** — agora há re-detecção.
- **WireGuard: erro genérico "não instalado" quando só um dos dois
  binários existia** — erro agora diz qual binário falta.
- **Kill-switch: a preferência ficava LIGADA quando a ativação
  falhava no connect** — agora desliga junto com a falha.
- **VPN: país errado por falso positivo** — `"my-vpn"` virava Malásia
  e `"sign-in"` virava Índia na detecção de país pelo nome.
- **Overlay de desempenho:** status inicial sempre dizia "desligado";
  a seção do jogo nunca percebia que o jogo começou; duplo clique no
  toggle podia gravar o valor antigo.
- **Auth: login concluído no navegador externo era silenciosamente
  perdido** — agora a sessão é recuperada.
- **Home: trocar o idioma rápido mostrava destaques do idioma errado**
  (carrossel).
- **Atualização automática: falha do feed era silenciosa**
  (unhandled rejection) — agora é tratada e registrada.
- **Seletor de variantes de tema marcava a variante errada como
  ativa**; comentários desatualizados que documentavam o comportamento
  errado foram corrigidos.
- **Janela de login não aparecia (Windows, crítico)** — criada com
  `show: false` e só aparecendo no `ready-to-show`; se a página
  falhasse ao carregar, ficava invisível para sempre. Correção:
  `armAuthWindowShowFallback()` em `window-manager.ts` — `did-fail-load`
  mostra a janela + temporizador de 20 s.
- **Toggle "não persistia"** — `updateUserPreferences` fazia
  read-modify-write sem serialização; dois IPCs concorrentes apagavam
  a mudança um do outro. Correção: fila seriada.
- **Telemetria:** o texto prometia mais do que o toggle faz (Sentry só
  inicializa com DSN, que não há no `.env`) e não avisava que precisa
  reiniciar. Correção: `telemetry_enabled_hint` em pt-BR/en. Verificado:
  nenhum caminho grava `telemetryEnabled: true` por padrão — o padrão é
  `false`.

### Bugs corrigidos — Catálogo, Biblioteca e rebranding (frente 1)

Detalhes em `BUGFIXES-v1.2.md` (consolidação), `BUGFIXES-v1.2-catalogo.md`,
`BUGFIXES-v1.2-biblioteca.md` e `BUGFIXES-v1.2-rebranding.md`:

- **Busca do catálogo dava HTTP 400 (crítico)** — o Jolly enviava
  `shops: []` em todo `POST /catalogue/search`; a API rejeita array
  vazio. Correção: `shops` só entra no corpo quando há loja escolhida.
  Testado ao vivo: 200, `count: 220666`.
- **Texto do destaque duplicado/sobreposto na Home** — as imagens do
  Hero usavam `alt={game.description}`; com a imagem quebrada, o
  navegador renderizava o alt 2×. Correção: `alt=""`, logo só se
  existir, `onError` esconde imagem quebrada.
- **Chip "Epic" na Home esvaziava Hot / Top da semana / Games to
  beat** — o filtro era no cliente por `game.shop`; o servidor filtra
  `shops` por disponibilidade. Correção: Hot/Weekly passam a ser
  buscados via `POST /catalogue/search` com `shops: [loja]`.
- **Tempo de jogo do GOG nunca era lido** — todo jogo GOG importado
  entrava com 0h. Correção: novo `gog-galaxy-playtime.ts` lê
  `GameTimes` (`minutesInGame`) do `galaxy-2.0.db` via `node:sqlite`,
  e `syncGogGalaxyPlaytime()` corrige também os já importados. 10
  testes novos.
- **Biblioteca não atualizava quando só o playtime era sincronizado**
  — o evento `on-library-batch-complete` agora também é enviado quando
  o playtime muda.
- **Título do documento ainda "Hydra Launcher"** (janela/barra de
  tarefas) e **título do Big Picture ainda "Hydra Big Picture"** —
  corrigidos para Jolly; "Hydra" hardcoded em 15 chaves e 15
  ocorrências em TSX do Big Picture também corrigido. Versão unificada
  via `useAppVersion()` (fonte única: `package.json` = 1.2.0).

### Bugs de downloads — patches prontos, NÃO aplicados nesta versão

`BUGFIXES-v1.2-downloads.md` documenta 6 bugs com patches exatos, mas
**nenhum código foi editado e nenhum teste foi rodado nessa frente**
(bloqueio de execução do ambiente) — verificado no código em
2026-12-09: `DownloadOrchestrator.setDownloadQueuePaused` continua
só persistindo o estado, sem iniciar o próximo item, e
`verify-download.ts` não distingue arquivo ausente de pasta
multi-arquivos. Não liste estes como corrigidos:

- **B1 (ALTA):** retomar a fila pausada não inicia o próximo download.
- **B2 (MÉDIA):** download agendado dispara mesmo com a fila pausada;
  agendamento some se falhar.
- **B3 (ALTA, já conhecida):** limite de upload só persistido, nunca
  aplicado — o bridge de torrent só conhece
  `download_rate_limit` (causa raiz confirmada até o C++); a UI já
  avisa isso no tooltip.
- **B4 (MÉDIA/BAIXA):** entrada inválida no limite de velocidade apaga
  o limite silenciosamente.
- **B5 (MÉDIA/BAIXA):** verificação SHA-256 — arquivo esperado ausente
  vira `no-hash` e a extração prossegue.
- **B6 (BAIXA):** normalização do limite de download inconsistente.
- Gaps documentados (não são bugs): download manual — resolvido por
  outra frente (ver "Download manual" acima); SHA-256 quase nunca
  verifica de verdade porque a API não envia hash; hosters sem
  regressão. Aplicar os patches B1–B6 é tarefa da v1.3 (ver ROADMAP).

### Rebranding Hydra → Jolly em Configurações (e na UI visível)

- Varredura completa em `REBRANDING-SWEEP-v1.2.md`: as 71 chaves de
  Settings em pt-BR que diziam "Hydra" foram renomeadas para Jolly,
  assim como sidebar, detalhes do jogo, downloads, chat/perfil/
  conquistas e Big Picture (34 linhas em pt-BR).
- **O que restou dizendo "Hydra" em pt-BR é intencional e deve
  ficar:** "Hydra Cloud" (recurso do servidor Hydra), "Hydra
  Classics" (recurso do servidor), o nome oficial "Hydra" na
  atribuição MIT e nas mensagens sobre a API/servidor — o servidor
  continua sendo o Hydra. Verificado em
  `src/locales/pt-BR/translation.json` em 2026-12-09: só 6 valores
  com "Hydra", todos nesses casos.
- **Pendências de rebranding (v1.3):** renomear "Hydra Cloud" na UI
  para "Jolly Cloud" (ou nome próprio) e decidir a loja de temas
  (`THEME_WEB_STORE_URL` ainda aponta para o Hydra); `build/icon.icns`
  e `build/installerSidebar.bmp` ainda são do Hydra; outros idiomas
  além de pt-BR não foram varridos.

### Novidades

- **Notificações, atalhos de teclado e Big Picture melhorado (frente 3 — novidades):**
  centro de notificações dentro do app com 4 tipos novos (download
  concluído, jogo atualizado, VPN caiu, oferta de jogo grátis), cada um
  com liga/desliga próprio em Configurações → Notificações, notificação
  nativa do Electron quando suportada e fallback in-app (toast +
  `/notifications`); atalhos Ctrl+K, Ctrl+1..6, Ctrl+/, Ctrl+B e Esc,
  documentados no modal "Atalhos de teclado"; Big Picture com anel de
  foco visível de 3 px na navegação por teclado/comando e cards maiores
  (`LargeGameCard`). Detalhes em
  `docs/v1.2-novidades-notificacoes-atalhos-big-picture.md`.
- **Traduções:** relatório de faltas em `I18N-FALTAS-v1.2.md` — 11
  chaves novas do app principal faltam em 31 idiomas (0 em pt-BR) e 4
  chaves do Big Picture faltam em el, fr e vi (completas em es, pt-BR
  e ru). Só pt-BR e EN estão completas.

### Interface

- **Home reescrita** (`docs/UI-v1.2-home.md`): 3 categorias do
  catálogo carregam em paralelo (Hot, Weekly, Achievements), cada uma
  com loading próprio; seções novas — Continuando, Hot now, Top games
  of the week, Games to beat, Surprise me, Jogos grátis da Epic e
  Recentes; busca no topo da Home com sugestões (capa, título, loja,
  origem) e navegação por teclado; filtros rápidos por loja e gênero;
  estados vazios amigáveis.
- **Catálogo + Biblioteca** (`docs/UI-v1.2-catalogue-library.md`):
  filtro por loja (Steam/Epic) no catálogo, estado vazio com botão de
  limpar filtros; na biblioteca, filtro instalado/não instalado em 3
  estados, barra de estatísticas (total, instalados, horas, espaço) e
  botão Jogar/Instalar em todos os cards. Filtro por preço **não**
  implementado — a API não devolve preço.
- **Downloads + detalhes do jogo**
  (`docs/UI-v1.2-downloads-details.md`): cada item da fila mostra
  mais detalhes e estados; ficha rica na página do jogo.
- **Componentes compartilhados** (`docs/UI-v1.2-components.md`):
  `SearchBar`, `Skeleton` e `EmptyState` novos; `Badge`, `StarRating`,
  `GameCard`, `Toast` e `Modal` estendidos; sidebar e busca global
  melhoradas.
- **Settings em abas + temas novos** (`docs/UI-v1.2-settings-themes.md`):
  Settings com tablist WAI-ARIA (teclado, roving tabindex, tab bar
  horizontal em telas estreitas) e aba **Sobre** (versão via
  `useAppVersion()`, links e atribuição MIT); **2 temas novos: Jolly
  Ocean e Jolly Forest**; modo claro com contraste corrigido (selos
  `#65A30D` → `#4D7C0F`); animações globais com toggle **"Reduzir
  animações"** persistido; `:focus-visible` global e `aria-live` ao
  aplicar tema.
- Ver também `docs/UI-CHANGES.md` (v1.0/v1.1).

### Validação (fechamento da v1.2.0, 2026-12-10)

- **Testes: 371 rodados, 371 passando, 0 falhando** (frente 4,
  `TESTES-v1.2.md`): 253/253 em VPN e downloads (30 testes novos) e
  118/118 de integração (catálogo → detalhe → download mock, login/
  refresh, settings, temas). A frente 3 rodou ainda **116 testes nos
  seus módulos** (download manual 22, biblioteca 19, fallback 17, VPN
  12, notificações/atalhos/Big Picture 46), com sobreposição parcial
  com os 118 de integração. A área B (catálogo/busca/biblioteca/temas)
  da frente 4 ficou **bloqueada sem rodar nada** (execution-risk
  reemitido na sessão) — precisa de aprovação do Jaca nomeando o passo
  para destravar.
- **Typecheck/lint/build: NÃO PASSARAM na rodada da frente 4**
  (2026-12-09 23:03–00:45): typecheck node com 6 erros TS, lint com
  650 problemas (572 erros + 78 warnings, 565 de prettier
  auto-corrigíveis) e `electron-vite build` com 1 erro Rollup — causa
  raiz: 3 arquivos de `user-library` importando `"../../register-event"`
  em vez de `"../register-event"`. **Essa causa foi corrigida depois
  pela frente 3** (imports corrigidos + alias `@types` no
  `electron.vite.config.ts`) e o `electron-vite build` passou (exit 0).
  O typecheck completo não concluiu em nenhuma frente (OOM na VM, exit
  137) — rodar `npm run typecheck` e `lint --fix` com a VM livre antes
  do `yarn build:win`. O build final desta integração está em
  `VERIFICACAO-v1.2.md`.
- **Runtime sob Xvfb (frente 4):** app abre e catálogo carrega (Hot now
  com RDR2, Elden Ring, Cyberpunk 2077; hero Phantom Blade Zero), mas a
  versão só estava certa na barra da janela — sidebar e hero mostravam
  v1.1.0 no build da época e o `document.title` ainda era "Hydra
  Launcher" (corrigidos depois pela frente 1, ver "Bugs corrigidos"
  acima; o print novo com a versão certa ainda precisa ser refeito
  após o build final). Crash do renderer ao navegar para a VPN
  (recuperou sozinho) e GPU morreu 2× na VM — investigar no Windows.
- O `yarn build:win` no Windows continua sendo o passo final para
  gerar o instalador `JollyLauncher-1.2.0-setup.exe` — e é obrigatório
  para o catálogo funcionar no PC, porque o exe da v1.1.0 tem o `.env`
  antigo embutido.

### O que ficou para a v2.0 (não está na v1.2.0)

- **Backend próprio do Jolly** — catálogo, busca,
  `GET /games/{shop}/{objectId}/download-sources`,
  `POST /download-sources`, auth JWT e scraper/matching de repacks no
  servidor. Design + protótipo mínimo em `BACKEND-PROPRIO.md`
  (mock local na porta 3001, sem JWT real) e alternativas de catálogo
  em `API-ALTERNATIVAS.md` (Hydra Library, Steam Store API,
  CheapShark, RAWG/IGDB). Sem ele, o download com 1 clique de repack
  continua exigindo **conta Hydra + fontes de download cadastradas**.
- **Cloud saves / perfil / social próprios** (ou remoção clara dessas
  funções, em vez de apontar para o servidor do Hydra).
- **Download com 1 clique sem depender do Hydra** — consequência do
  backend próprio; até lá, o caminho sem conta Hydra é o download
  manual (magnet/link) desta versão.
- Apontar `MAIN_VITE_API_URL` / `MAIN_VITE_AUTH_URL` para o backend
  Jolly no build, e decisão de hospedagem e custos (servidor 24h).
  Ver ROADMAP.md.

## Correção da API — 2026-12-09 (não lançada, precisa recompilar o exe)

- **A API do Hydra nunca esteve bloqueada.** O `.env` apontava para `https://api.jollylauncher.dev`, um domínio placeholder que não existe — por isso o catálogo ficava vazio ("No results found").
- **URLs reais descobertas no binário oficial do Hydra v4.4.3** (strings ofuscadas decodificadas) e testadas: API `https://hydra-api-us-east-1.losbroxas.org`, auth `https://auth.hydra.losbroxas.org`, checkout `https://checkout.hydralauncher.gg`.
- `.env` e `.env.example` corrigidos; `src/main/constants.ts` ficou null-safe (sem `.env` o app não quebra mais no arranque).
- **Prova:** Jolly rebuildado e rodado sob Xvfb — a Home agora mostra Phantom Blade Zero, Red Dead Redemption 2 e Cyberpunk no "Hot now" (antes: "No results found"). Print: `screenshot-catalogo-funcionando.png`.
- **Atenção:** o exe v1.1.0 já compilado tem o `.env` antigo embutido — precisa recompilar (`yarn build:win`) para o catálogo funcionar no PC. Detalhes em `API-BLOQUEADA.md`.

## v1.1.0 — 2026-12-07

### Interface — muito mais bonita

- Design system premium: glassmorphism (cards com blur, bordas translúcidas), gradientes limão→laranja, animações suaves (fade-in, hover lift, progresso animado) e escala tipográfica nova.
- **Modo claro + modo escuro**: tema Jolly Light (fundo `#F6F7F9`, superfícies brancas) além do escuro padrão, com seletor em Configurações → Aparência.
- **Mais temas**: Jolly Midnight (azul-escuro) e Jolly Sunset (laranja/rosa), além do Jolly padrão.
- Home com **carrossel de destaques** (até 5 jogos, autoplay de 6 s, setas e dots; fallback de marca quando o catálogo não responde), sidebar em glass com item ativo em pill gradiente, downloads com barra de progresso em gradiente animado, porcentagem, velocidade e ETA.
- Novos assets: `jolly-hero.svg` e `jolly-pattern.svg`.

### VPN — melhor

- **OpenVPN**: importar `.ovpn`, conectar/desconectar, detecção de `openvpn.exe`. Sem OpenVPN instalado, erro claro com link oficial — nunca finge conexão.
- **Lista de servidores por país** a partir dos `.conf`/`.ovpn` importados e **troca de país em 1 clique** (`Conectar em <país>`).
- Kill-switch no Firewall do Windows e proteção de DNS mantidos nos dois protocolos.
- Guia atualizado (`docs/vpn/VPN-GUIDE.md`) com como conseguir config grátis limitada (ProtonVPN Free; Cloudflare WARP explicado como não importável).
- **Honestidade: o Jolly NÃO tem servidor VPN próprio grátis.** A lista só mostra configs importadas pelo usuário.

### Download — mais esperto

- Fila com **prioridade** (alta/normal/baixa), reordenação e pausa da fila inteira, persistida.
- **Pausa/retomada de verdade** com estado persistido (bytes, ranges, `fileIndices`); torrent retoma por peças, HTTP por `Range`.
- **Limite de velocidade** de download configurável (KB/s); limite de upload só persistido (o addon nativo v4.4.3 só expõe limite de download — a UI avisa).
- **Agendamento**: começar em horário marcado ou "de madrugada" (próximas 02:00); precisa do launcher aberto no horário.
- **Download seletivo**: escolher quais arquivos do torrent baixar (modal na página Downloads).

### Biblioteca e jogos

- **Importação GOG** (Galaxy): detecta jogos instalados pelos manifestos locais, importa sem duplicar, capa best-effort. Tempo de jogo do Galaxy não é lido (fica no SQLite sem driver no app) — o Jolly conta a partir da importação.
- **Gerenciador de mods**: pasta `<jogo>/mods/`, ativar/desativar renomeando com `.disabled`; não injeta mods nem descompacta `.zip`.
- **Backups locais de saves** ("Jolly Cloud" local, via Ludusavi): backup manual, listar, restaurar e apagar. É backup **local** — nada sai do PC; o servidor de nuvem próprio só chega na v2.0.
- **Emuladores**: atalhos para DuckStation, PCSX2, RPCS3, shadPS4, PPSSPP e Dolphin, com detecção do executável e atalho no desktop.
- **Overlay de desempenho**: CPU e RAM reais, GPU via `nvidia-smi` (só NVIDIA), toggle em Configurações e na página do jogo. **FPS sempre nulo** — sem injeção no jogo, nenhum número é inventado.

### Segurança

- **Checagem de assinatura digital** do instalador no Windows (PowerShell `Get-AuthenticodeSignature`); "assinado" não prova que é seguro.
- **Modo restrito**: nunca executa instalador automaticamente — abre a pasta do jogo.
- Documentado em `SECURITY.md`: o Jolly **NÃO tem sandbox/VM** para instaladores.
- Auto-update já apontava para `davimikeben/jolly-launcher` (confirmado); atalhos no desktop reaproveitados para emuladores.

### Validação

- Typecheck node + web: **0 erros**.
- Testes dos módulos novos da v1.1: **118/118 passando**.
- `electron-vite build`: **OK**.
- Não foi feito `build:win` aqui (a tentativa anterior foi parada pelo usuário após ~48 min no Linux); testes de runtime no Windows seguem pendentes (ver ROADMAP).

## v1.0.0 — 2026-12-07

Fork do Hydra v4.4.3 com identidade própria: tema Jolly (limão + laranja), tokens JWT no `safeStorage` (DPAPI), SHA-256 antes de extrair, confirmação de instalador de terceiros, telemetria desligada por padrão e cliente VPN WireGuard embutido. Typecheck 0 erros, 52/52 testes, `electron-vite build` OK.
