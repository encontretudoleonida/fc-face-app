# FICHA-CRANIUM.md — A ficha do app espelhando o Cranium real

**O que é:** a estrutura nova da FICHA de configuração do app, reorganizada pra
espelhar como o criador do EA FC **realmente** funciona por dentro (pesquisas de
2026-12-19: `MODDING-PC.md` e `CATALOGO-COMUNIDADE.md`).

**Status:** estrutura **pronta e parada** — ainda **NÃO aplicada** no
`index.html` (outra frente está editando o arquivo; aplicar depois, junto com a
atualização da §7/§14 da `ESPECIFICACAO.md`). A versão máquina desta estrutura
está em `dados-cranium.json`, no mesmo formato pensado pra receber o catálogo
do primo (§7 da spec).

---

## 1. Princípios

1. **A ficha segue a organização do jogo, não a nossa conveniência.** O criador
   do FC mistura três tipos de escolha, e a ficha agora separa os três:
   - **Grade numerada** — o menu mostra um número (Hair Style 261, Neck 175…).
     A ficha traz o número **quando confirmado**; sem confirmação, traz a
     descrição visual + "ache o nº com essa descrição e anote" (regra §11.6).
   - **Opção nomeada** — o menu mostra um nome (cores de cabelo/olhos/pele).
     A ficha traz o nome exato da grade.
   - **Custom + sliders (Sculpt)** — não existe número: a ficha traz a
     instrução por eixo (largura / altura-posição / projeção / formato) no
     nível medido.
2. **Etiquetas honestas em cada item:**
   - ✅ **CONFIRMADO** — visto em fonte citada (print/vídeo do jogo, ferramenta
     de modding documentada, EA oficial).
   - ⚠️ **A CONFIRMAR** — plausível ou parcialmente documentado, mas **ninguém
     publicou a prova**; tratar como hipótese até o primo conferir no jogo.
   - ❌ **NÃO EXISTE** — a pesquisa mostrou que o item não existe no criador
     vanilla (não prometer, não "preencher" como se existisse).
3. **Campo interno é referência técnica, não instrução pro usuário.** A coluna
   "campo interno" (ex.: `hairtypecode`) serve pro catálogo do primo e pras
   ferramentas de PC (RDBM, FC Editor). Quem usa a ficha no console continua
   seguindo o **menu do jogo**. Campo interno **nunca** é apresentado ao
   usuário final como se fosse o número do menu — essa igualdade, pra
   cabelo/barba, **não está documentada** (ver §4).
4. **Nada aqui foi inventado.** Todo dado duro tem a fonte ao lado, herdada dos
   dois arquivos de pesquisa.

## 2. Como o Cranium organiza o rosto (o resumo que manda na estrutura)

- **Presets + morph:** fora a escultura, a aparência clássica mora na tabela
  `players` do banco do jogo, em campos herdados da era FIFA (`hairtypecode`,
  `facialhairtypecode`, `skintonecode`, `eyecolorcode`, `eyebrowcode`…).
- **O rosto esculpido NÃO é um modelo 3D guardado:** é **dado de morph em 3
  tabelas do banco — `fat`, `flesh` e `skeletal` — com 550+ colunas** no
  total, que deformam um modelo-base (FB Morph/Frostbite). Os sliders do
  criador são uma abstração sobre esses dados.
  Fonte: decoruiz (FCE Character Editor) —
  https://www.patreon.com/decoruiz/posts/fce-character-162876939 ·
  EA oficial — https://www.ea.com/news/cranium-technology-ea-sports-fc-25
- **Os 8 grupos de presets internos do Cranium** (os que o próprio decoruiz usa
  ao mapear foto → rosto na ferramenta dele): **Forehead, Eyebrows, Eyes,
  Nose, Cheeks, Mouth, Chin, Jaw** — testa, sobrancelhas, olhos, nariz,
  bochechas, boca, queixo, mandíbula. A ficha nova é organizada por eles.
- O menu **Sculpt** mostra regiões além dos 8 grupos (Head/Skull, Ears, Neck,
  Define, têmporas) — elas entram como regiões adicionais do Bloco D.

## 3. A ficha nova — bloco por bloco

### Bloco A — Base e pele (menu Head → Select Head + Skin)

| Item no app | No menu do jogo | Campo interno | Tipo | Status | O que já sabemos |
|---|---|---|---|---|---|
| Cabeça base | Select Head / Full Head (grade de rostos prontos) | `headtypecode` + `headclasscode`; cabeça escaneada: `headassetid` + `hashighqualityhead` | Grade (rostos) | ⚠️ total da grade desconhecido | Cabeça escaneada: `headassetid` = **playerid** do dono (Messi = 158023) ✅ documentado nas wikis do Aranaktu. Quantas cabeças base tem a grade: **ninguém contou publicamente** — item do §7. |
| Tom de pele | Skin Tone (numerado) | `skintonecode` | Grade numerada | ✅ campo e seletor confirmados; ⚠️ total de tons NÃO confirmado | Receitas FC 25 usam Tone **5** e **6**. A estimativa "12 tons" é de ferramenta de IA não-oficial 🔴 — **não usar como fato**. |
| Tez | Complexion (numerado) | ⚠️ campo exato não documentado (`skintypecode` é o candidato; o Cryo Texture Compositor gera complexion em runtime) | Grade numerada | ✅ seletor confirmado; ⚠️ campo interno | Receitas FC 25 usam Complexion **4, 5 e 9**. |
| Superfície da pele | Skin Surface (numerado) | ⚠️ idem Complexion | Grade numerada | ✅ seletor confirmado; ⚠️ campo interno | Receitas FC 25 usam Surface **10, 19 e 21**. |
| Detalhe da pele | Freckles / Scarring / Moles / Rosacea (menu Skin) | — (gerado pelo Cryo Texture Compositor) | Presets nomeados/numerados | ✅ existem no editor (gravação do FC 26) | Detalhe fino: valores e totais a confirmar no jogo (§7). |

### Bloco B — Cabelo e barba (menu Head → Hair)

| Item no app | No menu do jogo | Campo interno | Tipo | Status | O que já sabemos |
|---|---|---|---|---|---|
| Estilo de cabelo | Hair Style (grade numerada) | `hairtypecode` (+ `hairstylecode`, semântica exata ⚠️) | Grade numerada, **não-sequencial** | ✅ grade e números; ⚠️ menu ↔ código | Grade vista até **638**; **422 estilos escondidos** fora da grade (FIFER). Números com descrição confirmados no §4. |
| Cor do cabelo | Hair Colour (nomeada) | `haircolorcode` | Nomeada | ✅ | Confirmadas: **Warm Black, Cool Black, Dark Brown, Medium Brown, Dirty Blonde, Blonde** (e outras na grade). |
| Barba / pelo facial | Facial Hair (grade numerada, incl. "nenhum") | `facialhairtypecode` | Grade numerada | ✅ grade; ⚠️ menu ↔ código | **Total = 105 opções no FC 26** (FIFER). Nº **287** (FC 25) reutilizado em receitas; **243 e 286** vistos no FC 26. |
| Cor da barba/sobrancelha | Eyebrow & Facial Hair Colour (nomeada) | `facialhaircolorcode` | Nomeada | ✅ | Ex.: Warm Black nas receitas. |

### Bloco C — Rosto: presets numerados/nomeados (menu Head → Face)

| Item no app | No menu do jogo | Campo interno | Tipo | Status | O que já sabemos |
|---|---|---|---|---|---|
| Sobrancelhas (preset) | Eyebrows (grade numerada) | `eyebrowcode` | Grade numerada | ✅ grade; ⚠️ menu ↔ código | Grade passa de **221** (FC 25). Confirmados: **215, 218, 219 "Hard Angled", 221** — algumas variantes mostram **nome** na grade. (Ajuste fino da sobrancelha é no Sculpt, Bloco D.) |
| Cor dos olhos | Eye Colour (nomeada) | `eyecolorcode` | Nomeada | ✅ | Confirmadas: Brown, Dark Brown, Light Brown, Light Green, Light Blue (e outras). |
| Dentes | Teeth (grade numerada) | ⚠️ campo interno não documentado nas fontes — **não inventar nome de campo** | Grade numerada | ✅ grade; ⚠️ total | Vistos **1, 5 e 6** (FC 25). Total desconhecido (≥ 6) — contar no jogo (§7). |
| Pescoço (preset) | Neck (grade numerada) | ⚠️ campo interno não documentado | Grade numerada | ✅ grade; ⚠️ total | Vistos **9, 52 e 175** (FC 25) — passa de 175. O pescoço **também** é região do Sculpt (Bloco D): preset escolhe a base, sculpt ajusta. |

### Bloco D — Sculpt: os 8 grupos do Cranium + regiões adicionais

Por baixo de tudo deste bloco: morphs nas tabelas **`fat` / `flesh` /
`skeletal`** (550+ colunas). **Não existe número público** pra slider nenhum:
a EA nunca publicou a faixa nem o mapeamento slider → colunas. A ficha traz,
por grupo, os eixos que o menu mostra: **largura** (estreito↔largo),
**altura/posição** (baixo↔alto), **projeção** (trás↔frente) e **formato**
(arredondado↔angular) — nem todo grupo tem os 4 eixos; conferir no jogo.

| Grupo (app PT · termo do jogo) | O que a ficha entrega | Status |
|---|---|---|
| **Testa · Forehead** | Nível por eixo (altura/largura da testa) | ✅ grupo real do Cranium |
| **Sobrancelhas · Eyebrows (Sculpt)** | Espessura, arco, posição — por eixo (o preset numerado é o Bloco C) | ✅ |
| **Olhos · Eyes** | Formato, tamanho, espaçamento, posição — por eixo (+ cor no Bloco C) | ✅ |
| **Nariz · Nose** | Largura, projeção, ponta — por eixo | ✅ grupo real; ❌ **grade numerada NÃO existe** (ver §4) |
| **Bochechas · Cheeks** | Volume, maçãs, posição — por eixo | ✅ |
| **Boca · Mouth** | Largura, posição, lábios — por eixo | ✅ grupo real; ❌ **grade numerada NÃO existe** (ver §4) |
| **Queixo · Chin** | Formato, projeção, posição — por eixo | ✅ |
| **Mandíbula · Jaw** | Largura, definição/angularidade — por eixo | ✅ |
| Cabeça/Crânio · Head/Skull (adicional) | Largura do crânio, têmporas, formato geral | ✅ região do menu Sculpt |
| Orelhas · Ears (adicional) | Tamanho, posição (cima/baixo, frente/trás) | ✅ região do menu Sculpt; sem grade numerada conhecida |
| Pescoço · Neck/Define (adicional) | Largura/definição — ajuste fino do preset do Bloco C | ✅ região do menu Sculpt |

### Bloco E — Fora do rosto (contexto, fora da ficha de rosto)

Abas **Info / Athletic / Kit / Animations** existem no editor completo, mas
seguem fora do escopo da ficha de rosto. **Tatuagem de pescoço: ❌ NÃO existe
no FC 26** (comunidade aponta vídeos disso como mod/fake) — a ficha nunca
promete. Tatuagem de braço existe no ecossistema Clubs; categoria exata no
editor do boneco: ⚠️ a confirmar (§7).

## 4. Dados duros já confirmados (integrados, com fonte)

**Contagens e estrutura**
- Barba: **105 opções** no total no FC 26 — FIFER (🟡 modder).
  https://fifermods.com/mods/fc26/features
- Cabelo: grade **não-sequencial**, números lidos na tela até **575+** no
  showcase do FC 26 e até **638** com o desbloqueio do FIFER; **422 estilos
  escondidos** além da grade — FIFER (🟡) + showcase MXEVIDEOS (🟢).
  https://fifermods.com/mods/fc26/features ·
  https://www.instagram.com/reel/DUOjLeFAZxm/
- Sobrancelhas: grade numerada passa de **221** (FC 25, 🟢 tutoriais).
- Morph do Cranium: 3 tabelas (`fat`, `flesh`, `skeletal`), **550+ colunas**
  — decoruiz (🟡). Uma ferramenta paga fala em "646 controles" 🔴 (marketing,
  não usar).

**Números com descrição (🟢 vistos na tela em tutoriais)**
- Cabelo **25** = curto/raspado (receita R9, FC 25) ·
  **94** = curto clássico anos 2000 (CR7 2008, FC 25) ·
  **113** = curto descolorido platinado (Neymar 2017, FC 25) ·
  **524** = longo preso pra trás (Ronaldinho, FC 25).
  Fontes: reels @ak.10hd — links completos em `CATALOGO-COMUNIDADE.md` §1/§10.
- Cabelo FC 26 vistos na grade, **sem descrição confirmada**: 21, 45, 69, 82,
  223, 226, 261 (+ os do showcase: 39, 41, 43, 47, 53, 56, 57, 60, 63–65,
  374, 390, 431, 445, 446, 448, 451, 462, 529, 543–546, 572, 574, 575).
- Sobrancelhas: **215** (CR7 2008), **218** (Neymar 2017), **219 "Hard
  Angled"** (Ronaldinho), **221** (R9) — FC 25.
- Barba: **287** (FC 25, Neymar 2017 e Ronaldinho — curta/cavanhaque);
  **243, 286** (FC 26, cavanhaque/bigode).
- Dentes: **1** (Neymar 2017), **5** (Ronaldinho), **6** (R9) — FC 25.
- Pescoço: **9** (Neymar 2017), **52** (R9 e Ronaldinho), **175** (CR7 2008)
  — FC 25.
- Pele (FC 25): Skin Tone **5–6** · Complexion **4–9** · Skin Surface
  **10–21** (faixas do que as 4 receitas usam — **não** são os totais).

**Correções que a pesquisa impôs (não voltar atrás)**
- ❌ **Nariz e boca NÃO têm grade numerada no criador vanilla** — é sempre
  "Custom" + sliders. "Nose 170"/"Mouth 202" em conteúdo de terceiros vem de
  mod/ferramenta de PC. Nunca usar como número do jogo.
- ❌ **FC 27 "ainda não lançou"** — lançou em **25/09/2026** (EA oficial).
  O que falta é extrair os dados do editor dele (§7 vale pros dois jogos).
- ⚠️ **Menu ↔ código interno (cabelo/barba/sobrancelha): NÃO documentado.**
  O banco usa `hairtypecode`/`facialhairtypecode`/`eyebrowcode`, mas nenhuma
  fonte pública afirma que o número do menu é esse código. Só a cabeça
  escaneada tem mapeamento público (`headassetid` = playerid).

## 5. Como a análise automática atual (3 níveis) se encaixa

A análise da foto (§11 da spec) mede proporções 2D e classifica cada item em
**3 níveis**. Nesta estrutura, cada medida cai num grupo do Cranium e vira a
instrução daquele grupo — sem prometer precisão que não existe: nível é
**direção de slider** (esquerda / centro / direita), não número, porque a
faixa dos sliders não é pública.

| Medida atual da análise (§11.2) | Cai em | Vira na ficha nova |
|---|---|---|
| Formato da cabeça | Bloco D · Head/Skull (+ proporções gerais) | Formato geral + ponto de partida da cabeça base (Bloco A) |
| Testa (altura) | Bloco D · **Forehead** | Eixo altura da testa, 3 níveis |
| Sobrancelhas (espessura) | Bloco D · **Eyebrows** + Bloco C (preset/cor) | Eixo espessura, 3 níveis; preset numerado só com catálogo confirmado |
| Olhos — espaçamento e formato | Bloco D · **Eyes** | Eixos espaçamento/formato, 3 níveis |
| Cor dos olhos (íris amostrada) | Bloco C · Eye Colour | **Nome** da grade mais próximo ✅ |
| Nariz — largura | Bloco D · **Nose** | Eixo largura, 3 níveis |
| Nariz — projeção e ponta (inferidas) | Bloco D · **Nose** | Eixos projeção/ponta, 3 níveis, selo ⚠ confira (sem foto de perfil não se mede profundidade) |
| Bochechas — volume e maçãs | Bloco D · **Cheeks** | Eixos volume/maçãs, 3 níveis |
| Boca — largura; lábios | Bloco D · **Mouth** | Eixos largura/lábios, 3 níveis |
| Queixo — formato e projeção (inferida) | Bloco D · **Chin** | Eixos formato/projeção, 3 níveis |
| Mandíbula (largura) | Bloco D · **Jaw** | Eixo largura, 3 níveis |
| Tom de pele (pixel das bochechas) | Bloco A · Skin Tone | Tom mais próximo da escala; **número** só quando o catálogo confirmar a escala |
| Detalhe da pele (variação de luminância) | Bloco A · Complexion/Surface + detalhe | Sugestão ⚠ confira (sardas são ambíguas em foto) |
| Cor do cabelo (faixa acima da testa) | Bloco B · Hair Colour | **Nome** da grade mais próximo ✅ |
| Estilo de cabelo (comprimento/textura) | Bloco B · Hair Style | **Descrição** genérica + "anote o nº" — número exato a análise não chuta (§11.6) |
| Barba (presença, Δ luminância) | Bloco B · Facial Hair | Descrição ("curta e desenhada"…) + "anote o nº", sempre ⚠ confira |
| Pescoço (inferido da mandíbula) | Bloco C · Neck + Bloco D · Neck/Define | Nível de largura ⚠ confira |
| Orelhas (sem medida frontal) | Bloco D · Ears | Valor mais provável ⚠ confira (§11.6) |
| Dentes (sem medida, boca fechada) | Bloco C · Teeth | Valor mais provável ⚠ confira (§11.6) |

**Regras que continuam valendo:** nenhum campo vazio (§11.6); selos
"✔ automático / ⚠ confira" (§11.3); quando o catálogo do primo confirmar um
número/descrição, o item correspondente **troca a descrição genérica pelo
número real** — e só aí.

## 6. Formato da ficha nova (saída, quando aplicada no app)

```
⚽ MEU BONECO — EA FC 26 (ficha gerada pelo app)
A. BASE E PELE
   Cabeça base: <formato> · Tom de pele: <tom> · Tez: <…> · Superfície: <…> · Detalhe: <…>
B. CABELO E BARBA
   Cabelo: <cor nomeada> · Estilo: <descrição ou nº confirmado> · Barba: <descrição ou nº> · Cor do pelo: <nomeada>
C. ROSTO — PRESETS
   Sobrancelhas: <nº confirmado ou descrição> · Olhos: <cor nomeada> · Dentes: <nº ou "padrão"> · Pescoço: <nº ou nível>
D. ESCULTURA (Sculpt — deslize conforme o nível)
   Testa: <…> · Sobrancelhas: <…> · Olhos: <…> · Nariz: <…> · Bochechas: <…>
   Boca: <…> · Queixo: <…> · Mandíbula: <…> · Crânio: <…> · Orelhas: <…>
⚠ Aproximação máxima com as opções do jogo — não é scan 3D.
```

## 7. O que continua impossível / a confirmar (não esconder)

- **Lista completa número → descrição** de cabelo, barba, sobrancelha, dentes
  e pescoço: **não existe publicamente** — só se constrói pelo caminho do §7
  da spec (banco bruto + cruzamento empírico no jogo/ferramenta).
- **Faixa dos sliders do Sculpt:** a EA nunca publicou; terceiros estimam
  0–100 🔴. Até o primo ler no jogo, a ficha trabalha com 3 níveis.
- **Totais:** tons de pele, cabeças base, dentes — ninguém contou em aberto.
- **Editor do FC 27:** jogo lançado (25/09/2026), mas categorias/numeração do
  criador dele ainda **não extraídos** — o §7 vale pros dois.
- **Render "igual ao jogo" fora do jogo:** impossível — as ferramentas de PC
  só chegam lá rodando com a engine e os assets do próprio jogo. A prévia do
  app continua ilustrativa; o que se leva pro jogo é esta ficha.
