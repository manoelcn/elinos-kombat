# Pesquisa de Motores e Bibliotecas 2D Web em TypeScript para o Elinos Kombat

> **Escopo da investigação:** Comparação técnica baseada em fontes primárias (especificações W3C/WHATWG, MDN Web Docs, documentações e repositórios oficiais) entre **Canvas 2D puro (HTML5 API)**, **PixiJS (v8) + game loop próprio**, **Phaser (v3)**, **Kaplay (v3001)** e **Excalibur.js (v0.30+)** para sustentar **Partidas** 2D em pixel art (1 contra 1 em melhor de 3 **Rounds**), tanto em **Partida no Mesmo Aparelho** quanto em **Partida em Sala**, em navegadores desktop e mobile (iOS Safari e Android Chrome).

---

## 1. Tabela Comparativa Sintética

| Critério | Canvas 2D Puro (HTML5 API) | PixiJS (v8) + Loop Próprio | Phaser (v3.87–v3.90) | Kaplay (v3001) | Excalibur.js (v0.30+) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Papel arquitetural** | API nativa de desenho 2D do navegador | Biblioteca de renderização GPU (WebGL2/WebGPU + fallback Canvas) | Motor completo monolítico (*batteries-included*) | Motor 2D leve baseado em composição funcional de componentes | Motor 2D completo orientado a objetos / ECS |
| **Nitidez de Pixel Art** | `ctx.imageSmoothingEnabled = false` + CSS `image-rendering: pixelated` + `Math.round` manual (atenção: resize do `<canvas>` reseta o contexto) | `TextureStyle.defaultOptions.scaleMode = 'nearest'` + `roundPixels: true` + `antialias: false` | `pixelArt: true` + `roundPixels: true` no `GameConfig` | `crisp: true` + `texFilter: "nearest"` em `KAPLAYOpt` | `pixelArt: true` em `EngineOptions` (inclui shader *sub-pixel* dedicado) |
| **Escala Responsiva em Paisagem** | Manual via CSS (`aspect-ratio` / *flexbox*) + `ResizeObserver` / `visualViewport` | Manual via `renderer.resize()` ou escala do `Container` da **Arena** + CSS *letterbox* | Nativa pronta via `ScaleManager` (`Phaser.Scale.FIT` + `CENTER_BOTH`) | Nativa pronta via `letterbox: true` + `width`/`height` fixos da **Arena** | Nativa pronta via `DisplayMode.FitScreen` / `FitContainer` |
| **Multi-touch Mobile (Direcional + Golpes)** | Nativo via W3C `PointerEvent` (`pointerId` + `setPointerCapture`) ou `TouchEvent` + CSS `touch-action: none` | Nativo via `EventSystem` (`FederatedPointerEvent.pointerId`) sem limite artificial de toques + CSS `touch-action: none` | Requer configuração explícita: padrão aloca só 1 toque (`activePointers` precisa ser `>= 3` ou `addPointer`) | **Armadilha:** `touchToMouse: true` (padrão) colapsa toques em 1 cursor; exige usar `onTouchStart`/`Move`/`End` crus | Nativo via `engine.input.pointers` (W3C Pointer Events com índices estáveis `at(index)`) |
| **Fixed Timestep Determinístico** | 100% controlado pelo código do projeto (acumulador fixo desacoplado de `requestAnimationFrame`) | 100% controlado pelo código do projeto (`autoStart: false` + `renderer.render()` manual) | **Acoplado:** `Scene.update` roda em taxa variável (`rAF`), mesmo com `arcade.fps` fixo | Possui `onFixedUpdate()` (60 Hz), mas preso ao loop interno de `rAF` (sem avanço manual de *tick*) | Possui `fixedUpdateFps: 60` + interpolação gráfica e `TestClock.step()`, mas acoplado a `ex.Engine` |
| **Simulação Pura / Headless (`Partida em Sala`)** | **Excelente:** estado dos **Lutadores** e da **Arena** 100% puro em TS; roda em Node.js sem DOM e suporta *rollback*/*lockstep* | **Excelente:** estado 100% puro em TS separado dos `Sprite`s; roda em Node.js sem DOM e suporta *rollback*/*lockstep* | **Difícil:** `Phaser.HEADLESS` exige DOM (`jsdom`); corpos `Arcade` dificultam *snapshot*/*rollback* | **Inviável com objetos do motor:** `kaplay()` exige `<canvas>`/WebGL no boot; obriga duplicar/separar estado | **Restrito no Node.js:** `ex.Engine` exige DOM/Canvas (`#2759`); exige desacoplar simulação dos `ex.Actor`s |
| **Tamanho do Bundle (min + gzip)** | **0 kB** (0 dependências) | **~115–125 kB** (8 microdependências internas no `package.json`; suporta *tree-shaking*) | **~348–401 kB** (~1,2–1,5 MB minificado; 0 dependências externas, pacote monolítico) | **~55–65 kB** (~180–200 kB minificado; 0 dependências externas) | **~161 kB** (~622 kB minificado; 0 dependências externas; ESM *tree-shakeable*) |
| **Qualidade da Tipagem TypeScript** | Nativa (`lib.dom.d.ts`), estrita e estável | **1ª classe:** código-fonte 100% em TypeScript 5+ | **Secundária:** código-fonte em JavaScript com `phaser.d.ts` gerado via JSDoc | **1ª classe:** escrito em TypeScript com inferência de componentes | **1ª classe:** escrito 100% em TypeScript desde a origem |
| **Curva de Complexidade** | API mínima, mas exige criar *spritesheets*, animações, áudio e efeitos (*hit flash*/*tint*) na mão | Baixa-média: resolve GPU, *spritesheets*, animações e *tint* sem impor arquitetura | Média-alta: API vasta com muitos subsistemas ociosos para combate 1v1 em **Arena** única | Muito baixa para protótipos locais; atrito alto ao sair do caminho padrão (multi-touch e rede) | Baixa-média: API ergonômica e bem documentada, porém opinativa sobre ciclo de vida de entidades |

---

## 2. Requisitos Transversais da Plataforma Web (Desktop e Mobile)

Independentemente da biblioteca escolhida, as especificações Web impõem três regras fundamentais para um combate 2D em pixel art no iOS Safari e no Android Chrome:

1. **Bloqueio de gestos nativos do navegador para Multi-touch (`touch-action: none`):**
   Por padrão, navegadores mobile interceptam o segundo toque simultâneo (ex.: segurar o direcional virtual com o polegar esquerdo e acionar ataque básico, **Arma** ou **Poder** com o polegar direito) para iniciar gestos de *pinch-to-zoom* ou rolagem do *viewport*, disparando `pointercancel` para a aplicação. A especificação W3C Pointer Events determina o uso de `touch-action: none` no elemento interativo, combinado no iOS WebKit com `user-select: none` e `-webkit-touch-callout: none` para impedir seleção e menu de toque longo.
   - Fontes primárias:
     - W3C Pointer Events Level 3 (`touch-action` e `pointercancel`): https://www.w3.org/TR/pointerevents3/#the-touch-action-css-property
     - MDN `touch-action`: https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action
     - MDN `Element.setPointerCapture()`: https://developer.mozilla.org/en-US/docs/Web/API/Element/setPointerCapture

2. **Escalonamento CSS do elemento `<canvas>` (`image-rendering: pixelated`):**
   Quando a resolução lógica interna da **Arena** (ex.: `320x180` ou `480x270` em proporção 16:9 paisagem) é ampliada via CSS para ocupar o *viewport* do aparelho, o compositor do navegador aplica interpolação bilinear ao elemento `<canvas>` a menos que a propriedade CSS `image-rendering: pixelated` esteja declarada.
   - Fonte primária: MDN `image-rendering`: https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering

3. **Comportamento de `requestAnimationFrame` em diferentes taxas de atualização e abas em segundo plano:**
   Conforme a especificação HTML / MDN, `window.requestAnimationFrame()` dispara na taxa nativa do *display* do aparelho (60 Hz, 90 Hz, 120 Hz ProMotion/Android, 144 Hz desktop) e **pausa completamente** quando a aba perde foco. Por isso, a simulação de um **Round** (cronômetro, *hitboxes*, recarga de **Poder**) nunca deve depender de contagem de chamadas de `requestAnimationFrame` nem de deltas variáveis sem passo fixo, especialmente durante uma **Partida em Sala**.
   - Fonte primária: MDN `Window.requestAnimationFrame()`: https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame

---

## 3. Análise Detalhada por Tecnologia

### 3.1. Canvas 2D Puro (HTML5 API)

#### Renderização de Pixel Art e Modo Paisagem
- **Nitidez:** Configurada via `ctx.imageSmoothingEnabled = false` no `CanvasRenderingContext2D`, combinada com CSS `image-rendering: pixelated` no `<canvas>` e arredondamento inteiro (`Math.round` / `Math.floor`) nas coordenadas de `ctx.drawImage()` para evitar *sub-pixel blurring*.
- **Armadilha da especificação HTML ao redimensionar:** De acordo com o algoritmo *set bitmap dimensions* do HTML Living Standard, qualquer atribuição a `canvas.width` ou `canvas.height` limpa o buffer e **reseta todo o estado do contexto 2D para os padrões de fábrica**, fazendo `imageSmoothingEnabled` voltar silenciosamente para `true`. Na prática, para pixel art, o padrão mais seguro e performático é manter `canvas.width` e `canvas.height` fixos na resolução lógica da **Arena** (ex.: `480x270`) e escalar apenas as dimensões CSS do `<canvas>` com *letterbox*/*pillarbox* calculado via `ResizeObserver` / `window.visualViewport` em modo paisagem.
- **Limitação gráfica em combate:** O Canvas 2D não possui *tinting* acelerado por hardware direto em `drawImage` (como piscar um **Lutador** em branco ao receber dano de **Arma** ou colorir efeitos de **Poder**); isso exige composições extras com `globalCompositeOperation = 'source-atop'` em um `OffscreenCanvas` auxiliar.

#### Multi-touch Mobile
- Usa diretamente a API nativa `PointerEvent` do DOM (`pointerdown`, `pointermove`, `pointerup`, `pointercancel`), rastreando cada dedo ativo em um `Map<number, PointerState>` indexado por `event.pointerId`.
- Chamar `canvas.setPointerCapture(event.pointerId)` garante que, se o polegar do **Jogador** escorregar para fora da área do direcional virtual durante o **Round**, os eventos `pointermove` e `pointerup` continuem chegando sem perda de estado. Alternativamente, os botões virtuais mobile podem ser elementos HTML/CSS posicionados sobre o `<canvas>`, recebendo `PointerEvent` diretamente cada um com seu `setPointerCapture`.

#### Passo de Tempo Fixo (*Fixed Timestep*) e `Partida em Sala`
- **Desacoplamento máximo:** A lógica da **Partida** (máquina de estados dos **Lutadores**, caixas de colisão AABB de golpes básicos, alcance da **Arma**, energia/recarga de **Poder** e tempo do **Round**) é escrita em TypeScript puro (`simularTick(estado, entradas)`), sem importar nada do DOM.
- O loop de navegador usa apenas um acumulador clássico (`PASSO_MS = 1000 / 60`), executando `while (acumulador >= PASSO_MS) { simularTick(...); acumulador -= PASSO_MS; }` antes de `renderizar(ctx, estado)`.
- Para **Partida em Sala**, a mesma função `simularTick` pode rodar de forma idêntica nos dois aparelhos conectados à **Sala** (*lockstep* ou *rollback*, bastando clonar o objeto puro de estado da **Partida** e reexecutar *ticks*) ou em um processo Node.js *headless* sem nenhum *shim* de navegador, além de permitir testes unitários em Vitest que simulam um **Round** inteiro de 90 segundos (5.400 *ticks*) em poucos milissegundos.

#### Bundle, TypeScript e Complexidade
- **Bundle:** `0 kB` externos, zero dependências.
- **TypeScript:** Tipagem oficial do DOM (`lib.dom.d.ts`).
- **Complexidade:** Baixa no começo, porém exige construir internamente o carregador de *atlas/spritesheets*, o controlador de quadros de animação dos **Lutadores**, o gerenciador de efeitos sonoros (Web Audio API) e o mapeamento de coordenadas do *viewport* para a **Arena**.

#### Fontes Primárias (Canvas 2D / Web Specs)
- HTML Living Standard — *Canvas 2D Context (`imageSmoothingEnabled` & bitmap reset on resize)*: https://html.spec.whatwg.org/multipage/canvas.html#image-smoothing e https://html.spec.whatwg.org/multipage/canvas.html#concept-canvas-set-bitmap-dimensions
- MDN `CanvasRenderingContext2D.imageSmoothingEnabled`: https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/imageSmoothingEnabled
- MDN `Pointer events` & Multi-touch interaction: https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events/Multi-touch_interaction
- MDN `VisualViewport` (barras dinâmicas em navegadores mobile): https://developer.mozilla.org/en-US/docs/Web/API/VisualViewport

---

### 3.2. PixiJS (v8) + Game Loop Próprio

#### Renderização de Pixel Art e Modo Paisagem
- **Nitidez:** Na v8, o PixiJS substituiu constantes globais antigas por `TextureStyle`. Definir `TextureStyle.defaultOptions.scaleMode = 'nearest'` antes de carregar os recursos via `Assets.load()` força filtragem *nearest-neighbor* em todas as texturas e *spritesheets* dos **Lutadores** e da **Arena**. Além disso, a opção `roundPixels: true` (configurável globalmente em `app.init({ roundPixels: true, antialias: false })` ou em `autoDetectRenderer`) arredonda as coordenadas de vértices para inteiros na matriz de renderização, eliminando artefatos subpixel.
- **Modo Paisagem:** O PixiJS não impõe um gerenciador opinativo de *letterbox*; mantém-se a resolução lógica da **Arena** (escalando o `Container` raiz ou mantendo o buffer fixo com CSS `image-rendering: pixelated` e *flexbox*/*aspect-ratio*, exatamente como no Canvas 2D), ganhando aceleração WebGL2/WebGPU em lote (*sprite batching*), `AnimatedSprite` pronto para folhas de *sprites*, `BitmapText` para fontes pixeladas e `sprite.tint` instantâneo na GPU para feedback visual de golpes, **Arma** e **Poder**.

#### Multi-touch Mobile
- O `EventSystem` do PixiJS v8 implementa um modelo federado estilo DOM sobre W3C Pointer Events (`FederatedPointerEvent`). Basta definir `botao.eventMode = 'static'` nos elementos interativos da interface no canvas e escutar `pointerdown`, `globalpointermove`, `pointerup` e `pointerupoutside`, diferenciando cada dedo simultâneo por `event.pointerId` (ou usar um overlay HTML sobre o canvas para os controles virtuais mobile, deixando o PixiJS focado apenas em desenhar a **Arena** e os **Lutadores**). Não há limite pré-alocado de ponteiros.

#### Passo de Tempo Fixo (*Fixed Timestep*) e `Partida em Sala`
- **Desacoplamento total idêntico ao Canvas 2D puro:** Por ser estritamente uma biblioteca de renderização (e não um motor com física acoplada), o PixiJS permite desligar completamente seu relógio interno:
  - Passando `autoStart: false` em `app.init({ autoStart: false })` e parando o `Ticker.shared` (`Ticker.shared.autoStart = false; Ticker.shared.stop()`), ou instanciando diretamente `const renderer = await autoDetectRenderer(...)` e um `Container` raiz sem usar `Application`/`Ticker`.
  - O *game loop* próprio executa o acumulador determinístico de 60 Hz sobre o modelo puro em TypeScript da **Partida** e chama `renderer.render(stage)` apenas para pintar o quadro atual.
- **Vantagem para `Partida em Sala`:** Como os **Lutadores**, *hitboxes*, **Arma** e **Poder** não herdam de classes do PixiJS (uma camada fina de apresentação apenas lê `lutador.x`, `lutador.estado`, `lutador.quadroAtual` e atualiza o `Sprite`), toda a simulação da **Partida** roda em Node.js puro sem DOM/WebGL, suporta *snapshots* instantâneos para *rollback*/*lockstep* na **Sala** e testes determinísticos ultrarrápidos.

#### Bundle, TypeScript e Complexidade
- **Bundle:** Na v8, o PixiJS voltou a ser distribuído em pacote único (`pixi.js`) com arquitetura modular baseada em extensões e suporte a *tree-shaking* e *dynamic imports* (carregando apenas o backend WebGL ou WebGPU necessário). O bundle minificado + gzip fica em torno de **~115–125 kB** (~430 kB minificado). Possui 8 microdependências leves declaradas em `package.json` (`@pixi/colord`, `earcut`, `eventemitter3`, `ismobilejs`, `gifuct-js`, `@xmldom/xmldom`, `@webgpu/types`, `@types/earcut`).
- **TypeScript:** Escrito **100% em TypeScript moderno (TS 5+)**, com tipos nativos rigorosos.
- **Complexidade:** Baixa-moderada. Entrega o pipeline de *spritesheets*, animações, texto pixelado e GPU pronta sem sequestrar o loop nem o modelo de domínio da **Partida**.

#### Fontes Primárias (PixiJS v8)
- PixiJS v8 Render Loop & Ticker: https://pixijs.com/8.x/guides/components/render-loop e https://pixijs.com/8.x/guides/components/ticker
- PixiJS v8 Application (`autoStart`, `roundPixels`): https://pixijs.com/8.x/guides/components/application
- PixiJS v8 Textures (`TextureStyle`, `scaleMode: 'nearest'`): https://pixijs.com/8.x/guides/components/textures
- PixiJS v8 Events (`EventSystem`, `eventMode`, `FederatedPointerEvent`): https://pixijs.com/8.x/guides/components/events
- Repositório oficial & `package.json` (v8): https://github.com/pixijs/pixijs/blob/dev/package.json

---

### 3.3. Phaser (v3 — série v3.87 a v3.90)

#### Renderização de Pixel Art e Modo Paisagem
- **Nitidez:** Configuração declarativa de linha única no `GameConfig`: `pixelArt: true` (desativa suavização tanto em WebGL quanto no fallback Canvas 2D e força `NEAREST` em todas as texturas) combinada com `roundPixels: true`.
- **Modo Paisagem:** Ponto forte do Phaser. O `ScaleManager` embutido oferece `scale: { mode: Phaser.Scale.FIT, autoCenter: Phaser.Scale.CENTER_BOTH, width: 480, height: 270 }`, ajustando automaticamente a **Arena** em modo paisagem com centralização e *letterbox* responsivos em desktop e mobile.

#### Multi-touch Mobile
- **Armadilha importante na configuração padrão:** No código-fonte de `InputManager.js`, o Phaser inicializa por padrão apenas `activePointers: 1` além do ponteiro de mouse (`mousePointer` + `pointer1`), o que significa que **apenas 1 toque é rastreado por padrão** — no celular, ao segurar o direcional virtual, tocar no botão de ataque/**Arma**/**Poder** com o segundo dedo é ignorado!
- **Solução oficial:** É obrigatório declarar `input: { activePointers: 4 }` (ou mais) no `GameConfig`, ou chamar `this.input.addPointer(3)` na criação da cena. Uma vez alocados os slots, os eventos `pointerdown`/`pointermove`/`pointerup` entregam instâncias `Phaser.Input.Pointer` distintas por dedo.

#### Passo de Tempo Fixo (*Fixed Timestep*) e `Partida em Sala`
- **Aviso explícito de acoplamento no loop:** O coração do Phaser (`src/boot/TimeStep.js`) executa `Scene.update(time, delta)` uma vez por `requestAnimationFrame` com **`delta` variável**. Mesmo configurando `physics: { arcade: { fixedStep: true, fps: 60 } }` (`src/physics/arcade/World.js`), apenas a integração interna de velocidade/colisão do `ArcadePhysics` roda em subpassos fixos; o método `Scene.update()` onde normalmente ficam a máquina de estados dos **Lutadores**, leitura de inputs e janelas de *hitboxes* continua rodando na frequência variável do monitor (60 Hz vs 120 Hz). Para obter determinismo real no Phaser, é necessário ignorar `Scene.update()` para lógica de combate (usando um acumulador próprio ou o evento `physics.world.on('worldstep')`) e evitar depender da física interna.
- **Dificuldade para simulação pura / `Partida em Sala`:** Mesmo no modo `type: Phaser.HEADLESS`, o Phaser exige objetos globais do navegador (`window`, `document`, criação de `<canvas>`) durante o boot, falhando em Node.js puro sem emulação pesada via `jsdom`. Além disso, se os **Lutadores** forem modelados como `Phaser.Physics.Arcade.Sprite`, serializar, rebobinar (*rollback*) ou avançar *ticks* determinísticos isolados para sincronizar uma **Partida em Sala** torna-se trabalhoso — obrigando a equipe a separar o estado puro da **Partida** fora dos objetos do Phaser de qualquer maneira.

#### Bundle, TypeScript e Complexidade
- **Bundle:** O maior entre todos os avaliados: **~348–401 kB** minificado + gzip (~1,2 a 1,5 MB de JS minificado para o navegador fazer *parse* em celulares de entrada), com `0` dependências externas em `package.json` por embutir múltiplos sistemas de física (Arcade, Matter.js), *tilemaps*, câmeras, som e partículas num pacote monolítico (reduzível apenas mantendo builds customizados).
- **TypeScript:** O Phaser 3 é escrito inteiramente em **JavaScript**, fornecendo um arquivo `phaser.d.ts` gerado a partir de anotações JSDoc. Embora completo para autocompletar, a tipagem é menos estrita e idiomática que bibliotecas escritas nativamente em TypeScript. *(Nota: o Phaser 4 encontra-se em evolução paralela modernizando o renderizador, mas a base consolidada avaliada aqui é a v3).*
- **Complexidade:** Moderada-alta pela extensão da API; traz muita bagagem desnecessária para um jogo focado em **Arenas** 1v1 contidas.

#### Fontes Primárias (Phaser v3)
- Phaser `GameConfig` (`pixelArt`, `roundPixels`, `input`, `scale`): https://docs.phaser.io/api-documentation/typedef/phaser-types-core-gameconfig
- Phaser `ScaleManager` (`Phaser.Scale.FIT`): https://docs.phaser.io/api-documentation/class/scale-scalemanager
- Phaser `InputConfig` (`activePointers`): https://docs.phaser.io/api-documentation/namespace/phaser-types-core#inputconfig
- Código-fonte `InputManager.js` (alocação padrão de ponteiros): https://github.com/phaserjs/phaser/blob/master/src/input/InputManager.js
- Código-fonte `TimeStep.js` & `arcade/World.js` (`rAF` variável vs `fixedStep` da física): https://github.com/phaserjs/phaser/blob/master/src/boot/TimeStep.js e https://github.com/phaserjs/phaser/blob/master/src/physics/arcade/World.js

---

### 3.4. Kaplay (v3001 — sucessor do Kaboom.js)

#### Renderização de Pixel Art e Modo Paisagem
- **Nitidez e Paisagem prontas em `KAPLAYOpt`:** Extremamente direto para pixel art: `kaplay({ width: 480, height: 270, letterbox: true, crisp: true, texFilter: "nearest" })`. `crisp: true` ativa renderização pixelada sem suavização no `<canvas>`, `texFilter: "nearest"` garante amostragem *nearest-neighbor* nas texturas WebGL dos **Lutadores**, e `letterbox: true` mantém automaticamente a proporção paisagem da **Arena** com barras laterais/superiores ao redimensionar.

#### Multi-touch Mobile
- **Armadilha crítica para controles virtuais de combate:** Por padrão, `touchToMouse` é `true` em `KAPLAYOpt`, traduzindo eventos de toque para uma **única posição global de cursor (`mousePos()`)** e cliques simples. Isso faz os utilitários ergonômicos de UI do Kaplay (como `.onClick()` ou `.isHovering()` no componente `area()`) falharem quando o **Jogador** mantém um dedo no direcional e toca em um botão de golpe/**Arma**/**Poder** com outro dedo.
- **Como contornar:** É necessário definir `touchToMouse: false` (ou não usar `onClick()` de `area()` para HUD mobile) e implementar o rastreamento multi-touch manualmente usando os eventos globais de baixo nível `onTouchStart((pos, touch) => ...)`, `onTouchMove` e `onTouchEnd`, inspecionando `touch.identifier` do objeto nativo `Touch` e testando interseção geométrica com os retângulos dos botões.

#### Passo de Tempo Fixo (*Fixed Timestep*) e `Partida em Sala`
- **Loop fixo local presente, mas fechado:** A partir da v3001.0, o Kaplay adicionou `onFixedUpdate()` e `fixedDt()`, que rodam em passo de tempo fixo (60 Hz) desacoplado da taxa variável de `onUpdate()`, o que resolve a consistência local de física e movimento em monitores de 120/144 Hz numa **Partida no Mesmo Aparelho**.
- **Aviso explícito para simulação pura / `Partida em Sala`:** O Kaplay **não expõe controle externo para avançar o loop *tick a tick* sob demanda** (tudo roda preso ao `requestAnimationFrame` interno inicializado por `kaplay()`) e **não roda em modo *headless* em Node.js** (a inicialização cria imediatamente `<canvas>`, contexto WebGL, shaders e áudio no navegador). Se os **Lutadores** e *hitboxes* forem construídos com os componentes `pos()`, `area()` e `body()` do Kaplay, não é possível rodar a simulação pura fora do navegador nem rebobinar *ticks* (*rollback*) para sincronizar uma **Partida em Sala** — seria preciso manter toda a lógica da **Partida** fora do sistema de componentes do Kaplay, reduzindo o motor a um mero desenhista de *sprites*.

#### Bundle, TypeScript e Complexidade
- **Bundle:** Muito enxuto: **~55–65 kB** minificado + gzip (~180–200 kB minificado) e `0` dependências em `package.json`.
- **TypeScript:** Reescrito e mantido em **TypeScript**, com boa tipagem das opções e inferência nos arrays de componentes `k.add([...])` (recomenda-se `global: false` para manter importações explícitas e tipos previsíveis).
- **Complexidade:** A menor curva inicial para prototipação rápida de **Partida no Mesmo Aparelho** no teclado, mas perde sua principal vantagem (o sistema declarativo de componentes `area()`/`body()`) assim que se exige multi-touch robusto e simulação determinística desacoplada para **Partida em Sala**.

#### Fontes Primárias (Kaplay)
- Documentação oficial `KAPLAYOpt` (`crisp`, `texFilter`, `letterbox`, `touchToMouse`): https://kaplayjs.com/doc/KAPLAYOpt
- Documentação oficial `onFixedUpdate`: https://kaplayjs.com/doc/onFixedUpdate
- Documentação oficial `onTouchStart`: https://kaplayjs.com/doc/onTouchStart
- Repositório oficial & código-fonte: https://github.com/kaplayjs/kaplay

---

### 3.5. Excalibur.js (v0.30+)

#### Renderização de Pixel Art e Modo Paisagem
- **Nitidez:** `new ex.Engine({ pixelArt: true, ... })` ativa um pipeline dedicado de pixel art (filtragem `ImageFiltering.Pixel`, desativação de antialiasing nativo e ativação do shader `pixelArtSampler` que previne distorção/tremulação de pixels em câmeras ou escalas não inteiras).
- **Modo Paisagem:** `displayMode: ex.DisplayMode.FitScreen` (ou `FitContainer`) redimensiona automaticamente o canvas para ocupar o máximo do *viewport* preservando a proporção lógica da **Arena** em modo paisagem.

#### Multi-touch Mobile
- Suporte nativo e bem projetado via `engine.input.pointers`, baseado na especificação W3C Pointer Events (`pointerScope: ex.PointerScope.Canvas` ou `Document`).
- O Excalibur normaliza os IDs nativos dos dedos em índices estáveis durante todo o contato (`engine.input.pointers.at(index)` e eventos `down`, `move`, `up`, `cancel`), permitindo consultar múltiplos dedos simultâneos sem limite pré-fixado — adequado para direcional virtual + botões de ataque, **Arma** e **Poder** no iOS Safari e Android Chrome (lembrando sempre de aplicar CSS `touch-action: none` no canvas).

#### Passo de Tempo Fixo (*Fixed Timestep*) e `Partida em Sala`
- **Excelente suporte a passo fixo local:** Configurar `fixedUpdateFps: 60` em `EngineOptions` faz com que o loop de lógica (`Actor.onPreUpdate`, `onPostUpdate` e física) rode estritamente com delta constante de `16,66 ms` (acumulando múltiplos *updates* ou pulando conforme a taxa do monitor), enquanto o `GraphicsComponent` faz **interpolação visual automática** entre *ticks* para manter fluidez em *displays* de 120 Hz+. Além disso, o Excalibur oferece um `TestClock` (`const clock = game.debug.useTestClock(); clock.step(16.66)`) que permite avançar quadros manualmente em testes automatizados no navegador.
- **Aviso explícito para simulação pura / `Partida em Sala`:** Conforme registrado nas discussões oficiais de arquitetura do projeto (`excaliburjs/Excalibur#2759`), `new ex.Engine()` acopla seu ciclo de vida a APIs do navegador (`window`, `HTMLCanvasElement`, contexto WebGL/2D), **não rodando nativamente em Node.js puro sem *shims* de DOM/Canvas ou um navegador headless (Playwright/Vitest Browser Mode)**. Da mesma forma, o solver de física interna dos `ex.Actor`s não expõe *snapshot/restore* trivial de estado completo em um único objeto serializável para *rollback* de **Partida em Sala**. Caso a **Partida em Sala** precise de autoridade em Node.js ou *rollback* entre os aparelhos na **Sala**, a simulação dos **Lutadores** e *hitboxes* ainda precisaria ser mantida em estruturas TypeScript puras separadas de `ex.Actor`.

#### Bundle, TypeScript e Complexidade
- **Bundle:** Moderado e enxuto para um motor completo: **~161 kB** minificado + gzip (~622 kB minificado), `0` dependências externas em `package.json`, distribuído em ESM moderno compatível com *tree-shaking*.
- **TypeScript:** **1ª classe absoluta** — projetado desde o início 100% em TypeScript, com arquitetura limpa, classes bem documentadas e tipos previsíveis.
- **Complexidade:** Baixa-moderada. Muito mais coeso e idiomático em TypeScript do que o Phaser 3, trazendo cenas, carregadores, som, câmera, `pixelArt` e `fixedUpdateFps` prontos.

#### Fontes Primárias (Excalibur.js)
- Excalibur `EngineOptions` (`pixelArt`, `fixedUpdateFps`, `displayMode`, `pointerScope`): https://excaliburjs.com/api/symbols/EngineOptions.html
- Excalibur Pixel Art Guide: https://excaliburjs.com/docs/pixelart/
- Excalibur Screen & Viewport (`DisplayMode.FitScreen`): https://excaliburjs.com/docs/screen/
- Excalibur Pointers / Mouse & Touch Input: https://excaliburjs.com/docs/input/
- Repositório oficial & discussão sobre execução sem navegador (`#2759`): https://github.com/excaliburjs/Excalibur e https://github.com/excaliburjs/Excalibur/discussions/2759

---

## 4. Síntese de Trade-offs para a Decisão Humana

A escolha tecnológica para o **Elinos Kombat** divide as cinco opções em **dois modelos arquiteturais distintos**, cujo principal divisor de águas é **como a simulação da Partida se relaciona com a futura Partida em Sala e com os testes determinísticos**:

### Caminho A — Simulação Pura em TypeScript + Camada Fina de Renderização (`Canvas 2D Puro` ou `PixiJS v8 + Loop Próprio`)
Neste modelo, **Arena**, **Partida**, **Round**, **Lutador**, *hitboxes*/*hurtboxes*, golpe de **Arma** e recarga de **Poder** são estruturas de dados e funções puras em TypeScript (`tick(estado, entradasP1, entradasP2) -> novoEstado`), sem nenhuma dependência de motor gráfico ou DOM.
- **Por que favorece um jogo de luta com `Partida em Sala`:**
  - Jogos de luta 1v1 não usam física contínua de corpos rígidos complexos — usam máquinas de estados finitos baseadas em quadros (*startup*, *active*, *recovery*), gravidade simples de pulo e interseção determinística de retângulos AABB (*hitboxes* vs *hurtboxes*). Escrever essa lógica em TypeScript puro é mais simples e previsível do que lutar contra a física genérica de um motor.
  - A mesma simulação roda no navegador (60 Hz fixos), em testes unitários instantâneos no Vitest (sem abrir navegador) e em **Partida em Sala** (permitindo tanto sincronização determinística *lockstep*/*rollback* entre os dois aparelhos na **Sala** quanto validação em processo Node.js puro sem `jsdom`).
  - Controles mobile multi-touch (direcional + ataques/**Arma**/**Poder**) podem ser feitos com um overlay HTML/CSS simples usando W3C Pointer Events + `setPointerCapture` + `touch-action: none`, isolando totalmente a UI de toque da renderização da **Arena**.
- **Trade-off interno entre `Canvas 2D Puro` vs `PixiJS v8`:**
  - **Canvas 2D Puro (`0 kB`)**: Zero dependências e máxima simplicidade conceitual, mas exige escrever na mão carregamento/recorte de *spritesheets*, animação de quadros, redimensionamento e truques de `OffscreenCanvas` para efeitos simples como piscar o **Lutador** em branco ao levar golpe (*hit flash*) ou colorir um **Poder**.
  - **PixiJS v8 (`~115–125 kB` gzip)**: Custa ~120 kB no bundle, mas entrega renderização GPU (WebGL2/WebGPU), carregador `Assets` de *spritesheets* JSON, `AnimatedSprite`, fontes pixeladas, `TextureStyle` (`nearest`), `roundPixels` e `sprite.tint` instantâneo, mantendo exatamente a mesma liberdade de desligar o `Ticker` (`autoStart: false`) e rodar o *game loop* determinístico próprio.

### Caminho B — Motor 2D Completo *Batteries-Included* (`Excalibur.js`, `Kaplay` ou `Phaser 3`)
Neste modelo, o motor fornece ciclo de vida de cenas, câmera, `ScaleManager`/`FitScreen`/`letterbox`, áudio, colisão e loop de atualização prontos de fábrica.
- **Excalibur.js (`~161 kB` gzip)** destaca-se claramente dentro deste grupo quando o critério é **TypeScript de 1ª classe + `pixelArt: true` + `fixedUpdateFps: 60` + multi-touch nativo sem armadilhas**. Seu *trade-off* real aparece na **Partida em Sala**: `ex.Engine` exige DOM/Canvas (não roda em Node.js puro) e acoplar os **Lutadores** a `ex.Actor` dificulta serialização/*rollback* — exigindo disciplina para manter o estado lógico da **Partida** separado dos `ex.Actor`s se houver sincronização por *ticks* na **Sala**.
- **Kaplay (`~55–65 kB` gzip)** é o motor mais leve e rápido para levantar um protótipo de **Partida no Mesmo Aparelho** no teclado, com `crisp: true`, `letterbox: true` e `onFixedUpdate()`. Porém, apresenta dois atritos diretos com os requisitos do projeto: `touchToMouse: true` por padrão inviabiliza multi-touch nos componentes `area()` (exigindo gerenciar `onTouchStart` na mão) e seu loop interno fechado sem modo *headless* dificulta **Partida em Sala**.
- **Phaser 3 (`~348–401 kB` gzip)** possui o ecossistema mais maduro de exemplos Web, ótimo `Scale.FIT` e `pixelArt: true`, mas cobra o maior bundle (~3x maior que PixiJS, ~2,2x maior que Excalibur), possui código-fonte em JavaScript (tipagem `.d.ts` via JSDoc), traz `activePointers` limitado a 1 toque por padrão e executa `Scene.update` em passo variável acoplado ao `requestAnimationFrame` (além de exigir `jsdom` para rodar `Phaser.HEADLESS` fora do navegador).

### Matriz de Decisão Rápida

| Prioridade do Projeto | Opção Mais Alinhada | Motivo Factual |
| :--- | :--- | :--- |
| Simulação 100% pura e determinística (fácil de testar em Node/Vitest e pronta para **Partida em Sala**) **com** produtividade visual (*spritesheets*, animações, *tint* GPU) | **PixiJS (v8) + game loop próprio** | Une renderizador TypeScript nativo leve (~120 kB gzip) com desacoplamento total entre `renderer.render()` e o *fixed timestep* puro da **Partida**. |
| Zero dependências absolutas (`0 kB`) e controle total sobre cada linha, aceitando escrever *spritesheets*, animações e *hit flash* manualmente | **Canvas 2D puro (HTML5 API)** | API padrão dos navegadores; simulação igualmente pura e determinística, com custo maior de código utilitário visual. |
| Motor completo (*scenes*, câmera, áudio, `FitScreen`, `pixelArt: true`, `fixedUpdateFps: 60`, multi-touch pronto) com TypeScript nativo, aceitando adaptar a arquitetura se **Partida em Sala** exigir Node.js/*rollback* | **Excalibur.js** | Melhor ergonomia TypeScript e melhor suporte nativo combinados a passo fixo + multi-touch entre os motores completos (~161 kB gzip). |
