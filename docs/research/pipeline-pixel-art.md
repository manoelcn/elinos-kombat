# Pesquisa Técnica: Fluxo Enxuto e Modular de Criação de Sprites em Pixel Art para Familiares (*Elinos Kombat*)

> **Contexto**: Investigação para a issue `#4` (*Pesquisar fluxos práticos de criação de sprites em pixel art para familiares*). Todo o vocabulário segue o modelo de domínio do projeto (`GLOSSARY.md`: **Jogador**, **Lutador**, **Arma**, **Poder**, **Arena**, **Partida**, **Round**). Todas as afirmações técnicas citam fontes primárias oficiais (documentações de ferramentas, especificações W3C/MDN/Khronos, código-fonte/licenças oficiais e palestras técnicas primárias da GDC).

---

## Resumo Executivo

Para um desenvolvedor que não é animador profissional transformar dezenas de familiares e amigos em **Lutadores** reconhecíveis — cada um com golpes básicos, **Arma** característica e **Poder** próprio — desenhar spritesheets monolíticos quadro a quadro por parente é inviável (12 familiares × ~28 quadros = **336 quadros manuais**).

O fluxo mais enxuto, prático e reproduzível combina quatro decisões técnicas:

1. **Resolução contida com escala inteira 16:9**: **Arena** lógica em **`384×216`** (divisor inteiro exato `5×` de `1920×1080`, com a mesma largura horizontal de `384 px` do hardware arcade Capcom CPS-1/CPS-2) e **Lutadores** com corpo de **`48×48` pixels** (em célula de trabalho `64×64` para acomodar a extensão da **Arma**), evitando o salto quadrático de `4×` na área de pixels em relação a `32×32`.
2. **Orçamento enxuto de ~26 quadros no corpo-base + "juice" via código**: Estados de ataque de 3 estágios (*startup*, *active* com *smear*, *recovery*) somam apenas **24 a 28 quadros** no corpo compartilhado, amplificados em runtime por *hitstop* (4–10 ticks congelados no impacto), *shake* de ±1–2 px, *flash* de dano via shader e *squash & stretch* procedural.
3. **Arquitetura modular *Paper-Doll* + *Palette Swap* indexado (LUT)**: Anima-se **1 (ou 2) corpos-base** uma única vez em índices neutros, exportando âncoras por quadro via **Slices com Pivot** (`--list-slices`). Para adicionar um novo familiar ao elenco, desenham-se apenas **2 poses estáticas de cabeça (`16×16` a `20×20` px)**, **2–3 poses da Arma**, **2–3 quadros do efeito do Poder** e **1 linha de paleta (`16×1` ou `32×1` px)** aplicada por *fragment shader* WebGL — reduzindo o esforço marginal em **~80%** (de ~28 quadros complexos para **6–8 mini-sprites**).
4. **Stack gratuito/acessível com IA restrita à prototipagem estática**: **Pixelorama** (MIT, gratuito) ou **Aseprite** (US$ 19,99 ou compilado do código-fonte para uso pessoal sob o `EULA.txt`) + paleta unificada do **Lospec** (ex.: *Endesga 32*) + **PixelLab** (tier gratuito ou créditos avulsos) usado **somente** para rascunhar a caricatura estática `20×20` da cabeça e o ícone da **Arma**, eliminando problemas de deriva facial entre quadros.

---

## 1. Resolução Lógica da Arena e do Lutador

### 1.1. Escala Inteira (*Integer Scaling*) em Displays 16:9 vs. Arcades Clássicos

Em jogos 2D de pixel art renderizados em navegadores ou engines modernas, qualquer fator de escala fracionário (ex.: `4,82×`) com filtragem *nearest-neighbor* gera pixels de larguras desiguais no display físico (*pixel shimmering* durante o movimento de câmera ou dos **Lutadores**). Para preservar pixels quadrados nítidos sem borramento bilinear, a especificação CSS Images Module Level 3 da W3C e a documentação da MDN determinam o uso combinado de `image-rendering: pixelated` no elemento `<canvas>` e `ctx.imageSmoothingEnabled = false` no contexto 2D (ou `gl.NEAREST` no WebGL) ([W3C CSS Images 3](https://www.w3.org/TR/css-images-3/#the-image-rendering), [MDN `image-rendering`](https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering), [MDN `imageSmoothingEnabled`](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/imageSmoothingEnabled)).

Hardwares clássicos de combate 2D operavam em proporções próximas de 4:3 para monitores CRT, conforme documentado nos drivers oficiais do projeto MAME:
- **Capcom CPS-1 / CPS-2** (*Street Fighter II*, *Pocket Fighter*): **`384×224`** ([MAME `cps1.cpp`](https://github.com/mamedev/mame/blob/master/src/mame/capcom/cps1.cpp));
- **SNK Neo Geo** (*The King of Fighters*, *Samurai Shodown*): **`320×224`** ([MAME `neogeo.cpp`](https://github.com/mamedev/mame/blob/master/src/mame/snk/neogeo.cpp));
- **Midway Y-Unit / T-Unit** (*Mortal Kombat*, *Mortal Kombat II*): **`400×254`** ([MAME `midyunit.cpp`](https://github.com/mamedev/mame/blob/master/src/mame/midway/midyunit.cpp)).

Como `1080 ÷ 224 = 4,821` e `1080 ÷ 254 = 4,251`, essas resoluções históricas exigem barras pretas (*letterboxing*) ou distorção em displays `16:9` modernos. Já as resoluções lógicas `16:9` divisoras exatas de `1920×1080` preenchem 100% do visor com multiplicadores inteiros:

| Resolução Lógica da **Arena** | Multiplicador em `1280×720` (HD) | Multiplicador em `1920×1080` (FHD) | Multiplicador em `3840×2160` (4K) | Avaliação para *Elinos Kombat* |
| :--- | :---: | :---: | :---: | :--- |
| **`320×180`** | `4×` (exato) | `6×` (exato) | `12×` (exato) | Excelente compatibilidade universal (720p/1080p/4K). Espaço horizontal mais curto para projéteis de **Poder**, exigindo **Lutadores** menores (`32×32` a `40×40`). |
| **`384×216`** *(Recomendada)* | `3,33×` (ou `3×` c/ margem) | **`5×` (exato)** | **`10×` (exato)** | **Ponto ideal**: entrega exatamente os `384 px` horizontais do arcade CPS-1 (*Street Fighter II*), dando fôlego tático para espaçamento de **Arma** e **Poder** com **Lutadores** `48×48`. |
| **`480×270`** | `2,66×` (ou `2×` c/ margem) | `4×` (exato) | `8×` (exato) | Exige **Lutadores** `64×64+` para não parecerem minúsculos na **Arena**, encarecendo drasticamente a produção dos **Lutadores** e das **Arenas**. |
| **`640×360`** | `2×` (exato) | `3×` (exato) | `6×` (exato) | Custo artístico proibitivo para não-animadores (**Arenas** com `4×` mais pixels que `320×180` e **Lutadores** de `80×80` a `96×96`). |

### 1.2. Impacto Quadrático da Resolução do Lutador no Esforço de Desenho

Dobrar a dimensão linear de um sprite quadruplica ($2^2 = 4\times$) a quantidade de pixels na grade, aumentando exponencialmente o tempo de sombreamento, limpeza de contornos (*jaggies*) e correção anatômica a cada quadro:

| Grade Base do **Lutador** | Área Bruta ($W \times H$) | Pixels Opacos Médios (~40% da célula) | Fator de Esforço vs. `32×32` | Área para o Rosto do Familiar | Legibilidade da Caricatura e da **Arma** |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`32×32` px** | 1.024 px | ~410 px | `1,00×` | ~`10×10` a `12×12` px | Rápido de animar, mas **insuficiente para diferenciar rostos de familiares** sem depender apenas de cabelo/roupa (olhos viram 1–2 pixels). |
| **`48×48` px** *(Recomendada)* | 2.304 px | ~920 px | **`2,25×`** | **`16×16` a `20×20` px** | **Equilíbrio ótimo (estilo *chibi/proporção 1:2,5*)**: cabeça destacada permite desenhar óculos, barba, bigode, calvície, brinco e corte de cabelo reconhecíveis, mantendo tronco e membros simples. *(Usar canvas `64×64` c/ `--trim` para a **Arma** não cortar nas bordas).* |
| **`64×64` px** | 4.096 px | ~1.640 px | `4,00×` | ~`18×18` a `22×22` px | Anatomia realista exige dobras de roupa, dedos e musculatura; um desenvolvedor solo leva 3× a 4× mais tempo por quadro com ganho marginal no rosto se comparado a um `48×48` cabeçudo. |

> **Decisão Técnica Recomendada**: **Arena** em **`384×216`** + **Lutador** com altura útil de **`44–48 px`** (proporção estilizada *cabeça `18×18` + corpo `28–30 px`*, similar a *Pocket Fighter* / *Kunio-kun*), trabalhando dentro de um canvas de exportação `64×64` com corte automático de transparência (`--trim`) para acomodar golpes estendidos com **Arma**.

---

## 2. Orçamento Mínimo de Quadros (*Frame Budget*) e "Juice" Procedural

### 2.1. Princípio de Animação para Jogos de Luta: *Gameplay First*

Na apresentação técnica *"Animation Bootcamp: Making Fluid and Powerful Animations For 'Skullgirls'"* na GDC, Mariel Cartwright (animadora-chefe de *Skullgirls*) demonstra que animações de luta 2D diferem radicalmente da animação tradicional de cinema: o golpe não pode ter *ease-in* lento porque o **Jogador** espera resposta imediata ao apertar o botão ([GDC Vault — Mariel Cartwright](https://www.gdcvault.com/play/1020307/Animation-Bootcamp-Making-Fluid-and)).

Todo movimento ofensivo divide-se em três estágios discretos ligados à máquina de estados da **Partida**:
1. **Startup (Antecipação)**: 1 quadro de silhueta clara preparando o golpe (telegrafa a intenção sem atrasar o comando);
2. **Active (Impacto + *Smear*)**: 1 quadro na extensão máxima onde a *hitbox* está ativa, frequentemente incorporando um rastro de movimento (*smear*) desenhado no próprio quadro para simular velocidade extrema sem quadros intermediários;
3. **Recovery (Retorno)**: 1 quadro intermediário desacelerando de volta à postura `idle` (janela de punição caso o golpe erre ou seja defendido).

### 2.2. Tabela de Orçamento Mínimo de Quadros do Corpo-Base

Aplicando essa estrutura a um jogo de luta casual legível, um **Lutador** completo funciona com apenas **25 a 29 quadros no corpo-base**:

| Estado (`frameTag`) | Quadros Mínimos | Duração Sugerida (ms/quadro) | Notas de Reutilização e Legibilidade |
| :--- | :---: | :---: | :--- |
| `idle` (Postura neutra) | **3** (mín. 2) | 140–180 ms (ping-pong) | Tronco sobe/desce 1 px; braços em guarda leve. |
| `walk` (Andar frente/trás) | **4** | 100–120 ms (loop) | Ciclo clássico de 4 poses (contato, passagem, contato oposto, passagem). **Andar para trás reutiliza a mesma tag em `reverse`**! |
| `jump` (Pulo: subida / queda) | **2** (+1 reuso) | Estático por velocidade $v_y$ | 1 quadro subindo (`v_y < 0`), 1 quadro caindo (`v_y >= 0`). A decolagem/aterrissagem reutiliza 1 quadro agachado por 3 ticks + *squash* via código. |
| `block` (Defesa) | **1** | Enquanto segurar defesa | Braços cruzados à frente do rosto/tronco; recuo horizontal (*pushback*) feito em código ao absorver golpe. |
| `punch` (Soco rápido) | **3** (mín. 2) | 50 / 70 / 80 ms | `1` startup (ombro recua) + `1` active (punho estendido c/ *smear* branco/cor) + `1` recovery. |
| `kick` (Chute médio) | **3** | 70 / 90 / 100 ms | `1` joelho erguido + `1` perna estendida + `1` recolhimento. |
| `weapon_attack` (Golpe de **Arma**) | **4** (mín. 3) | 80 / 60 / 90 / 100 ms | `1` armando o braço + `1` arco de corte/impacto (*active*) + `1` extensão final + `1` retorno. A **Arma** é acoplada na camada superior. |
| `power_cast` (Uso de **Poder**) | **2** (+2–3 VFX) | 90 / 140 ms | `1` concentrando energia + `1` disparo/lançamento. O efeito/projétil do **Poder** é um sprite separado de 2–3 quadros em loop. |
| `hit` (Levando dano) | **2** (mín. 1) | 80 / 120 ms | Tronco arqueado para trás; combinado com expressão `hit` na camada da cabeça. |
| `ko` (Nocaute no fim do **Round**) | **3** (mín. 2) | 110 / 110 / fixo | `1` lançado no ar + `1` quicando no chão da **Arena** + `1` estatelado horizontalmente. |
| `victory` (Vitória no **Round**) | **2** | 200 ms (loop/hold) | Braço erguido comemorando (ex.: vibrando a **Arma** no alto). |
| **TOTAL DO CORPO-BASE** | **29 quadros** *(mín. 23)* | — | **Desenhado apenas 1 vez e compartilhado entre familiares!** |

### 2.3. Técnicas via Código que Substituem Dezenas de Quadros

Em vez de desenhar transições intermediárias, quatro técnicas de engine entregam peso de impacto superior com **zero sprites adicionais**:

1. **Hitstop (*Hitfreeze*) + Vibração Local (*Hitshake*)**: Quando a *hitbox* de um soco, chute, **Arma** ou **Poder** colide com o oponente, a simulação congela o relógio de animação de ambos os **Lutadores** no quadro `active` (atacante) e `hit` (defensor) por **4 a 6 ticks** (golpes leves, ~66–100 ms a 60 Hz) ou **8 a 12 ticks** (golpe de **Arma** / **Poder**, ~133–200 ms), conforme detalhado por Cartwright sobre *impact framing* ([GDC Vault — Mariel Cartwright](https://www.gdcvault.com/play/1020307/Animation-Bootcamp-Making-Fluid-and)). Durante o *hitstop*, o sprite do defensor oscila horizontalmente `±1` ou `±2` pixels lógicos a cada tick.
2. **Squash & Stretch Procedural**: Aplicar interpolação curta (50–80 ms) na matriz de transformação do nó do **Lutador** em eventos instantâneos:
   - *Decolagem de pulo*: `scaleX = 0.88, scaleY = 1.14` voltando para `(1.0, 1.0)`;
   - *Aterrissagem na **Arena***: `scaleX = 1.16, scaleY = 0.84` (ancorado nos pés, `originY = 1.0`);
   - *Início do quadro `active` de ataque*: leve esticamento horizontal `scaleX = 1.08, scaleY = 0.94`.
3. **Flash de Dano e Recarga de Poder via Shader**: Substituir temporariamente a cor de saída do *fragment shader* por branco puro (`vec4(1.0, 1.0, 1.0, texColor.a)`) por 2–3 ticks ao sofrer dano, ou pulsar contorno colorido quando o **Poder** estiver pronto para uso.
4. **Espelhamento Horizontal (`flipX`)**: Todo **Lutador** é desenhado olhando apenas para a direita; quando posicionado à direita da **Arena**, o motor inverte `scaleX = -1` (em jogos casuais, a inversão simétrica da **Arma** entre mão esquerda/direita é padrão consagrado desde *Street Fighter II* e economiza 50% de todos os assets).

---

## 3. Arquitetura Modular (*Paper-Doll* + Troca de Paleta) para Escalar o Elenco Familiar

### 3.1. Composição em Camadas com Âncoras (*Slices & Pivots*)

Para que criar o "Tio Churrasqueiro", a "Prima Musicista" ou a "Avó do Chinelo" leve menos de 30 minutos cada, separa-se o **Lutador** em **4 componentes desacoplados** compostos em runtime (ou pré-montados em *build time* via script):

```
[ Camada 3: Efeito do Poder (VFX/Projétil independente, 2-3 quadros) ]
[ Camada 2: Arma do Familiar (ancorada ao Slice "hand_anchor")       ]
[ Camada 1: Cabeça do Familiar (ancorada ao Slice "head_anchor")     ]
[ Camada 0: Corpo-Base Compartilhado + Shader LUT de Paleta Pessoal  ]
```

A documentação oficial do Aseprite especifica dois recursos nativos que viabilizam essa montagem com precisão de 1 pixel sem rigging 2D complexo ([Aseprite Docs — Slices](https://www.aseprite.org/docs/slices/), [Aseprite Docs — CLI](https://www.aseprite.org/docs/cli/)):

- **`--split-layers`**: Exporta camadas separadas a partir do mesmo arquivo `.aseprite` de referência (permitindo desenhar uma cabeça de teste sobre o corpo para validar o movimento e exportar `body_base.png` isolado).
- **`--list-slices` com `pivot` e `keys` por quadro**: Um *Slice* no Aseprite armazena chaves animadas ao longo da linha do tempo (`keys`), registrando a posição exata `(x, y)` e o `pivot` da âncora do pescoço (`head_anchor`) e da mão (`hand_anchor`) em cada um dos ~29 quadros do corpo-base:

```json
"slices": [
  {
    "name": "head_anchor",
    "keys": [
      { "frame": 0, "bounds": { "x": 24, "y": 14, "w": 16, "h": 16 }, "pivot": { "x": 8, "y": 14 } },
      { "frame": 1, "bounds": { "x": 24, "y": 15, "w": 16, "h": 16 }, "pivot": { "x": 8, "y": 14 } }
    ]
  },
  {
    "name": "hand_anchor",
    "keys": [
      { "frame": 15, "bounds": { "x": 40, "y": 26, "w": 8, "h": 8 }, "pivot": { "x": 4, "y": 4 } }
    ]
  }
]
```

Em runtime (ex.: Phaser 3, PixiJS ou Godot), o container do **Lutador** lê `head_anchor.keys[currentFrame]` e posiciona o sprite estático da cabeça do familiar naquela coordenada inteira exata:
- **Apenas 2 poses de cabeça (`18×18` ou `20×20` px) bastam por familiar**:
  1. `head_neutral.png`: expressão característica do parente (usada em `idle`, `walk`, `jump`, `block`, `punch`, `kick`);
  2. `head_action_hit.png`: boca aberta / olhos expressivos (usada tanto ao levar dano em `hit`/`ko` quanto como grito de esforço em `weapon_attack`, `power_cast` e `victory` — ou 3 poses caso se deseje separar `head_hit` de `head_smile` na vitória).
- **Apenas 2 a 3 poses da Arma bastam por familiar**:
  - Como rotações livres (ex.: `37°`) destroem a grade do pixel art, desenha-se a **Arma** em **2 ângulos limpos** (`0°` horizontal/em punho e `45°` diagonal, usando rotações exatas de `90°`/`180°` via código sem perda de grade) + **1 sprite de arco de impacto (*smear*)**.

> **Nota sobre Variação de Biotipos Familiares**: Caso a família tenha biotipos muito distintos (ex.: um primo muito alto/magro, um tio corpulento, uma criança/avó baixinha), basta criar **2 ou 3 corpos-base** (ex.: `body_standard`, `body_heavy`, `body_short`). Mesmo com 3 corpos-base para 15 familiares, todos os parentes daquele biotipo herdam os mesmos 29 quadros prontos.

### 3.2. Troca de Paleta em Runtime (*Indexed Palette Swap* via WebGL LUT)

Para que dois familiares que compartilham o mesmo `body_standard` tenham **tons de pele, cor de camiseta, calça/bermuda e sapatos totalmente personalizados** sem duplicar texturas PNG:

1. O spritesheet `body_standard.png` é pintado com **índices codificados no canal Vermelho (`R`)** (ex.: `R = 1..3` para sombra/base/luz da pele; `R = 4..6` para a camiseta; `R = 7..9` para a calça; `R = 10..11` para o calçado; `A = 0` para fundo transparente).
2. Cada familiar possui uma minúscula textura PNG `16×1` (ou `32×1`) chamada **Lookup Texture (LUT)** (`palette_tio_joao.png`), onde cada pixel na coordenada $x$ contém a cor RGBA real daquele familiar.
3. De acordo com a especificação **OpenGL ES 3.0 / WebGL 2.0** da Khronos Group, ambas as texturas (`u_sprite` e `u_palette`) **devem** ser configuradas com filtragem `gl.NEAREST` (`GL_NEAREST`) para impedir interpolação linear entre índices vizinhos ([Khronos WebGL 2.0 Spec](https://registry.khronos.org/webgl/specs/latest/2.0/), [Khronos OpenGL ES 3.0 Spec, Seção 3.8](https://registry.khronos.org/OpenGL/specs/es/3.0/es_spec_3.0.pdf)):

```glsl
#version 300 es
precision mediump float;

in vec2 v_texCoord;
out vec4 fragColor;

uniform sampler2D u_sprite;   // Corpo-base indexado (canal .r = índice 0..15 / 255.0)
uniform sampler2D u_palette;  // Textura 16x1 do familiar (filtrada com gl.NEAREST)

void main() {
    vec4 samplePx = texture(u_sprite, v_texCoord);
    if (samplePx.a == 0.0) {
        discard;
    }
    // Converte o valor 0..255 do canal R para o centro exato do texel na LUT 16x1
    float index = floor(samplePx.r * 255.0 + 0.5);
    float uvX = (index + 0.5) / 16.0;
    fragColor = vec4(texture(u_palette, vec2(uvX, 0.5)).rgb, samplePx.a);
}
```

*(Bonus: se dois **Jogadores** escolherem o **mesmo familiar** em uma **Partida**, basta carregar uma segunda linha na LUT `16×2` com uma cor alternativa de camiseta, resolvendo "mirror matches" instantaneamente!)*

### 3.3. Economia Real de Esforço (Monolítico vs. Modular *Paper-Doll*)

| Escala do Elenco de **Lutadores** | Abordagem Monolítica (29 quadros completos por familiar) | Abordagem Modular *Paper-Doll* (1 Corpo-Base + 7 mini-sprites/familiar) | Redução de Quadros Desenhados |
| :--- | :---: | :---: | :---: |
| **1º Lutador** | 29 quadros (`48×48`) | 29 quadros corpo + 7 mini-sprites (`18×18` / **Arma** / **Poder**) = 36 | — *(investimento base)* |
| **6 Familiares** | 174 quadros (`48×48`) | 29 quadros corpo + (6 × 7 mini-sprites) = **71 sprites** | **-59% em contagem (~78% em área de pixels)** |
| **12 Familiares** | **348 quadros (`48×48`)** | 29 quadros corpo + (12 × 7 mini-sprites) = **113 sprites** | **-67% em contagem (~85% em área de pixels)** |
| **20 Familiares (2 corpos-base)** | **580 quadros (`48×48`)** | 58 quadros corpos + (20 × 7 mini-sprites) = **198 sprites** | **-66% em contagem (~84% em área de pixels)** |

---

## 4. Comparativo de Ferramentas e Assistentes de IA em Pixel Art

### 4.1. Editores de Pixel Art e Gerenciamento de Paletas

Todas as informações abaixo foram verificadas nas documentações e arquivos `LICENSE` / `EULA.txt` oficiais de cada projeto:

| Ferramenta | Licença Oficial e Custo | Exportação PNG + JSON / CLI | Suporte a Camadas, Tags e Âncoras (*Slices*) | Veredito para *Elinos Kombat* |
| :--- | :--- | :--- | :--- | :--- |
| **Pixelorama** ([pixelorama.org](https://pixelorama.org/), [Docs](https://orama-interactive.github.io/Pixelorama-Docs/)) | **MIT License** — 100% gratuito e open-source, inclusive para uso comercial ([LICENSE](https://github.com/Orama-Interactive/Pixelorama/blob/master/LICENSE)). | **Sim**: UI e CLI headless (`pixelorama --headless --quit -- --spritesheet --json --split-layers`) ([CLI Docs](https://orama-interactive.github.io/Pixelorama-Docs/)). | Suporta camadas, tags de animação, *onion skinning*, paletas indexadas e CLI de automação; não possui equivalente idêntico ao *Slice Pivot* nativo do Aseprite no JSON padrão. | **Melhor opção 100% gratuita e livre (MIT)** para quem não quiser comprar ou compilar o Aseprite. |
| **Aseprite** ([aseprite.org](https://www.aseprite.org/), [CLI Docs](https://www.aseprite.org/docs/cli/)) | **EULA Proprietário** ([EULA.txt](https://github.com/aseprite/aseprite/blob/main/EULA.txt)) — **US$ 19,99** (binário oficial). A cláusula `2(g)` permite compilar o código-fonte gratuitamente para *uso próprio/pessoal* (vedada a redistribuição de binários pela `2(b)`); o [FAQ oficial](https://www.aseprite.org/faq/) confirma direito comercial sobre a arte criada. | **Sim (Padrão da indústria)**: `aseprite -b sprite.aseprite --trim --sheet-pack --sheet out.png --data out.json --format json-array --list-tags --list-slices` ([CLI Docs](https://www.aseprite.org/docs/cli/)). | **Completo**: *Frame Tags*, `--split-layers`, **Slices animados com `pivot`** (`--list-slices`), modo de cor Indexado e automação via Lua ([Scripting Docs](https://www.aseprite.org/docs/scripting/)). Carregado nativamente em engines web como Phaser 3 (`load.aseprite`, [Phaser Docs](https://docs.phaser.io/api-documentation/class/loader-loaderplugin#aseprite)) e PixiJS ([PixiJS Spritesheet](https://pixijs.download/release/docs/assets.Spritesheet.html)). | **Escolha nº 1 em produtividade técnica**, especialmente pelos *Slices* animados que exportam as âncoras `head_anchor` e `hand_anchor` prontas no JSON. |
| **LibreSprite** ([GitHub](https://github.com/LibreSprite/LibreSprite)) | **GNU GPLv2** — 100% gratuito e open-source ([LICENSE.txt](https://github.com/LibreSprite/LibreSprite/blob/master/LICENSE.txt)), fork do último commit GPLv2 do Aseprite v1.1. | Exporta spritesheets PNG e suporta scripts JS/Duktape e CLI básico herdado da árvore v1.1, mas carece das flags modernas de JSON/Slices da série Aseprite v1.3. | Possui camadas, *onion skinning* e modo indexado clássicos, porém sem a ferramenta moderna de *Slices com Pivot por quadro* nem ecossistema de plugins v1.3+. | Útil como editor leve desktop GPLv2, mas superado pelo **Pixelorama** (no mundo FOSS) e pelo **Aseprite v1.3** em automação JSON. |
| **Piskel** ([GitHub](https://github.com/piskelapp/piskel)) | **Apache License 2.0** — Gratuito e open-source ([LICENSE](https://github.com/piskelapp/piskel/blob/master/LICENSE)). | Exporta spritesheet PNG em grade e bundle PNG + JSON compatível com PixiJS Movie pela interface web/desktop. | Camadas básicas e *onion skin*; **não possui** tags múltiplas no mesmo arquivo, modo indexado real, *Slices* de ancoragem nem CLI oficial mantido. | Bom apenas para familiares desenharem um rascunho rápido no navegador, insuficiente como pipeline principal de *build*. |
| **Lospec Palette List** ([lospec.com/palette-list](https://lospec.com/palette-list)) | Gratuito para consulta e download de paletas. | Exporta paletas prontas em `.png (1x)`, `.gpl` (GIMP/Pixelorama/Aseprite), `.pal` (JASC), `.ase` e `.hex`. | Padroniza rampas de cor coesas (ex.: *Endesga 32* ou *DawnBringer 32* — 32 cores cobrindo vários tons de pele, metais e efeitos vibrantes). | **Indispensável**: usar **uma única paleta mestre de 32–64 cores** do Lospec garante que todos os familiares, **Armas**, **Poderes** e **Arenas** pareçam pertencer ao mesmo universo visual. |

### 4.2. Assistentes de IA Especializados em Pixel Art: Limites e Consistência Real

Modelos generalistas de imagem (Midjourney, DALL-E, Stable Diffusion base) **não geram pixel art verdadeiro**: produzem imagens de alta resolução com "aspecto blocudo", cheias de *mixels* (blocos de tamanhos inconsistentes fora de grade), anti-aliasing sujo e centenas de cores redundantes. Já as ferramentas especializadas treinadas diretamente em grades baixas (`16×16` a `256×256`) evoluíram, mas possuem limites claros documentados em suas próprias fontes primárias:

| Assistente IA | Modelo de Preço e Limite Gratuito (Fonte Oficial) | Integração Técnica | Realidade sobre Consistência de Quadros |
| :--- | :--- | :--- | :--- |
| **PixelLab** ([pixellab.ai/docs](https://www.pixellab.ai/docs), [API v2 Docs](https://api.pixellab.ai/v2/docs), [MCP Docs](https://api.pixellab.ai/mcp/docs)) | **Tier Gratuito (sem cartão)**: 40 gerações rápidas iniciais + 5 gerações lentas/dia (acumuláveis até 20), incluindo geração de sprite, inpainting, rotação, API REST e integração MCP (`https://api.pixellab.ai/mcp`). *Animate with Skeleton* avançado requer créditos pré-pagos (a partir de US$ 5; ~US$ 0,014 a US$ 0,06 por execução em `32×32`–`64×64`) ou assinatura (a partir de US$ 12/mês). | Web App, editor integrado baseado em Pixelorama, extensão para Aseprite pago (`v1.3.7+`), API HTTP v2 e protocolo **MCP** com +120 ferramentas para agentes de código. | **Honestidade da própria documentação oficial**: na ferramenta *Animate with Skeleton*, a documentação do PixelLab alerta explicitamente para a deriva facial entre quadros e recomenda ativar `fixed head -> 'always'` (*"copies over the head from the reference skeleton"*), pois redes difusoras alteram traços pequenos (óculos, bigode, olhos de 1–2 px) a cada quadro gerado ([PixelLab Docs](https://www.pixellab.ai/docs)). |
| **Retro Diffusion** ([retrodiffusion.ai](https://www.retrodiffusion.ai/)) | **Sem tier gratuito recorrente na extensão local**: Extensão local para Aseprite custa **US$ 65** (pagamento único, uso em até 3 máquinas pessoais, licença comercial royalty-free). Modelos pesados em nuvem (animações multi-quadro e rotações) usam créditos pré-pagos sem expiração a partir de **US$ 5** (~US$ 0,03/imagem; ~US$ 0,10+/animação). | Extensão nativa dentro do Aseprite + plataforma web em nuvem com restrição estrita de paleta (*palette-locked generation*). | Excelente respeito à grade real de pixels e travamento em paleta Lospec; contudo, animações geradas em nuvem são voltadas a ciclos genéricos (ex.: caminhada RPG 4 direções) e ainda exigem retoque manual para *hitboxes* precisas de luta e golpes customizados de **Arma**. |

#### Como usar IA do jeito certo em *Elinos Kombat* (Sem depender dela para animar)
Tentar gerar os 29 quadros de cada familiar via IA produzirá rostos que "derretem" durante o soco, tamanhos desiguais entre primos e retrabalho constante. Em contrapartida, **combinar IA estática + arquitetura *Paper-Doll*** extrai o melhor dos dois mundos:
1. O **corpo-base de 29 quadros** é feito **1 única vez à mão** (ou rascunhado com *Animate with Skeleton* do PixelLab e limpo manualmente pixel a pixel no Aseprite/Pixelorama), garantindo *frame data*, *hitboxes* e âncoras 100% determinísticas.
2. Para cada novo familiar, usa-se o **tier gratuito do PixelLab** (ou desenho manual direto sobre um template `18×18` de cabeça) apenas para gerar **rascunhos estáticos** da caricatura do rosto, da **Arma** (`24×24`) e do ícone/projétil do **Poder**, aplicando a paleta do Lospec e limpando em 10–15 minutos.

---

## 5. Fluxo Prático Recomendado ("Receita Reprodutível")

### Bloco A — Fundação Única do Projeto (Feita 1 única vez)
1. **Fixar resolução e paleta mestre**: Configurar o canvas lógico da **Arena** em **`384×216`** (`image-rendering: pixelated`, `imageSmoothingEnabled = false` / `gl.NEAREST`) e baixar uma paleta versátil de 32 ou 64 cores no [Lospec](https://lospec.com/palette-list) (ex.: *Endesga 32* ou *Resurrect 64*) em formato `.png (1x)` e `.gpl`.
2. **Construir o `body_standard.aseprite` (ou `.pxo`)**:
   - Canvas de célula `64×64` (**Lutador** centralizado ocupando ~`46 px` de altura total, deixando espaço superior/lateral para golpes);
   - Desenhar os **~25–29 quadros** da Seção 2.2 apenas para o tronco, braços e pernas usando **índices de cor semânticos** (3 tons p/ pele, 3 p/ camisa, 3 p/ calça, 2 p/ sapato, 1 p/ contorno escuro);
   - Marcar as `frameTags` (`idle`, `walk`, `jump`, `block`, `punch`, `kick`, `weapon_attack`, `power_cast`, `hit`, `ko`, `victory`);
   - Marcar os 2 *Slices* animados (`head_anchor` no pescoço e `hand_anchor` na mão ativa) ao longo dos quadros.
3. **Automatizar o *build* do corpo-base no repositório**:
   ```bash
   # Exemplo com Aseprite CLI gerando atlas compactado + tags + âncoras Slices em JSON:
   aseprite -b assets/src/body_standard.aseprite \
     --layer "body" \
     --trim --sheet-pack \
     --sheet public/assets/fighters/body_standard.png \
     --data public/assets/fighters/body_standard.json \
     --format json-array --list-tags --list-slices
   ```
   *(Ou equivalente open-source via `pixelorama --headless --quit -- --spritesheet --json` acompanhado de um pequeno arquivo JSON de offsets `[dx, dy]` do pescoço/mão para os 29 quadros).*

### Bloco B — Cadastrando um Novo Familiar como Lutador (~30 a 45 minutos por parente)
Para transformar qualquer familiar ou amigo em um novo **Lutador** jogável em uma **Partida**:

| Passo | Artefato Criado | Dimensão / Esforço | Descrição Prática |
| :--- | :--- | :---: | :--- |
| **1. Paleta Pessoal** | `lutadores/<id>/palette.png` | `16×1` px (~2 min) | Preencher os 16 pixels da LUT com o tom de pele do familiar e suas cores típicas de camisa, calça/saia e sapato (escolhidas da paleta Lospec). |
| **2. Cabeça Caricatural** | `lutadores/<id>/head.png` | 2 quadros `20×20` px (~15 min) | Partir de um template base de crânio `18×18` e desenhar os 2–3 traços marcantes do parente (óculos, barba, cabelo, chapéu) na pose `neutral` e duplicar alterando boca/olhos para `action_hit`. |
| **3. Arma Característica** | `lutadores/<id>/weapon.png` | 2–3 quadros `24×24` px (~10 min) | Desenhar o objeto fixo daquele familiar (ex.: espátula, violão, chinelo, livro) em `0°`, `45°` e 1 *smear* de impacto para o estado `weapon_attack`. |
| **4. Efeito do Poder** | `lutadores/<id>/power.png` | 2–3 quadros `24×24` px (~10 min) | Desenhar o projétil ou aura da habilidade especial (ex.: nota musical, brasa, onda de choque) disparado no estado `power_cast`. |
| **5. Manifesto JSON** | `lutadores/<id>/fighter.json` | ~20 linhas (~3 min) | Apontar `bodyArchetype` (`"standard"`), `palette`, `head`, `weapon`, `power` e parâmetros de gameplay do **Poder** e da **Arma**. |

Esse pipeline garante que **todos os Lutadores** nasçam com controles responsivos, *hitboxes* equilibradas e suporte completo aos 11 estados de combate da **Partida**, enquanto cada familiar mantém identidade visual imediata através do rosto, cores, **Arma** e **Poder**.

---

## Referências Primárias

1. **W3C — CSS Images Module Level 3 (`image-rendering`)**: https://www.w3.org/TR/css-images-3/#the-image-rendering
2. **MDN Web Docs — CSS `image-rendering` (`pixelated` / `crisp-edges`)**: https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering
3. **MDN Web Docs — `CanvasRenderingContext2D.imageSmoothingEnabled`**: https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/imageSmoothingEnabled
4. **Khronos Group — WebGL 2.0 Specification & OpenGL ES 3.0 Specification (`GL_NEAREST`, Texture Lookup)**: https://registry.khronos.org/webgl/specs/latest/2.0/ e https://registry.khronos.org/OpenGL/specs/es/3.0/es_spec_3.0.pdf
5. **MAME Official Source Drivers (Resoluções nativas de hardware arcade 2D)**:
   - Capcom CPS-1 (`384×224`): https://github.com/mamedev/mame/blob/master/src/mame/capcom/cps1.cpp
   - SNK Neo Geo (`320×224`): https://github.com/mamedev/mame/blob/master/src/mame/snk/neogeo.cpp
   - Midway Y-Unit / *Mortal Kombat* (`400×254`): https://github.com/mamedev/mame/blob/master/src/mame/midway/midyunit.cpp
6. **GDC Vault — Mariel Cartwright (*Skullgirls*), *"Animation Bootcamp: Making Fluid and Powerful Animations For 'Skullgirls'"***: https://www.gdcvault.com/play/1020307/Animation-Bootcamp-Making-Fluid-and
7. **Aseprite — Documentação Oficial e Licenciamento**:
   - Command Line Interface (`--sheet`, `--data`, `--split-layers`, `--list-tags`, `--list-slices`, `--trim`, `--sheet-pack`): https://www.aseprite.org/docs/cli/
   - Slices & Pivots: https://www.aseprite.org/docs/slices/
   - Sprite Sheet Export: https://www.aseprite.org/docs/sprite-sheet/
   - Lua Scripting: https://www.aseprite.org/docs/scripting/
   - FAQ Oficial (uso comercial de assets e compilação): https://www.aseprite.org/faq/
   - End-User License Agreement (`EULA.txt`, cláusulas `2(b)` e `2(g)`): https://github.com/aseprite/aseprite/blob/main/EULA.txt
8. **Pixelorama (Orama Interactive) — Documentação Oficial e Licença MIT**:
   - Site oficial: https://pixelorama.org/
   - Documentação oficial (Import/Export e CLI `--headless --spritesheet --json --split-layers`): https://orama-interactive.github.io/Pixelorama-Docs/
   - Repositório e Licença MIT: https://github.com/Orama-Interactive/Pixelorama/blob/master/LICENSE
9. **LibreSprite — Repositório Oficial e Licença GPLv2**: https://github.com/LibreSprite/LibreSprite e https://github.com/LibreSprite/LibreSprite/blob/master/LICENSE.txt
10. **Piskel — Repositório Oficial e Licença Apache 2.0**: https://github.com/piskelapp/piskel e https://github.com/piskelapp/piskel/blob/master/LICENSE
11. **Lospec — Palette List & Formatos de Exportação**: https://lospec.com/palette-list
12. **Phaser 3 / PixiJS / TexturePacker — Especificações de Spritesheet JSON**:
    - Phaser `LoaderPlugin.aseprite`: https://docs.phaser.io/api-documentation/class/loader-loaderplugin#aseprite
    - PixiJS `Spritesheet`: https://pixijs.download/release/docs/assets.Spritesheet.html
    - CodeAndWeb TexturePacker Data Formats (`json-array` / `json-hash`): https://www.codeandweb.com/texturepacker/documentation/data-formats
13. **PixelLab — Documentação Oficial, API v2 e MCP**:
    - Documentação oficial (`Animate with Skeleton`, configuração `fixed head -> always`): https://www.pixellab.ai/docs
    - Documentação da REST API v2 e custos por endpoint: https://api.pixellab.ai/v2/docs
    - Integração MCP oficial: https://api.pixellab.ai/mcp/docs
14. **Retro Diffusion — Plataforma Oficial e Licenciamento Comercial**: https://www.retrodiffusion.ai/
