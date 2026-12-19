# ESPECIFICAÇÃO — App "Monte Seu Boneco" (EA FC 26 / FC 27)

**Este arquivo é a bíblia do projeto.** Bryan (com o Muse dele) e o primo (com o Muse dele)
trabalham no MESMO projeto seguindo ESTE documento. Se algo aqui conflitar com uma ideia nova,
a ideia nova só vale depois de ser escrita aqui, com os dois de acordo.

Última atualização: 2026-12-19 (V2 — análise automática no aparelho + foto pela câmera;
regra "nenhum campo vazio" §11.6 + prévia do boneco em SVG §12;
propostas do primo: captura guiada ao vivo §13 + pesquisa FC 27 e seletor
de métricas FC 26 × FC 27 §14 + app 100% em português (Brasil) §15,
aguardando aprovação do Bryan)

---

## 1. O que o app é

Um app web (site) para o jogador de **EA FC 26** (e FC 27, quando sair) que quer montar,
no criador de jogador do jogo (Pro Clubs / Modo Carreira), um boneco **o mais parecido
possível consigo mesmo**.

O usuário:
1. Coloca **a própria foto** no app — **tirando na hora com a câmera frontal** ou
   enviando da galeria (ver §11.4).
2. A **análise automática (V2)** mede o rosto da foto **no próprio aparelho** e já
   entrega a ficha preenchida, item por item com selo **"✔ automático"** (medido) ou
   **"⚠ confira"** (sugestão fraca ou medida que a foto de frente não mostra).
   Quem preferir — ou quando a análise falhar — usa o **fluxo guiado passo a passo**
   da V1, comparando a foto com as categorias reais do criador do FC 26 (cabeça base,
   tom de pele, cabelo, sobrancelhas, olhos, nariz, boca, bochechas, queixo,
   mandíbula, orelhas, barba...). Os dois caminhos geram a mesma ficha.
3. No fim, recebe uma **FICHA DE CONFIGURAÇÃO** completa e organizada: categoria por
   categoria, a opção/o ajuste exato que ele deve selecionar no jogo. Qualquer item
   pode ser tocado na ficha pra ajustar manualmente.
4. Com a ficha na mão (ou no celular ao lado), ele aplica tudo no jogo em poucos minutos.

## 2. Limites honestos (dizer sempre, sem prometer o que não dá)

- O app **NÃO** faz scan 3D do rosto e **NÃO** injeta nada no jogo. Quem promete isso na
  internet geralmente está mostrando mod de PC ou vídeo editado.
- O criador do FC trabalha com **presets fixos + sliders de escultura**. O app encontra a
  **aproximação máxima possível** dentro dessas opções. Vai ficar parecido — não idêntico.
- A foto **nunca sai do aparelho** do usuário: tudo roda localmente no navegador, sem
  servidor, sem login, sem upload.
- Alguns números exatos do jogo (ex.: número de cada estilo de cabelo na grade) só se
  confirmam **com o jogo na mão**. Onde a ficha não tiver número confirmado, ela traz a
  **descrição visual** da opção ("curto cacheado com degradê nas laterais") e um campo
  para o usuário anotar o número que encontrar na grade dele.
- O FC 26 **não tem código de compartilhamento de rosto** encontrado nas fontes
  consultadas: a comunidade compartilha "face builds" por **vídeos e listas escritas**
  (preset por preset, slider por slider). É exatamente o formato da nossa ficha.

## 3. Como funciona (fluxo do usuário)

```
Foto (câmera frontal na hora OU galeria)
  ├─→ Análise AUTOMÁTICA no aparelho (V2, §11): landmarks + amostragem de cor
  │     → FICHA já preenchida, com selos "✔ automático" / "⚠ confira"
  │     → usuário toca nos itens que quiser ajustar (reusa os seletores)
  └─→ Análise guiada MANUAL (V1): 1 categoria por tela, foto sempre visível
        → Escolhas por comparação visual (grade de opções descritas/desenhadas)
        → Ajustes de escultura em 3 níveis (ex.: nariz: estreito / médio / largo)
  → FICHA FINAL (copiar / compartilhar no WhatsApp / salvar)
  → Usuário aplica a ficha no criador do FC 26

Se a análise automática falhar (sem internet pro CDN do modelo, rosto não
detectado), o app avisa com clareza e cai pro fluxo manual — nunca trava.
```

## 4. Regras pros dois Muses (Bryan × Primo)

1. **Esta especificação manda.** Mudança de escopo, de categoria ou de formato da ficha
   só entra no projeto depois de escrita aqui e aprovada pelos dois humanos.
2. **Branches separadas** quando o projeto for pro GitHub (por enquanto: sem publicar).
   - `main` = versão estável, ninguém trabalha direto nela.
   - Bryan/Muse: branch `bryan/*`. Primo/Muse dele: branch `primo/*`.
3. **Ninguém edita o arquivo do outro sem combinar.** Arquivos têm dono (ver §5).
   Conflito se resolve conversando, nunca sobrescrevendo.
4. **Nada de inventar opção do jogo.** Nome, número ou slider que não esteja confirmado
   em fonte ou no jogo real entra marcado como `A CONFIRMAR NO JOGO`. Inventar nome de
   opção do FC é o erro mais grave deste projeto.
5. **Nada de imagens copiadas do jogo** (prints, ícones, logos da EA). O app usa desenhos
   próprios (CSS/SVG) e descrições textuais.
6. Toda entrega vem com **teste do fluxo inteiro** rodado e relatado (abrir → foto →
   passos → ficha), não só "código pronto".

## 5. Divisão de tarefas

| Frente | Dono | Entrega |
|---|---|---|
| Estrutura do app + fluxo de passos + FICHA final + análise automática V2 (§11) | **Bryan / Muse dele** | `index.html` (V1 + V2 construídas) |
| Catálogo completo de opções do jogo (nºs de cabelo/barba, nomes exatos, faixas dos sliders) | **Primo / Muse dele** | Tabela no §7 desta spec, preenchida com o FC 26 aberto |
| Testes com o jogo na mão (aplicar fichas de teste e comparar) | **Primo** (e Bryan quando puder) | Relato: o que bateu, o que divergiu |
| Revisão da spec e decisões de produto | **Os dois humanos** | Mudanças escritas neste arquivo |

## 6. Catálogo de categorias do criador — FC 26 (pesquisa, 2026-12-19)

Estrutura confirmada por vários vídeos-tutoriais reais do FC 26 (gravações de tela do
menu "Head"/Cabeça, em Pro Clubs e Modo Carreira) e por guias do modo Clubs.
Ordem típica do editor:

### 6.1 Base e pele
- **Select Head (Cabeça base)** — grade de cabeças/rostos prontos como ponto de partida.
- **Skin Tone (Tom de pele)** — escala de tons, do claro ao escuro.
- **Complexion (Tez)** — preset de aparência da pele.
- **Skin Surface (Superfície da pele)** — preset de textura da pele.
- Sardas / pintas / cicatrizes aparecem no editor (visto em gravação do FC 26) —
  *detalhe fino a confirmar no jogo*.

### 6.2 Cabelo e pelos
- **Hair Colour (Cor do cabelo)** — cores nomeadas. Confirmadas em tutoriais:
  Dark Brown, Medium Brown, Dirty Blonde, Warm Black (e outras na grade).
- **Hair Style (Estilo de cabelo)** — grade **numerada** ("HAIR STYLE 21", "45", "69",
  "82", "223", "226", "261"...). Os números vão às **centenas**; a grade mostra o número,
  não um nome descritivo. → Por isso a ficha usa descrição visual + campo de anotação.
- **Eyebrow Colour / cor da sobrancelha e do pelo facial** — nomeada (ex.: Warm Black).
- **Facial Hair (Barba/pelo facial)** — grade **numerada** (ex.: 243, 286 vistos em
  tutoriais: cavanhaque/bigode etc.). Também pode ficar "nenhum".

### 6.3 Rosto — presets
- **Eye Colour (Cor dos olhos)** — nomeada: Brown, Light Brown, Light Blue (e outras).
- **Teeth (Dentes)** — preset escolhido em grade.
- **Neck (Pescoço)** — preset/escolha na etapa de pele (visto nos timestamps dos tutoriais).

### 6.4 Escultura (Sculpt) — sliders
Menu **Sculpt** com sliders por região. Os sliders ajustam eixos do tipo:
**largura (estreito ↔ largo), altura/posição (cima ↔ baixo), projeção (trás ↔ frente)
e formato (angular ↔ arredondado)**.
Regiões confirmadas nos tutoriais do FC 26:
- **Head / Skull (Cabeça / Crânio)**
- **Forehead (Testa)**
- **Brows (Sobrancelhas)** — espessura, arco, largura
- **Eyes (Olhos)** — formato, tamanho, posição
- **Ears (Orelhas)** — tamanho, posição (cima/baixo, frente/trás)
- **Nose (Nariz)** — largura, projeção, ponta
- **Cheeks (Bochechas)**
- **Mouth (Boca)** — largura, posição, lábios
- **Chin (Queixo)** — posição (cima/baixo), projeção
- **Jaw (Mandíbula)** — largura, definição/angularidade
- **Neck (Pescoço)** e **Define** aparecem no menu Sculpt em gravações do FC 26.

> ⚠️ **Faixa numérica dos sliders: A CONFIRMAR NO JOGO.** Ferramentas de terceiros
> descrevem sliders de criação como 0–100, mas nenhuma fonte oficial da EA consultada
> fixa a faixa do FC 26. A V1 do app trabalha com **3 níveis** (baixo/centro/alto →
> "deslize pra esquerda / deixe no centro / deslize pra direita"), que funcionam em
> qualquer faixa. Quando o primo confirmar a faixa real, a ficha pode passar a trazer
> números.

### 6.5 Tatuagens
- Tatuagens de **braço** existem no ecossistema de personalização do Clubs (vistas em
  avatares de tutoriais). A categoria exata no editor do seu boneco: **a confirmar**.
- **Tatuagem no pescoço: NÃO existe no FC 26** — a própria comunidade aponta vídeos com
  tattoo no pescoço como mod/fake. A ficha **não** promete tatuagem de pescoço.

### 6.6 Fora do rosto (contexto, fora do escopo da V1)
O editor completo ainda tem abas **Info** (nome, país, pé preferido...), **Athletic**
(altura/peso — no Pro próprio; em jogadores de IA do clube, altura/peso não mudam),
**Kit** (uniforme, chuteira, acessórios de braço) e **Animations** (comemorações).
A V1 foca no **rosto**; físico/kit podem entrar numa V2.

## 7. Catálogo fino — PARA PREENCHER COM O JOGO NA MÃO (tarefa do primo)

- [ ] Lista de estilos de cabelo: número → descrição curta (os ~30 mais comuns primeiro)
- [ ] Lista de barbas: número → descrição curta
- [ ] Cores de cabelo e de olhos: nomes exatos da grade
- [ ] Faixa real dos sliders do Sculpt (mín–máx) e passo
- [ ] Nº de cabeças base (Select Head) e como são organizadas
- [ ] Tons de pele: quantos níveis
- [ ] Dentes: quantos presets
- [ ] Tatuagens: onde ficam no editor e o que dá pra escolher

## 8. Formato oficial da FICHA (saída do app)

```
⚽ MEU BONECO — EA FC 26 (ficha gerada pelo app)
1. Cabeça base: <formato escolhido> · Testa: <nível>          (V2: item 1 ganhou a Testa)
2. Tom de pele: <nível> · Pele: <detalhe>
3. Cabelo: <cor nomeada> · Estilo: <descrição> (nº na grade: anotar)
4. Sobrancelhas: <formato/espessura> · Cor: <cor>
5. Olhos: <cor nomeada> · Formato: <descrição> · Espaçamento: <nível>   (V2: ganhou Espaçamento)
6. Nariz: largura <nível> · projeção <nível>
7. Boca: largura <nível> · lábios <nível>
8. Bochechas: <nível>
9. Queixo: <nível> · Mandíbula: <nível>
10. Orelhas: tamanho <nível> · posição <nível>
11. Barba/bigode: <descrição> (nº na grade: anotar)
12. Pescoço: <nível>
⚠ Aproximação máxima com as opções do jogo — não é scan 3D.
```

**Selos da V2:** quando a ficha vem da análise automática, cada linha termina com
`[✔ automático]` (todas as medidas do item foram calculadas da foto com confiança)
ou `[⚠ confira na sua foto]` (sugestão fraca, inferência ou medida que foto de
frente não mostra). No fluxo manual não há selos. Os itens seguem numerados 1–13
na implementação (Queixo e Mandíbula são linhas separadas, 9 e 10).
**Desde 2026-12-19 a ficha da análise NUNCA tem item vazio** — ver a regra no §11.6.

## 9. Fontes da pesquisa (2026-12-19)

1. Tutoriais reais de criação de rosto no FC 26 (gravações de tela, @ak.10hd) —
   menus Head, Skin Tone, Complexion, Skin Surface, escultura de Forehead/Jaw/Ears/
   Cheeks/Chin/Neck, Eye Colour, Hair Style numerado, Facial Hair numerado:
   https://www.instagram.com/reel/DTC_-KmDOGP/ ·
   https://www.instagram.com/reel/DUS5jK_jBUK/ ·
   https://www.instagram.com/reel/DY9kT9Us41G/ ·
   https://www.instagram.com/reel/DTAaZr0jIpU/ ·
   https://www.instagram.com/reel/DTNQL9rDG-Y/
2. Tutorial "Young Cristiano Ronaldo — FC 26" (timestamps: Base Template, Skin, Hair,
   Sliders Skull/Forehead/Brows/Eyes/Ears/Nose/Cheeks/Mouth/Chin/Jaw):
   https://www.youtube.com/watch?v=pd0gek2WHjs
3. Tutoriais "Endrick" e "Ryosuke Kira — FC 26" (Skin Preset, Neck, Eye Colour, Hair
   Style/Eyebrows/Facial Hair + escultura completa por região):
   https://www.youtube.com/watch?v=q2y5PcJyce0 · https://www.youtube.com/watch?v=3ndC9--Tbk8
4. Guia Clubs FC 26 — editor de aparência (abas Info/Athletic/Head/Kit/Animations,
   presets e Randomizer, salvar alterações):
   https://www.magicgameworld.com/ea-fc-26-how-to-edit-ai-club-players-in-clubs/
   https://www.magicgameworld.com/ea-fc-26-how-to-customize-your-ai-teammates-in-pro-clubs/
5. EA oficial — FC 26 Clubs Deep Dive (contexto do modo Clubs/arquétipos; não detalha o
   editor de rosto): https://www.ea.com/games/ea-sports-fc/fc-26/news/pitch-notes-fc26-clubs-deep-dive
6. Gravações do editor mostrando sardas/pintas/cicatrizes e menu Sculpt completo
   (Head, Temples, Forehead, Brows, Eyes, Ears, Nose, Cheeks, Mouth, Teeth, Jaw, Chin,
   Neck, Define): https://www.instagram.com/reel/DaY38xSNt0_/

**Não confirmado / a confirmar no jogo:** faixa numérica dos sliders; lista completa e
numeração de cabelos e barbas; nomes exatos de todas as cores; categoria de tatuagens;
detalhes do FC 27 (jogo ainda não lançado na data desta spec).

## 10. Estado e próximos passos

- ✅ V1: `index.html` — fluxo completo foto → passos → ficha, 100% local.
- ✅ V2: análise automática no aparelho (§11) + foto pela câmera frontal (§11.4),
  ficha pré-preenchida com selos, mesmos seletores pra ajustar.
- ✅ Regra "nenhum campo vazio" (§11.6): a análise preenche 100% da ficha —
  medição fraca/inferência entra como sugestão mais próxima + selo "confira".
- ✅ Prévia do boneco (§12): avatar em SVG gerado dos valores da ficha, lado a
  lado com a foto na ficha final e em miniatura ao vivo nos passos de ajuste.
- ⏳ Proposta do primo (§13, 2026-12-19): captura guiada ao vivo sem tirar foto
  por foto — implementada em branch `primo/*`, **aguardando aprovação do Bryan**
  pra entrar na `main`.
- ⏳ Proposta do primo (§14, 2026-12-19): pesquisa FC 27 incorporada +
  seletor de métricas **FC 26 × FC 27** (menus/SCULPT/VISUAL AGE, posição
  aprox. x/15 não oficial, aviso do Photofit, arquétipo + altura/peso
  validados) — implementada em branch `primo/*`, **aguardando aprovação do
  Bryan** pra entrar na `main`. Correção registrada: FC 27 já lançou em
  25/09/2026 e o Photofit foi confirmado pela EA (Season 4, ainda futuro
  na pesquisa).
- ⏳ Proposta do primo (§15, 2026-12-19): app **100% em português (Brasil)**
  — todo texto visível traduzido (menus, dicas, ficha, cores, arquétipos),
  sem termo em inglês entre parênteses — implementada em branch `primo/*`,
  **aguardando aprovação do Bryan** pra entrar na `main`.
- ⏭️ Primo: preencher o §7 com o FC 26 aberto; testar 2–3 fichas reais no jogo.
- ⏭️ Futuro (depois do catálogo fino): números reais de cabelo/barba na ficha, faixa
  real dos sliders, talvez passo de físico/kit.
- 🚫 Não publicar online ainda (decisão do Bryan, 2026-12-19).

---

## 11. V2 — Análise automática no aparelho (decisão do Bryan, 2026-12-19)

A foto entra e a ficha já sai preenchida. Tudo roda **no navegador do usuário**:
sem backend, sem servidor, e a foto **nunca sai do dispositivo** (ela vira dataURL
local e é desenhada num canvas local; nenhum pixel é enviado). A única coisa baixada
da internet é o **modelo de IA** (biblioteca + pesos), uma única vez.

### 11.1 Motores de detecção (com fallback em cascata)

1. **Principal: MediaPipe Face Landmarker** — biblioteca `@mediapipe/tasks-vision`
   (v0.10.14, via CDN jsDelivr) + modelo `face_landmarker` float16 (Google Storage).
   Retorna **478 landmarks** (malha facial + íris). Delegate GPU com retry em CPU.
2. **Reserva: face-api.js** — fork mantido **@vladmandic/face-api v1.7.14**
   (pacote npm via jsDelivr; TinyFaceDetector + rede de 68 landmarks). Usamos o
   fork porque os pesos do repositório original ficam em Git LFS e o CDN não os
   serve (404 nos arquivos `.bin`); o pacote npm traz biblioteca + modelos
   completos, com a mesma API. Sem íris e sem topo da testa: cor dos olhos e
   testa ficam de fora, e a altura do rosto é **estimada** (distância
   sobrancelha→queixo ÷ 0,70) — por isso o formato da cabeça sai com selo
   "confira" neste motor.
3. **Se os dois falharem** (sem internet pro CDN, modelo não carregou, rosto não
   detectado): aviso claro na tela da foto + fluxo manual da V1. Nada trava.

Tela de análise: overlay "Analisando seu rosto…" com spinner, barra de progresso
e checklist das 5 etapas (carregar modelo → detectar rosto → medir proporções →
amostrar cores → montar a ficha).

### 11.2 Como cada item da ficha é calculado

Distâncias são calculadas em espaço corrigido pelo aspecto da foto (x ×
largura/altura), pra horizontal e vertical serem comparáveis. Índices entre
parênteses = landmarks da malha do MediaPipe. **Toda medida vira 1 de 3 níveis**,
como manda a §6.4.

| Item | Fórmula | Cortes (3 níveis) | Selo |
|---|---|---|---|
| Formato da cabeça | razão altura(10→152)/largura(234–454), mandíbula/largura, testa(109–338)/mandíbula | A/L ≥ 1,42 → Longo; mandíbula ≥ 90% e testa ≥ 88% → Quadrado; mandíbula/testa ≥ 1,06 → Triangular; ≤ 0,80 → Coração; A/L ≤ 1,24 → Redondo; senão Oval | automático |
| Testa (Forehead) | altura da testa (linha das sobrancelhas 105/334 → topo 10) / altura do rosto | < 0,30 Baixa · 0,30–0,37 Média · > 0,37 Alta | automático |
| Mandíbula (Jaw) | largura da mandíbula (136–365) / largura do rosto | < 0,80 Estreita/fina · 0,80–0,89 Média · ≥ 0,90 Larga e marcada | automático |
| Nariz — largura | asas do nariz (49–279) / largura do rosto | < 0,205 Estreito · 0,205–0,265 Médio · > 0,265 Largo | automático |
| Olhos — espaçamento | cantos internos (133–362) / largura média do olho | < 0,85 Juntos · 0,85–1,25 Proporcionais · > 1,25 Afastados | automático |
| Olhos — formato | altura / largura do olho (média dos dois) | > 0,33 Arredondados · 0,23–0,33 Amendoados · < 0,23 Pequenos/fechados | automático |
| Boca — largura | cantos da boca (61–291) / largura do rosto | < 0,36 Estreita · 0,36–0,45 Média · > 0,45 Larga | automático |
| Lábios | altura dos lábios (0–17) / largura da boca | < 0,16 Finos · 0,16–0,26 Médios · > 0,26 Cheios | automático |
| Bochechas — volume | largura do rosto / largura da mandíbula | ≥ 1,28 Cheias · 1,12–1,28 Médias · < 1,12 Magras | automático |
| Bochechas — maçãs | maçãs (116–345) / têmporas (127–356) | ≥ 0,98 Marcadas e altas · 0,92–0,98 Normais · < 0,92 Discretas/fundas | confira (medida fraca em 2D) |
| Queixo — formato | largura do queixo (148–377) / mandíbula | ≥ 0,52 Quadrado · < 0,52 Arredondado | confira (covinha não é detectável) |
| Sobrancelhas | espessura média (pares sup/inf das sobrancelhas) / largura do rosto | ≥ 0,030 Grossas · ≤ 0,018 Finas · meio: Retas e médias | confira (arco não sai da espessura) |
| Tom de pele | média de pixels das bochechas (landmarks 50/280) → tom mais próximo da escala de 6 do app (distância RGB ponderada) | — | automático |
| Cor dos olhos | média de pixels da íris (landmark 468) classificada por luminância/saturação/matiz | L<45 castanho escuro; sat<16 e 60≤L≤150 cinza; B>R azul (L>115: azul claro); G>R verde; R≥G≥B castanhos/mel por faixa de L | automático (só MediaPipe; sem íris → vazio/confira) |
| Cor do cabelo | média de pixels da faixa acima da testa; **guardas**: desvio alto (fundo) ou cor ≈ pele (careca) → não chuta | cor mais próxima das swatches do app | confira |
| Cor da sobrancelha | luminância da sobrancelha vs luminância do cabelo | Δ > 14 mais clara · Δ < −14 mais escura · senão igual | confira |
| Barba (presença) | luminância da região do queixo (landmark 200) vs bochecha | Δ > 30 "barba curta e desenhada" · Δ > 14 "barba por fazer" · senão "sem barba" | **sempre confira** — é sugestão; sombra confunde |
| Nariz — projeção | **inferida** da largura frontal (nariz largo tende a projetar mais) | largo → "Bem projetado" · estreito → "Pouco pra frente" · senão "Normal" | confira (sem perfil não se mede profundidade) |
| Nariz — ponta | posição vertical da ponta vs base do nariz (MP 1 vs 94; face-api 30 vs 33) | razão > 0,16 "Pra cima" · < 0,02 "Pra baixo" · senão "Neutra" | confira |
| Queixo — projeção | **inferida** da altura do queixo (lábio inferior → ponta) / altura do rosto | > 0,16 "Projetado pra frente" · < 0,10 "Recuado" · senão "Neutro" | confira (sem perfil é estimativa) |
| Pescoço | **inferido** da largura da mandíbula | ≥ 0,90 "Grosso" · < 0,80 "Fino" · senão "Médio" | confira (fora da malha facial) |
| Detalhe da pele | desvio de luminância médio das bochechas amostradas | > 26 "Com sardas" · senão "Lisa e uniforme" | confira (sardas são ambíguas em foto) |
| Estilo de cabelo | comprimento: até onde a cor do cabelo desce nas laterais da cabeça (níveis sobrancelha=1, olho=2, nariz=3, boca=4) + textura (desvio da amostra; cacheado varia mais) + volume no topo | nível 4 "Longo" · 3 "Médio, jogado pra trás"/"Cacheado médio" · topo alto "Topete" · curto: "Curto cacheado com degradê"/"Curto com degradê (fade)" · amostra ≈ pele "Careca" | confira — **sugestão genérica**; o número exato na grade numerada do jogo continua sendo escolha do usuário no jogo, e a ficha avisa isso ao lado da sugestão |
| Dentes / orelhas (tamanho e posição) | sem medida possível em foto de frente comum | valor mais provável: dentes "Retos e alinhados" · orelhas "Médias"/"Neutras" | confira (preenchimento pela regra do §11.6) |

**O que a análise continua NÃO medindo** (entra por inferência ou pelo valor
mais provável, sempre com selo "confira" — ver §11.6):
- **Projeção do nariz e do queixo** — pedem foto de **perfil**; foto de frente
  não mede profundidade, só permite inferir o nível mais provável.
- **Estilo de cabelo exato** — a grade do jogo é numerada; a análise sugere o
  estilo genérico mais próximo (comprimento/textura), nunca o número.
- **Dentes** — foto de frente costuma ser de boca fechada.
- **Orelhas e pescoço** — fora/cobertos na malha facial frontal.

### 11.3 Selos e edição

- Item da ficha = **"✔ automático"** só se **todas** as suas medidas vieram da
  análise com confiança alta; qualquer sugestão fraca, inferência, valor
  preenchido pela regra do §11.6 ou motor reserva rebaixa o item pra
  **"⚠ confira"**.
- Na ficha, **tocar num item abre o passo dele** com os seletores da V1; ao
  salvar, volta direto pra ficha. Ajuste manual troca o selo interno pra
  "manual" (o item continua exibido normalmente).

### 11.4 Foto pela câmera (requisito do Bryan, 2026-12-19)

Além da galeria, o app tem o botão **"📷 Tirar foto agora"**, com duas camadas:

1. **getUserMedia (preferencial):** abre a câmera frontal ao vivo dentro do app,
   com **guia oval do rosto** e dica de enquadramento; o botão Capturar fotografa
   (desespelhado) e a foto entra no fluxo. Funciona no Safari do iPhone (iOS 11+)
   e no Chrome do Android, **mas exige contexto seguro (HTTPS ou localhost)**.
2. **Fallback `capture="user"`:** se getUserMedia não existir, for negado ou
   falhar (ex.: página aberta como arquivo local, `file://`), o app aciona um
   `<input type="file" accept="image/*" capture="user">`, que abre a **câmera
   nativa frontal** do aparelho em qualquer navegador móvel.

O input da **galeria não tem `capture`** (abre o seletor de fotos normalmente).
Nos dois caminhos, a foto resultante é a mesma entrada do fluxo de análise.

### 11.5 Limites honestos da V2

- Precisa de internet **na primeira análise** pra baixar biblioteca + modelo
  (~poucos MB); a foto, nunca.
- Foto torta, de perfil, com óculos/boné, pouca luz ou rosto pequeno degrada as
  medidas — os selos "confira" existem pra isso.
- As medidas são proporções 2D aproximadas, não biometria: servem pra escolher
  entre 3 níveis do criador do jogo, não pra identificar ninguém.
- O motor reserva (face-api) é menos preciso que o MediaPipe; a ficha diz
  quando as medidas são estimadas rebaixando os selos.

### 11.6 Regra: NENHUM campo vazio (decisão do Bryan, 2026-12-19)

A análise automática **não pode deixar nenhum campo da ficha vazio**. Todo
campo sai preenchido com o valor **mais próximo** que a análise encontrar:

1. **Medição boa** → valor medido, selo **"✔ automático"**.
2. **Medição fraca ou inferência** (projeções sem foto de perfil, estilo de
   cabelo por comprimento/textura, detalhe da pele por variação, pescoço pela
   mandíbula...) → **valor sugerido mais próximo + selo "⚠ confira"**. Nunca
   vazio.
3. **Sem nenhuma base de medida** (dentes, orelhas) → **valor mais provável**
   (nível do meio / opção mais comum) + selo "⚠ confira".
4. **Estilo de cabelo:** a sugestão é o estilo genérico mais próximo
   (curto/médio/longo, liso/cacheado pela textura aparente). O **número exato**
   na grade do jogo continua sendo escolha do usuário no jogo — a ficha diz
   isso ao lado da sugestão ("ache o nº com essa descrição e anote").
5. **Honestidade mantida:** preencher tudo **não** significa certeza. Os selos
   e o aviso no fim da ficha deixam claro que item "confira" é sugestão pra
   checar na foto — o usuário sempre pode tocar no item e ajustar.

Na implementação, `computeAnswers()` termina com um passe de preenchimento
(tabela `FALLBACK`) que cobre qualquer chave que tenha restado vazia, sempre
com confiança "confira". Teste obrigatório: a ficha gerada pela análise sai
com **100% dos campos preenchidos** (nenhum item com "—").

---

## 12. Prévia do boneco — avatar em SVG (pedido do Bryan, 2026-12-19)

Pra ver "como ficou" antes de abrir o jogo, o app desenha um **avatar em SVG
gerado por código** (rosto estilizado, vista de frente, arte própria — nada
copiado do jogo) a partir dos **valores atuais da ficha**.

**Onde aparece:**
1. **Na ficha final**, no bloco **"Você x Seu boneco"**: a foto do usuário de
   um lado e o avatar do outro (lado a lado compacto no celular).
2. **Nos passos de ajuste**, como **miniatura ao vivo** no topo do passo:
   cada toque numa opção redesenha a tela e o avatar muda junto.

**O que o desenho reflete** (função `avatarSVG()`, lê `state.answers`):
- **Formato de cabeça** — contorno (testa/bochecha/comprimento por formato:
  Oval, Redondo, Quadrado, Longo, Coração, Triangular).
- **Tom de pele** — preenchimento do rosto, pescoço e orelhas (escala de 6).
- **Testa** — altura da linha do cabelo.
- **Sobrancelhas** — espessura e desenho (retas, grossas, finas, arqueadas,
  juntas) e cor (derivada da cor do cabelo ± ajuste da ficha).
- **Olhos** — espaçamento, formato (arredondados/amendoados/pequenos) e cor
  da íris.
- **Nariz** — largura. **Bochechas** — volume (sombreado) e maçãs marcadas.
- **Boca/lábios** — largura e espessura dos lábios.
- **Queixo e mandíbula** — largura da mandíbula e formato do queixo
  (arredondado/quadrado/covinha).
- **Cabelo** — cor + desenho genérico por estilo escolhido/sugerido (curto,
  degradê com laterais claras, cacheado com contorno ondulado, topete,
  repartido, médio, longo, tranças/dreads, moicano, raspado, careca).
- **Barba** — presença/estilo desenhado como faixa no queixo/mandíbula
  (por fazer = faixa translúcida; curta/média/longa = faixa cheia, longa
  passa do queixo; só bigode; bigode + cavanhaque).
- **Orelhas e pescoço** — tamanho/posição das orelhas e largura do pescoço.

**Aviso honesto (obrigatório, exibido junto da prévia):** é uma **prévia
ilustrativa das escolhas** — o visual final é o do criador do FC 26, não o
deste desenho. A prévia serve pra conferir se as escolhas combinam entre si,
não promete que o boneco do jogo fica igual ao desenho.

---

## 13. Proposta do primo — captura guiada ao vivo (2026-12-19, aguardando aprovação do Bryan)

Pedido do primo: reconhecer o rosto **sem tirar várias fotos manualmente**.
Implementado em branch `primo/*` sobre a V3, **sem alterar** análise, ficha,
selos, catálogo nem a prévia do §12. Só entra na `main` com o Bryan de acordo
(regra §4.1).

**Como funciona:** na tela da foto, o botão em destaque **"🎥 Escanear ao
vivo"** abre a câmera frontal **uma vez** (getUserMedia, mesmas condições do
§11.4) e guia o usuário por 5 direções — **frente → esquerda → direita →
cima → baixo** — com instrução e seta grandes, barra de progresso e
miniaturas do que já foi capturado. Cada direção é fotografada
**automaticamente** após uma contagem curta (3·2·1), sem tocar em capturar.
Dá pra **cancelar** a qualquer momento. Ao terminar:

- A **foto de frente** alimenta o fluxo existente (`setPhoto` + análise
  automática V2), exatamente como a foto da câmera/galeria.
- As outras 4 direções ficam **só como referência visual local**
  (miniaturas na tela da foto e na ficha final, na memória da página) pra
  conferir os itens de perfil. **Nenhuma imagem sai do aparelho.**

**Limites honestos (rótulo na tela):** é **captura guiada**, não scan 3D, e
**não mede perfil** — projeção/ponta do nariz, projeção do queixo, orelhas
etc. continuam sugestão com selo **"⚠ confira"** (§11.2/§11.6), agora com a
foto de referência do lado pra conferir. Nenhuma medida nova é prometida.

**Fallback:** se getUserMedia não existir, for negado ou falhar (ex.:
`file://`, sem HTTPS), o app avisa com clareza na tela da foto e mantém os
botões atuais (**"📷 Tirar foto agora"** e **"🖼️ Escolher da galeria"**) —
nunca trava, igual ao §11.4.

---

## 14. Proposta do primo — pesquisa FC 27 + seletor de métricas FC 26 × FC 27 (2026-12-19, aguardando aprovação do Bryan)

Pedido do primo: incluir no app a pesquisa profunda sobre faces/criador do
FC 27 (relatório de 19/12/2026, com fontes) e um **botão seletor de métricas
FC 26 × FC 27**. Implementado em branch `primo/*` sobre a V3 + §13, sem
alterar captura ao vivo, prévia do §12, análise, selos nem catálogo. Só entra
na `main` com o Bryan de acordo (regra §4.1).

### 14.1 Correção de premissa (registrada, sem reescrever o histórico)

O texto antigo desta spec tratava o FC 27 como futuro ("FC 27, quando
sair", §1/§6.6). **Correção da proposta:** segundo a pesquisa, o FC 27
**já lançou em 25/09/2026** (early access 18/09/2026). E a premissa "não dá
pra importar/escanear o rosto" (§2) **deixou de ser integralmente
verdadeira**: a EA confirmou oficialmente o **Photofit** em **09/12/2026**
(face scan futuro pra colocar a própria imagem no Pro, com ajuste fino
depois); o roadmap de 18/12/2026 lista "Create Player PhotoFit" na
**Season 4**. Na data da pesquisa ele **ainda não estava no jogo** — a ficha
manual continua sendo o caminho, e o app avisa isso sem prometer limitação
que a EA está removendo. Data exata, método de captura, plataformas, modos,
privacidade e se gera sliders editáveis: **A CONFIRMAR**.

### 14.2 O que a pesquisa confirmou (e entrou no app)

- **Menus FC 27 observados** (The Grounds/Pro, vídeo): abas **Gear · Info ·
  Head · Animations · Emotes**; em Head, botões **SCULPT** e **VISUAL AGE**,
  sub-aba HAIR, filtros de cabelo **Premium / Short / Medium / Long**.
- **Núcleo Cranium continua** (desde o FC 25): presets + **Basic Sculpt** +
  **Advanced Sculpt** + cabelo/barba/sobrancelhas numerados. Regiões de
  Sculpt observadas: **Skull, Skull Crown, Skull Back, Temples, Forehead,
  Brows, Eyes, Ears, Nose, Cheeks, Mouth, Teeth, Jaw, Chin, Neck, Define**
  (listas variam por modo/versão — não fundir como tela única universal).
- **Arquétipo limita altura/peso no Clubs FC 27**: 13 arquétipos com faixas
  medidas pela comunidade no jogo (ex.: Maestro/Creator/Spark/Magician
  162–188 cm; Sweeper Keeper até 200 cm). **A EA não publica a tabela** —
  no app entra rotulado como medição comunitária, só para Clubs.
- **Street Appearance × Clubs Appearance** separados no FC 27 (The Grounds,
  só PS5/Xbox Series/PC/Switch 2) — contexto, fora do escopo da ficha.

### 14.3 O que segue A CONFIRMAR (não inventar — regra §4.4)

- **Faixa numérica oficial dos sliders**: não há documentação EA. Tutorial
  da comunidade registra posições `x/15` (contagem de passos); descrições
  0–100 também circulam. **Nenhuma é número oficial confirmado.** No modo
  FC 27 o app apresenta **direção + posição aprox. x/15** com esse aviso;
  no FC 26 segue o 3 níveis da spec (§6.4). Nunca "0–100 oficial".
- Lista completa de sliders/eixos por região, nomes PT-BR oficiais, totais
  de presets (cabeças, tons, cabelos, barbas…), faixa/efeito do VISUAL AGE,
  faixas de altura/peso fora do Clubs e femininas completas, detalhes do
  Photofit, e **diferenças item a item FC 26→FC 27** (a EA não publicou):
  onde não há diferença confirmada, o app usa a **mesma base** e diz isso.

### 14.4 Como o seletor se comporta no app

- Dois botões grandes **🎮 FC 26 | 🎮 FC 27** no topo, na tela da foto e na
  ficha; escolha guardada no aparelho (`localStorage`) e trocável a qualquer
  momento **sem perder foto nem respostas**.
- **FC 26**: comportamento atual da spec — ficha "EA FC 26", sliders em
  3 níveis, menus/categorias do §6.
- **FC 27**: ficha "EA FC 27" com menus observados (Gear/Info/Head/
  Animations/Emotes, Head → SCULPT + VISUAL AGE), regiões de Sculpt
  expandidas, sliders como direção + posição aprox. x/15 (não oficial),
  aviso honesto do Photofit, filtros de cabelo Premium/Short/Medium/Long e
  **item 0 da ficha: Arquétipo + altura/peso** (opcional, validado contra a
  faixa do arquétipo; fora da faixa, o app avisa e mostra a faixa certa).
- Selos ✔/⚠, regra "nenhum campo vazio" (§11.6), foto só no aparelho e
  prévia ilustrativa (§12) valem nos dois modos.

### 14.5 Fontes principais da pesquisa (19/12/2026)

- EA oficial: Launch Update FC 27 (14/09/2026)
  https://www.ea.com/games/ea-sports-fc/fc-27/news/pitch-notes-fc27-launch-update
- EA oficial: The Grounds & Clubs Deep Dive
  https://www.ea.com/games/ea-sports-fc/fc-27/news/pitch-notes-fc27-the-grounds-deep-dive
- EA oficial: December The Grounds Developer Notes — **Photofit** (09/12/2026)
  https://www.ea.com/games/ea-sports-fc/news/fc27-december-the-grounds-developer-notes
- EA via Steam: roadmap FC 27, Season 4 "Create Player PhotoFit" (18/12/2026)
  https://steamcommunity.com/games/4080220/announcements/detail/296838234821886441
- EA oficial: Cranium Technology (30/09/2024)
  https://www.ea.com/news/cranium-technology-ea-sports-fc-25
- Observação FC 27 (menus/SCULPT/VISUAL AGE/filtros): CodeName Max, vídeo
  https://www.youtube.com/watch?v=pzB4k61Xeno
- Arquétipos altura/peso Clubs FC 27 (comunidade): PRO11
  https://www.pro11.net/best-height-and-weight-pro-clubs/
- Posições x/15 (tutorial da comunidade): EA FC25 Face Tutorial — Nakata
  https://www.youtube.com/watch?v=lTOQD9CES_c

---

## 15. Proposta do primo — app 100% em português (Brasil) (2026-12-19, aguardando aprovação do Bryan)

Pedido do Axl (primo), 2026-12-19: **"O app precisa ser todo em português
(Brasil)"**. Esta proposta traduz **todo o texto visível ao usuário** do
`index.html` para PT-BR, sem deixar o termo em inglês entre parênteses.
Termos técnicos em inglês podem continuar citados **nesta especificação**
(como referência de pesquisa, ex.: §14), mas **no app visível é 100%
PT-BR**. Exceções: nomes próprios/marcas (EA FC 26, EA FC 27, WhatsApp,
MediaPipe) e a sigla IA.

### 15.1 O que foi traduzido (antes → depois)

- **Menus do FC 27:** Gear/Info/Head/Animations/Emotes → Equipamento /
  Informações / Cabeça / Animações / Comemorações; SCULPT → Modelar;
  VISUAL AGE → Idade visual; Cranium Basic/Advanced → crânio
  básico/avançado; filtros Premium/Short/Medium/Long → especial / curto /
  médio / longo; regiões Skull/Skull Crown/Skull Back/Temples/Forehead →
  crânio / topo do crânio / parte de trás do crânio / têmporas / testa.
- **Photofit / face scan / Season 4** → escaneamento oficial de rosto /
  Temporada 4. **The Grounds / Clubs / Pro Clubs** → Clubes (e Carreira).
- **Dicas e ficha (categorias do criador):** Select Head → escolher a
  cabeça; Head/Skull → cabeça/crânio; Forehead → testa; Skin Tone /
  Complexion / Skin Surface → tom de pele / tez / superfície da pele;
  Hair Colour → cor do cabelo; Hair Style → estilo de cabelo; Brows →
  sobrancelhas; Eye Colour/Eyes → cor dos olhos/olhos; Nose → nariz;
  Mouth/Teeth → boca/dentes; Cheeks → bochechas; Chin/Jaw → queixo/
  mandíbula; Ears → orelhas; Facial Hair → barba; Neck → pescoço.
  Títulos da ficha idem, sem o inglês entre parênteses.
- **Cores:** Warm Black/Dark Brown/Medium Brown/Dirty Blonde → preto
  quente / castanho escuro / castanho médio / loiro escuro; Brown/Light
  Brown/Light Blue (olhos) → castanho / castanho claro / azul claro.
- **Arquétipos (Clubes FC 27):** Shot Stopper → Goleiro de reflexos;
  Sweeper Keeper → Goleiro líbero; Boss → Chefe da zaga; Marauder →
  Invasor; Disruptor → Destruidor; Recycler → Reciclador; Creator →
  Criador; Spark → Faísca; Magician → Mágico; Finisher → Finalizador;
  Target → Pivô. Progressor e Maestro já são PT-BR e ficaram.
  ⚠ Os nomes oficiais dos arquétipos no jogo em PT-BR seguem **A
  CONFIRMAR NO JOGO** — a tradução é descritiva, não nome oficial.
- **Termos soltos:** sliders → barrinhas de ajuste; presets/preset →
  modelos prontos/modelo pronto; scan 3D → escaneamento 3D; landmarks →
  pontos do rosto; login/upload → entrar em conta/enviar a foto;
  fade → degradê; twists/dreads → cachos torcidos; HTTPS (no aviso de
  câmera) → conexão segura. Título da página: "Monte Seu Boneco — EA FC
  26 e FC 27" (coerente com o seletor).

### 15.2 O que NÃO mudou

- Comportamento, ids, chaves de estado/`localStorage` e lógica intactos —
  só textos visíveis. Valores de opção exibidos na ficha (cores,
  arquétipos, estilo com degradê, tranças/cachos torcidos) foram
  traduzidos **em todos os lugares** (opções, análise automática, prévia
  do boneco), pra nenhuma comparação interna quebrar.
- Captura guiada ao vivo (§13), prévia do boneco (§12), análise
  automática (§11), seletor FC 26 × FC 27 (§14), arquétipo/altura/peso
  e selos ✔/⚠ preservados.
- Código, CSS e comentários internos podem manter nomes em inglês
  (não são texto visível).

### 15.3 Regra proposta daqui pra frente

Todo texto novo visível ao usuário entra **em PT-BR**, sem termo em
inglês entre parênteses. Se um nome oficial do jogo em PT-BR for
confirmado no jogo (§7), ele substitui a tradução descritiva.
