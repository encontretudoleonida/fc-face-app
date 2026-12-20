# CALIBRACAO.md — a verdade de campo do app FC Face

> **O que isto é (honestidade primeiro):** este sistema **não é uma rede neural
> treinada do zero**. É *medição rica* (landmarks, blendshapes, mapas de textura
> por região, pose) + *casamento calibrado* (vetor de atributos comparado por
> distância com os vetores das receitas reais). O "treino" dele é **calibração
> com verdade de campo**: cada ficha confirmada no jogo vira um caso
> ground-truth que reajusta cortes e pesos. Sem casos, nada melhora — com
> casos, melhora de forma auditável, caso a caso.

## 1. O formato do caso

O app gera o caso sozinho, na tela da ficha (bloco "📝 Montou no jogo? Ensine
o app"): botão **✔ Ficou igual!** ou **Registrar troca** (item + número que
funcionou). O texto copiável é um JSON assim:

```json
{
  "tipo": "calibracao",
  "versao": 1,
  "data": "2026-12-19",
  "jogo": "FC 26",
  "vetor": {
    "pele": { "tom": "Tom 4 de 6" },
    "cabelo": { "comprimento": "curto", "textura": "cacheado", "estilo": "Curto cacheado com degradê", "cor": "Preto" },
    "barba": { "classe": "Bigode + barba rala", "bigode": true,
               "cobertura": { "bigode": 71, "queixo": 38, "mandibula": 31, "bochecha": 12 } },
    "rosto": { "formato": "Oval", "pescoco": "Médio" },
    "pose": { "yaw": 0.03, "roll": 2.1 },
    "qualidade": { "fotoEscura": false, "poseOk": true, "motor": "MediaPipe" }
  },
  "receitaProxima": { "nome": "Neymar (Copa 2026)", "distancia": 0.21 },
  "sugestoes": { "cabelo": "…", "sobrancelha": "…", "barba": "…" },
  "resultado": "corrigido",
  "correcoes": [ { "item": "cabelo", "sugerido": 21, "correto": 25 } ]
}
```

Campos que importam:
- **`vetor`** — o que a análise mediu (a entrada). Sem ele, o caso não calibra nada.
- **`resultado`** — `ficou-igual` (a sugestão estava certa) ou `corrigido`.
- **`correcoes[]`** — item a item: o que o app sugeriu × o que funcionou no jogo.
- **`jogo`** — a versão onde foi confirmado (número do FC 25 ≠ FC 26).

## 2. Como os casos entram

1. O usuário monta o boneco no jogo com a ficha, compara e registra no app
   (botões acima) → copia o JSON.
2. O JSON é colado na conversa com o Muse (ou guardado num arquivo) e entra
   em `calibracao.json` → `casos[]`, sem edição do conteúdo.
3. Confirmações do **primo** entram do mesmo jeito (o campo `jogo` + o vetor
   dele) — caso de outra pessoa também calibra: o vetor é da foto dele, a
   verdade é do jogo dele.
4. Uma confirmação **dentro do jogo** (número visto/funcionando na tela) tem
   peso maior que qualquer consenso de receitas: no catálogo aprendido, ela
   promove a sugestão pra `confianca: "jogo"`.

## 3. O que cada caso ajusta

| Sinal no caso | Ajuste |
|---|---|
| `ficou-igual` com a receita X próxima | Reforça X: o par (vetor → números de X) ganha um caso confirmado; se outro caso com vetor parecido confirmar outra receita, o `limiar_ancora` e os `pesos_matching` são revistos |
| `correcoes` num item (ex.: cabelo 21 → 25) | Se o padrão se repetir (≥2 casos com vetor parecido corrigindo pro mesmo número), a regra genérica daquele perfil passa a sugerir o número corrigido, com `confianca` promovida |
| Barba medida ≠ barba confirmada | Reajusta os cortes de cobertura em `calibracao.json → cortes.barba_cobertura_pct` (ex.: bigode detectado com cobertura 38% → `bigode_min` desce de 45 pra ~35) |
| Tom de pele medido ≠ confirmado | Reajusta o ganho de exposição / cortes de tom (`cortes.tom_pele`) |
| Cabelo (comprimento/textura) errado | Reajusta `cortes.cabelo` (profundidade mínima, escore de textura) |
| Caso com `qualidade.fotoEscura` ou `poseOk:false` | Vale menos: foto ruim não calibra corte — no máximo confirma que o aviso funciona |

Regra de ouro: **nenhum corte muda por um caso só** (exceto erro grosseiro
óbvio). Mudança de corte/peso exige ≥2 casos apontando na mesma direção, e a
mudança é registrada aqui com data e motivo.

## 4. Estado atual

- `calibracao.json` criado em 2026-12-19 com os cortes e pesos que o app usa
  hoje (snapshot do código). `casos[0]` é o **caso de exemplo do teste de
  ponta a ponta da V8.1** (marcado `"exemplo": true`, `"confirmado_no_jogo":
  false`) — prova o caminho, mas **não é confirmação real e não conta** pra
  regra dos ≥2 casos. Nenhum caso real confirmado ainda.
- O app embute um *snapshot* dos cortes/pesos/receitas (é um site estático);
  quando `calibracao.json` ganhar casos e os cortes mudarem, o snapshot do
  `index.html` é atualizado na mesma leva e a spec (§19) registra a mudança.
