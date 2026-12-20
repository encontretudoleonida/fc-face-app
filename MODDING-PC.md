# MODDING-PC.md — O mecanismo de criar atleta do FC no PC, segundo a cena de modding

Pesquisa de 2026-12-19. Só fontes públicas citadas (URL em cada bloco). Nada foi baixado de fonte suspeita; nenhum código proprietário da EA é reproduzido aqui — só estrutura, nomes de campos e links.

**Resumo de 10 segundos:** o código-fonte da EA **não** vazou e não existe publicamente. O que a comunidade abriu foram os **arquivos de dados** do jogo (banco de dados de elencos + assets Frostbite) usando ferramentas próprias. O Cranium guarda o rosto como **dados de morph em 3 tabelas do banco (fat, flesh, skeletal — 550+ colunas)**, não como modelo 3D. Uma **lista completa e pública de IDs de cabelo/barba (número → descrição) NÃO existe** — o que existe é o banco bruto extraído, planilhas parciais de IDs de cabeças de jogadores reais, e mods que desbloqueiam tudo dentro do próprio editor do jogo.

---

## 1. Como o Cranium funciona por dentro (o que é público)

- A EA descreve oficialmente o Cranium como 4 pilares: **Sculpting** (tecnologia **FB Morph**, blend shapes dentro da Frostbite), **Movement** (Rigamate + GPU Deform + ANT), **Textures** (**Cryo Texture Compositor**, gera complexion/cicatrizes em runtime) e **UI** (Rime ECS). Fonte oficial: https://www.ea.com/news/cranium-technology-ea-sports-fc-25
- O decoruiz (criador do FC Editor) explica a parte que importa pra gente: as cabeças geradas pela EA **não são modelos 3D guardados no jogo** — são **dados de morph**. No banco de dados do FC existem **três tabelas — `fat`, `flesh` e `skeletal` — com mais de 550 colunas no total**, que dizem ao jogo como deformar um modelo-base até virar aquele rosto. Fonte: https://www.patreon.com/decoruiz/posts/fce-character-162876939
- Consequência prática: os "sliders" que o jogador vê no criador (testa, sobrancelha, olhos, nariz, bochechas, boca, queixo, mandíbula) são uma **abstração** sobre grupos dessas 550+ colunas. O próprio decoruiz, ao implementar "gerar rosto por foto" na ferramenta dele, mapeia a foto para **os mesmos presets padrão do jogo** nesses 8 grupos (Forehead, Eyebrows, Eyes, Nose, Cheeks, Mouth, Chin, Jaw) — e avisa que o resultado "não será perfeito, nem perto disso", servindo só como base. Fonte: mesma URL acima.
- Aparência "clássica" (fora o morph) continua na tabela `players` do banco, com campos herdados da era FIFA (documentados nas APIs Lua do Live Editor):
  `hairtypecode` (modelo de cabelo), `hairstylecode`, `haircolorcode`, `facialhairtypecode`, `facialhaircolorcode`, `headtypecode`, `headclasscode`, `headassetid`, `hashighqualityhead`, `skintypecode`, `skintonecode`, `eyecolorcode`, `eyebrowcode` etc.
  Fontes: https://github.com/xAranaktu/FIFA-23-Live-Editor/blob/main/lua/DOC.MD e https://github-wiki-see.page/m/xAranaktu/FC-25-Live-Editor/wiki/LUA-API

## 2. Ferramentas de modding (PC) — o que cada uma expõe

| Ferramenta | Autor | O que expõe do criar-atleta | Acesso |
|---|---|---|---|
| **Frosty Editor / Mod Manager** (FrostyToolsuite) | CadeEvs (open source) | Editor genérico de assets Frostbite: navega/exporta/edita **EBX**, meshes e texturas; é a base de tudo. **Não suporta oficialmente FC 25/26** (a suíte oficial cobre até FIFA 20; pros FC novos a comunidade usa FET/FMT). Licença CC BY-NC-ND 4.0. | Grátis, código aberto |
| **FIFA Editor Tool + FIFA Mod Manager** | FIFER | Fork do Frosty feito pro FC: cria/aplica mods `.fifamod`, edita banco e assets; é a ferramenta por trás do Realism Mod. Versão 2.3.0 cobre FC 27/26 e FIFA 21–23. | Grátis com builds via Patreon/Discord |
| **FMT (Frostbite Modding Tool)** | Paulv2k4 | Editor Frostbite alternativo, FC 25/26 estável, FC 27 em teste. A edição **Pro** (assinatura, autenticação via Discord) adicionou **"Morph Blends and Morph Presets"**: importar, ver e exportar **morphs de rosto de jogador** — ou seja, mexe direto nos dados do Cranium. | Base grátis; Pro pago |
| **Live Editor** (FC 25 e FC 26) | Aranaktu (xAranaktu) | DLL C++ injetada no jogo: edita **em tempo real** atributos, aparência, acessórios; Player Editor com aba Appearance; **Database Editor** (edita as tabelas relacionais do jogo); **API Lua** pública e documentada; gera/importa minifaces. **Não funciona em modos online (Pro Clubs/FUT/Volta)** — é ferramenta de Carreira offline. | Grátis (builds públicas) / Patreon p/ acesso antecipado |
| **Cheat Table FC 25 (Cheat Engine)** | Aranaktu | Tabela de Cheat Engine + GUI que edita os mesmos campos do banco na memória (inclui trocar head model). Exige o Live Editor rodando junto (bypass do anticheat). | Grátis via wiki; download via Patreon |
| **FC Editor + FCE Character Editor** | decoruiz | FC Editor: editor de banco/squads (alpha). **FCE Character Editor: a ferramenta mais importante pro Cranium** — abre squad file do FC 26, navega jogadores com dados Cranium, **edita o formato da cabeça em tempo real com controle total dos morphs**, usa presets no estilo do jogo, cria presets próprios, pré-visualiza pele/cabelo/barba/cor dos olhos, carrega texturas de rosto customizadas, **exporta cabeça e cabelo em OBJ/FBX**, e salva de volta no squad file. Pacote ~900 MB; previews de cabelo/barba vêm em pacote separado. A lógica é a mesma do FC 25, mas foi desenhado pro FC 26. | Grátis (Google Drive, link no post) |
| **RDBM 26 (Revolution Database Master)** | Rinaldo / Fidel | O editor clássico de banco: abre squad files e career saves e expõe **todas as tabelas** (é por ele que se vê as tabelas cruas, incl. as de morph). No lançamento do FC 26 estava restrito a apoiadores do Patreon. | Pago/Patreon no início; liberações públicas depois |
| **FIFER's Realism Mod** | FIFER | Não é editor — é um mod. Relevante porque o "Head editor" dele **desbloqueia no editor do próprio jogo 422 hairstyles escondidos + as 105 opções de facial hair** (ver §3). Exige Live Editor. | Grátis |
| **Artificial Tool** (turco, pago) | — | Editor de FC 27 com "Capture Studio": CaptureUV (foto → cabeça do jogo), CaptureSync (converte rostos entre FC 27/26/25/24/FIFA 23) e **CaptureGen (foto → perfil Cranium, salvo como `.cranium.json`, com "646 controles de rosto" segundo o site)**. É propaganda do fornecedor — não verificado de forma independente; licenças pagas e tokens extras de €5. | Pago (Lite/Standard/Ultimate) |

Fontes desta seção:
- Frosty: https://github.com/CadeEvs/FrostyToolsuite · rewrite .NET 8: https://github.com/FrostyToolsuite/FrostyToolsuite
- Guia comparativo FET/FMT/Live Editor: https://mymodmanager.com/fifa/
- FMT Pro e morphs: https://www.patreon.com/FrostbiteModdingTool/posts/fmt-pro-edition-177606477 · releases: https://github.com/FMTDev/FMT.Releases
- Live Editor FC 26: https://github.com/xAranaktu/FC-26-Live-Editor · wiki Database Editor: https://github.com/xAranaktu/FC-26-Live-Editor/wiki/Editing-Database
- Cheat Table: https://github.com/xAranaktu/FC-25-CM-Cheat-Table/wiki/Getting-Started
- FC Editor (SoccerGaming): https://soccergaming.com/forums/threads/fc-editor-db-editing-tool-alpha-test.6474351/
- FCE Character Editor: https://www.patreon.com/decoruiz/posts/fce-character-162876939
- RDBM 26 / panorama das ferramentas: https://soccergaming.com/can-we-mod-fc-26-yet/
- Artificial Tool: https://artificialtool.org/

## 3. A pergunta que importa: a lista completa de IDs existe?

**Resposta curta: NÃO — não como lista pública número → descrição de cabelos/barbas/cabeças genéricas.** O que existe de verdade:

1. **FC 26 IDs Sheet (Aranaktu)** — Google Sheets pública, mas contém **só a lista de head models (cabeças escaneadas de jogadores reais)**, montada na época do beta, incompleta e sendo atualizada aos poucos ("Currently, it contains only a list of available head models in the beta"). Serve pra Head Asset ID (= playerid), não é catálogo de cabelo/barba.
   https://soccergaming.com/forums/threads/fc-26-ids-sheet.6474992/
2. **O banco bruto extraído** — o ModdingWay publica como download o **"EA FC 26 Database"** extraído (ex.: Update 1.6.0) e squad files atualizados; com RDBM/FC Editor qualquer um abre as tabelas. Isso dá, **por jogador**, os códigos que ele usa (`hairtypecode`, `facialhairtypecode`, `headassetid`…) dos 20 mil+ jogadores — matéria-prima, não um catálogo descritivo.
   https://www.moddingway.com/game/466/ea-fc-26 · item "EA FC 26 Database - Update 1.6.0" em https://moddingway.com/modder/1602 (registrado aqui sem baixar, conforme a regra da pesquisa)
3. **Os números que a comunidade já confirmou em texto aberto:**
   - **105 opções de facial hair no total** no FC 26 (FIFER). https://fifermods.com/mods/fc26/features
   - **422 hairstyles escondidos** além da grade normal do editor — ou seja, o pool total de cabelos do jogo é bem maior que o menu do criador (os extras são os usados pelas cabeças genéricas/Cranium). Mesma fonte; idem FC 27: https://fifermods.com/mods/fc27/features
   - No criador com o desbloqueio do FIFER, vídeos mostram a grade indo até **HAIR STYLE 638** (vistos 57, 372, 638) — os números **não são sequenciais nem completos**. https://www.facebook.com/groups/359673891784017/permalink/1702109627540430/
   - Cabeças escaneadas: facemods são publicados com **HEAD ID** explícito (ex.: 27008, 16619, 54033, 44897) — e o Head Asset ID de jogador real **é o próprio playerid** (Messi = 158023). https://github-wiki-see.page/m/xAranaktu/FC-25-Live-Editor/wiki/Editing-Player
4. **Dumps de atributos (SoFIFA/Kaggle)** — bancos de jogadores extraídos/raspados existem em CSV (18–20 mil jogadores), mas focados em atributos/ratings; não são catálogo de aparência.
   https://www.kaggle.com/datasets/nyagami/ea-sports-fc-25-database-ratings-and-stats
5. **Ferramentas que funcionam como "lista viva"**: o FCE Character Editor (com o pacote de previews de cabelo/barba) e os option pickers do Live Editor mostram os itens **com preview visual** — na prática, é assim que a comunidade "consulta o catálogo": dentro da ferramenta, com o jogo/squad aberto. Não há um site/planilha equivalente aberto.

## 4. Número do menu ↔ ID interno: o que dá pra afirmar

- **Cabeça escaneada (starhead): mapeamento resolvido e público.** No banco: `hashighqualityhead = Yes` + `headclasscode = Specific(0)` + `headassetid = playerid do dono da cabeça`. A wiki do Aranaktu documenta o passo a passo, e a FC 26 IDs Sheet lista os playerids. Não funciona em jogador criado (created player) — só em jogador "de banco".
  https://github-wiki-see.page/m/xAranaktu/FC-25-CM-Cheat-Table/wiki/Changing-Player-Head-Model · https://fc26liveeditor.com/player-editor/appearance-head-tattoos/
- **Cabelo/barba: o campo interno é o `*typecode`, mas a igualdade com o número do menu NÃO está documentada publicamente.** No banco, jogador genérico carrega `hairtypecode` + `hairstylecode` + `haircolorcode` (e `facialhairtypecode` + `facialhaircolorcode`). No criador, o menu mostra "HAIR STYLE N" como índice da lista desbloqueável. **Nenhuma fonte pública encontrada nesta pesquisa afirma que N do menu = hairtypecode**, nem publica a tabela de conversão. A ponte que a comunidade usa é empírica: escolher com preview nas ferramentas (FCE Character Editor / Live Editor) ou direto no editor desbloqueado pelo FIFER. **Tratar qualquer equivalência menu↔código como A CONFIRMAR com o jogo aberto.**
- **Morphs do Cranium: não existe "número" público.** Os valores vivem nas tabelas `fat`/`flesh`/`skeletal` (550+ colunas) dentro do squad/DB; quem lê/escreve isso hoje é o FCE Character Editor (e o FMT Pro, com Morph Presets). Os sliders do criador são a única "interface pública" desses valores — e a EA nunca publicou a faixa nem o mapeamento slider → colunas.
- **Assets Frostbite**: nas ferramentas Frosty/FET/FMT, assets são nós **EBX**/resources dentro dos arquivos do jogo (superbundles), referenciados por GUID/hash — não por nomes amigáveis tipo `hair_261`. Facemods circulam como `.fifamod` apontando um HEAD ID; geradores de script (ex.: MG Headmodels Lua Generator, Nexus) convertem planilhas `playerid → headassetid` em `headmodels.lua` pro Live Editor — de novo: ID de cabeça = playerid.
  https://www.nexusmods.com/easportsfc26/mods/2067

## 5. Comunidades e fóruns (incl. a zona cinzenta)

- **SoccerGaming** (fórum principal da cena FIFA/FC): threads do FC Editor, da FC 26 IDs Sheet e o panorama "Can We Mod FC 26 Yet?". https://soccergaming.com/forums/threads/fc-editor-db-editing-tool-alpha-test.6474351/ · https://soccergaming.com/forums/threads/fc-26-ids-sheet.6474992/ · https://soccergaming.com/can-we-mod-fc-26-yet/
- **ModdingWay**: hub de downloads do FC 26 — Live Editor grátis, **banco de dados extraído**, squad files, faces/kits. É o lugar onde o DB bruto é postado abertamente como download. https://www.moddingway.com/game/466/ea-fc-26 · https://moddingway.com/file/243293/fc-26-live-editor-v26-3-6-free
- **Evo-Web**: tem seção "FIFA Editing" ativa pro FC 26/27 (mais forte em PES, mas com threads de FC). https://cdn.evoweb.uk/forums/fifa-editing.236/
- **Nexus Mods (FC 26/FC 27)**: geradores de script de headmodels, mods de cabelo expandido etc. https://www.nexusmods.com/easportsfc26/mods/2067 · https://www.nexusmods.com/easportsfc27/mods/413
- **Discord**: é onde a cena vive de fato — servidor do FIFER's Realism Mod com **161 mil membros** (downloads, suporte, anúncios), Discord do FIFA Editor Tool e do Aranaktu (links nos READMEs/Patreons). Muita coisa (builds, listas em planilha Google) circula **só dentro dos Discords**. https://discord.com/servers?query=fc+26&offset=24 · https://github.com/xAranaktu/FC-26-Live-Editor
- **Telegram**: canais agregadores repostam mods com links diretos (ex.: canal "KristzZ" repostando bootpacks e o New Season Mod do RODE) — é a camada mais "alternativa" da distribuição; registrado aqui como existência, sem baixar nada. Evidência pública do repost: https://www.facebook.com/permalink.php?story_fbid=pfbid03rZExwxoQDiUXXe8htNz21L6wUPW2aWFKRB1TNrRNUPTjMkk4Xt6K6NZM7MFRY73l&id=61585244390897
- **Comunidade russa**: o portal **Playground.ru** hospeda as ferramentas traduzidas (ex.: RDBM 26 com instrução em russo, incluindo editar "прическу, head id (лицо), цвет кожи" — cabelo, head id, cor da pele). https://www.playground.ru/fc_26/cheat/ea_sports_fc_26_redaktor_bazy_igry_revolution_database_master_rdbm-1800463
- **Comunidade chinesa**: nesta varredura **não apareceu uma fonte pública chinesa verificável** com tabelas de IDs do Cranium — a distribuição CN parece ocorrer pelos mesmos Discords/Telegrams e espelhos de Patreon. (Ausência registrada honestamente; não é prova de que não exista em fóruns fechados tipo 3DM/Baidu, só não foi localizado em aberto.)
- **YouTube**: tutoriais de facemaking mostram o fluxo FaceGen → Blender → ferramenta (ex.: "Create a Base Headmesh Using Facegen" — T-Rex), úteis pra entender o pipeline de quem cria faces. https://www.youtube.com/watch?v=ChqfKo4O7zM

## 6. Limites honestos

- **Código-fonte da EA: NÃO é público.** Nada de "código do jogo vazado" foi encontrado — o que existe é engenharia reversa de **formatos de arquivo e banco de dados** feita pela comunidade. Quem prometer "o código do Cranium" está vendendo ilusão.
- **Tudo é PC-only.** Nenhuma dessas ferramentas roda em console; quem joga FC no PlayStation/Xbox **não** tem acesso a banco, morphs nem desbloqueios — só ao criador do próprio jogo.
- **Tudo exige o jogo instalado no PC** (ou ao menos os squad files dele): FCE Character Editor, RDBM, Live Editor e FET/FMT leem os arquivos locais do FC 25/26/27.
- **Anticheat EA Javelin**: as ferramentas incluem bypass **só pra uso offline**; usar mod em modo online (FUT/Clubs) pode banir a conta. Live Editor explicitamente não funciona em Pro Clubs/FUT/Volta.
- **Camadas pagas/fechadas**: FMT Pro (assinatura + login Discord), RDBM 26 (Patreon no início), Artificial Tool (licença + tokens), builds antecipadas do Aranaktu/FIFER via Patreon. O núcleo (Frosty, Live Editor público, FCE Character Editor, FIFER mod) é grátis.
- **A lista "completa" não existe em aberto**: nem de hairstyles (grade não-sequencial, 422+ escondidos), nem de facial hair além do total (105), nem das 550+ colunas de morph com nomes/significados — a documentação das colunas vive dentro das ferramentas (FC Editor/FCE), não num documento público.

## 7. O que é aproveitável pro FC Face × o que é beco sem saída

### Aproveitável
- **A estrutura real dos dados** (§1 e §4): nosso app pode espelhar os nomes/grupos reais — os 8 grupos de sculpt do Cranium (testa, sobrancelhas, olhos, nariz, bochechas, boca, queixo, mandíbula) + campos `hairtypecode`/`facialhairtypecode`/`skintypecode`/`eyebrowcode` — pra ficha sair no vocabulário que o primo vai ver nas ferramentas.
- **A matéria-prima do catálogo existe**: o banco extraído (ModdingWay) + RDBM permitem **contar e listar os códigos realmente usados** pelos 20 mil+ jogadores (quais hairtypecodes existem, frequência de cada um) — é trabalho de PC com o jogo instalado, exatamente o §7 da spec, agora com o caminho das pedras: baixar o DB público no ModdingWay, abrir no RDBM/FC Editor, exportar as colunas de aparência.
- **Head ID = playerid**: qualquer receita de "rosto de famoso escaneado" pode referenciar o playerid público (SoFIFA/IDs Sheet) — dado aberto e estável.
- **O FCE Character Editor é a referência de UX**: ele prova que dá pra editar Cranium por presets dos 8 grupos + sliders, e que foto→rosto automático "não fica nem perto" mesmo na ferramenta de PC mais avançada — valida o posicionamento honesto do nosso app.
- **Os presets do jogo são nomeados por grupo** no fluxo do decoruiz — reforça desenhar a ficha do app por grupo de feição, não por slider solto.

### Beco sem saída (não perseguir)
- **"Código do jogo" / algoritmo do Cranium**: não é público; engenharia reversa completa das 550+ colunas não está documentada em aberto.
- **Mapeamento pronto menu ↔ hairtypecode**: não existe publicado; só se constrói empiricamente com o jogo + ferramenta de preview (trabalho manual do primo, item a item).
- **Qualquer coisa de modding pra usuário de console**: impossível por definição — o app continua sendo a ponte (ficha) pra quem joga no console.
- **Render "igual ao jogo" fora do jogo**: as ferramentas de PC só chegam lá porque rodam **com os assets e a engine do próprio jogo** no PC. Um app web não tem esse caminho — o teto já comunicado ao Bryan se mantém.
