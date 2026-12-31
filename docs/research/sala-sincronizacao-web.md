# Pesquisa: Arquiteturas Gratuitas de Sala e Sincronização 1v1 na Web

**Contexto:** Ticket de pesquisa `#3` (`wayfinder:research`) — *Elinos Kombat*  
**Escopo:** Investigar, em fontes primárias oficiais, arquiteturas de custo zero mensal para volume casual (família e amigos) que conectem dois navegadores (PC e/ou celular, tanto no mesmo Wi-Fi quanto em redes distintas como 4G móvel + fibra doméstica) em uma **Sala** por código curto (ex.: 4 letras) ou link para disputar uma **Partida em Sala** 1v1 sem infraestrutura dedicada paga, bem como comparar modelos de sincronização 1v1 para combate 2D casual de botões diretos.

---

## Sumário Executivo

1. **WebRTC P2P sem TURN falha em redes móveis (4G/5G + CGNAT):** Embora `RTCDataChannel` em modo não ordenado e sem retransmissão (`{ ordered: false, maxRetransmits: 0 }`) ofereça semântica estilo UDP sem *Head-of-Line blocking* e conexão direta via mDNS (`< 5 ms`) quando ambos os aparelhos estão no mesmo Wi-Fi doméstico, a travessia apenas com STUN público gratuito falha quando há **NAT Simétrico** (padrão recorrente em CGNAT de operadoras 4G/5G e provedores de fibra no Brasil). Para atingir confiabilidade próxima de 100% em P2P entre 4G e fibra, um relé **TURN** (RFC 8656) é obrigatório.
2. **Existe TURN gratuito generoso, mas exige emissor de credenciais efêmeras:** O **Cloudflare Realtime TURN** inclui **1.000 GB/mês gratuitos** de tráfego de saída (suficiente para centenas de milhares de **Partidas em Sala** apenas de dados, embora exija cartão cadastrado no perfil de cobrança por uso e um endpoint backend/Worker para emitir credenciais temporárias sem vazar a chave secreta). O **Metered OpenRelay** oferece **20 GB/mês gratuitos** com teto rígido (*hard cap*), mas embutir credenciais fixas em frontend puramente estático expõe a cota a abuso externo.
3. **WebSockets via Cloudflare Workers + Durable Objects (SQLite) eliminam falhas de NAT a custo zero e sem cartão:** No **Workers Free Plan** (sem exigir cartão de crédito e sem pausa por inatividade), cada **Sala** de 4 letras mapeia deterministicamente para um Durable Object (`idFromName(codigo)`). Como a cobrança aplica razão **20:1** para mensagens WebSocket recebidas e **isenta 100% das mensagens enviadas**, a cota gratuita de `100.000` requisições/dia equivale a **até 2.000.000 de mensagens WebSocket recebidas por dia** (suportando de ~90 a >500 **Partidas em Sala** completas por dia dependendo da taxa de envio), com *WebSocket Hibernation* zerando o consumo de duração enquanto os **Jogadores** aguardam na **Sala**. Em contrapartida, o tráfego roda sobre TCP (sujeito a *Head-of-Line blocking* sob perda de pacotes) e passa pelo PoP de borda da Cloudflare (ex.: São Paulo/Rio, adicionando ~15–40 ms mesmo se os dois aparelhos estiverem no mesmo Wi-Fi).
4. **Cuidado operacional com BaaS gratuitos e sinalizadores públicos:** O plano gratuito do **Supabase** (200 conexões simultâneas, 2 milhões de mensagens/mês no Realtime Broadcast) **pausa o projeto automaticamente após 7 dias sem atividade no banco PostgreSQL**, o que interrompe jogos casuais de fim de semana. O **PeerJS Cloud (`0.peerjs.com`)** e os relays públicos do **Trystero** (Nostr/BitTorrent/MQTT) dispensam backend próprio, mas operam em infraestrutura pública compartilhada **sem SLA** (e continuam precisando de TURN para 4G). O **Firebase Realtime Database (Spark)** possui teto rígido gratuito (100 conexões simultâneas, 10 GB/mês) sem pausa de 7 dias, servindo bem apenas para sinalização SDP/ICE.
5. **Sincronização 1v1:** Para lançamento rápido ou MVP, **Host Autoritativo** tem a menor complexidade de código (reaproveita a lógica de **Partida no Mesmo Aparelho**, sem exigir determinismo matemático estrito), porém impõe assimetria de `1 RTT` (`20–80 ms`, ou 2 a 5 frames a 60 Hz) nos comandos do **Jogador** convidado. **Lockstep com Input Delay** sofre congelamentos visíveis (*freezes*) sob jitter de 4G ou retransmissão TCP. Já um **Rollback Netcode Simplificado** (estado lógico puro em aritmética inteira/ponto fixo separado da renderização, buffer circular de ~8–12 frames) entrega resposta simétrica quase instantânea (`0–2 frames` de atraso local) e absorve oscilações de `20–80+ ms` sem travar a **Partida**.

---

## 1. Opções de Transporte, Sinalização e Travessia de NAT (Planos Gratuitos)

### 1.1. WebRTC DataChannels P2P (`RTCDataChannel`)

A especificação WebRTC permite abrir canais de dados bidirecionais ponto a ponto entre dois navegadores sobre **SCTP encapsulado em DTLS sobre UDP** ([RFC 8831 — WebRTC Data Channels](https://www.rfc-editor.org/rfc/rfc8831), [MDN `RTCDataChannel`](https://developer.mozilla.org/en-US/docs/Web/API/RTCDataChannel)). Uma única `RTCPeerConnection` pode multiplexar dois canais simultâneos para uma **Partida em Sala**:

- **Canal de combate (estilo UDP — baixa latência):** configurado com `pc.createDataChannel("combat", { ordered: false, maxRetransmits: 0 })` ([MDN `RTCPeerConnection.createDataChannel()`](https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDataChannel)). Pacotes perdidos não bloqueiam a entrega dos frames seguintes (*zero Head-of-Line blocking*), ideal para envio contínuo de estados de botões ou snapshots de 60 Hz.
- **Canal de controle da Sala (confiável e ordenado):** configurado com `{ ordered: true }` (padrão), garantindo entrega ordenada para seleção de **Lutador**, início/fim de **Round** e revanche.

#### Comportamento em Mesmo Wi-Fi vs. 4G Móvel + Fibra Doméstica (NAT/CGNAT)

O protocolo **ICE** ([RFC 8445](https://www.rfc-editor.org/rfc/rfc8445)) coleta candidatos de rede e testa pares de conectividade nesta ordem de prioridade:

1. **Mesmo Wi-Fi doméstico (Candidatos `host` via mDNS):** Para proteger a privacidade e não expor IPs privados da LAN ao JavaScript, navegadores modernos ofuscam candidatos locais com nomes **mDNS** efêmeros (`<uuid>.local`) ([RFC 8828 / IETF WebRTC mDNS](https://datatracker.ietf.org/doc/html/draft-ietf-rtcweb-mdns-ice-candidates), [MDN WebRTC Connectivity](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity)). Quando dois aparelhos estão no mesmo roteador Wi-Fi doméstico (sem *AP Client Isolation*), o mDNS resolve localmente e o tráfego flui diretamente via UDP na rede local com **latência `< 2–5 ms`** e consumo zero de banda externa durante o **Round**.
2. **Redes distintas com NAT Cone / Port-Restricted (Candidatos `srflx` via STUN):** Servidores **STUN** públicos gratuitos ([RFC 8489](https://www.rfc-editor.org/rfc/rfc8489)), como os do Google (`stun:stun.l.google.com:19302`) ou da Cloudflare (`stun:stun.cloudflare.com:3478` — gratuito e ilimitado conforme [Cloudflare Realtime TURN Docs](https://developers.cloudflare.com/realtime/turn/)), apenas informam ao navegador qual IP:porta público o roteador abriu para aquela requisição.
3. **O gargalo do 4G móvel e CGNAT (NAT Simétrico -> exigência de TURN):** Operadoras móveis 4G/5G e grande parte dos provedores de fibra residenciais brasileiros operam sob **CGNAT** (*Carrier-Grade NAT*), frequentemente com **NAT Simétrico** — onde o gateway aloca uma porta externa diferente para *cada par IP:porta de destino* ([MDN WebRTC Connectivity](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity), [RFC 8445](https://www.rfc-editor.org/rfc/rfc8445)). Assim, a porta descoberta junto ao servidor STUN **não coincide** com a porta exigida para receber pacotes do outro **Jogador**. Sem um servidor **TURN** ([RFC 8656](https://www.rfc-editor.org/rfc/rfc8656)) para intermediar os pacotes UDP/TCP, **a conexão P2P falha completamente** em combinações comuns de celular 4G + Wi-Fi residencial.

#### Opções de TURN com Plano Gratuito

| Provedor TURN | Franquia Gratuita Oficial | Exige Cartão / Backend? | Adequação para *Elinos Kombat* | Fonte Primária |
| :--- | :--- | :--- | :--- | :--- |
| **Apenas STUN público** (Google / Cloudflare STUN) | Ilimitado (`$0`) | Não / Não | **Insuficiente sozinho:** funciona em mesmo Wi-Fi e NATs abertos, mas falha em 4G com NAT Simétrico. | [Cloudflare STUN/TURN](https://developers.cloudflare.com/realtime/turn/) / [RFC 8489](https://www.rfc-editor.org/rfc/rfc8489) |
| **Cloudflare Realtime TURN** | **1.000 GB (1 TB) / mês** de saída gratuita (compartilhados com SFU; entrada gratuita; excedente `$0,05/GB`) | **Sim** (método de pagamento no perfil Cloudflare) e **Sim** (endpoint/Worker para gerar credenciais efêmeras via API REST) | **Excelente escala:** uma **Partida em Sala** de 3 min (só dados, ~10 KB/s) consome ~1,8 MB (`> 500.000` **Partidas**/mês na franquia grátis). | [Cloudflare Realtime Pricing](https://developers.cloudflare.com/realtime/pricing/) / [Generate TURN Credentials](https://developers.cloudflare.com/realtime/turn/generate-credentials/) |
| **Metered OpenRelay / Managed TURN** | **20 GB / mês** no OpenRelay (ou **500 MB / mês** no painel Managed Free Trial); *hard cap* sem cobrança surpresa; portas 80 e 443 UDP/TCP/TLS | Não exige cartão; credenciais estáticas no frontend são possíveis, mas vulneráveis a extração/abuso de cota | **Viável para protótipo/uso restrito:** 20 GB cobrem milhares de **Partidas** 1v1 de dados, mas chave exposta em app 100% estático pode esgotar a cota se terceiros copiarem. | [Metered OpenRelay](https://www.metered.ca/tools/openrelay/) / [Metered STUN/TURN Pricing](https://www.metered.ca/stun-turn/) |

#### Opções Gratuitas de Sinalização WebRTC (Código Curto de 4 Letras ou Link)

O WebRTC não define protocolo de descoberta ([RFC 8831](https://www.rfc-editor.org/rfc/rfc8831)): os dois navegadores precisam trocar descrições **SDP** (*offer/answer*) e candidatos **ICE** ao entrar na **Sala** (ex.: código `KMBT` ou URL `?sala=KMBT`).

1. **PeerJS Cloud Server (`0.peerjs.com`):**
   - **Como funciona:** O criador da **Sala** registra um Peer ID determinístico derivado do código curto (ex.: `elinos-kombat-sala-KMBT`) no servidor público padrão `0.peerjs.com`, e o convidado chama `peer.connect("elinos-kombat-sala-KMBT")` ([PeerJS Docs](https://peerjs.com/docs/), [PeerServer Cloud](https://peerjs.com/peerserver), [GitHub `peers/peerjs`](https://github.com/peers/peerjs)).
   - **Limites e riscos:** Gratuito e sem cadastro, permitindo hospedagem 100% estática (ex.: GitHub Pages / Cloudflare Pages). Contudo, os próprios mantenedores documentam que `0.peerjs.com` é infraestrutura comunitária compartilhada **sem SLA**, sujeita a instabilidades, limites de taxa não contratuais e colisão de IDs caso o prefixo não seja único ([GitHub `peers/peerjs-server`](https://github.com/peers/peerjs-server)).
2. **Trystero (`dmotz/trystero`):**
   - **Como funciona:** Biblioteca *serverless* que agrupa pares via `joinRoom({ appId: "elinos-kombat" }, "KMBT")` usando redes públicas intercambiáveis — relays **Nostr**, trackers WebSocket **BitTorrent**, brokers **MQTT**, ou integrações Firebase/Supabase — com hash SHA-256 do tópico e criptografia AES-256-GCM dos pacotes SDP/ICE ([GitHub `dmotz/trystero`](https://github.com/dmotz/trystero), [trystero.dev](https://trystero.dev/)).
   - **Limites e riscos:** Zero backend e `$0`, mas depende da disponibilidade e latência de relays/trackers públicos de terceiros (que não oferecem SLA, podem levar `1–5 s` no *handshake* inicial e ocasionalmente sofrem bloqueio por extensões/firewalls corporativos). Assim como o PeerJS, **não resolve NAT Simétrico sem servidor TURN configurado em `rtcConfig`**.
3. **Firebase Realtime Database (Plano Spark Gratuito — apenas sinalização):**
   - **Como funciona:** O criador grava o SDP *offer* e candidatos ICE em `/salas/KMBT` (com regras de expiração/sobrescrita) e escuta a resposta; após a abertura do `RTCDataChannel`, ambos chamam `goOffline()` para liberar a conexão com o Firebase.
   - **Limites oficiais:** **100 conexões simultâneas**, **1 GB** de armazenamento e **10 GB/mês** de download, com teto rígido gratuito (*hard cap*, `$0`, sem cartão e **sem pausa por inatividade de 7 dias**) ([Firebase Pricing](https://firebase.google.com/pricing), [Firebase RTDB Limits](https://firebase.google.com/docs/database/usage/limits)). Como a conexão dura apenas os `~2–5 segundos` da negociação da **Sala**, 100 conexões simultâneas suportam até 50 **Salas** pareando no exato mesmo instante.
4. **Supabase Realtime Broadcast (Plano Free — apenas sinalização):**
   - **Limites oficiais:** **200 conexões simultâneas**, **2 milhões de mensagens/mês**, **100 mensagens/s** e payload de 256 KB ([Supabase Pricing](https://supabase.com/pricing), [Supabase Realtime Quotas](https://supabase.com/docs/guides/realtime/quotas)).
   - **Risco crítico para uso casual:** Projetos no Plano Free do Supabase **são pausados automaticamente após 7 dias sem atividade de consultas ao banco PostgreSQL** ([Supabase Going into Prod / Free Tier](https://supabase.com/docs/guides/platform/going-into-prod), [Supabase Pricing](https://supabase.com/pricing)) — e tráfego puramente em WebSocket Broadcast não impede a pausa, exigindo reativação manual no painel caso a família fique uma semana sem jogar.

---

### 1.2. WebSockets via Edge / Serverless Gratuito (Relé de Sala sem P2P)

Nesta arquitetura, os dois aparelhos **não** estabelecem conexão P2P entre si: ambos abrem uma conexão **WebSocket** (`wss://`, [RFC 6455](https://www.rfc-editor.org/rfc/rfc6455)) padrão na porta 443 contra uma instância de **Sala** na borda (*Edge*).

- **Vantagem estrutural em redes móveis:** Como ambos os navegadores fazem apenas uma conexão HTTPS/WSS de saída para um IP público na porta 443, **não existe travessia de NAT, CGNAT ou NAT Simétrico** — funciona de forma idêntica em Wi-Fi doméstico, 4G/5G móvel e redes restritas, sem STUN e sem TURN.

#### Cloudflare Workers + Durable Objects (SQLite) no Workers Free Plan

A Cloudflare disponibiliza **Durable Objects com backend SQLite** diretamente no **Workers Free Plan** (`$0/mês`, **sem exigir cartão de crédito** e sem pausa por inatividade) ([Durable Objects Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/), [Workers Plans](https://developers.cloudflare.com/workers/platform/pricing/)).

- **Mapeamento direto de código de 4 letras:** `const id = env.SALA.idFromName("KMBT")` roteia globalmente os dois **Jogadores** para a **mesma instância single-threaded em memória** daquela **Sala**, instanciada automaticamente no data center da Cloudflare mais próximo da primeira requisição (ex.: PoPs brasileiros como São Paulo/GRU ou Rio/GIG, podendo também receber `{ locationHint: "sam" }` para América do Sul) ([Durable Objects Location Hints](https://developers.cloudflare.com/durable-objects/reference/data-location/)).
- **Cotas gratuitas oficiais (diárias, reiniciadas às 00:00 UTC):**
  - **Requisições:** **100.000 requisições cobráveis / dia** ([Durable Objects Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/), [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/)).
  - **Razão 20:1 para mensagens WebSocket:** Para fins de cota/cobrança, **cada 20 mensagens WebSocket recebidas pelo Durable Object contam como apenas 1 requisição**, e **mensagens WebSocket enviadas pelo Durable Object aos navegadores (bem como pings de protocolo) são gratuitas (0 requisições)** ([Durable Objects Pricing — WebSockets](https://developers.cloudflare.com/durable-objects/platform/pricing/)). Na prática, isso equivale a **até 2.000.000 de mensagens WebSocket recebidas por dia** no plano gratuito!
  - **Duração de computação e WebSocket Hibernation:** Inclui **13.000 GB-s / dia** (~28,2 horas/dia de objeto ativo em memória de 128 MB). Além disso, usando a **WebSocket Hibernation API** (`this.ctx.acceptWebSocket(ws)`), períodos ociosos (ex.: **Jogador** aguardando o amigo digitar o código da **Sala** ou escolhendo **Lutador**) **não consomem duração cobrável** ([Durable Objects WebSockets Best Practices](https://developers.cloudflare.com/durable-objects/best-practices/websockets/), [Durable Objects Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/)).
  - **SQLite embutido:** **5 milhões de linhas lidas / dia**, **100.000 linhas escritas / dia** e **5 GB** armazenados ([Durable Objects Limits](https://developers.cloudflare.com/durable-objects/platform/limits/)). Como o estado de combate de uma **Sala** efêmera vive em memória RAM (ou usa `ws.serializeAttachment()` apenas para metadados de hibernação), o consumo de linhas SQLite durante um **Round** é zero.
  - **Comportamento ao atingir o limite:** Teto rígido gratuito (*hard cap*) — se a cota diária for excedida, novas operações retornam erro até `00:00 UTC`, sem gerar fatura ([Durable Objects Pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/)).
- **Capacidade prática para *Elinos Kombat*:**
  - Se dois **Jogadores** enviarem pacotes continuamente a **60 Hz** (`120 msg/s` recebidas pelo objeto), uma **Partida em Sala** intensa de 3 minutos gera `21.600` mensagens recebidas = **`1.080` requisições cobráveis** (razão 20:1), permitindo **~92 Partidas completas por dia (~2.760/mês)** a custo zero.
  - Se o protocolo enviar inputs agrupados a **30 Hz** ou **apenas quando o estado dos botões mudar** (+ *heartbeat* leve, média ~15–20 msg/s por **Jogador**), o consumo cai para **`180–540` requisições por Partida**, permitindo **185 a 550+ Partidas completas por dia** gratuitamente.

#### Status do PartyKit (`partyserver`) e do Supabase Realtime Broadcast como Relé de Jogo

- **PartyKit / PartyServer:** A plataforma hospedada própria do PartyKit foi descontinuada (encerrada em outubro de 2026), migrando oficialmente para bibliotecas open-source mantidas pela Cloudflare — **`partyserver`** — que rodam diretamente na conta Cloudflare do desenvolvedor sobre **Workers + Durable Objects SQLite**, herdando exatamente os limites gratuitos acima ([PartyKit Website](https://www.partykit.io/), [GitHub `cloudflare/partykit`](https://github.com/cloudflare/partykit)).
- **Supabase Realtime Broadcast como transporte do Round:** Inadequado como transporte principal de 60 Hz no plano gratuito por três motivos documentados ([Supabase Realtime Quotas](https://supabase.com/docs/guides/realtime/quotas)): (1) limite global de taxa de **100 mensagens/segundo** no projeto gratuito (uma única **Sala** enviando a 60 Hz de cada lado já estoura `120 msg/s`); (2) cada mensagem enviada em Broadcast conta `1 envio + N entregas` (`2` mensagens descontadas da franquia mensal de 2 milhões a cada pacote 1v1); e (3) **pausa automática após 7 dias sem uso do PostgreSQL** ([Supabase Pricing](https://supabase.com/pricing)).

---

### 1.3. Tabela Comparativa: Arquiteturas Gratuitas de Sala e Transporte

| Arquitetura | Custo Mensal e Exigências | Confiabilidade em 4G + Fibra (CGNAT) | Latência no Mesmo Wi-Fi | Latência em Redes Distintas (Brasil) | Limites Reais do Plano Gratuito | Principais Riscos / Trade-offs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A. WebRTC P2P + Sinalização Pública (PeerJS / Trystero) + Apenas STUN** | `$0` (100% estático, sem cartão) | **Baixa/Média** (falha em NAT Simétrico no 4G) | **Excelente (`< 5 ms`)** via mDNS local + UDP | **Ótima (`20–60 ms`)** *quando conecta*, sem salto intermediário | Sem teto rígido, mas sem SLA nos servidores públicos | Falha silenciosa de conexão para familiares no 4G; dependência de `0.peerjs.com` ou relays públicos sem garantia. |
| **B. WebRTC P2P + Worker/DO (Sinalização + Credencial) + Cloudflare TURN** | `$0` na franquia, mas **exige cartão** para habilitar Realtime TURN | **Muito Alta (~99%+)** (P2P direto ou fallback TURN UDP/TCP/TLS) | **Excelente (`< 5 ms`)** via mDNS local + UDP | **Ótima (`20–60 ms` P2P / `30–80 ms` via TURN)** | `100k req/dia` no Worker + **1.000 GB/mês** de TURN grátis (`$0,05/GB` após) | Exige cartão cadastrado na Cloudflare (sem *hard cap* nativo no TURN caso haja abuso) e maior código de negociação ICE. |
| **C. WebSockets Puros via Cloudflare Workers + Durable Objects (SQLite)** | **`$0` absoluto** (sem cartão, *hard cap*, sem pausa de 7 dias) | **Máxima (~100%)** (HTTPS/WSS porta 443 padrão, imune a NAT Simétrico) | **Boa (`15–40 ms`)** (vai até o PoP Cloudflare BR e volta) | **Boa (`25–80 ms`)** via PoP Cloudflare na América do Sul | `100k req/dia` (**2M msg WS/dia** na razão 20:1; saída grátis) + `13k GB-s/dia` | Rodar sobre **TCP** (perda de pacote gera *Head-of-Line blocking* de ~1 RTT); não aproveita rota LAN direta no mesmo Wi-Fi. |
| **D. Híbrida: Cloudflare DO WebSocket (Sinalização + Fallback) + WebRTC DataChannel** | **`$0` absoluto** (sem cartão, *hard cap*) | **Máxima (~100%)** (usa WebRTC UDP quando STUN/mDNS conecta; cai para o próprio WS do DO se 4G bloquear P2P!) | **Excelente (`< 5 ms`)** via WebRTC mDNS | **Ótima (`20–60 ms` P2P UDP)** ou **Boa (`30–80 ms` fallback WS no DO)** | Mesma cota do Workers Free (`2M msg WS/dia` só usadas pelas **Salas** em fallback 4G!) | Adiciona uma camada fina de abstração de transporte (`send`/`onMessage`), mas entrega o melhor dos mundos sem cartão de crédito. |
| **E. Supabase Realtime Broadcast** | `$0` (sem cartão, *hard cap*) | **Alta** (WebSocket porta 443) | **Média (`20–90 ms` conforme região AWS)** | **Média (`30–100 ms`)** | `200 conexões`, `2M msg/mês`, **máx. `100 msg/s`** | **Projeto pausa após 7 dias sem uso do banco SQL**; teto de `100 msg/s` inviabiliza múltiplos **Rounds** a 60 Hz. |

> **Destaque arquitetural (Opção C vs. Opção D):** Começar pela **Opção C (Cloudflare Workers + Durable Objects WebSocket)** exige o menor código de infraestrutura possível, custa `$0` sem cartão de crédito, resolve o código de 4 letras nativamente (`idFromName`) e conecta 100% dos celulares 4G. Se futuramente desejar-se latência sub-5 ms no mesmo Wi-Fi e eliminação de *Head-of-Line blocking* TCP na maioria das **Partidas em Sala**, o **mesmo** canal WebSocket do Durable Object já serve como canal de sinalização SDP/ICE para fazer *upgrade* transparente para `RTCDataChannel` (`{ ordered: false, maxRetransmits: 0 }`), mantendo o próprio WebSocket do Durable Object como *fallback* gratuito (substituindo o servidor TURN pago/com cartão!) quando o 4G tiver NAT Simétrico (**Opção D**).

---

## 2. Modelos de Sincronização 1v1 para Combate 2D Casual na Web

Em um jogo de luta 2D a `60 Hz` (`1 frame = 16,67 ms`) onde cada **Jogador** aciona ataques básicos, **Arma** e **Poder** por botões diretos, a percepção de responsividade depende de dois fatores: **atraso de comando local** (*input lag* entre apertar o botão e ver o próprio **Lutador** iniciar o golpe) e **consistência visual** (ausência de congelamentos da **Arena** ou cortes bruscos de animação).

Abaixo comparam-se os três modelos clássicos documentados na literatura primária de *game networking* ([Glenn Fiedler — Gaffer On Games](https://gafferongames.com/), [Tony Cannon — GGPO](https://www.ggpo.net/) / [GitHub `pond3r/ggpo`](https://github.com/pond3r/ggpo)) e frente às regras de determinismo do JavaScript ([ECMA-262 Specification](https://tc39.es/ecma262/)).

### 2.1. Modelo 1: Host Autoritativo (Simulação Centralizada no Criador da Sala)

O criador da **Sala** (Host / **Jogador** 1) executa sozinho a simulação de 60 Hz do **Round** (física na **Arena**, colisões de golpes, **Arma**, tempo de recarga de **Poder**, dano e cronômetro). O convidado (**Jogador** 2) envia apenas o estado de seus botões ao Host e renderiza os *snapshots* e eventos recebidos ([Glenn Fiedler — State Synchronization / Snapshot Interpolation](https://gafferongames.com/post/snapshot_interpolation/)).

- **Complexidade de implementação:** **Baixa.** Reaproveita quase integralmente o motor da **Partida no Mesmo Aparelho**. Não exige determinismo entre motores JS distintos (ex.: V8 no Android vs. JavaScriptCore no iPhone), pois apenas o navegador do Host calcula a verdade do **Round**.
- **Latência percebida:**
  - **No mesmo Wi-Fi (WebRTC `< 5 ms`):** Imperceptível para ambos (`< 1 frame` de diferença).
  - **Na internet brasileira (`20–80 ms` RTT, ou via WebSocket Edge):** O Host joga com **`0 ms`** de atraso. Já o convidado, sem predição local, sofre **`1 RTT` completo** (+ eventual buffer de interpolação de 1–2 frames) antes de ver seu **Lutador** agir: em `50–80 ms` de RTT, são **3 a 5 frames (`50–83 ms`) de atraso exclusivo para o convidado** (chegando a `6–9 frames` em picos de jitter do 4G), criando vantagem perceptível para o criador da **Sala**.
  - *Mitigação parcial:* Adicionar um atraso artificial curto (ex.: 2 frames) ao próprio Host equilibra a justiça competitiva em **Partidas** casuais, embora reduza a sensação imediata dos botões do Host. Se o convidado tentar prever localmente seus próprios movimentos e golpes para esconder o RTT, precisará reconciliar erros de predição (hitstun/bloqueio), aproximando a complexidade da de um *rollback* sem seus benefícios simétricos.

### 2.2. Modelo 2: Lockstep Determinístico com Input Delay Fixo ou Adaptativo

Ambos os navegadores executam a mesma simulação passo a passo. O comando apertado no frame `F` é agendado para executar no frame `F + d` (onde `d` é o *input delay* em frames, ex.: `2` ou `3` frames) e transmitido ao oponente. Nenhum aparelho pode avançar para o frame `F + d` enquanto não receber o comando do oponente para aquele frame ([Glenn Fiedler — Deterministic Lockstep](https://gafferongames.com/post/deterministic_lockstep/)).

- **Complexidade de implementação:** **Média.** A banda consumida é mínima (poucos bytes por frame), e não há código de salvar/restaurar estado. Contudo, exige **determinismo matemático bit a bit** entre os dois aparelhos: na especificação ECMAScript ([ECMA-262 Clause 6.1.6.1 `Number`](https://tc39.es/ecma262/#sec-ecmascript-language-types-number-type) e [Clause 4.4.1 *implementation-approximated* / `Math`](https://tc39.es/ecma262/#sec-implementation-approximated)), operações aritméticas básicas IEEE 754 `binary64` (`+`, `-`, `*`, `/`) são estritamente especificadas, mas funções transcendentais como `Math.sin`, `Math.cos`, `Math.atan2` e `Math.pow` são **aproximadas pela implementação** e podem divergir nos bits menos significativos entre motores/arquiteturas (x86 vs. ARM). Portanto, a lógica do **Round** deve usar **aritmética inteira ou de ponto fixo** (ex.: posições em subpixels inteiros `1 px = 256 unidades`), tabelas de consulta se houver ângulos, e gerador pseudoaleatório (PRNG) com semente sincronizada, sem jamais depender de `deltaTime` flutuante de `requestAnimationFrame`.
- **Latência percebida e fragilidade no 4G / TCP:**
  - Com RTT estável de `30–60 ms`, um *input delay* de `2 a 3 frames` (`33–50 ms`) é simétrico e perfeitamente aceitável para jogo casual.
  - **Problema grave em 4G e WebSockets (TCP):** Qualquer pico de jitter no 4G ou retransmissão TCP (*Head-of-Line blocking*) que atrase um pacote além da janela `d` **congela imediatamente a Arena e os comandos de ambos os Jogadores** (*stutter/freeze*), quebrando o ritmo do combate.

### 2.3. Modelo 3: Rollback Netcode Simplificado (Estilo GGPO)

Evolução do modelo determinístico criada para jogos de luta ([Tony Cannon — GGPO](https://www.ggpo.net/), [GitHub `pond3r/ggpo`](https://github.com/pond3r/ggpo)): ambos os navegadores rodam a simulação determinística de 60 Hz **sem esperar** pelo pacote remoto. Se o comando do oponente para o frame `F` ainda não chegou, a simulação avança imediatamente prevendo que o oponente manteve os mesmos botões do frame `F - 1` (opcionalmente combinada com `1` ou `2` frames de *input delay* local fixo). Quando o pacote real do frame `F` chega (ex.: 2 ou 3 frames depois) e difere da predição, o motor restaura o snapshot local salvo no frame `F - 1`, injeta os comandos reais e re-simula instantaneamente (`F`, `F+1`, ..., `F_atual`) no mesmo ciclo antes de desenhar a **Arena**.

- **Complexidade de implementação (em projeto 2D novo):** **Média-Alta, porém enxuta quando projetada desde o início.** Em um jogo de luta 2D casual com apenas 2 **Lutadores** e poucos projéteis de **Arma**/**Poder**, o estado completo de um frame cabe em um objeto plano minúsculo (`< 512 bytes` de inteiros/booleanos). Re-simular `4 a 8 frames` de caixas de colisão AABB 2D em JavaScript leva **menos de `0,05 ms`** (fração ínfima do orçamento de `16,67 ms` do frame). Os requisitos arquiteturais são três:
  1. **Estado puro desacoplado de apresentação:** Toda a verdade do **Round** vive em uma estrutura pura (`GameState`), avançada exclusivamente por `nextState = step(prevState, inputP1, inputP2)` com inteiros/ponto fixo (respeitando [ECMA-262](https://tc39.es/ecma262/)).
  2. **Buffer circular de estado e inputs:** Guardar os últimos `N` estados (ex.: `15–30 frames`) e últimos comandos confirmados/previstos, enviando em cada pacote os últimos `k` frames de input redundantes (ex.: últimos 5 frames em 10 bytes) para que uma perda de pacote UDP seja recuperada automaticamente no pacote seguinte.
  3. **Tratamento de efeitos colaterais (Áudio/VFX):** Sons de impacto e efeitos visuais de **Poder** não devem disparar diretamente dentro de `step()` durante frames re-simulados, mas sim ser derivados da comparação entre o estado apresentado ao **Jogador** ou agendados por ID único de evento (`evento_golpe_id`) para não tocarem duas vezes num *rollback*.
- **Latência percebida:**
  - **Excelente e simétrica em todos os cenários:** Tanto no mesmo Wi-Fi quanto em `20–80 ms` de internet brasileira (e até em picos de `100–130 ms` no 4G ou *Head-of-Line blocking* pontual de WebSocket), **o jogo nunca congela** e os botões locais respondem em `0 a 2 frames` (`0–33 ms`). Como ataques básicos, golpes de **Arma** e **Poder** em jogos de luta possuem *frames de preparação (startup)* (ex.: 4 a 10 frames antes da caixa de acerto ativar), uma correção de `2 a 4 frames` consome apenas os primeiros frames de início da animação do oponente, tornando o *rollback* visualmente quase invisível.

---

### 2.4. Tabela Comparativa: Modelos de Sincronização 1v1

| Critério | 1. Host Autoritativo | 2. Lockstep + Input Delay | 3. Rollback Simplificado (GGPO) |
| :--- | :--- | :--- | :--- |
| **Complexidade de Código** | **Baixa** (reutiliza loop local; sem determinismo cross-browser nem re-simulação) | **Média** (exige determinismo estrito inteiro/ponto fixo; sem snapshot rollback) | **Média-Alta** (exige determinismo estrito + estado puro serializável + separação de áudio/VFX) |
| **Latência no Mesmo Wi-Fi (`< 5 ms` P2P / `~20 ms` WS)** | Host: `0 ms` \| Convidado: `~5–25 ms` (`0–2 frames`, quase imperceptível) | Simétrica: `1 frame` (`16,7 ms`) | Simétrica: `0–1 frame` (`0–16,7 ms`) |
| **Latência em Internet BR (`20–80 ms` RTT)** | **Assimétrica:** Host `0 ms` vs. Convidado `30–85+ ms` (`2–5 frames` de peso nos botões) | Simétrica: `2–3 frames` (`33–50 ms`), porém **trava** em picos de jitter | **Simétrica:** `1–2 frames` (`16–33 ms`), **sem travar**; `0–2 frames` de ajuste de animação |
| **Resiliência a 4G Móvel e WebSocket (TCP)** | **Média** (picos atrasam comandos/snapshots do convidado, sem travar o Host) | **Ruim** (qualquer pacote atrasado no 4G ou TCP congela a **Arena** para ambos) | **Excelente** (absorve jitter de 4G e atrasos pontuais de TCP sem congelar os comandos locais) |
| **Justiça Competitiva entre Jogadores** | Desigual (favorece quem criou a **Sala**, salvo se aplicar delay artificial no Host) | Igualitária (ambos têm o mesmo delay e mesmos travamentos) | Igualitária (ambos têm resposta imediata e simétrica) |
| **Risco de Dessincronização (*Desync*)** | **Nulo** (o Host envia periodicamente o estado autoritativo) | **Alto se usar `float`/`Math.*`**; nulo se usar inteiros + checksum periódico | **Alto se usar `float`/`Math.*`**; nulo se usar inteiros + checksum periódico |

---

## 3. Síntese de Recomendações Baseadas nas Evidências

1. **Para infraestrutura de Sala (código de 4 letras / link) a custo zero real (sem cartão e sem pausa de 7 dias):**
   - **Cloudflare Workers + Durable Objects (SQLite) no Workers Free Plan** destaca-se como fundação: resolve descoberta de **Sala** por código curto (`idFromName`), suporta até **2 milhões de mensagens WebSocket recebidas/dia** (graças à razão 20:1 e saída gratuita), usa *WebSocket Hibernation* para espera gratuita na **Sala** e funciona em 100% das redes 4G/CGNAT sem TURN.
   - **Evolução opcional para P2P UDP sem custo de TURN:** O próprio WebSocket do Durable Object pode trocar SDP/ICE para tentar abrir um `RTCDataChannel` (`{ ordered: false, maxRetransmits: 0 }`) direto entre os navegadores (ganhando `< 5 ms` via mDNS no mesmo Wi-Fi e UDP sem *Head-of-Line blocking* quando o NAT permitir), mantendo o WebSocket do Durable Object como *fallback* automático e gratuito para os casos de NAT Simétrico no 4G.
2. **Para arquitetura do motor da Partida e sincronização:**
   - Independentemente de começar com **Host Autoritativo** (para validar um protótipo rápido) ou ir direto para **Rollback Simplificado**, **projetar o motor do Round desde o dia 1 como uma função pura determinística em inteiros (`step(state, input1, input2) -> nextState`) totalmente separada da renderização e do áudio** mantém a porta aberta para Rollback Netcode com retrabalho quase zero — e evita os congelamentos do Lockstep puro sobre conexões 4G e WebSockets.

---

## Referências Primárias

- **WebRTC, DataChannels, ICE, STUN, TURN e mDNS:**
  - IETF RFC 8831 — *WebRTC Data Channels*: https://www.rfc-editor.org/rfc/rfc8831
  - IETF RFC 8445 — *Interactive Connectivity Establishment (ICE)*: https://www.rfc-editor.org/rfc/rfc8445
  - IETF RFC 8489 — *Session Traversal Utilities for NAT (STUN)*: https://www.rfc-editor.org/rfc/rfc8489
  - IETF RFC 8656 — *Traversal Using Relays around NAT (TURN)*: https://www.rfc-editor.org/rfc/rfc8656
  - IETF Draft — *Using Multicast DNS to protect privacy when exposing ICE candidates*: https://datatracker.ietf.org/doc/html/draft-ietf-rtcweb-mdns-ice-candidates
  - IETF RFC 6455 — *The WebSocket Protocol*: https://www.rfc-editor.org/rfc/rfc6455
  - MDN Web Docs — `RTCPeerConnection.createDataChannel()`: https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/createDataChannel
  - MDN Web Docs — `RTCDataChannel` (`ordered`, `maxRetransmits`): https://developer.mozilla.org/en-US/docs/Web/API/RTCDataChannel
  - MDN Web Docs — *WebRTC Connectivity (NAT, STUN, TURN)*: https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Connectivity
- **Cloudflare Workers, Durable Objects, PartyKit e Realtime TURN:**
  - Cloudflare Docs — *Durable Objects Pricing (Free Plan SQLite, WebSocket 20:1 ratio, Hibernation)*: https://developers.cloudflare.com/durable-objects/platform/pricing/
  - Cloudflare Docs — *Durable Objects Limits*: https://developers.cloudflare.com/durable-objects/platform/limits/
  - Cloudflare Docs — *Durable Objects WebSockets Best Practices (Hibernation API)*: https://developers.cloudflare.com/durable-objects/best-practices/websockets/
  - Cloudflare Docs — *Durable Objects Data Location (`locationHint`)*: https://developers.cloudflare.com/durable-objects/reference/data-location/
  - Cloudflare Docs — *Workers Plans & Limits (Free Plan 100k req/day, 10ms CPU)*: https://developers.cloudflare.com/workers/platform/limits/
  - Cloudflare Docs — *Cloudflare Realtime Pricing (TURN 1,000 GB/month free)*: https://developers.cloudflare.com/realtime/pricing/
  - Cloudflare Docs — *Cloudflare Realtime TURN Service & Generating Credentials*: https://developers.cloudflare.com/realtime/turn/ e https://developers.cloudflare.com/realtime/turn/generate-credentials/
  - PartyKit / Cloudflare PartyServer — Site Oficial e Repositório: https://www.partykit.io/ e https://github.com/cloudflare/partykit
- **Outras Plataformas Gratuitas de Sinalização, BaaS e TURN:**
  - Metered.ca — *OpenRelay Free TURN Server (20 GB/month)* e *STUN/TURN Pricing*: https://www.metered.ca/tools/openrelay/ e https://www.metered.ca/stun-turn/
  - PeerJS — *PeerJS Docs*, *PeerServer Cloud (`0.peerjs.com`)* e Repositórios Oficiais: https://peerjs.com/docs/ , https://peerjs.com/peerserver , https://github.com/peers/peerjs e https://github.com/peers/peerjs-server
  - Trystero — Documentação Oficial e Repositório (`dmotz/trystero`): https://trystero.dev/ e https://github.com/dmotz/trystero
  - Firebase — *Firebase Pricing (Spark Plan)* e *Realtime Database Usage & Limits*: https://firebase.google.com/pricing e https://firebase.google.com/docs/database/usage/limits
  - Supabase — *Supabase Pricing (Free Plan & 7-day inactivity pause)* e *Realtime Quotas*: https://supabase.com/pricing e https://supabase.com/docs/guides/realtime/quotas
- **Sincronização Multiplayer e Determinismo em JavaScript:**
  - TC39 / ECMA-262 — *ECMAScript Language Specification (`Number` IEEE 754 & `implementation-approximated` Math)*: https://tc39.es/ecma262/
  - Tony Cannon — *GGPO Rollback Networking SDK*: https://www.ggpo.net/ e https://github.com/pond3r/ggpo
  - Glenn Fiedler (Gaffer On Games) — *Deterministic Lockstep* e *Snapshot Interpolation*: https://gafferongames.com/post/deterministic_lockstep/ e https://gafferongames.com/post/snapshot_interpolation/
