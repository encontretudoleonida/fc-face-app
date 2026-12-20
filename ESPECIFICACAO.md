# ESPECIFICAÇÃO — App "Monte Seu Boneco" (EA FC 26 / FC 27)

**Este arquivo é a bíblia do projeto.** Bryan (com o Muse dele) e o primo (com o Muse dele)
trabalham no MESMO projeto seguindo ESTE documento. Se algo aqui conflitar com uma ideia nova,
a ideia nova só vale depois de ser escrita aqui, com os dois de acordo.

Última atualização: 2026-12-19 (V4 — prévia 3D do boneco + layout estilo criador em
todo o app + presets de famosos §13 + seletor FC 26/FC 27 §14; V4 fica LOCAL,
sem publicar no GitHub até o primo atualizar o repositório dele ou o Bryan autorizar.
Mesmo dia, pós-pesquisa de modding: §7 reescrito com o caminho concreto
(ModdingWay + RDBM/FC Editor), correções em §6/§9/§14 — nariz/boca NÃO têm
grade numerada no vanilla e o FC 27 JÁ LANÇOU em 25/09/2026 — e a estrutura
nova da ficha espelhando o Cranium em `FICHA-CRANIUM.md` + `dados-cranium.json`.
V6, 2026-12-19: a estrutura Cranium foi APLICADA no `index.html` — a ficha
(tela e texto copiável) sai em blocos A–D com termo do menu, campo interno
quando documentado e etiqueta ✅/⚠ por item; sugestões nomeadas dos números
já descritos (cabelo 25/94/113/524, sobrancelha 219 "Hard Angled", barba
243/286/287) entram como sugestão com selo de confira; e o aviso do FC 27 foi
corrigido conforme o §14. Suíte v6: 30/30 checks, prints em `prints-teste-v6/`)

---

## 1. O que o app é

Um app web (site) para o jogador de **EA FC 26** (e do **FC 27**, lançado em
25/09/2026 — categorias e números do editor dele ainda a confirmar com o jogo,
§14) que quer montar,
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
| Catálogo completo de opções do jogo (nºs de cabelo/barba, nomes exatos, faixas dos sliders) | **Primo / Muse dele** | Arquivo CSV/JSON no formato do §7.4 — exportado do banco do jogo no PC (ModdingWay + RDBM/FC Editor) e cruzado com o FC 26 aberto |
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
- Os três seletores de pele são **numerados**. Valores reais vistos em receitas
  do FC 25 (parcial, não são os totais): Skin Tone **5–6**, Complexion **4–9**,
  Skin Surface **10–21**. **Total de tons NÃO confirmado** — a estimativa de
  "12 tons" é de ferramenta de IA não-oficial e **não** deve ser usada como
  fato. Fonte: `CATALOGO-COMUNIDADE.md` §7.

### 6.2 Cabelo e pelos
- **Hair Colour (Cor do cabelo)** — cores nomeadas. Confirmadas em tutoriais:
  Dark Brown, Medium Brown, Dirty Blonde, Warm Black (e outras na grade).
- **Hair Style (Estilo de cabelo)** — grade **numerada** ("HAIR STYLE 21", "45", "69",
  "82", "223", "226", "261"...). Os números vão às **centenas** e **não são
  sequenciais** (vistos até **638** com desbloqueio de mod); a grade mostra o número,
  não um nome descritivo. → Por isso a ficha usa descrição visual + campo de anotação.
  Extras da pesquisa: existem **422 hairstyles escondidos** fora da grade normal
  (mod do FIFER, FC 26) e 4 números já têm descrição confirmada em tutoriais do
  FC 25 — **25** (curto/raspado), **94** (curto clássico anos 2000), **113**
  (curto descolorido), **524** (longo preso). Fonte: `CATALOGO-COMUNIDADE.md` §1.
- **Eyebrow Colour / cor da sobrancelha e do pelo facial** — nomeada (ex.: Warm Black).
- **Facial Hair (Barba/pelo facial)** — grade **numerada** (ex.: 243, 286 vistos em
  tutoriais do FC 26: cavanhaque/bigode etc.; **287** é o número mais reutilizado
  nas receitas do FC 25). Também pode ficar "nenhum". **Total no FC 26: 105
  opções** (modder FIFER). Fonte: `CATALOGO-COMUNIDADE.md` §2.

### 6.3 Rosto — presets
- **Eye Colour (Cor dos olhos)** — nomeada: Brown, Dark Brown, Light Brown, Light
  Green, Light Blue (e outras).
- **Eyebrows (Sobrancelhas)** — TAMBÉM têm grade **numerada** (passa de **221**
  no FC 25; confirmados **215, 218, 219 "Hard Angled"** — algumas variantes
  exibem nome na grade — **e 221**), além do ajuste fino no Sculpt (§6.4).
- **Teeth (Dentes)** — grade **numerada** (vistos **1, 5 e 6** em receitas do
  FC 25; total de presets desconhecido, ≥ 6 — contar no jogo, §7).
- **Neck (Pescoço)** — grade **numerada** (vistos **9, 52 e 175** em receitas
  do FC 25 — passa de 175) e TAMBÉM região do menu Sculpt (§6.4).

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

> ⚠️ **Correção da pesquisa de modding (2026-12-19): nariz e boca NÃO têm grade
> numerada no criador vanilla** — são sempre "Custom" + estes sliders. Números
> do tipo "Nose 170" / "Mouth 202" que circulam em conteúdo de terceiros vêm
> de mod/ferramenta de PC, **não** do menu do jogo — nunca usar na ficha como
> número do jogo. Por baixo dos sliders, o rosto é dado de morph em 3 tabelas
> do banco (`fat`, `flesh`, `skeletal`, **550+ colunas** — decoruiz/FCE
> Character Editor), e os **8 grupos de presets internos** do Cranium são:
> Forehead, Eyebrows, Eyes, Nose, Cheeks, Mouth, Chin e Jaw. A estrutura nova
> da ficha espelhando isso está em `FICHA-CRANIUM.md` (+ `dados-cranium.json`);
> o mapa completo da pesquisa, em `MODDING-PC.md`.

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

## 7. Catálogo fino — caminho concreto (tarefa do primo; reescrito em 2026-12-19)

A pesquisa de modding (`MODDING-PC.md`) provou que a lista completa **não existe
pronta em lugar nenhum** — nem em fórum, nem em ferramenta, nem em planilha da
comunidade. Mas a matéria-prima existe, e o caminho deixou de ser "abrir o jogo
e anotar tudo na mão": é **exportar o banco do jogo no PC e cruzar com o menu**.
São 4 passos:

### 7.1 Passo 1 — Pegar o banco bruto do FC 26 (PC)
- Baixar o **"EA FC 26 Database"** (banco extraído do jogo, ex.: Update 1.6.0)
  no **ModdingWay**: https://www.moddingway.com/game/466/ea-fc-26
- Abrir com uma das ferramentas gratuitas da cena:
  - **RDBM 26** (Rinaldo/Fidel) — expõe todas as tabelas cruas do squad/DB.
  - **FC Editor / FCE Character Editor** (decoruiz) — abre squad file do FC 26,
    mostra **preview de cabelo/barba** e edita os morphs do Cranium:
    https://www.patreon.com/decoruiz/posts/fce-character-162876939
- Tudo isso é **PC com os arquivos do jogo**; nada roda em console.

### 7.2 Passo 2 — Exportar as colunas de aparência de TODOS os jogadores
Da tabela **`players`**, exportar em **CSV** exatamente estas colunas:

```
playerid, hairtypecode, hairstylecode, haircolorcode, facialhairtypecode,
facialhaircolorcode, headtypecode, headclasscode, headassetid,
hashighqualityhead, skintypecode, skintonecode, eyecolorcode, eyebrowcode
```

- São os códigos que os **20 mil+ jogadores** do banco realmente usam. Com a
  exportação dá pra **contar quais códigos existem e a frequência de cada um**
  → a ordem de trabalho sai dos dados (ex.: os ~30 `hairtypecode` mais usados
  primeiro), não do chute nem de vídeo.
- As tabelas de morph **`fat` / `flesh` / `skeletal`** (550+ colunas) **não**
  precisam ser exportadas pro catálogo: elas são o "porquê" dos sliders, não
  itens de menu. (Se um dia quisermos estudar os presets internos, é nelas —
  via FCE Character Editor —, não no CSV.)

### 7.3 Passo 3 — Cruzar código ↔ menu do jogo (só se faz com o jogo/ferramenta)
- ⚠️ **NÃO assumir que o número do menu = código interno.** Nenhuma fonte
  pública documenta essa igualdade pra cabelo/barba/sobrancelha
  (`MODDING-PC.md` §4). Cada item se confirma **empiricamente**, um a um:
  código aberto com preview na ferramenta (FCE Character Editor) × número e
  visual no criador do jogo. O mod do **FIFER** desbloqueia a grade completa
  no editor, incluindo os 422 cabelos escondidos:
  https://fifermods.com/mods/fc26/features
- **Exceção confirmada:** cabeça escaneada — `headassetid` = `playerid`
  (Messi = 158023), documentado nas wikis do Aranaktu. Vale pra referenciar
  rostos escaneados; não se aplica a jogador criado.
- **Nariz e boca ficam FORA deste cruzamento:** no vanilla são "Custom" +
  sliders (§6.4), sem número de menu pra mapear.
- **Só se lê no jogo, em nenhuma ferramenta:** a **faixa real dos sliders** do
  Sculpt (mín–máx e passo) e os **totais** das grades (tons de pele, cabeças
  base, dentes, pescoço). Anotar direto do criador.

### 7.4 Formato da entrega (o que o primo devolve)
Um arquivo **CSV ou JSON**, um registro por item, com as colunas:

```
categoria | numero_menu | codigo_interno | descricao_curta | cor_ou_variante |
jogo (FC 26 / FC 27) | confirmado_no_jogo (sim/não) | fonte_ou_observacao
```

Prioridades (nesta ordem):
1. [ ] ~30 cabelos mais frequentes (da contagem do Passo 2): número → descrição
2. [ ] Barbas mais frequentes: número → descrição (total da grade: **105**, já
   confirmado pelo FIFER — não precisa recontar, só mapear)
3. [ ] Sobrancelhas: número → descrição (grade passa de 221; 215/218/219/221
   já confirmados — ver `CATALOGO-COMUNIDADE.md` §3)
4. [ ] Dentes e pescoço: **quantos** presets a grade tem + os mais usados
5. [ ] Faixa real dos sliders do Sculpt (mín–máx) e passo — **só no jogo**
6. [ ] Nº de cabeças base (Select Head) e nº de tons de pele — **só no jogo**
7. [ ] Cores de cabelo e de olhos: nomes exatos e completos da grade
8. [ ] Tatuagens: onde ficam no editor e o que dá pra escolher
- O que a comunidade já confirmou **não** precisa ser caçado de novo: está em
  `CATALOGO-COMUNIDADE.md` (cabelos 25/94/113/524 com descrição, barba 287,
  pele 5–6/4–9/10–21, receitas completas de Neymar/R9/Ronaldinho/CR7).

### 7.5 Como a entrega alimenta o app
- O arquivo do primo vira a base de **`dados-cranium.json`** (estrutura em
  `FICHA-CRANIUM.md`): cada item confirmado ganha o **número real na ficha**,
  no lugar da descrição genérica + "anote o nº"; item sem confirmação continua
  como descrição, sem número inventado (regra nº 4).
- O mesmo caminho vale pro **FC 27** quando ele for conferir o editor dele:
  exportar o banco do FC 27, cruzar, entregar no mesmo formato com
  `jogo = FC 27`.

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

7. Pesquisa da comunidade (2026-12-19) — `CATALOGO-COMUNIDADE.md`: dados por
   categoria com fonte e nível de confiança (números confirmados de
   cabelo/barba/sobrancelha/dentes/pescoço, total de 105 barbas e 422 cabelos
   escondidos via FIFER, receitas públicas completas, seção do FC 27).
8. Pesquisa de modding de PC (2026-12-19) — `MODDING-PC.md`: como o Cranium
   funciona por dentro (tabelas `fat`/`flesh`/`skeletal`, 550+ colunas),
   ferramentas (FCE Character Editor, Live Editor, RDBM 26, FIFA Editor Tool),
   o banco bruto no ModdingWay e o que **não** existe publicamente (lista
   completa de IDs; mapeamento menu ↔ código interno de cabelo/barba).

**Não confirmado / a confirmar no jogo:** faixa numérica dos sliders; lista completa e
numeração de cabelos e barbas; nomes exatos de todas as cores; categoria de tatuagens;
detalhes do editor do FC 27 (**o jogo lançou em 25/09/2026** — categorias e
numeração do criador dele ainda não foram extraídos; ver §14).

## 10. Estado e próximos passos

- ✅ V1: `index.html` — fluxo completo foto → passos → ficha, 100% local.
- ✅ V2: análise automática no aparelho (§11) + foto pela câmera frontal (§11.4),
  ficha pré-preenchida com selos, mesmos seletores pra ajustar.
- ✅ Regra "nenhum campo vazio" (§11.6): a análise preenche 100% da ficha —
  medição fraca/inferência entra como sugestão mais próxima + selo "confira".
- ✅ Prévia do boneco (§12): avatar em SVG gerado dos valores da ficha, lado a
  lado com a foto na ficha final e em miniatura ao vivo nos passos de ajuste.
- ✅ **V4 (LOCAL, ainda NÃO publicada):** prévia **3D** do boneco (Three.js,
  §12) substituindo o SVG (que virou reserva), layout estilo criador em todo o
  app (fundo de estádio desfocado procedural, linhas de menu, barra de
  comandos), **presets de famosos** (§13) e **seletor FC 26 / FC 27** (§14).
  Testes automatizados: 24/24 checks (prints em `prints-teste-v4/`).
- ⏭️ Primo: executar o §7 novo — exportar as colunas de aparência do banco do
  FC 26 (ModdingWay + RDBM 26/FC Editor) e cruzar com o menu do jogo no
  formato de entrega do §7.4; testar 2–3 fichas reais no jogo.
- ✅ Estrutura nova da ficha espelhando o Cranium (`FICHA-CRANIUM.md` +
  `dados-cranium.json`) pronta — aplicação no `index.html` **pendente**
  (fazer quando nenhuma outra frente estiver editando o arquivo).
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

## 12. Prévia do boneco — 3D (V4) + layout estilo criador

### 12.1 Prévia 3D (Three.js) — substitui o avatar SVG

Pra chegar mais perto da sensação de "se ver no jogo", a prévia agora é um
**busto 3D procedural** (Three.js r149 via CDN jsDelivr, mesmo padrão dos
outros CDNs do app): cabeça gerada por código — esfera subdividida deformada
por parâmetros — com nariz, olhos (íris colorida), sobrancelhas, boca/lábios,
orelhas, pescoço e **busto de camisa genérica própria** (tecido escuro com
listras finas desenhadas em canvas; sem escudo, sem marca). **Nenhum modelo
ou arte da EA é usado** — toda a geometria é nossa.

- **Deformação ao vivo:** TODOS os valores da ficha viram parâmetros da cena
  (`faceParams()` → `PV3D.apply()`): formato/proporções da cabeça (perfil de
  largura por altura: testa, bochecha, mandíbula, queixo), testa, sobrancelhas
  (espessura/arco/cor), olhos (espaçamento, formato, cor da íris), nariz
  (largura, projeção, ponta), bochechas (volume e maçãs), boca/lábios,
  queixo (projeção e formato), orelhas (tamanho/posição), pescoço, tom de
  pele (textura de pele gerada em canvas, com microtextura; sardas e pintas
  viram pontinhos sobre a pele quando o item "detalhe da pele" pede), cabelo
  (cor + malha por estilo: curto, fade com faixa translúcida, cacheado com
  cachos, topete, repartido, médio pra trás, longo com painéis laterais,
  tranças/dreads, moicano, raspado, careca) e barba (casca sobre o terço
  inferior do rosto; por fazer = translúcida; só bigode; cavanhaque; média/
  longa com volume sob o queixo).
- **Interação:** arrastar gira (com inércia e retorno suave a um balanço
  ocioso), pinça ou roda do mouse dá zoom. Iluminação de visualizador de
  personagem: luz principal + preenchimento azulado + contorno, sobre fundo
  transparente (o fundo é o do app, §12.2). Geometria leve (alvo celular) e
  **a renderização pausa quando a cena sai da tela** (IntersectionObserver).
- **Um único renderer:** o mesmo canvas é movido entre a mini-prévia dos
  passos e o palco da ficha. Se o WebGL ou o CDN do Three.js falhar, a prévia
  **cai pro avatar SVG** da versão anterior, sem quebrar o app.
- **Aviso honesto (obrigatório, exibido junto da prévia):** "Prévia 3D
  ilustrativa das suas escolhas — os modelos e o visual final são os do
  criador do FC 26." É uma aproximação estilizada, **não** o modelo do jogo.

### 12.2 Layout estilo criador (identidade visual de todo o app)

Direção do Bryan: "abrir o app e lembrar do jogo". A identidade inspirada na
tela de criação do FC vale pra **abertura + edição + ficha/prévia**, com
elementos 100% próprios (nada de assets/arte da EA):

- **Fundo de estádio desfocado:** estádios **procedurais** desenhados por
  canvas na hora (céu, holofotes, arquibancada com multidão em pontinhos,
  faixa de LED, gramado) em **4 variações** de cor/luz, bem borrados, com
  vinheta escura — alternam **aleatoriamente com crossfade** (~10 s) atrás de
  tudo. Nenhuma imagem de terceiros; custo ~zero de rede.
- **Tela da ficha = tela de criação:** palco com o busto 3D (foto do usuário
  vira **miniatura alternável** no canto — toque troca foto ↔ boneco) e, ao
  lado/abaixo, **painel de linhas no formato do menu do jogo**: nome da parte
  (PT + termo do jogo, ex.: "Maçãs do rosto · Cheeks") + valor escolhido +
  **setas ‹ › que trocam o valor na hora** (a prévia e a ficha atualizam
  juntas). Linha selecionada com **destaque teal**. Botão no canto do palco
  no espírito do "Sculpt" do jogo, rotulado **"Ajuste fino"**, leva ao passo
  de ajuste da parte selecionada.
- **Passos de edição no mesmo formato:** opções em **linhas** de menu
  (seleção com destaque teal), cartões em vidro fosco (fundo translúcido +
  desfoque) sobre o estádio, e a **mini-prévia 3D** no topo de cada passo.
- **Barra de comandos inferior estilo menu do jogo** (todas as telas):
  faixa escura com comandos em ícone + rótulo — **○ Voltar**, **⟲ Girar** e
  **＋ Zoom** (agem na prévia 3D) e **✕ + ação principal** (Começar/Próximo/
  Gerar ficha). Ícones genéricos próprios (✕, ○, setas) — nada de ícones
  oficiais de console/EA.
- As telas de câmera/análise mantêm a função, sobre o mesmo fundo.

### 12.3 Avatar SVG (reserva)

O `avatarSVG()` continua no código como **reserva automática** da prévia 3D
(WebGL indisponível ou CDN fora do ar) e desenha o mesmo conjunto de campos
em 2D, com o mesmo aviso honesto.

---

## 13. Presets prontos — famosos e personagens (V4, pedido do Bryan)

Nova seção **"⭐ Presets prontos"** (passo próprio logo após a foto, botão na
tela inicial e botão na ficha): receitas que **preenchem a ficha inteira**
(os 26 campos) e atualizam a prévia 3D na hora. O usuário pode ajustar
qualquer item depois e copiar a ficha como sempre.

- **São receitas APROXIMADAS e autorais**, escritas por nós a partir das
  feições conhecidas de cada figura — **nunca** copiadas de sites de
  terceiros que vendem/divulgam "face builds". Cada card diz isso e traz o
  nome + uma frase da característica marcante.
- **Presets iniciais (10):** Michael Jackson · Julius Rock (Todo Mundo Odeia
  o Chris) · Cristiano Ronaldo · Neymar Jr · Lionel Messi · Dwayne "The Rock"
  Johnson · Mr. Bean · Albert Einstein · Bob Marley · John Wick. Todos têm
  feições humanas reproduzíveis pelos ajustes do criador — nenhum precisou
  ser trocado.
- **Como adicionar um preset novo (pro primo também):** no `index.html`,
  array `PRESETS` — copie um bloco `{ nome, frase, valores }` e preencha os
  **26 campos** usando **somente valores que já existem nas opções dos
  passos** (grafias exatas das `STEPS`). Campo com valor fora da lista quebra
  a prévia e as setas do painel — confira a grafia. Mantenha o rótulo
  "receita aproximada" e a frase curta de característica.

---

## 14. FC 26 / FC 27 — seletor de versão (V4; corrigido em 2026-12-19)

O app é pro **FC 26 E pro FC 27**:

- **Seletor "Jogo: FC 26 / FC 27"** na tela inicial e na ficha. A escolha
  entra no cabeçalho da ficha copiada ("EA FC 26" ou "EA FC 27").
- **FC 26 vale agora:** todas as categorias, opções e a ficha são as do
  criador do FC 26 (§6), confirmadas nas fontes do §9.
- **FC 27 JÁ LANÇOU (correção):** lançamento global em **25/09/2026**, com
  acesso antecipado desde 18/09/2026 (fontes oficiais da EA — ver
  `CATALOGO-COMUNIDADE.md` §11). A versão anterior desta seção dizia que o
  jogo não tinha lançado; **estava errada**. O que continua verdade: **nenhuma
  categoria, número ou faixa de slider do editor do FC 27 foi confirmada
  ainda** — criadores já publicam tutoriais "Cranium FC 27", mas sem números
  extraídos. Até o primo confirmar com o jogo (§7.5), ao escolher FC 27 o app
  deve avisar na tela e na ficha: *"a ficha usa as categorias do FC 26 como
  base — os números do FC 27 ainda não foram confirmados"*. ✅ O texto antigo
  do aviso no `index.html` ("o FC 27 ainda não foi lançado…") foi corrigido
  na V6 (2026-12-19): botão, caixa de aviso e linha da ficha copiada usam o
  texto novo.
- **Ficar de olho — PhotoFit:** o roadmap oficial do FC 27 anuncia **"Create
  Player PhotoFit"** na **Season 4** (foto → rosto via QR code no celular,
  pra Career e Clubs, segundo cobertura do beta). Se sair como anunciado, a
  EA passa a oferecer foto→rosto oficial — o que muda o posicionamento do
  app e deve ser reavaliado quando a Season 4 chegar.

## 15. V4.1 — Realismo máximo da prévia 3D (2026-12-19) — ⚠ MODO FOTO-TEXTURA REVOGADO NA V7 (§17)

> **Atenção:** a textura da foto projetada (§15.1) e a deformação da malha
> pelas proporções dos landmarks (§15.2) foram **removidas na V7** por
> feedback real do Bryan (ver §17). Esta seção fica como registro histórico
> da técnica; o que vale hoje é: prévia 3D **só procedural** + prévia
> realista por IA (AI Horde, §16) como palco principal da ficha.

Pedido do Bryan: "faz o boneco ficar realista igual o do jogo — resolve, se
vira, usa o que tiver". Autorização expressa para usar tudo que estiver
disponível. Nada foi publicado no GitHub (regra de publicação vigente).

### 15.1 Textura da foto real projetada na cabeça 3D (o maior salto)

- Quando o usuário fornece foto, os **landmarks guardados da análise**
  (`state.lmData`: MediaPipe 478 pontos ou face-api 68, em pixels) alinham a
  foto e ela vira a **textura da pele** do modelo 3D (canvas 1024×1024).
- Caixa do rosto pelos landmarks (MP: 234/454 laterais, 10 testa, 152 queixo;
  face-api: contorno da mandíbula 0–16). Âncoras UV medidas na esfera:
  frente em u=0,25; testa→canvasY≈208; linha dos olhos→≈478; queixo→≈908;
  bordas do rosto→x 74/450.
- Desenho em **duas faixas verticais ancoradas na linha dos olhos** (testa e
  parte inferior escalam separadas), com **feather** nas bordas
  (destination-out 54–66px). Fora do rosto, a base é a **cor da pele
  amostrada da bochecha** (média 7×7 no ponto da bochecha guardado na
  análise), com sombreamento lateral/nuca e sombra sob o queixo.
- **Bump map** derivado da mesma composição (cinza + contraste + blur leve,
  bumpScale 0,05) — relevo sutil de pele/óculos/barba da foto.
- **Decisão de design (validada por prints):** no modo foto, as malhas de
  olhos, sobrancelhas, boca, **nariz**, cabelo e barba ficam **escondidas** —
  a foto já traz esses traços reais; malha por cima duplicava os traços e o
  nariz em malha virava uma mancha clara no meio do rosto. Cabelo/barba da
  prévia passam a ser os da foto; os ajustes de cabelo/barba continuam
  valendo para a **ficha do jogo** (a nota da prévia no app diz isso).
- Sem foto (presets), vale a textura procedural rica (512², manchas de tom,
  poros, calor no centro do rosto) e todas as malhas voltam a aparecer.
- No modo foto a cabeça ganha **+10% de altura** (a projeção frontal numa
  esfera pura achatava o rosto) e pescoço/orelhas usam a cor amostrada da
  foto escurecida (×0,62 — peças lisas sob luz direta estouravam com ×0,84).

### 15.2 Deformação da malha pelas proporções reais

- `lmFaceRatios()` calcula das landmarks: testa/bochecha, mandíbula/bochecha,
  queixo/bochecha e comprimento/largura (neutros de referência 0,94 / 0,80 /
  0,30 / 1,32; face-api usa testa estimada). `faceParams()` mistura esses
  fatores no **perfil de largura da cabeça (12 linhas de controle)** por
  cima dos parâmetros da ficha, com fatores limitados e atenuados
  (blend 0,45–0,55) para não deformar demais com medição ruidosa.

### 15.3 Malha externa realista — decisão: NÃO usar

- Avaliado o modelo "Lee Perry-Smith" (Infinite Realities, clássico dos
  demos de three.js): **não foi usado**. Em vez disso, a malha procedural
  própria foi densificada e refinada (cabeça 96×64 segmentos, perfil de 12
  linhas, normais suaves; shells de barba 64×40, caps de cabelo 64×36).
  Motivos: manter o app 100% com assets próprios/licença clara e o pipeline
  de deformação por perfil de largura, que é feito sob medida para a malha
  procedural. **Nenhum asset externo além das bibliotecas já usadas.**

### 15.4 Material e luz de estúdio

- Renderer: `outputEncoding` sRGB + **ACESFilmicToneMapping** (exposição 1,06).
- Pele: `MeshPhysicalMaterial` com clearcoat 0,30. Olhos: branco físico
  (clearcoat 1, roughness 0,08) + íris com **textura de fibras radiais em
  canvas** (tons de cinza; a cor vem do material) + segundo brilho.
- Cabelo/barba/sobrancelha: **textura de fios desenhada em canvas**.
- **Ambiente PMREM procedural**: cena própria (caixa escura + 4 painéis
  emissivos — softbox quente, preenchimento teal, faixa de contorno,
  rebatedor) via `PMREMGenerator.fromScene`. **Armadilha registrada:** gerar
  o PMREM dentro do `init()` travava a thread principal por minutos em
  máquinas fracas — a geração é **adiada** (`setTimeout` ~40ms após o init);
  a cena abre com as luzes diretas e o ambiente entra quando fica pronto.
- Nariz e orelhas usam material liso próprio (`skinPlainMat`), nunca o
  material com o mapa do rosto (os UVs deles cobrem o mapa inteiro e
  exibiam o rosto em miniatura — bug encontrado e corrigido).
- Loop de render: pausa fora da tela calculada pelo **retângulo do canvas**
  a cada ~12 quadros (o IntersectionObserver sozinho já deixou a prévia
  congelada com estado "invisível" preso em falso após remontagens).

### 15.5 Licenças

- **Three.js r149 — licença MIT** (única biblioteca nova da prévia 3D).
- MediaPipe Tasks Vision e face-api.js: já documentados no §11.
- Malha da cabeça, texturas (pele procedural, íris, fios, camisa), ambiente
  PMREM e estádios: **gerados por código, sem assets de terceiros**.
- A foto do usuário é processada **no aparelho** e usada como textura só na
  sessão — nunca sai do dispositivo (mesma regra de privacidade do §11).

### 15.6 Testes (Chromium headless, viewport de celular 390×844)

- Suíte `test-v41.js`: **20/20 checks** — fluxo foto→ficha com textura ativa;
  landmarks 'mp' guardados; textura 1024px aplicada + bump; malhas
  escondidas no modo foto; pescoço com cor amostrada; razões de deformação
  calculadas; PMREM assíncrono entra; loop renderizando; giro com a textura
  (diff de pixels 4,4–4,7); fluxo com foto colorida + comparativo montado;
  preset sem foto volta à procedural com malhas visíveis; fallback SVG sem
  Three.js; zero erros de página/console.
- Prints em `prints-teste-v41/`: `comparativo-cor.png` e
  `comparativo-foto-boneco.png` (foto | boneco), `cor-frente.png`,
  `cor-girada.png`, `foto-textura-frente.png`, `foto-textura-girada.png`,
  `ficha-foto-textura.png`, `preset-sem-foto.png`.
- **Ressalva de ambiente:** os testes rodam em SwiftShader (GPU por
  software) nesta VM — FPS medido (~1,5) é piso de ambiente, não desempenho
  de celular. A validação final (WebGL real, Safari do iPhone, download do
  Three.js por CDN) é no celular do Bryan. A infraestrutura de testes em
  `/tmp/fcface-test/` serve os bytes exatos dos CDNs por interceptação
  local (a VM não alcança os CDNs pelo proxy); o código do app aponta pros
  CDNs reais.

### 15.7 Teto honesto da V4.1

- É **projeção 2D da foto sobre uma esfera deformada** — não é digitalização
  3D. De frente, a semelhança com a foto é visível e imediata (é o rosto
  real da pessoa). Ao girar, a projeção distorce: os traços "deslizam" na
  superfície, as laterais e a nuca são cor amostrada (não há foto lateral),
  o topo da cabeça estica as linhas de cima da foto (cabelo/fundo), as
  orelhas são peças lisas e o pescoço é um cilindro liso mais claro que o
  rosto. Foto com o rosto pequeno no quadro projeta pior (menos pixels de
  rosto, mais distorção).
- **Igual ao boneco do FC 26 a prévia não fica** — os modelos da EA são
  fechados e não podem ser usados fora do jogo. O aviso no app continua:
  "Prévia 3D ilustrativa das suas escolhas — os modelos e o visual final
  são os do criador do FC 26." O que se leva pro jogo é a **ficha**.

## 16. V5 — Prévia realista gerada por IA dentro do app (2026-12-19, LOCAL — não publicado)

Pedido do Bryan: o APP sozinho tem que gerar a prévia realista (foto → render
estilo criador do FC, ao lado da foto, junto com a ficha), pra qualquer
usuário, no celular, a partir do site estático. Esta seção registra a
pesquisa de rotas COM TESTE REAL de cada uma, a rota escolhida, os limites
medidos e o plano B pago.

### 16.1 Rotas testadas (evidência, não promessa)

| Rota | Teste real | Resultado |
|---|---|---|
| Pollinations `image.pollinations.ai` (clássico, sem chave) | GET text2img e img2img | text2img funciona (só tem o modelo `sana`); img2img (`kontext`) = **403** "isn't part of the Classic API" |
| Pollinations `gen.pollinations.ai` (nova API) | GET text2img sem chave = 200; img2img `nanobanana`/`kontext` sem chave = **401**; upload `media.pollinations.ai/upload` sem chave = **401** | img2img exige chave de API (conta + saldo "pollen"). Sem chave do Bryan, não serve |
| HF Spaces ZeroGPU (InstantID oficial, PuLID-FLUX, PhotoMaker) | upload + `/queue/join` anônimos no InstantID | fila aceita, mas a execução volta **"You have exceeded your ZeroGPU runs limit. Authenticate with a Hugging Face token"** — cota anônima zerada/instável por IP. Não confiável pra amigos |
| HF Spaces duplicados (InstantID/PhotoMaker/PuLID de terceiros) | status via API | todos `PAUSED`, `RUNTIME_ERROR` ou `BUILD_ERROR` — mortos |
| **AI Horde (stablehorde.net)** | POST `/generate/async` img2img anônimo (chave pública `0000000000`), CORS `Access-Control-Allow-Origin: *` | **FUNCIONA ponta a ponta, sem chave e sem conta** — ver §16.2 |

### 16.2 Rota escolhida: AI Horde + Juggernaut XL (img2img)

- Fluxo do app: foto → (recorte cabeça-e-ombros pelos landmarks, §16.3) →
  base64 → `POST /generate/async` (modelo **Juggernaut XL**, sampler
  `k_dpmpp_2m`, 768×1024, 25 steps, cfg 6, denoise 0.5, `r2: true`) →
  polling em `/generate/check/{id}` a cada 8 s mostrando **posição na fila e
  estimativa reais** → `/generate/status/{id}` → render exibido ao lado da
  foto no bloco "✨ Prévia realista — você no jogo". A prévia 3D continua
  como alternativa/fallback automático em qualquer falha.
- **Tempos medidos (2026-12-19, ~20h-20h30, horário de pico):** posição
  inicial na fila ~1.100 → **~19-21 min** até o render (2 jobs completos).
  Fora de pico deve ser bem menos; o app mostra a estimativa ao vivo e para
  de acompanhar após 45 min, com mensagem honesta.
- **Qualidade — o que os testes mostraram de verdade:**
  - v1 (foto inteira 512×341 paisagem, denoise 0.55): o ESTILO veio certo
    (busto 3D de jogo, camisa, fundo de estúdio), mas a IDENTIDADE falhou —
    a foto era meio-corpo paisagem e o modelo reinterpretou a pessoa
    (rejuvenesceu, trocou o cabelo, pescoço alongado).
    Arquivo: `render-ia/render-horde-v1-foto-inteira.webp`.
  - SD1.5 (AbsoluteReality 512×640): saída **censurada** pelo filtro NSFW do
    Horde (falso positivo) — modelo descartado.
    Arquivo: `render-ia/render-horde-sd15-censurado.webp`.
  - v2 (recorte retrato no rosto + denoise 0.5 + prompt "mesma idade, mesma
    cor de cabelo, manter óculos"): as correções entraram no app, mas a
    validação visual não foi possível nesta rodada — **os dois jobs da v2
    expiraram na fila** (~22-23 min de espera, `RequestNotFound` na
    checagem). Padrão medido: os jobs que completaram levaram ~19-21 min;
    quem passa de ~22 min na fila anônima em horário de pico pode ser
    descartado pelo Horde. O app trata isso: HTTP 404 na checagem = mensagem
    honesta "o pedido expirou na fila" + botão de tentar de novo (§16.3.4).
- Prompt fixo no código (`AI_RENDER.prompt`): render fotorrealista de
  personagem de jogo, mesma pessoa/idade/cabelo/óculos, busto de camisa
  escura de listras finas sem logos, pele realista, fundo de estádio
  desfocado; negativos de deformação/curadoria. **Sem interface falsa
  desenhada** — a moldura é o próprio app.

### 16.3 Correções que entraram no app por causa dos testes

1. **Recorte pelo rosto antes de enviar** (`aiPhotoBase64`): usa os
   landmarks da análise local (MediaPipe ou face-api) pra recortar um
   retrato cabeça-e-ombros (~2,3× a largura do rosto × 3,1× a altura).
   Sem landmarks, envia a foto inteira reduzida.
2. **Polling tolerante**: falha transitória de rede/JSON NÃO cancela a
   espera (a API do Horde devolve resposta inválida de vez em quando —
   visto nos testes); só desiste após 10 falhas seguidas ou 45 min.
3. **Modelo único Juggernaut XL**: SD1.5 fotorrealista foi censurado pelo
   filtro; `censor_nsfw: true` permanece (app pra amigos/família).
4. **Expiração na fila**: checagem com HTTP 404 (pedido descartado pelo
   Horde após espera longa) encerra a espera na hora, com a explicação e o
   convite pra tentar de novo — sem deixar o usuário pendurado.

### 16.4 Privacidade (obrigatório, exibido no app antes de gerar)

- A **análise** do rosto continua 100% no aparelho, sem enviar nada.
- A **prévia realista** exige enviar a foto ao **AI Horde**: a foto é
  processada em computadores de voluntários da rede e o render volta por
  **link público temporário** (CDN R2 do Horde, URL assinada). Quem tiver o
  link vê o render enquanto ele existir. O app mostra esse aviso com o nome
  do serviço ANTES do botão, e nada é enviado sem o toque do usuário.
- Amigos usam a mesma chave anônima pública embutida no app — sem conta,
  sem custo, com a fila lenta descrita acima.

### 16.5 Plano B (pago) — pronto pra plugar, NÃO ativo

Se a fila gratuita ficar inviável, a rota paga recomendada é a **fal.ai**:

- Modelo: **FLUX.1 Kontext [pro]** (`fal-ai/flux-pro/kontext`) — edição
  img2img por instrução, preserva bem a identidade.
  **Preço: US$ 0,04 por imagem** (página oficial do modelo na fal.ai:
  https://fal.ai/docs/model-api-reference/image-generation-api/flux-pro-kontext
  — "Your request will cost $0.04 per image"). Alternativa mais barata no
  mesmo provedor: FLUX Kontext [dev], cobrado por segundo de computação
  (~US$ 0,00125/s; uma edição sai por centavos de dólar, valor variável).
  Replicate cobra os mesmos US$ 0,04/imagem pelo Kontext Pro.
- **Onde entra a chave (ponto exato):** NUNCA neste `index.html` (site
  estático = chave pública vazada). O desenho pronto é: criar uma função de
  borda (Cloudflare Worker gratuito ou Supabase Edge Function, que o
  projeto já usa) que guarda `FAL_API_KEY` como segredo e expõe
  `POST /gerar-render` recebendo a foto em base64 e devolvendo a URL do
  render; no app, trocar `AI_RENDER.api`/`gerarPreviaRealista()` pra chamar
  essa função (o restante — bloco, progresso, exibição — não muda).
  Custo estimado: 100 renders ≈ US$ 4 (Kontext Pro).

### 16.6 Testes desta rodada (Chromium headless, viewport 390×844)

Suíte `test-v5.js`: **10/12 checks** — os 2 "FAIL" são falso alarme da
suíte (log INFO do TensorFlow Lite do MediaPipe contado como erro de
console; não é erro do app). Passaram: bloco com aviso nomeando o AI Horde;
**fluxo real pelo JS do app** (clique → job criado no Horde → estado de
fila com posição); foto × render real lado a lado com legendas; caminho de
erro honesto com ficha/3D intactas; sem foto = sem bloco.
Prints em `prints-teste-v5/` (`ficha-foto-x-render.png`,
`ficha-bloco-ia.png`, `gerando-na-fila.png`).
Ressalva: o Chromium da VM não tem saída direta — as chamadas ao Horde
foram feitas pelo JS do app com uma ponte de transporte via fetch do Node
(mesmo padrão das rodadas anteriores). A validação final (Safari/Chrome do
celular, rede real) é no aparelho do Bryan. **Nada foi publicado no
GitHub** (regra vigente).

## 17. V7 — Fora o modo foto-textura; palco principal vira FOTO × PRÉVIA REALISTA (2026-12-19, LOCAL — não publicado)

### 17.1 O feedback que motivou (real, do celular do Bryan)

O Bryan testou a V6 publicada no iPhone dele e mandou print da tela "Você x
Seu boneco": a prévia que abria era a **3D com a foto projetada na esfera**
(V4.1). Com a foto dele (pouca luz) + a deformação "Triangular" da ficha, o
resultado ficou **grotesco** — rosto esticado e derretido na esfera. Ele
comparou com o print do render de IA (§16) e perguntou por que o dele não
ficava igual. Diagnóstico: o modo foto-textura era a cara do app e era
justamente a fonte do resultado ridículo; a projeção 2D numa esfera não
aguenta foto real de celular (luz ruim, ângulo, deformação da ficha por
cima). **Decisão do agente principal: o modo foto-textura não pode ser a
cara do app.**

### 17.2 O que foi removido do `index.html`

- `PV3D`: removidos `buildPhotoTexture()` / `composePhotoTexture()` /
  `updateSkin()` / `invalidatePhoto()` e os campos `photoTex`, `photoBump`,
  `photoVer`, `photoBuiltVer`, `photoBuilding`, `photoMode`, `skinMode`,
  `photoCheekCss`. A pele da prévia 3D volta a ser **só a textura
  procedural** (`skinTexture()`, chamada direto no `apply()`).
- Removida a **deformação da malha pelas proporções dos landmarks**
  (`lmFaceRatios()` e a mistura em `faceParams()`): a cabeça 3D agora segue
  **somente** as respostas da ficha.
- Removidos os comportamentos do "modo foto" no `apply()`: olhos/
  sobrancelhas/boca/nariz/cabelo/barba **não** somem mais com foto presente;
  fora o +10% de altura da cabeça e as cores de pescoço/orelhas amostradas
  da foto. Sardas/pintas voltam a depender só da ficha.
- Removidas as chamadas `PV3D.invalidatePhoto()` (em `setPhoto()` e no fim
  da análise) e os textos que prometiam a projeção (nota sob a prévia 3D e
  rodapé do app). Os landmarks (`state.lmData`) **continuam** existindo —
  são a base das medidas da análise e do recorte da foto pro render de IA.

### 17.3 O novo palco principal da ficha

- Com foto, o bloco **"Você x Seu boneco"** passa a ser **FOTO | PRÉVIA
  REALISTA (AI Horde)**, reusando o bloco da §16 como palco (não mais um
  bloco separado abaixo do palco 3D):
  - **antes de gerar:** a célula do boneco é um painel com o botão
    **"✨ Gerar prévia realista"** em destaque, o aviso de privacidade
    (foto enviada ao AI Horde) e a expectativa honesta de tempo/fila
    (~19-21 min quando completa; pico pode expirar e pedir nova tentativa);
  - **gerando:** a mesma célula mostra o progresso real da fila
    (`#air-status`, posição e estimativa do Horde);
  - **gerado:** o render ocupa a célula, ao lado da foto, com "Gerar outra
    versão" e "Abrir o render em tamanho cheio".
- A **prévia 3D procedural** (palco do criador com painel de linhas) fica
  acessível por um alternador discreto **"ver prévia 3D simples"** logo
  abaixo do palco — nunca é o padrão quando há foto. A montagem do palco 3D
  é preguiçosa (só na primeira abertura do alternador).
- **Sem foto (presets), nada muda:** o palco segue sendo a prévia 3D
  procedural com o painel do criador, como na V4/V6.
- Todo o resto fica: ficha em blocos do Cranium (§V6), análise local,
  presets, layout estilo criador, barra de comandos.

### 17.4 Testes desta rodada

Suíte `test-v7.js` (Chromium headless, viewport 390×844, CDNs servidos
localmente por interceptação; AI Horde simulado na borda da rede do teste —
async → check done → status com render — pra validar as transições do palco
sem depender da fila real): fluxo com foto → palco principal é foto × painel
de gerar, **sem canvas 3D visível** e sem nenhum resíduo do modo foto-textura
(`PV3D.photoMode`/`buildPhotoTexture`/`updateSkin` não existem mais);
alternador abre a 3D procedural (canvas presente, pele procedural); gerar →
progresso → render no palco; presets sem foto → palco 3D como antes; ficha
em blocos intacta. Prints em `prints-teste-v7/`. **Nada foi publicado no
GitHub** (publicação é do agente principal).

## 18. Sistema de aprendizado — catálogo vivo número→aparência (2026-12-19, exigência do Bryan)

> Pedido do Bryan: colher as receitas públicas da comunidade e APRENDER com elas como
> é cada opção do jogo ("pega todos os jogadores que tiverem a lista de configurações,
> coloca nos presets e usa e estuda e grava as opções pra saber como é cada barba,
> cada olho... assim a gente consegue ver visualmente e podemos salvar isso"). E a
> exigência de reforço: o sistema tem que ser FORTE E INTELIGENTE — não uma lista boba.
> Arquivos: `receitas-jogadores.json` (base bruta + camada aprendida) e
> `CATALOGO-APRENDIDO.md` (leitura humana da camada aprendida).

### 18.1 Arquitetura em 4 camadas

1. **Colheita (receitas brutas):** cada receita pública vira um registro com fonte
   (URL), criador, versão do jogo e os itens que a fonte REALMENTE publicou.
   Campo não publicado = `null`. Extração tem 3 estados: `numeros_extraidos`
   (números lidos de texto/descrição pública), `parcial_descritiva` (parte número,
   parte descrição), `so_link` (a receita existe e a configuração está DENTRO do
   vídeo — entra com a fonte, sem número nenhum). Nada é "lido" de vídeo não aberto.
2. **Vetor de perfil:** cada receita é convertida num vetor de atributos da
   taxonomia (§18.3) — é a representação que o matching consulta (§18.6).
3. **Camada aprendida (`numeros_aprendidos` no JSON):** por número e por jogo,
   o consenso calculado POR ATRIBUTO, com nível de confiança, fontes, conflitos,
   perfil de uso e referência visual.
4. **Verdade do jogo (loop de confirmação, §18.5):** camada acima de todas —
   confirmação de Bryan/primo dentro do FC sobrescreve o aprendizado.

### 18.2 Hierarquia de verdade e confiança numérica

| Nível | Confiança | Fonte da verdade |
|---|---|---|
| 5 | 100 | Confirmado NO JOGO por Bryan/primo (número selecionado e observado) |
| 4 | 80 | Consenso de 3+ fontes INDEPENDENTES sem divergência |
| 3 | 60 | Consenso de 2 fontes independentes |
| 2 | 35 | Fonte única |
| 1 | 15 | Autoral (preset nosso, sem receita) |

Regras de cálculo:
- Independência = criadores diferentes. Mesmo criador, mesma receita, 2 posts = 1 fonte.
  Consistência multi-receita do mesmo especialista (2+ receitas coerentes) sobe o
  item 1 nível, com TETO no nível 3 — nível 4 exige criadores diferentes de verdade.
- Divergência num atributo derruba a confiança DAQUELE atributo um nível e grava o
  conflito no item (as duas versões + fontes). Conflito nunca é "resolvido" por
  maioria silenciosa — fica visível até uma fonte nova ou o jogo decidir.
- Item de nível 5 CONGELA: aprendizado posterior não o altera.
- Camadas separadas por jogo (FC 25 ≠ FC 26 ≠ FC 27). Promover número entre jogos
  é proibido sem receita/confirmação na versão destino.

### 18.3 Taxonomia visual estruturada (o consenso roda por atributo)

- **Barba:** comprimento · densidade · cobertura · bigode · cavanhaque · contorno
- **Cabelo:** comprimento · textura · estilo · fade · topo
- **Sobrancelha:** espessura · arco · ponta
- **Pele:** tom / complexion / surface como grades SEPARADAS; aprendizado = faixa
  de uso por perfil, NUNCA descrição visual por número (só o jogo descreve tom)
- **Dentes / Pescoço:** número + perfil de uso; aparência só via nível 5
- **Olhos e cores:** grades NOMEADAS; consenso = existência e grafia dos nomes

(Vocabulários fechados de cada atributo: ver `sistema_aprendizado.taxonomia_visual`
no JSON e §2 do CATALOGO-APRENDIDO.md.)

### 18.4 Referência visual obrigatória

Todo número aprendido guarda `referencia_visual`: link da fonte + onde o número
aparece selecionado na tela (receita em vídeo/reel = pausar no trecho da grade;
confirmação = foto/print salvo em `referencias/`). O catálogo tem que deixar a
gente VER cada opção — descrição sem referência visual não sobe de nível 2.

### 18.5 Loop de confirmação (desenho)

1. **Entrada:** Bryan ou o primo, no jogo, selecionam o número e registram:
   categoria, número, descritores que o jogo exibe (quando houver) e/ou os
   atributos da taxonomia observados + foto/print quando possível.
2. **Escrita:** o registro entra no JSON como fonte "jogo" e o item vai a
   **nível 5 / confiança 100**, com data e autor da confirmação.
3. **Sobrescrita:** a descrição de nível 5 substitui a descrição aprendida em
   qualquer exibição (ficha, presets, matching). O histórico do consenso fica
   guardado no item (não apaga — fica como trilha).
4. **Descongelamento:** só outra confirmação no jogo altera um item nível 5.
5. **Fila de pendências** (campo `loop_confirmacao.pendencias_abertas` no JSON):
   último nº da grade de barba FC 26 · teto do Neck FC 26 · dentes 1/3/5/6 ·
   sobrancelhas 209/215/218/221 · fade do cabelo 21 FC 26.
6. **Primeira confirmação real (já aconteceu):** sobrancelha 219 no FC 26 —
   foto da TV do Bryan (2026-12-19) mostra o número selecionado com os
   descritores "Ponta caída" e "Sem arco". Item nível 5 desde a estreia da base.

### 18.6 Como a base alimenta o app

- **Matching da análise (próxima integração no index.html — frente separada):**
  a análise da foto produz um vetor de perfil na MESMA taxonomia; o matching
  ordena as receitas pelo encaixe do vetor e sugere os números das receitas mais
  próximas, cada sugestão exibindo nível/confiança e fonte. Número de nível 2
  entra sempre com ⚠ confira; nível 5 entra como ✅. Sem receita próxima, a
  ficha cai pra descrição visual + direção de slider (comportamento atual) —
  NUNCA inventa número pra preencher.
- **Presets:** a base tem duas prateleiras SEPARADAS no JSON —
  `presets_autorais_app` (os 10 atuais, formato { nome, frase, valores } dos 26
  campos, nível 1) e `receitas_comunidade` (fichas numéricas do jogo + fonte).
  Receita da comunidade NÃO é convertida pros 26 campos por atacado: só os
  campos com correspondência EXATA e segura entram em `valores_app_parcial`
  (hoje: cores nomeadas de olho/cabelo com grafia idêntica às opções do app,
  "Sem barba" quando a fonte diz nenhum, e estilo de cabelo quando a descrição
  da fonte é literalmente a descrição de uma opção do app). O resto fica como
  ficha numérica consultável — converter o resto seria inventar correspondência.
- **Regra de confiança na exibição:** toda sugestão vinda da base mostra o selo
  do seu nível (§18.2). A ficha copiável inclui a fonte das receitas usadas.

### 18.7 Exemplo trabalhado de ponta a ponta — cabelo nº 21 (FC 26)

1. **Fontes (colheita):** 3 receitas do @ak.10hd trazem o nº 21 selecionado na
   grade Hair Style do FC 26 — Neymar World Cup 2026
   (instagram.com/reel/DYpAjbssQ4Y), Cristiano Ronaldo 2018
   (instagram.com/reel/DTAaZr0jIpU) e Désiré Doué
   (instagram.com/reel/DY9kT9Us41G).
2. **Vetores de perfil:** os três jogadores têm cabelo curto com textura no topo
   → vetor comum: comprimento=curto, textura=cacheado/ondulado no topo.
3. **Consenso por atributo:** comprimento "curto" = 3/3 fontes → forte.
   Textura: a receita do CR7 2018 descreve o nº 21 textualmente como
   "short curly top"; os visuais das outras duas são compatíveis, sem
   divergência → aceito. Fade: nenhuma fonte descreve as laterais do 21 →
   atributo fica DESCONHECIDO (não se preenche pelo nº 82 do Yamal — número
   diferente, grade diferente dentro do mesmo jogo).
4. **Nível (a regra morde — e é assim que tem que ser):** 3 receitas, mas de UM
   criador só: @ak.10hd = 1 fonte → base nível 2. A consistência das 3 receitas
   em perfis diferentes sobe 1 nível (regra §18.2), com teto no 3. **Gravado:
   nível 3, confiança 60** — NÃO 4. Pra virar 4, falta um segundo criador
   independente usando o 21 em perfil compatível; pra virar 5, só o jogo.
   Divergência futura (outro criador usando 21 em perfil incompatível) abre
   conflito no item e derruba o atributo em conflito até o jogo decidir.
5. **Descrição final gravada:** "Cabelo curto, topo curto cacheado/texturizado"
   (nível 3, confiança 60, referência visual = os 3 reels).
6. **Uso no matching:** foto com cabelo curto e textura no topo → vetor próximo
   dos 3 perfis → ficha sugere "Hair Style nº 21" com o selo do seu nível (3)
   e as fontes. Se o Bryan abrir o 21 no FC 26 e confirmar/corrigir os atributos,
   o item vira nível 5 e congela.

### 18.8 Limites declarados da base (v1, 2026-12-19)

36 entradas (12 com números, 21 só-link, 3 showcases); viés de 1 criador nas
receitas numéricas; sculpt sem NENHUM valor de slider extraído (todos dentro dos
vídeos); cabeça base nunca nomeada nas receitas; cobertura pequena das grades
(cabelo ~7 de 575+, barba 3 de 105); FC 27 zerado; risco de mod em parte das
receitas do canal dominante (receita com suspeita de mod não vira nível 5 sem
passar pelo jogo). Crescimento: (a) colheita assistida dos vídeos só-link,
(b) loop de confirmação de Bryan/primo, (c) catálogo fino do primo (§7), que
quando chegar entra como fonte estruturada e pode elevar vários itens.

---

## 18. V8 — ficha prática passo a passo + correções de análise (2026-12-19)

Pedido do Bryan depois de testar com a própria foto (escura, deitado): a ficha saiu cheia de jargão interno e com medidas erradas (tom máximo, "cabelo Longo", "Sem barba" — ele tem bigode + barba rala).

### 18.1 Ficha do usuário SEM jargão
- A ficha (tela e texto copiável) virou **passo a passo prático** na ordem dos menus que o Bryan vê no criador em pt-BR (foto da TV dele em `referencias/fc-criador-ptbr-foto-bryan.jpg`): abas **Informações / Cabeça (Pele, Cabeça, Frente, Cabelo) / Modelar**, itens numerados, cada um com onde ir + o que escolher (número confirmado ou descrição visual curta) + direção de slider no Modelar.
- **Nenhum código interno na ficha do usuário** (nada de hairtypecode, morphs fat·flesh·skeletal, headassetid). Os campos internos ficam só na camada de catálogo: `dados-cranium.json`, `FICHA-CRANIUM.md` e esta spec.
- Na tela, a ficha mantém os blocos A–D (Base e pele / Cabelo e barba / Rosto / Modelagem) com o caminho de menu em cada bloco.

### 18.2 Qualidade da foto e tom de pele
- **Referência de exposição = esclera** (branco do olho, ~igual em todo mundo): se ela sai escura, a FOTO está subexposta. Ganho = alvo 200 / luminância da esclera, limitado a [0,85–2,0], aplicado às amostras de pele e cabelo **antes** de classificar.
- **Aviso de foto escura** na tela da ficha (e no texto) quando a esclera < 125 (ou rosto < 70 sem esclera): "sua foto está escura — isso atrapalha o tom de pele e o cabelo; tire outra com luz de frente". Estado: `state.photoDark`.

### 18.3 Barba: amostragem do bigode
- A detecção antiga era só no queixo e errou um bigode visível. Agora há ponto próprio do bigode (faixa entre a base do nariz e o lábio superior), limiar sensível (Δ luminância vs bochecha > 8). Bigode detectado ⇒ no mínimo **"Bigode + barba rala"** (nova opção, também no avatar SVG e na prévia 3D), nunca "Sem barba".

### 18.4 Cabelo: comprimento por continuidade
- A heurística antiga contava qualquer pixel escuro ao lado do rosto (fundo/sombra viravam "cabelo longo"). Nova regra: por lateral, conta níveis **em sequência** a partir do topo; o trecho só conta como cabelo se estiver mais perto da cor do cabelo do topo do que da pele **e** do que do fundo (cantos da foto), com textura (std > 4); o comprimento final é o **mínimo das duas laterais** ("Longo" exige os dois lados); empate curto×médio prefere o mais curto (a classificação sai com selo confira de qualquer forma).

---

## 19. V8.1 — análise reforçada, matching por distância e calibração (2026-12-19)

Reforço do Bryan: "não adianta só salvar um banco de dados — a IA que avalia a foto tem que saber interpretar a foto e ligar nos itens corretos; precisa estar bem treinada", + consumo de confiança (consenso > fonte única; confirmação no jogo vence tudo; divergência ⇒ sem número).

### 19.1 Honestidade sobre o "treino"
**Nada disso é uma rede neural treinada do zero.** O sistema é: (1) os modelos prontos de detecção (MediaPipe Face Landmarker / face-api) encontram o rosto; (2) por cima deles, **medição rica** escrita por nós (geometria, blendshapes, mapas de textura, pose); (3) **casamento calibrado**: o vetor medido é comparado por distância com os vetores das receitas reais, e os cortes/pesos são **calibrados por casos confirmados no jogo** (§19.5). É isso que "bem treinada" significa aqui — e é auditável caso a caso, sem prometer machine learning pesado.

### 19.2 Sinais da foto (além das distâncias de landmarks)
- **Blendshapes** do Face Landmarker (52 escores, `outputFaceBlendshapes:true`): entram no vetor como contexto (tensão de sobrancelha, abertura dos olhos, sorriso). São escores de **expressão**, não de morfologia — peso baixo, nunca decidem item sozinhos. No motor reserva (face-api) não existem: o vetor registra `blend: null`s.
- **Mapa de barba por sub-região**: cobertura em % (grade de amostras; ponto = "pelo" se Δ luminância vs pele > 20) em **bigode / queixo / mandíbula / bochecha baixa**. A classe da barba sai do **padrão** de cobertura (cortes em `calibracao.json`): mandíbula+queixo ≥ 50% ⇒ barba curta; bigode ≥ 45% + queixo/mandíbula parciais ⇒ bigode + barba rala; só bigode ⇒ só bigode; etc.
- **Textura do cabelo**: densidade de bordas na faixa do cabelo (gradientes horizontais+verticais) → escore 0–1; > 0,55 reforça cacheado, < 0,25 reforça liso (só corrige o estilo quando o sinal é forte).
- **Pose**: roll (inclinação da linha dos olhos) e yaw (desvio do nariz vs centro dos olhos). |yaw| > 0,10 ou |roll| > 10° ⇒ **aviso na ficha** + medidas de largura atenuadas pro nível do meio com selo confira (formato, bochechas, largura do nariz, espaçamento dos olhos).

### 19.3 Vetor de atributos (a saída oficial da análise)
`state.attrVector`, na mesma taxonomia do catálogo aprendido (`receitas-jogadores.json`):
```json
{ "pele": {"tom": "Tom N de 6"},
  "cabelo": {"comprimento": "curto|medio|longo|raspado", "textura": "cacheado|liso", "estilo": "…", "cor": "…"},
  "barba": {"classe": "…", "bigode": true, "cobertura": {"bigode": %, "queixo": %, "mandibula": %, "bochecha": %}},
  "rosto": {"formato": "…", "pescoco": "…"},
  "pose": {"yaw": 0.0, "roll": 0.0},
  "blend": {"sobrancelhaTensao": 0.0, "olhoAbertura": 0.0, "sorriso": 0.0},
  "qualidade": {"fotoEscura": false, "poseOk": true, "motor": "MediaPipe"} }
```
As respostas em 3 níveis (a ficha) são derivadas do vetor; presets e o fluxo manual montam um vetor equivalente a partir das respostas (`vetorDoUsuario()`).

### 19.4 Matching por distância + consumo de confiança
- Receitas viram vetores em `RECEITAS_VET` (snapshot de `receitas-jogadores.json`): hoje 10 receitas comparáveis (as 4 completas do FC 25 + 5 do FC 26 + 1 descritiva). Distância ponderada 0–1 sobre os atributos presentes nos dois lados (mín. 3 comparações): **pesos** cabeloComp 3 · cabeloTex 2 · barba 2 · tom 1,5 · cabeloCor 1 · formato 1 (espelho em `calibracao.json → pesos_matching`). Bônus de −0,03 pra receita da mesma versão escolhida no app. **Âncora** = receita mais próxima com distância ≤ 0,34: os números dela viram sugestão inicial dos itens, com a distância exibida.
- **Confiança consumida em toda sugestão** (tags na ficha): `jogo` ✔ confirmado no jogo (vence tudo) · `consenso` ✔ ≥ 2 **criadores distintos** no mesmo número pro mesmo perfil · `unica` ⚠ 1 fonte (destaque menor) · `conflito` ⚠ fontes divergem ⇒ **a ficha não usa número** (descrição + faixa/slider).
- **Estado real da base hoje (sem maquiagem):** quase todas as receitas extraídas são de **um único criador (@ak.10hd)** — receitas repetidas do mesmo criador contam **1 fonte**. Logo, hoje praticamente tudo é `unica`; `consenso` e `jogo` estão implementados e passam a aparecer quando a base ganhar criadores distintos e confirmações em jogo. Caso concreto de **conflito**: sobrancelhas — as receitas usam 209/215/218/219/221 pros modelos retos ⇒ fora de âncora, a ficha mostra a faixa 215–221 + descrição, **sem cravar número** (a regra antiga sugeria 219 direto; foi revogada). Caso concreto de **versão**: cabelo curto cacheado no FC 26 = nº 21 (3 receitas), no FC 25 o Neymar era 113 — sugestão respeita a versão escolhida e sinaliza quando a receita é de outra versão.
- O arquivo `CATALOGO-APRENDIDO.md` (taxonomia + confiança por item) está sendo construído em paralelo à base `receitas-jogadores.json`; o app já consome os campos previstos (`confianca`, `fontes`, `conflito`) via o snapshot `RECEITAS_VET` + regras acima. Quando a base crescer, o snapshot é regenerado.

### 19.5 Calibração com verdade de campo
- Formato e regras: **`CALIBRACAO.md`** + **`calibracao.json`** (cortes atuais, pesos, `casos: []`).
- No app, a tela da ficha tem o bloco **"📝 Montou no jogo? Ensine o app"**: ✔ Ficou igual / Registrar troca (item + número que funcionou) → gera o caso JSON copiável (vetor + sugestões + correções).
- Casos entram em `calibracao.json → casos[]` sem edição; confirmações do primo entram iguais. **Nenhum corte muda por um caso só** (≥ 2 casos na mesma direção), e toda mudança de corte/peso é registrada com data/motivo no CALIBRACAO.md e nesta spec.
- Limite conhecido: o app é estático — ele embute um snapshot dos cortes/pesos; casos novos só passam a valer no app quando o snapshot é atualizado numa nova publicação.
