---
tags: [rule-system, pokemon-heroes]
aliases: [Moves, Pokémon Moves, Golpes, Power, Accuracy, Move Power, STAB, Priority Moves, Abilities, Ability, Habilidades, Common Effects]
fontes: ["HB v1.1 pp.9, 38, 41-43, 45, 50, 52-53, 56, 60, 63", "PG v1.1 pp.36, 39-41", "HB v1.0 pp.39-41", "Move Dex.xlsx › Move Dex / Ability Dex", "Pokemon Only.pdf p.4"]
---
# Moves — Como Funcionam

> Como se lê e se resolve um **Move** em Pokémon Heroes: escala de **Power** (0 → +6, `S`, `+0`), **Accuracy** (Minus Dice e Failures), tabela de conversão a partir dos valores dos jogos, fórmula de dano, a lista de **efeitos comuns** da HB p.42, os valores especiais do workbook (`X`, `+X`, `8`) e como funcionam as **Abilities**. Catálogo: [[Move Dex]] (entradas em `[[Moves <Tipo>#<Move>]]`) e [[Ability Dex]]. Ver também: [[Statblock do Pokémon]], [[Ronda de Batalha]], [[Mecânica Central]].

## Resumo rápido
- Cada Pokémon tem espaço para **4 Moves** na ficha; fora de Concursos só pode saber 4 de cada vez ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]], [[Pokémon Heroes Handbook v1.1.pdf#page=9|HB p.9]]). Excepção: Partner do Soul-Bond (5–6) — [[Statblock do Pokémon#Variante: ficha Partner]].
- **Power** de 0 a +6 = número somado aos Successes para o dano. **+0** = o Move **tem de acertar** (≥1 Success); serve tanto Moves de dano fracos (Power de jogo 0–30) como Moves sem dano que podem falhar (Thunder Wave) — ver [[#Power]]. **S** = não causa dano e não pode falhar ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]).
- **Accuracy** = Minus Dice (−) e, nos Moves menos precisos, Failures (F) já no pool ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]).
- **Dano** = Successes + Power + Strength (mínimo 1), se houver ≥1 Success; **STAB** põe 1 Success no pool à partida ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]).
- Efeitos comuns: condição em **d8 = 8**; multi-hit **+1d4** de dano; crítico normal com **8** num Plus Die (sem 1s), alta taxa com **7–8**; prioridade **+1** ou **Max** na Top of the Round ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).
- O Move Dex e o Ability Dex são **a versão dos autores**; o livro diz para definir com o Narrador e manter a definição consistente ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]], [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

## Ler uma entrada do Move Dex
O workbook [[Pokemon Heroes Move Dex.xlsx]], folha *Move Dex*, tem 772 Moves com as colunas **Name, Type, Power, Accuracy, Additional Effects** (Move Dex.xlsx › Move Dex). Copia-se para uma caixa de Move da ficha assim:

| Coluna do workbook | Campo da ficha | Como usar |
|---|---|---|
| Name | linha de título da caixa | — |
| Type | **Type:** | define STAB e Type Matchups do alvo |
| Power | **Power:** | ver [[#Power]] e [[#Valores especiais do workbook]] |
| Accuracy | **Acc:** | ver [[#Accuracy]] |
| Additional Effects | caixa de texto | regra específica do Move; se vazio, só Power/Accuracy se aplicam |

> [!example] Exemplo (HB p.52) — três Moves copiados para a ficha da Mightyena
> **Crunch** — Type Dark, Power +3, Acc 0; texto "Add 1 Success for STAB." · **Howl** — Type Normal, Power S, Acc 0; "User's ATK is increased by 1 stage." · **Fire Fang** — Type Fire, Power +2, Acc (−); "Roll 1d8. On an 8, target is Burned." ([[Moves Dark#Crunch]], [[Moves Normal#Howl]], [[Moves Fire#Fire Fang]])

> [!info] Narrador decide
> "Moves are up to narrative interpretation" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). O livro recomenda definir com o Narrador o que cada Move faz; o Move Dex é "how we defined each Move in our own games", e a lista de efeitos comuns serve para "structure your own Moves, whether changing how certain Moves work or creating new ones" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). Podes mudar um Move (p. ex. aumentar a chance de Burn do Fire Fang ou pôr o Howl a +2 estágios), desde que a mudança seja **consistente** sempre que o Move for usado ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

## Power
- Escala **0 → +6** ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). O Power é somado ao número de Successes para calcular o dano.
- **+0** — o Move **tem de acertar** (≥1 Success): "to show that the Move must still Succeed in order to hit" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). O mesmo valor cobre **dois casos**:
  - Moves **de dano** fracos — Power de jogo 0–30 → +0 na tabela de conversão ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); dano = Successes + 0 + Strength;
  - Moves **sem dano** que podem falhar — "Moves that do not inflict damage, but may miss, such as Thunder Wave, have a Power of +0" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); o Success = o efeito acontece.
  Saber qual dos dois é um Move `0` do workbook: caixa abaixo.
- **S** — o Move **não causa dano e não pode falhar** (ex.: Growl) ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). Exemplo: Howl tem S "since it just affects the user" ([[Pokémon Heroes Handbook v1.1.pdf#page=52|HB p.52]]).
- Moves que só infligem uma Condição têm **S** (acerta sempre) ou **+0** (Success = Condição infligida) ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).

> [!question] Interpretação — Power `0` no workbook: causa dano ou não?
> O workbook escreve `0` nos dois casos acima. Como ler cada entrada:
> 1. O texto diz **"deals no damage"** (ou "If this Move connects, it deals no damage") → **não causa dano**; Success = efeito. Ex.: [[Moves Electric#Thunder Wave]], [[Moves Fire#Will-o-Wisp]], [[Moves Ground#Shore Up]].
> 2. O texto fala **explicitamente de dano** (dados somados ao dano, "after doing damage", dano ao alvo) → **Move de dano** com Power +0 (dano = Successes + 0 + Strength). Ex.: [[Moves Grass#Bullet Seed]] (1d4 somado ao dano, regra de multi-hit, [[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).
> 3. **Nenhuma das duas coisas** → o workbook **não diz** se o Move causa dano → caixa *Narrador decide* abaixo.

> [!info] Narrador decide — Moves `0` cujo texto não diz se há dano
> "Moves are up to narrative interpretation", e o livro recomenda "working with your Narrator to define what each Move does in battle" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). Casos destes no workbook:
> - curas: [[Moves Fairy#Moonlight]], [[Moves Water#Life Dew]] e [[Moves Grass#Absorb]] (o texto só fala da cura);
> - estados/efeitos: [[Moves Dark#Taunt]], [[Moves Normal#Glare]], [[Moves Dark#Switcheroo]], [[Moves Normal#Feint]], [[Moves Poison#Mortal Spin]], [[Moves Poison#Acid]];
> - prender: [[Moves Normal#Constrict]], [[Moves Normal#Bind]], [[Moves Water#Clamp]], [[Moves Normal#Wrap]], [[Moves Bug#Infestation]];
> - Power variável escrito no texto: [[Moves Dark#Power Trip]], [[Moves Psychic#Stored Power]] (o Power cresce com ATK/DEF, o que pressupõe dano quando > 0);
> - sem texto nenhum: [[Moves Ground#Mud Slap]], [[Moves Ground#Sand Attack]] (o livro recomenda remover efeitos de Accuracy/Evasion, [[#Accuracy e Evasion]], o que explica o efeito vazio).
>
> Fixa a decisão para cada Move e mantém-na consistente sempre que for usado ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

## Accuracy
Para simular a precisão numa só rolagem, juntam-se **Minus Dice (−)** ou mesmo **Failures (F)** ao pool, que é preciso superar ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). Como os Minus Dice e as Failures anulam Successes: [[Mecânica Central]].

| Valor no workbook | Na tabela do livro | Significado |
|---|---|---|
| `0` | 0 | Sem penalização (precisão de jogo 100) |
| `(-)` | 1 | 1 Minus Die |
| `(--)` | 2 | 2 Minus Dice |
| `(---)` | 3 | 3 Minus Dice |
| `(--F)` | (--F) | 2 Minus Dice + 1 Failure no pool |
| `(-FF)` | (-FF) | 1 Minus Die + 2 Failures |
| `(FFF)` | (FFF) | 3 Failures |
| `X` | — | Não pode falhar (só 4 Moves: [[Moves Dark#False Surrender]], [[Moves Dark#Feint Attack]], [[Moves Dark#Hyperspace Fury]], [[Moves Dark#Kowtow Cleave]]; todos dizem "This Move cannot miss") |

(Contagem no workbook: 0 = 599, (−) = 96, (−−) = 56, (−−F) = 7, (−−−) = 5, X = 4, (FFF) = 4, (−FF) = 1 — Move Dex.xlsx › Move Dex.) Outros Moves que não falham usam Acc `0` e dizem "This Move cannot miss" no efeito (p. ex. [[Moves Flying#Aerial Ace]], [[Moves Normal#Swift]]).

## Tabela de conversão (valores dos jogos → Heroes)
"Use the following chart below to determine the base Power and Accuracy of a damaging Move" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]):

| In-Game Power | Heroes Power | In-Game Accuracy | Minus Dice Added |
|---|---|---|---|
| 0–30 | +0 | 100 | 0 |
| ⚠ 35–45 *(p.41)* / 30–40 *(p.46, p.54)* | +1 | 90–95 | 1 |
| 50–65 | +2 | 75–85 | 2 |
| 70–85 | +3 | 60–70 | 3 |
| 90–100 | +4 | 50–55 | (--F) |
| 110–120 | +5 | 40–45 | (-FF) |
| 130+ | +6 | 30–35 | (FFF) |

([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]; repetida com a coluna de Rank em [[Pokémon Heroes Handbook v1.1.pdf#page=46|HB p.46]] e [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]; [[Pokemon Heroes Pokemon Only.pdf#page=4|Pokemon Only p.4]]). A coluna "Max Level of a Move" por Trainer Rank está em [[Progressão do Pokémon#Aprender novos Moves]].

> [!danger] Discrepância — banda do Power +1 (a mesa tem de decidir)
> O HB v1.1 **contradiz-se a si próprio** sobre a linha do Power +1:
> - **35–45 → +1** na tabela da secção *Pokémon Moves* ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); igual em [[Pokémon Heroes Player's Guide v1.1.pdf#page=39|PG p.39]], [[Pokémon Heroes Handbook v1.0.pdf#page=39|HB1.0 p.39]] e nas Quick Reference das folhas ([[Pokemon Heroes Pokemon Only.pdf#page=4|Pokemon Only p.4]], [[Pokemon Heroes Trainer's License.pdf#page=6|Trainer's License p.6]]).
> - **30–40 → +1** nas tabelas de *Learning New Moves* e *Quick Review* ([[Pokémon Heroes Handbook v1.1.pdf#page=46|HB p.46]], [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]); igual em [[Pokémon Heroes Player's Guide v1.1.pdf#page=44|PG p.44]] e [[Pokémon Heroes Handbook v1.0.pdf#page=49|HB1.0 p.49]]. Com esta versão, Power de jogo **30** cabe em +0 e em +1 ao mesmo tempo e **45** fica sem banda.
>
> **Não há valor por defeito**: nenhuma das duas tabelas se declara prevalecente, e as duas estão no mesmo livro v1.1. A mesa tem de fixar uma (ver [[Questões em Aberto]]). Afecta Moves de jogo com Power 30, 35, 40 e 45.

> [!warning] Por resolver — valores fora da tabela
> A tabela tem buracos: Power de jogo 101–109 e 121–129 (e 46–49, 66–69, 86–89); Accuracy 96–99, 86–89, 71–74, 56–59, 46–49, 36–39 e abaixo de 30; e Moves que nos jogos nunca falham (sem valor de precisão). O livro não diz como arredondar. Para Moves que não falham há a regra de [[#Moves que não podem falhar]]; o resto fica para o Narrador ("work with your Narrator", [[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]).

## Resolver um Move de dano
Procedimento (síntese de [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]; a ronda completa está em [[Ronda de Batalha]]):
1. **Declarar** o Move e o alvo (se houver).
2. **Montar o pool:** Tactics do Treinador (selvagens: 1–2) + **Plus Dice** (Speed, Tags favoráveis, efeitos) + **Minus Dice / Failures** (Accuracy do Move, Burn, Tags desfavoráveis); máximo 4 Plus e 4 Minus. Se o Type do Move = Type do utilizador → **STAB**: 1 Success já no pool.
3. **Rolar.** Com **≥1 Success** o Move acerta. (Moves de acerto garantido: ver abaixo.)
4. **Dano** = Successes + **Power** + **Strength**, depois:
   - +1/+2 por subidas de ATK do atacante e/ou descidas de DEF do alvo; −1/−2 pelo inverso ([[Statblock do Pokémon#Stat Changes (ATK e DEF)]]);
   - +1 se o alvo for fraco, +3 se duplamente fraco; −1 se resistente, −3 se duplamente resistente ([[Statblock do Pokémon#Type Matchups]]);
   - **Critical Hit:** se algum Plus Die der **8** e nenhum dado der 1 → **+3** de dano;
   - **bónus/penalizações de dano de outras fontes**, se aplicáveis: Abilities (p.ex. +2 de [[Ability Dex#Blaze]]/[[Ability Dex#Overgrow]]), Held Items ([[Held Items]]), e o "+2 additional damage" de um alvo **Burned** atingido por Water/Ice, **Frostbitten** atingido por Fire ou **Wet** atingido por Electric ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]], [[Condições]]);
   - **mínimo 1** de dano enquanto o Move acertar — aplica-se ao **total final** da instância de dano: "An instance of damage can never be reduced to 0 as long as the Move hits" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]); "with a minimum damage of 1 HP" ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]).
5. **Efeitos adicionais** do Move (condição, stat change, etc.).
6. Se o alvo foi atingido por um Move de dano, pode ter declarado um [[Clashes|Clash]] antes da resolução.

> [!question] Interpretação — ordem dos modificadores de dano
> O livro não dá uma ordem para os ajustes do passo 4: Successes + Power + Strength ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]), Type Matchups e Critical ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]), ATK/DEF ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Como são todos **somas e subtrações**, a ordem não muda o total; o único ponto em que a ordem poderia importar é o mínimo 1, e o texto da [[Pokémon Heroes Handbook v1.1.pdf#page=42|p.42]] fala da "instance of damage" — o resultado final — por isso **soma tudo e só depois aplica o mínimo 1**. Os bónus de Abilities/Held Items/Condições não estão no ciclo da [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]; entram como mais uma parcela da mesma soma.

> [!warning] Por resolver — efeitos que anulam o dano vs mínimo 1
> Várias Abilities do workbook dizem que o Move "deal[s] 0 damage" ou que o Pokémon "takes no damage" ([[Ability Dex#Lightning Rod]], [[Ability Dex#Storm Drain]], [[Ability Dex#Motor Drive]], [[Ability Dex#Volt Absorb]], [[Ability Dex#Water Absorb]], [[Ability Dex#Sap Sipper]]), o que contradiz à letra o "never be reduced to 0" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). O livro não diz qual prevalece (o mais natural é a regra específica da Ability, mas não está escrito). O mesmo para a imunidade de tipo (X) — ver [[Statblock do Pokémon#Type Matchups]].

> [!question] Interpretação — o crítico precisa de Plus Dice
> O crítico só existe "if any Plus Dice result in an 8" ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]) ou "at least one 8 and no 1s" ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]); os dados normais de Tactics são d6 (não chegam a 8), por isso **sem Plus Dice no pool não há crítico** — salvo se o pool usar d8 (lendários, [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]). Tipos de dado: [[Mecânica Central]].

## Efeitos comuns (HB p.42)
Lista "brief description of common effects" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]], igual em [[Pokémon Heroes Player's Guide v1.1.pdf#page=40|PG p.40]] e [[Pokémon Heroes Handbook v1.0.pdf#page=40|HB1.0 p.40]]).

### Stat Changes (ATK/DEF)
ATK (= Attack + Sp. Attack) e DEF (= Defense + Sp. Defense) de −2 a +2; cada estágio = ±1 de dano; nunca 0 de dano se acertar. Regra completa: [[Statblock do Pokémon#Stat Changes (ATK e DEF)]].

### Efeitos de Speed
- Recomendação: **remover** efeitos que mudam a Speed, por causa da Initiative.
- Se os usares, limita-os **à ronda seguinte**: um Move que baixa Speed (String Shot) faz o alvo agir **em último** na ronda seguinte; um que sobe Speed (Flame Charge) faz o utilizador agir **primeiro** na ronda seguinte. ([[Moves Bug#String Shot]]: "target moves last in the next Round"; nota: o workbook definiu [[Moves Fire#Flame Charge]] como "+1 Priority".)
- Abilities de efeito duradouro (Speed Boost) podem dar pequenos bónus à Initiative; recomenda-se **no máximo +1 à Initiative de qualquer fonte**. (O workbook definiu [[Ability Dex#Speed Boost]] como "always acts first in Initiative after Top of the Round".)

### Accuracy e Evasion
- Recomendação: **remover** efeitos e Moves que alteram Accuracy e Evasion.
- Se os mantiveres: Accuracy limitada de 0 a −2 e Evasion de 0 a +2.
- Cada subida de Accuracy do utilizador = (+); cada descida = (−).
- Cada subida de Evasion do alvo = (−) para quem o ataca; cada descida = (+).

> [!question] Interpretação — "Accuracy de 0 a −2"
> O texto limita a Accuracy a "0 to −2" (só descidas) e a Evasion a "0 to +2" (só subidas), mas a seguir dá regra para subidas de Accuracy e descidas de Evasion. Lê-se como: o estágio negativo de Accuracy vai até −2 e o positivo de Evasion até +2; subidas de Accuracy/descidas de Evasion não têm limite escrito ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).

### Priority Moves
- Divididos em **+1** e **Max** (Max = qualquer Move com prioridade superior a 1 nos jogos).
- Usam-se durante a **Top of the Round**: primeiro os Max, depois (verificado tudo o resto) os +1; quem age na Top of the Round **não** tem o seu turno normal nessa ronda ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]], [[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]; ver [[Ronda de Batalha]]).
- No workbook: "This Move has +1 Priority" ([[Moves Normal#Quick Attack]]) / "This Move has Max Priority" ([[Moves Normal#Extreme Speed]], [[Moves Normal#Protect]]).

### Moves que não podem falhar
Se o Move **não pode falhar mas causa dano**: "you roll like normal, but you still deal the Move's Power even if you have 0 Successes in the pool" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).
- "Roll like normal" = monta-se o pool como em qualquer Move (passo 2 de [[#Resolver um Move de dano]]) e as Failures continuam a anular Successes; a única diferença é que 0 Successes já não é falhar. A regra análoga do Held Item **Zoom Lens** diz o mesmo por extenso: "Failures will still cancel out Successes, but the Move will always connect, and deal damage = 0 + Move's Power + Strength, minimum 1" ([[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]]).
- Workbook: "This Move cannot miss" (p.ex. [[Moves Electric#Shock Wave]], [[Moves Flying#Aerial Ace]]) e variantes condicionais ("cannot miss if it is rainy", [[Moves Electric#Thunder]]; "cannot miss against Flying-type Pokémon", [[Moves Fighting#Sky Uppercut]]).

> [!question] Interpretação — Thunder à chuva e outros "cannot miss" com Accuracy
> Três casos que o texto não resolve expressamente:
> 1. **Os dados de Accuracy entram?** Duas frases puxam em sentidos opostos. A p.42 diz "you roll like normal" (→ sim, o Thunder à chuva rola com (−−−), [[Moves Electric#Thunder]]). Mas a p.43 diz que o pool se monta com Tactics "and any applicable Plus or Minus Dice, **as long as the Move is not a guaranteed hit**" ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]) — à letra, num acerto garantido **não** se juntam (+)/(−) (ou nem sequer se monta pool). **Por resolver**: o Narrador escolhe entre (a) rolar Tactics com os (+)/(−) e garantir o Power, (b) rolar só Tactics, sem (+)/(−), e garantir o Power.
> 2. **Conta como "acertar" para gatilhos** (Static do alvo, "Roll 1d8 when this Pokémon is hit", [[Ability Dex#Static]]; d8 de Condição do próprio Move, que se rola "after the damage is resolved", [[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]])? O Zoom Lens chama a isto "the Move will always connect" ([[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]]) e "connects" é o termo de acertar ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]) → leitura: **sim, é um acerto** e os gatilhos aplicam-se.
> 3. **STAB anulado por uma Failure:** o Success do STAB é cancelado como qualquer outro ([[Mecânica Central#Failures forçadas (F) e Successes já colocados]]); com 0 Successes um Move "cannot miss" causa ainda o Power (+ Strength, pela analogia do Zoom Lens).
>
> Nenhum destes três está escrito para os Moves "cannot miss" em si; são leituras do texto da p.42 apoiadas pelo Zoom Lens.

> [!question] Interpretação — Strength com 0 Successes
> O texto diz só "you still deal the Move's Power". A regra análoga do Zoom Lens dá "0 + Move's Power + Strength, minimum 1" ([[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]]), o que sugere somar a Strength também aqui; o texto da p.42 não o diz expressamente.

### Chance de Condição
- Move **de dano** com chance de infligir uma Condição: depois de resolver o dano, rola **1d8**; com **8** a Condição é infligida ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Se o dano deixou o alvo a 0 HP: ver [[Condições#Casos-limite e interpretações]] (Por resolver).
- Move **só de Condição**: Power **S** (acerta sempre) ou **+0** (Success = Condição infligida).
- O workbook tem variações por Move (p. ex. [[Moves Electric#Thunder]] "on a 6+", [[Moves Poison#Smog]] "Roll 1d4. On a 3 or a 4") — é a definição desse Move ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]). Efeitos das Condições: [[Condições]].

### Multi-hit
Rola Tactics normalmente e **também 1d4**; soma o 1d4 ao dano ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Ex.: [[Moves Normal#Double Slap]] "Roll 1d4, and add result to damage."

### Vários alvos
"If a Move would target multiple Pokémon, **follow the games' rules**" — alguns só atingem adversários, outros todos os Pokémon presentes ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Regra publicada: consulta o alcance do Move nos jogos. O workbook marca muitos com "This Move hits all Pokémon" ([[Moves Ground#Earthquake]]). Só um Pokémon pode fazer Clash contra um Move multi-alvo ([[Clashes]]).

### Alta taxa de crítico
Moves com taxa de crítico aumentada fazem crítico com **7 ou 8 num Plus Die**, e continua a ser preciso que **nenhum 1** saia em todo o pool ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Workbook: "This Move Crits on a 7 or 8 on a (+)." ([[Moves Normal#Slash]]).

## Valores especiais do workbook
O Handbook só define 0→+6, +0 e S. O workbook usa ainda (Move Dex.xlsx › Move Dex):

| Valor | Nº | Significado | Base |
|---|---|---|---|
| Power `X` | 12 | Dano/efeito fixado pelo texto do Move (dano fixo, KO, Power escolhido pelo Narrador, sem efeito) | só o texto de cada Move |
| Power `+X` | 8 | Power **variável**, definido no texto | só o texto de cada Move |
| Power `8` | 1 | Explosion — fora da escala | nenhuma |
| Power `S ` | 2 | Belly Drum, Wish — é `S` com espaço a mais | erro de digitação |
| Accuracy `X` | 4 | Não pode falhar | texto "This Move cannot miss" |

Nenhuma regra do Handbook explica `X`, `+X` ou `8` (pesquisa no texto de HB e PG v1.0/v1.1). Moves afectados:
- **Power X:** [[Moves Dragon#Dragon Rage]] (sempre e só 5 de dano), [[Moves Normal#Sonic Boom]] (sempre e só 4), [[Moves Ground#Fissure]], [[Moves Ice#Sheer Cold]], [[Moves Normal#Guillotine]], [[Moves Normal#Horn Drill]] (Acc (FFF); se acertar, o alvo desmaia), [[Moves Normal#Crush Grip]] (5/3/2 conforme o HP do alvo), [[Moves Normal#Frustration]] (Narrador decide 1–4; Shadow 4, selvagem 1), [[Moves Normal#Return]] (Narrador decide 1–5; Shadow e selvagem 1), [[Moves Normal#Population Bomb]] (+1d8 ao dano), [[Moves Normal#Spike Cannon]] (+1d4 ao dano), [[Moves Normal#Splash]] (sem efeito).
- **Power +X:** [[Moves Dark#Beat Up]], [[Moves Dark#Comeuppance]], [[Moves Dragon#Dragon Energy]], [[Moves Electric#Electro Ball]], [[Moves Fighting#Counter]], [[Moves Fighting#Final Gambit]], [[Moves Fighting#Reversal]], [[Moves Ground#Magnitude]] (cada um define o seu Power no texto).
- **Power 8:** [[Moves Normal#Explosion]] ("hits all Pokémon. The user faints after").

> [!warning] Por resolver — X, +X e 8
> (1) Population Bomb e Spike Cannon têm Power `X` mas o texto só diz para somar 1d8/1d4 ao dano — falta o Power base (outros multi-hit como [[Moves Grass#Bullet Seed]] têm Power 0). (2) Nos Moves de dano fixo (Dragon Rage, Sonic Boom) "always and only" sugere que não se somam Successes, Strength, STAB, Type Matchups nem ATK/DEF, mas o livro não o confirma. (3) Explosion com Power 8 excede o máximo +6 da escala ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); não há regra para Power acima de 6.

> [!danger] Discrepância — Power S com Accuracy
> O livro define S como "cannot miss" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]), mas o workbook dá Power S **com** Minus Dice/Failures e texto "If this Move connects" a 6 Moves: [[Moves Normal#Lovely Kiss]] (−−), [[Moves Normal#Sing]] (−−F), [[Moves Normal#Supersonic]] (−−F), [[Moves Normal#Swagger]] (−−), [[Moves Poison#Toxic]] (−), [[Moves Steel#Metal Sound]] (−−). Pela regra do livro estes seriam Moves de Condição com Power **+0** (Success = Condição) ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).

> [!danger] Discrepância — Return/Frustration de Shadow Pokémon
> HB: o Frustration de um Shadow Pokémon é tratado como Move Normal de **+4 Power** sem STAB; ao purificar é substituído por Return, **+4 Power** que já pode ter STAB ([[Pokémon Heroes Handbook v1.1.pdf#page=60|HB p.60]]). Workbook: Frustration tem Power `X` (Narrador decide 1–4; "Shadow Pokémon always have 4" — **concorda** com o HB) e Return tem Power `X` (Narrador decide **1–5** conforme a amizade; "Shadow Pokémon and Wild Pokémon always have 1") ([[Moves Normal#Frustration]], [[Moves Normal#Return]]). O conflito é no Return do Pokémon **acabado de purificar**: +4 fixo pelo HB vs escala 1–5 pelo workbook (e, pelo HB, um Shadow Pokémon nem chega a ter Return). Para Shadow/purificados prevalece o HB v1.1 (ver [[Fenómenos de Batalha]]).

> [!danger] Discrepância — "Move Dex at the end of this document"
> O HB diz que o Move Dex está "no fim deste documento" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]), mas no v1.1 ele é o workbook separado (as páginas finais do HB são mapas, [[Pokémon Heroes Handbook v1.1.pdf#page=99|HB p.99]]). Ver [[Fontes e Edição]].

## Frases recorrentes do workbook
Como ler as fórmulas que o Move Dex e o Ability Dex repetem (Move Dex.xlsx › Move Dex / Ability Dex):

| Frase | Leitura | Base |
|---|---|---|
| "If this Move connects" / "If it hits" / "On hit" / "hits" | o Move teve **≥1 Success** líquido (ou é um Move que não pode falhar) | "As long as you roll at least one Success, the Move connects" ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]); "as long as the Move hits" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]) |
| "Successes rolled" (curas: [[Moves Grass#Absorb]], [[Moves Fire#Bitter Blade]], [[Moves Fire#Fire Pledge]]; recuo: [[Moves Fire#Flare Blitz]], [[Moves Normal#Double-Edge]]) | ver caixa abaixo | — |
| "deals no damage" | Move sem dano; o Success = o efeito | [[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]] (Power +0 / S) |

> [!question] Interpretação — "Successes rolled": rolados, líquidos, com STAB?
> O HB usa a mesma expressão para o número de Successes **que entra no dano**: o Power "gets added to the number of Successes rolled during a Move to calculate the damage dealt" ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); esse número é o **líquido** (cada Failure anula 1 Success, [[Pokémon Heroes Handbook v1.1.pdf#page=14|HB p.14]]) e inclui o Success do **STAB**, que "starts with 1 Success already in the pool" ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]). O Downtime *Train* usa a mesma frase para o resultado líquido de um Check ("2 * the number of Successes rolled", [[Pokémon Heroes Handbook v1.1.pdf#page=83|HB p.83]]). Leitura: **"Successes rolled" = Successes líquidos do pool, STAB incluído, sem Power nem Strength** (nem Type Matchups, Critical ou ATK/DEF, que são ajustes ao dano, não Successes).

> [!warning] Por resolver — "Successes rolled"
> O workbook não define a expressão e o HB nunca diz expressamente se o Success colocado pelo STAB (ou pela Mega Evolution, [[Pokémon Heroes Handbook v1.1.pdf#page=58|HB p.58]]) conta para curas e recuo. Ex.: Turtwig usa Absorb (Grass, STAB) e rola d6 4 e d4 1 → leitura acima: 1 (d6) + 1 (STAB) − 1 (Failure) = **1** cura; à letra "rolled" poderia excluir o STAB (0) ou ignorar a Failure (2).

## Abilities
**Onde o livro as define:** na secção do Statblock — a **Ability** é "a passive your Pokémon always has" ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]; [[Pokémon Heroes Player's Guide v1.1.pdf#page=36|PG p.36]]). Não há outro capítulo de regras de Abilities.

- **Escolher:** a Ability encontra-se online; a maioria dos Pokémon tem 1–2 possibilidades, outros têm **Hidden Abilities** mais raras ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]). Quem constrói o Pokémon (normalmente o Narrador) escolhe entre as da espécie ([[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]).
- **Traduzir:** "Work with your Narrator to decide how to best translate an Ability into battle"; o **Ability Dex** mostra como os autores as definiram ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]). Workbook, folha *Ability Dex*: colunas **Name, Ability** (286 Abilities) — ver [[Ability Dex]].
- **Método do livro** (exemplo da Mightyena, [[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]): converte o efeito de jogo nas estatísticas que existem em Heroes — estágios de Attack → **ATK**; Speed → **(+)** nos Moves (ou, em alternativa, Initiative). Pode-se redefinir à vontade ("this system is meant to serve you!").
- **Limite de Initiative:** Abilities de Speed duradouras dão no máximo **+1 à Initiative** ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).
- **Ganhar Hidden Abilities:** com NPCs especiais, pode gastar-se EXP em vez de Poké para ganhar Hidden Abilities ([[Pokémon Heroes Handbook v1.1.pdf#page=45|HB p.45]]; ver [[Progressão do Pokémon]]).
- **Evolução:** actualiza a Ability se mudar ([[Pokémon Heroes Handbook v1.1.pdf#page=47|HB p.47]]).
- **Pokémon King:** selvagens rolam a Ability (1d20 para a Hidden, 1d6 entre as normais), capturar mantém-na → [[Regras da Casa#Ability dos Pokémon selvagens e capturados]] (D191).
- Na ficha: nome no campo **Ability** e o efeito traduzido na caixa por baixo.

> [!example] Exemplo (HB p.50) — Intimidate e Quick Feet
> **Intimidate** (jogos: baixa 1 estágio de Attack aos adversários ao entrar) → "todos os Pokémon presentes quando a Mightyena entra na batalha descem 1 estágio de ATK". **Quick Feet** (jogos: +50% Speed com uma Condição) → "se a Mightyena tiver uma Condição, adiciona (+) a todos os Moves"; alternativa sugerida: a sua Initiative conta como 2 acima do valor rolado enquanto tiver uma Condição ([[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]). As duas primeiras versões são as do [[Ability Dex#Intimidate]] e [[Ability Dex#Quick Feet]].

> [!question] Interpretação — +2 de Initiative vs limite +1
> A alternativa do Quick Feet (Initiative +2, [[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]) excede a recomendação de "no more than +1 to Initiative from any source" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). As duas são recomendações; o Narrador escolhe.

> [!question] Leituras do texto das Abilities
> O [[Ability Dex]] reproduz o workbook à letra. Frases que não se aplicam como estão escritas:
> - **"at 1/3 or less, rounded up, of its remaining HP"** — [[Ability Dex#Blaze]], [[Ability Dex#Overgrow]], [[Ability Dex#Torrent]], [[Ability Dex#Swarm]] (igual nas fichas dos starters, [[The Runaway Pokeball Starters.pdf#page=1|Starters pp.1–3]]). O HP **restante** é sempre igual a si próprio, logo à letra a condição nunca (ou sempre) se cumpre. Leitura: **⅓ do HP máximo, arredondado para cima** (como as outras Abilities do workbook que dizem "half or less of its maximum HP", p.ex. [[Ability Dex#Berserk]], [[Ability Dex#Anger Shell]]). Ex.: Turtwig com 6 HP → ativa a 2 HP ou menos. Não está escrito; a mesa confirma.
> - **"deal 0 damage" / "takes no damage"** ([[Ability Dex#Lightning Rod]], [[Ability Dex#Storm Drain]], [[Ability Dex#Motor Drive]], …) contra o mínimo de 1 de dano ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]) — ver [[#Resolver um Move de dano]].
> - **"heals for the number of Successes rolled"** ([[Ability Dex#Volt Absorb]], [[Ability Dex#Water Absorb]]) — ver [[#Frases recorrentes do workbook]].
> - **"when this Pokémon is hit"** ([[Ability Dex#Static]], [[Ability Dex#Rough Skin]], …) — "hit" = o Move atacante acertou ([[#Frases recorrentes do workbook]]); para Moves que não podem falhar ver [[#Moves que não podem falhar]].

^leituras-abilities

## Ligações
- [[Move Dex]] · [[Ability Dex]] — catálogo
- [[Statblock do Pokémon]] — HP, Strength, Speed, Type Matchups, ATK/DEF
- [[Construir um Pokémon]] — escolher Moves e Abilities para uma espécie
- [[Progressão do Pokémon]] — aprender Moves por Rank, re-ensinar
- [[Ronda de Batalha]] · [[Clashes]] · [[Condições]] · [[Captura]] · [[Fenómenos de Batalha]] (Z-Moves, Dynamax) · [[Concursos]] (Moves em Concursos)
- [[Mecânica Central]] — Plus/Minus Dice, Failures, Successes
