---
tags: [rule-system, pokemon-heroes]
aliases: [Building a Pokémon, Building a Pokémon – In-Depth, Building a Pokémon – Quick Review, Criar um Pokémon, Statar um Pokémon, Fakemon]
fontes: ["HB v1.1 pp.38-43, 46-54", "HB v1.0 pp.42-46", "PG v1.1 p.42", "HB v1.1 pp.9, 93, 97"]
---
# Construir um Pokémon

> Procedimento publicado para transformar uma espécie (dados dos jogos) numa ficha de Pokémon Heroes — versão detalhada (exemplo Mightyena) e *Quick Review* — mais o que o livro manda procurar fora, e como aplicar o mesmo procedimento a Pokémon originais (fakemon) de Pokémon King. Ver também: [[Statblock do Pokémon]] (o que cada campo significa), [[Moves — Como Funcionam]], [[Progressão do Pokémon]].

## Resumo rápido
- Quem constrói é normalmente o **Narrador**, de antemão; ao ser capturado, o Pokémon passa para o Treinador entregando-lhe a ficha ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]], [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).
- A fonte de dados é "any Pokémon resource website, be that Bulbapedia, Serebii, etc." ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]).
- **HP** = max(base HP, Def, Sp. Def) ÷ 10 (para baixo), mín. 3 · **Strength** por max(Atk, Sp. Atk) · **Speed** por base Speed · **Moves** limitados pela Trainer Rank ([[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]).
- O jogo é "loosely-narrative": **equilibrar o combate não é objectivo**; quer-se uma tradução "generally accurate" dos jogos ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]).
- Pokémon selvagens rolam como **Tactics 1 ou 2**; mais fortes podem ter pool maior ou d8 ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

## Building a Pokémon – Quick Review (HB p.54)
Lista oficial ([[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]):
1. **Escolhe o Pokémon.**
2. Vai à secção **"Base Stats"** da página online do Pokémon.
3. **HP:** o mais alto de HP, Defense e Special Defense, ÷ 10, arredondado para baixo. (Se der 2 ou menos → 3 HP, [[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]].)
4. **Strength:** o mais alto de Attack e Special Attack, comparado com a tabela.
5. **Speed:** o stat Speed comparado com a tabela.
6. Se começas com um Pokémon "mais avançado", escolhe os **Moves** conforme a tua **Trainer Rank**; consulta o Move Dex, ou cria efeitos de Moves segundo a tabela.

| Base ATK ou Sp. ATK | Strength | | Base Speed | Speed |
|---|---|---|---|---|
| 1–89 | +0 | | 1–79 | +0 |
| 90–119 | +1 | | 80–110 | (+) |
| 120–149 | +2 | | 111+ | (++) |
| 150+ | +3 | | | |

| In-Game Power | Heroes Power | In-Game Accuracy | Minus Dice | Trainer Rank | Max Level of a Move |
|---|---|---|---|---|---|
| 0–30 | +0 | 100 | 0 | Bronze | 20 |
| ⚠ 30–40 | +1 | 90–95 | 1 | Silver | 30 |
| 50–65 | +2 | 75–85 | 2 | Gold | 40 |
| 70–85 | +3 | 60–70 | 3 | Platinum | 50 |
| 90–100 | +4 | 50–55 | (--F) | Diamond | 75 |
| 110–120 | +5 | 40–45 | (-FF) | Emerald | 90 |
| 130+ | +6 | 30–35 | (FFF) | Master | 100 |

([[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]). ⚠ A linha "30–40 → +1" está transcrita tal como impressa, mas **contradiz** a p.41 (35–45) — ver a caixa abaixo. A *Quick Review* é **nova no v1.1** (não existe no HB v1.0 nem no PG).

> [!danger] Discrepância — banda do Power +1 (a mesa tem de decidir)
> O HB v1.1 **contradiz-se a si próprio** sobre a linha do Power +1:
> - **35–45 → +1** na tabela da secção *Pokémon Moves* ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); igual em [[Pokémon Heroes Player's Guide v1.1.pdf#page=39|PG p.39]], [[Pokémon Heroes Handbook v1.0.pdf#page=39|HB1.0 p.39]] e nas Quick Reference das folhas ([[Pokemon Heroes Pokemon Only.pdf#page=4|Pokemon Only p.4]], [[Pokemon Heroes Trainer's License.pdf#page=6|Trainer's License p.6]]).
> - **30–40 → +1** nas tabelas de *Learning New Moves* e *Quick Review* ([[Pokémon Heroes Handbook v1.1.pdf#page=46|HB p.46]], [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]); igual em [[Pokémon Heroes Player's Guide v1.1.pdf#page=44|PG p.44]] e [[Pokémon Heroes Handbook v1.0.pdf#page=49|HB1.0 p.49]]. Com esta versão, Power de jogo **30** cabe em +0 e em +1 ao mesmo tempo e **45** fica sem banda.
>
> **Não há valor por defeito**: nenhuma das duas tabelas se declara prevalecente, e as duas estão no mesmo livro v1.1. A mesa tem de fixar uma (ver [[Questões em Aberto]]). Afecta Moves de jogo com Power 30, 35, 40 e 45.


## Procedimento completo (Building a Pokémon – In-Depth, HB pp.49–53)
1. **Espécie, Type e imagem.** Escreve a espécie e o(s) tipo(s); "pictures are nice" ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]).
2. **Type Matchups.** Na coluna lateral: fraquezas **+1**, resistências **−1**, imunidades **X** (e +3/−3 para fraqueza/resistência dupla, [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]). Obtêm-se da página da espécie ou da tabela de tipos impressa na [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]. Detalhes e ordem dos ícones: [[Statblock do Pokémon#Type Matchups]].
3. **Ability.** Escolhe uma das Abilities da espécie (1–2 normais, Hidden mais raras) que sirva o papel do Pokémon e traduz o efeito para regras Heroes (estágios de Attack → ATK; Speed → (+)/Initiative) ou usa a versão do [[Ability Dex]] ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]], [[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]). Ver [[Moves — Como Funcionam#Abilities]]. **Pokémon King:** nos selvagens rola-se (1d20 para a Hidden, 1d6 entre as normais) → [[Regras da Casa#Ability dos Pokémon selvagens e capturados]] (D191).
4. **HP.** Calcula pela base (passo 3 da Quick Review). O Narrador pode **subir** o HP de um Pokémon que quer mais ameaçador usando os aumentos normais de HP (+1 cada, máximo 5 aumentos, teto 30) — e esses aumentos **contam** para o limite se o Pokémon for capturado ([[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]; regras de aumento em [[Progressão do Pokémon#Aumentar HP]]).
5. **Strength e Speed.** Pelas tabelas ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]). Para um "chefe" o Narrador pode considerar torná-lo **Totem Pokémon**, com bónus ([[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]; regras de Totem em [[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]], ver [[Preparar Combates]]). Ace de Gym Leader: +1 Strength e 4–5 aumentos de HP ([[Pokémon Heroes Handbook v1.1.pdf#page=93|HB p.93]]).
6. **Moves.** Até 4 ([[Pokémon Heroes Handbook v1.1.pdf#page=9|HB p.9]]). Escolhe da lista de Moves da espécie; para cada um usa a entrada do [[Move Dex]] ou converte o Power/Accuracy de jogo pela tabela; acrescenta o efeito secundário segundo os [[Moves — Como Funcionam#Efeitos comuns (HB p.42)|efeitos comuns]]; anota STAB (1 Success) nos Moves do próprio tipo ([[Pokémon Heroes Handbook v1.1.pdf#page=52|HB p.52]]). Se for Pokémon de Treinador "mais avançado", limita pelos níveis da Trainer Rank ([[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]).
7. **Held Item** (opcional) — ver [[Held Items]].
8. **Pool de combate.** Selvagem: Tactics 1 ou 2; mais forte: pool maior; lendário: até ou acima de 6, ou d8 em vez de d6 ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]). De Treinador NPC: o Tactics desse NPC ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]).
9. **Personalidade** (opcional): o PG sugere usar a secção de **Natures** para dar rapidamente personalidade a um Pokémon novo ([[Pokémon Heroes Player's Guide v1.1.pdf#page=42|PG p.42]]; lista de Natures em [[Features e Natures]]). O livro não dá efeito mecânico a Natures de Pokémon. Ver [[Pokémon Fora de Batalha]].

> [!info] Narrador decide
> Ajustes são explicitamente permitidos: "this system is meant to serve you!" — redefinir Abilities ([[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]) e Moves (mais chance de Burn, Howl a +2), desde que de forma consistente sempre que o Move for usado ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

### Moves de um Pokémon selvagem ou recém-capturado
O que está publicado:
- A ficha tem espaço para 4 Moves ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]); o Narrador constrói o Pokémon e, ao ser capturado, entrega a ficha ao Treinador ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]], [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).
- Um Pokémon capturado num Event Node "may even come with unique Moves to represent where they were caught" (ex.: o Budew com Sing, o Snorlax com Rage) ([[Pokémon Heroes Handbook v1.1.pdf#page=89|HB p.89]]).
- O limite por Trainer Rank (nível máximo do Move) aplica-se a **aprender** Moves com EXP ([[Pokémon Heroes Handbook v1.1.pdf#page=46|HB p.46]]) e a escolher os Moves de um Pokémon "mais avançado" com que **começas** ([[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]).

> [!warning] Por resolver — quantos Moves tem um Pokémon acabado de capturar
> O livro diz só que a ficha tem espaço para 4 Moves e que um Pokémon "mais avançado" escolhe Moves pela Trainer Rank ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]], [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]). Não diz quantos Moves (nem quais) tem um Pokémon selvagem ou recém-capturado; na prática é a ficha que o Narrador preparou ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

> [!warning] Por resolver — Move acima do limite de nível do captor
> Se o Narrador deu ao selvagem um Move de nível de jogo superior ao permitido pela Trainer Rank de quem o captura (ex.: Move de nível 35 capturado por um Bronze, limite 20), **não está escrito** se o Pokémon o mantém. O limite da [[Pokémon Heroes Handbook v1.1.pdf#page=46|HB p.46]] fala de Moves que o Pokémon "can learn", e a [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]] de Pokémon com que se "começa"; nenhum fala de captura. Os "unique Moves" de Event Node ([[Pokémon Heroes Handbook v1.1.pdf#page=89|HB p.89]]) mostram que um capturado pode trazer Moves que não escolheste, mas não dizem nada sobre o limite de Rank.

## O que o livro manda consultar fora (regra publicada)
| Dado externo | Para quê | Fonte da instrução |
|---|---|---|
| Base Stats (HP, Attack, Defense, Sp. Atk, Sp. Def, Speed) | HP, Strength, Speed | [[Pokémon Heroes Handbook v1.1.pdf#page=54\|HB p.54]], [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]] |
| Tipo(s), fraquezas, resistências, imunidades | Type Matchups | [[Pokémon Heroes Handbook v1.1.pdf#page=49\|HB p.49]] (tabela impressa na p.43) |
| Abilities possíveis (incl. Hidden) | Ability | [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]] |
| Moves por level-up e respectivos níveis | Moves permitidos por Rank | [[Pokémon Heroes Handbook v1.1.pdf#page=46\|HB p.46]] |
| Power e Accuracy de jogo de cada Move | Power/Acc Heroes | [[Pokémon Heroes Handbook v1.1.pdf#page=41\|HB p.41]], [[Pokémon Heroes Handbook v1.1.pdf#page=52\|HB p.52]] |
| Prioridade do Move | +1 ou Max | [[Pokémon Heroes Handbook v1.1.pdf#page=42\|HB p.42]] |
| Alvos do Move (multi-alvo) | "follow the games' rules" | [[Pokémon Heroes Handbook v1.1.pdf#page=42\|HB p.42]] |
| Experience Group | custo de evolução (opcional) | [[Pokémon Heroes Handbook v1.1.pdf#page=47\|HB p.47]] |
| Método de evolução | condição de evolução | [[Pokémon Heroes Handbook v1.1.pdf#page=48\|HB p.48]] |

## Exemplo completo — Mightyena (HB pp.49–53)
> [!example] Exemplo (HB pp.49–53) — Narrador prepara uma Mightyena "chefe"
> 1. **Type/Matchups:** Dark; fraquezas Fighting, Bug, Fairy (+1); resistência Dark (−1); imunidade Ghost (X) ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]], ficha [[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]).
> 2. **Ability:** Intimidate (combate de chefe) → todos os Pokémon presentes quando entra descem 1 estágio de ATK. Alternativa Quick Feet → com uma Condição, (+) a todos os Moves (ou Initiative +2) ([[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]–[[Pokémon Heroes Handbook v1.1.pdf#page=51|51]]).
> 3. **HP:** base HP 70, Def 70, Sp. Def 60 → 7 HP; o Narrador sobe para **10** (+3), por isso só pode subir mais 2 vezes, até 12, se for capturada ([[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]).
> 4. **Strength e Speed:** "With both Attack and Sp. Attack and Speed below 100" → ambos **+0**; possível Totem para mais Strength ([[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]).
> 5. **Moves:** Crunch — 80 de Power → **+3**, com 1 Success de STAB; Fire Fang — 65 → **+2**, Accuracy 95% → **(−)**, Burn com 1d8 = 8; Howl — **S**, só afecta o utilizador, para subir ATK logo no início ([[Pokémon Heroes Handbook v1.1.pdf#page=52|HB p.52]]).
> 6. Resultado: ficha com HP 10/10, Speed +0, Strength +0, Intimidate, Crunch/Howl/Fire Fang ([[Pokémon Heroes Handbook v1.1.pdf#page=52|HB p.52]]). Se for capturada, o Narrador entrega a ficha ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

> [!danger] Discrepância — Strength/Speed do exemplo
> O critério "below 100 → +0" vem das tabelas do HB v1.0 (Strength +0 até 99; Speed +0 até 99, [[Pokémon Heroes Handbook v1.0.pdf#page=37|HB1.0 p.37]]; exemplo igual em [[Pokémon Heroes Handbook v1.0.pdf#page=44|HB1.0 p.44]]). Com as tabelas v1.1, Strength +0 só vai até 89 e Speed +0 até 79. A Mightyena tem base Attack 90 nos jogos (dado que o próprio livro manda ir buscar à Bulbapedia), o que pelas tabelas v1.1 daria **Strength +1**. Usa as tabelas v1.1.

> [!danger] Discrepância — imunidade do exemplo
> Pela tabela de tipos da [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], Dark é imune a **Psychic** e resiste a **Ghost**; o exemplo marca X em Ghost. Ver [[Statblock do Pokémon#Type Matchups]].

> [!danger] Discrepância — referência ao Totem
> O exemplo manda ver "Battle Phenomena in the Pokémon Battles section" para o Totem ([[Pokémon Heroes Handbook v1.1.pdf#page=51|HB p.51]]), mas no v1.1 as regras de Totem estão na secção do Narrador ([[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]]).

> [!example] Exemplo (HB p.93) — Ace de Gym Leader
> Onix de Brock: base Defense 160 → 16 HP; +4 aumentos de Ace → 20 HP; +1 Strength; todos os Moves Rock ganham pelo menos um Plus Die pelo benefício de Ace. (O texto diz "another Plus Die, on top of the Plus Die for STAB", mas o STAB é 1 Success no pool, [[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]].) Ver [[Preparar Combates]].

## Usar para Pokémon originais (fakemon)
O livro não tem regras para Pokémon inventados. O que se segue **só reaplica o procedimento publicado** e assinala onde ele depende de dados de jogo que um fakemon não tem. Não é regra da casa.

| Passo publicado | Funciona com um fakemon? | O que falta |
|---|---|---|
| Type(s) e Type Matchups | **Sim**, se o fakemon usar os 18 tipos oficiais: aplica a tabela da [[Pokémon Heroes Handbook v1.1.pdf#page=43\|HB p.43]] (+1/+3/−1/−3/X). | Um tipo novo não está na tabela → Por resolver. |
| HP (max HP/Def/Sp. Def ÷ 10, mín. 3) | Só se o fakemon tiver base stats escritos ao estilo dos jogos. | Sem base stats → não há fórmula; o livro só dá o intervalo resultante (3–25, teto 30, [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]], [[Pokémon Heroes Handbook v1.1.pdf#page=44\|HB p.44]]). |
| Strength (max Atk/Sp. Atk → +0…+3) | Idem. | Sem base stats → Narrador decide dentro de +0…+3 (tabela [[Pokémon Heroes Handbook v1.1.pdf#page=39\|HB p.39]]). |
| Speed (base Speed → +0/(+)/(++)) | Idem. | Idem. |
| Ability | **Sim**: o livro manda sempre "work with your Narrator to translate"; pode usar uma Ability existente do [[Ability Dex]] ou traduzir uma nova pelo método da Mightyena ([[Pokémon Heroes Handbook v1.1.pdf#page=50\|HB p.50]]). | Que Abilities o fakemon pode ter → Narrador decide. |
| Moves (do Move Dex ou convertidos) | **Sim** para Moves existentes (usa a entrada do [[Move Dex]]). Moves novos: o livro autoriza "creating new ones" com a lista de efeitos comuns ([[Pokémon Heroes Handbook v1.1.pdf#page=41\|HB p.41]]) e "create effects for Moves on your own according to the chart" ([[Pokémon Heroes Handbook v1.1.pdf#page=54\|HB p.54]]). | A tabela converte Power/Accuracy **de jogo**; um Move novo sem esses valores tem de receber Power 0–6/S e Accuracy directamente → Narrador decide. |
| Limite de Moves por Trainer Rank (nível máximo) | Só se o fakemon tiver uma lista de Moves com **níveis de aprendizagem**. | Sem learnset com níveis → Por resolver (o limite por Rank usa o nível de jogo, [[Pokémon Heroes Handbook v1.1.pdf#page=46\|HB p.46]]). |
| Custo de evolução (Experience Group) | Só se lhe for atribuído um Experience Group. | A tabela é opcional ("If you like", [[Pokémon Heroes Handbook v1.1.pdf#page=47\|HB p.47]]) → Narrador decide. |
| Método de evolução | **Sim**: "Unique Triggers: Narrator Decision"; "Unique Conditions: translate… Create the Items as needed" ([[Pokémon Heroes Handbook v1.1.pdf#page=48\|HB p.48]]). | — |
| Pool de combate (selvagem 1–2, lendário maior/d8) | **Sim**, não depende de dados de jogo ([[Pokémon Heroes Handbook v1.1.pdf#page=53\|HB p.53]]). | — |
| Personalidade (Natures) | **Sim** ([[Pokémon Heroes Player's Guide v1.1.pdf#page=42\|PG p.42]]). | — |

> [!warning] Por resolver — fakemon sem base stats
> Para construir um fakemon "pelas regras" o caminho publicado exige base stats, learnset com níveis e, opcionalmente, Experience Group ao estilo dos jogos. Se Pokémon King não os definir, HP/Strength/Speed, o limite de Moves por Rank e o custo de evolução ficam sem procedimento publicado (o Narrador decide dentro das escalas: HP 3–25 com teto 30, Strength +0…+3, Speed +0/(+)/(++), Power 0–6/S).

## Ligações
- [[Statblock do Pokémon]] · [[Moves — Como Funcionam]] · [[Progressão do Pokémon]] · [[Pokémon Fora de Batalha]]
- [[Move Dex]] · [[Ability Dex]] · [[Held Items]] · [[Itens de Evolução]]
- [[Preparar Combates]] (Gym Leaders, Aces, Totem, Horde) · [[Fenómenos de Batalha]] · [[Captura]] · [[Ronda de Batalha]]
- [[Ranks e EXP]] (Trainer Rank) · [[Features e Natures]]
