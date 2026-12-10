# Jolly Launcher v1.2.0

> **Launcher de jogos para Windows, com interface própria premium, segurança reforçada e cliente VPN WireGuard + OpenVPN embutido.**
> Fork do [Hydra Launcher](https://github.com/hydralauncher/hydra) v4.4.3 (licença MIT) — ver [NOTICE.md](./NOTICE.md) para a atribuição.

![Jolly Launcher](./src/renderer/src/assets/jolly-logo.svg)

## O que é

O Jolly Launcher organiza sua biblioteca de jogos, baixa, extrai, instala e lança jogos, rastreia tempo de jogo e conquistas — como o Hydra — mas com interface própria, segurança melhor e cliente VPN embutido.

**Novidades da v1.2 — Mega Atualização** (ver [CHANGELOG.md](./CHANGELOG.md)): correção da API — o catálogo agora usa a API real do Hydra (`https://hydra-api-us-east-1.losbroxas.org`, auth em `https://auth.hydra.losbroxas.org`) em vez do domínio placeholder que deixava o catálogo vazio; **download manual** por magnet/link na página Downloads (sem precisar de conta Hydra); Home reescrita, catálogo e biblioteca mais completos, notificações, atalhos de teclado e Big Picture melhorado; 15 bugs corrigidos em Configurações/Auth/VPN/interface (túnel WireGuard com nome errado, kill-switch, país errado, overlay, login perdido no navegador externo); rebranding Hydra→Jolly concluído em Configurações e na UI visível em pt-BR (o que restou dizendo "Hydra" é intencional: Hydra Cloud, Hydra Classics e a atribuição MIT). **Atenção:** os 6 bugs de downloads documentados em [BUGFIXES-v1.2-downloads.md](./BUGFIXES-v1.2-downloads.md) têm patches prontos mas **não foram aplicados** nesta versão — vão para a v1.3.

**Novidades da v1.1** (ver [CHANGELOG.md](./CHANGELOG.md)): interface premium com glassmorphism, modo claro + escuro e mais temas, VPN com OpenVPN e troca de país em 1 clique, downloads com fila/prioridade/agendamento/limite de velocidade, importação GOG, gerenciador de mods, backups locais de saves, overlay de desempenho (CPU/RAM/GPU) e checagem de assinatura de instaladores.

## O que é (v1.0)

O Jolly Launcher organiza sua biblioteca de jogos, baixa, extrai, instala e lança jogos, rastreia tempo de jogo e conquistas — como o Hydra — mas com três diferenças principais:

1. **Interface própria Jolly** — tema escuro moderno com acento verde-limão `#A3E635` e laranja, logo próprio (J + sorriso), home, sidebar e downloads redesenhados. Detalhes em [docs/UI-CHANGES.md](./docs/UI-CHANGES.md).
2. **Segurança melhor** — tokens cifrados pelo Windows (DPAPI), verificação SHA-256 do download antes de extrair, confirmação antes de rodar qualquer instalador de terceiros, telemetria desligada por padrão. Detalhes em [SECURITY.md](./SECURITY.md).
3. **Cliente VPN embutido (WireGuard + OpenVPN, Windows)** — cliente WireGuard e OpenVPN com kill-switch no Firewall do Windows, proteção contra vazamento de DNS e guarda de torrent (pausa o torrent se a VPN cair). Lista de servidores por país a partir dos arquivos importados e troca de país em 1 clique. **O Jolly não inclui servidor VPN grátis próprio**: você importa um arquivo `.conf` (WireGuard) ou `.ovpn` (OpenVPN) do seu provedor (ProtonVPN, Mullvad, servidor próprio, etc.). Guia em [docs/vpn/VPN-GUIDE.md](./docs/vpn/VPN-GUIDE.md), incluindo como conseguir config grátis limitada de um provedor externo (ex.: ProtonVPN Free).

## Limitação honesta — leia antes de instalar

O catálogo de jogos agora usa a **API real do Hydra** (`.env`
corrigido em 2026-12-09: API
`https://hydra-api-us-east-1.losbroxas.org`, auth
`https://auth.hydra.losbroxas.org` — URLs extraídas do binário oficial
do Hydra v4.4.3 e testadas; o domínio placeholder anterior,
`api.jollylauncher.dev`, não existe e era o motivo do catálogo vazio).
Com isso, busca, destaques e sugestões do catálogo funcionam sem login.

O matching de repacks e o download com 1 clique, porém, **dependem do
backend fechado do Hydra**: sem autenticação, as opções de download
devolvem lista vazia. Ou seja, para baixar um repack pelo catálogo com
1 clique é preciso **conta Hydra + fontes de download cadastradas** na
conta. Sem isso, o Jolly v1.2.0 funciona com a biblioteca local, jogos
da Steam/Epic importados, executáveis próprios e **magnets/links
adicionados manualmente** (botão "Adicionar download" na página
Downloads — modal novo da v1.2.0, com validação de magnet/link e
suporte a debrid com token configurado).

Criar o backend próprio é o objetivo da **v2.0** — ver [ROADMAP.md](./ROADMAP.md).

## Instalar no Windows

Ainda não há release oficial do Jolly. Para usar agora, compile no Windows:

```powershell
# Requisitos: Node.js LTS + Yarn 1.x, toolchain Rust, Visual Studio Build Tools (C++)
git clone https://github.com/davimikeben/jolly-launcher
cd jolly-launcher
yarn install
yarn build:win
# Instalador em: release/JollyLauncher-1.2.0-setup.exe
```

> O build precisa ser feito **no Windows**. Nesta VM Linux só foi possível validar testes unitários e typecheck parcial — ver "Status do build" abaixo.
>
> **Importante (v1.2.0):** o instalador precisa ser recompilado com o
> `.env` corrigido (API `https://hydra-api-us-east-1.losbroxas.org`,
> auth `https://auth.hydra.losbroxas.org`). O exe da v1.1.0 tem o `.env`
> antigo embutido e o catálogo fica vazio nele. Confira o `.env` (ou
> `.env.example`) antes do `yarn build:win` — sem essas URLs, o
> catálogo não funciona.

### Instalar o WireGuard (para a VPN)

```powershell
# Como administrador:
.\scripts\windows\install-wireguard.ps1
```

Ou baixe o instalador oficial em https://www.wireguard.com/install/.

## Configurar a VPN

1. Gere um arquivo `.conf` WireGuard no seu provedor (ProtonVPN, Mullvad) ou no seu servidor próprio — guia passo a passo em [docs/vpn/VPN-GUIDE.md](./docs/vpn/VPN-GUIDE.md). Um exemplo comentado (com chaves falsas) está em [docs/vpn/EXEMPLO-wireguard.conf](./docs/vpn/EXEMPLO-wireguard.conf).
2. No Jolly: **Configurações → VPN → Importar arquivo .conf**.
3. Ligue **kill-switch** (bloqueia o tráfego fora do túnel) e **"Exigir VPN para torrent"** (o torrent só começa com a VPN conectada e pausa se ela cair).
4. Clique **Conectar**. O indicador na sidebar mostra Conectado + IP.

## Segurança — resumo

- Tokens de login cifrados pelo SO (DPAPI no Windows), nunca em texto no banco local.
- SHA-256 do download conferido antes da extração (quando a fonte informa o hash; sem hash, aviso explícito).
- Antes de rodar um `setup.exe` de repack, o Jolly mostra origem, tamanho e hash e pede confirmação — e dá para desligar a execução automática.
- Telemetria/Sentry **desligados por padrão** (Configurações → Geral → Privacidade e segurança).
- Aviso: um repack malicioso **ainda pode rodar se você confirmar**. O Jolly não tem sandbox — a segurança real depende da fonte do jogo. Ver [SECURITY.md](./SECURITY.md).

## Arquitetura

Ver [ARCHITECTURE.md](./ARCHITECTURE.md) — stack (Electron 41 + React/TS + Rust + libtorrent), diagrama, módulos novos (VPN, secure storage, verificação de download) e onde ficam os dados (`%APPDATA%/Jolly Launcher`, banco `jolly-db`).

## Desenvolvimento

```bash
yarn install     # postinstall compila o addon Rust + prepara o Legendary
yarn dev         # modo desenvolvimento
yarn typecheck   # typecheck node + web
yarn test        # testes unitários (node --test)
yarn build:win   # build Windows (NSIS + portable)
```

> **Notas de build/teste:** o `yarn install` travou nesta VM Linux (o
> `yarn` 1.22 ficou preso em "Fetching packages" por 10+ min); o
> `bun install --ignore-scripts` instalou as mesmas dependências do
> `yarn.lock` em ~95 s e foi o que permitiu validar o projeto aqui.
> No Windows, use o `yarn install` normal. O `yarn test` usa um hook
> de resolução em `scripts/ts-resolve-hooks.mjs` (registrado em
> `scripts/register-ts-node.mjs`): o ts-node/esm no Node 24 não resolve
> imports relativos sem extensão (`./types`), e o hook completa para
> `./types.ts` como o electron-vite faz no build. Só afeta os testes.

## Status da validação (VM Linux, 2026-12-07)

### v1.2.0 — Mega Atualização

- **Status: frentes 1–5 concluídas; zip final gerado (ver
  [RELEASE-v1.2.0.md](./RELEASE-v1.2.0.md)).**
  Testes: **371 rodados, 371 passando, 0 falhando** (frente 4,
  [TESTES-v1.2.md](./TESTES-v1.2.md)): 253/253 em VPN e downloads e
  118/118 de integração; a frente 3 rodou ainda 116 nos seus módulos.
  A área B (catálogo/busca/biblioteca/temas) ficou bloqueada sem rodar
  nada (execution-risk reemitido) — precisa de aprovação do Jaca
  nomeando o passo.
- **Verificado no fechamento:** imports `"../../register-event"` que
  quebravam o build corrigidos pela frente 3; `electron-vite build`
  passou (exit 0) após a correção. Typecheck completo não concluiu em
  nenhuma frente (OOM na VM, exit 137) e o lint tinha 650 problemas na
  rodada da frente 4 — rodar `npm run typecheck` e `lint --fix` com a
  VM livre antes do `yarn build:win`.
- **Verificado por leitura de código (2026-12-09):** `.env` com as
  URLs reais do Hydra; download manual ligado na página Downloads
  (`manual-download-modal.tsx` + `downloads.tsx`); correções de
  Settings/VPN aplicadas (`vpn-service.ts`: nome do túnel = id da
  config, `tmpConfPath`, migração de `interfaceName`); rebranding em
  pt-BR com só 6 valores "Hydra" restantes, todos intencionais;
  atalhos (Ctrl+K etc.) e `LargeGameCard` no Big Picture presentes no
  código. **Não aplicado:** patches B1–B6 de downloads
  (`setDownloadQueuePaused` continua sem iniciar o próximo item) —
  vão para a v1.3.
- [ ] `yarn build:win` no Windows: instalador `JollyLauncher-1.2.0-setup.exe` com o `.env` corrigido (API real do Hydra) — o exe da v1.1.0 não serve, tem o `.env` antigo embutido.
- [ ] Testes de runtime no Windows das novidades e correções das frentes 1–4 (VPN real, deep link de login, download manual com magnet real, notificações, atalhos, Big Picture, temas Ocean/Forest).

### v1.1

- [x] `tsc` node + web: **0 erros** (3 erros de variável não usada da v1.1 corrigidos na integração).
- [x] Testes unitários dos módulos novos da v1.1: **118/118 passando** (VPN OpenVPN/perfis, fila/agendamento/throttle de downloads, GOG, mods, backups locais, overlay de performance, assinatura de instalador, SHA-256, confirmação de instalador, secure storage).
- [x] `electron-vite build`: **OK** (main + preload + renderer gerados; foi preciso adicionar o alias `@types` no `main` do `electron.vite.config.ts`, pois os módulos novos importam valores reais de `@types`).
- [ ] `yarn build:win` completo: **só no Windows** — não tentado de novo aqui (a tentativa anterior foi parada pelo usuário após ~48 min travada no Linux).
- [ ] Testes de runtime no Windows: túnel OpenVPN real, troca de país, GOG real, overlay com/sem NVIDIA, assinatura digital e modo restrito — ver ROADMAP e SECURITY.md §8.

### v1.0

- [x] `tsc` node + web: **0 erros**.
- [x] Testes unitários dos módulos novos: **52/52 passando** (`yarn test`
      nos arquivos de VPN, secure storage, verificação SHA-256, confirmação
      de instalador, Steam e downloads).
- [x] `electron-vite build`: **OK** (main + preload + renderer gerados).

## Licença

MIT — ver [LICENSE](./LICENSE). O código original é do Hydra Launcher (Los Broxas, 2024); as mudanças do Jolly estão em [NOTICE.md](./NOTICE.md).
