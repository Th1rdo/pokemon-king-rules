---
tags: [rule-system, pokemon-heroes]
aliases: [Pokémon Statblock, Statblock, Ficha do Pokémon, HP, Strength, Speed, Type Matchups, Stat Changes, ATK, DEF, Partner sheet]
fontes: ["HB v1.1 pp.9, 38-43, 53", "PG v1.1 pp.36-41", "HB v1.0 pp.36-41", "Pokemon Only.pdf pp.1-4", "Partner Pokemon.pdf", "HB v1.1 p.25 (Soul-Bond)"]
---
# Statblock do Pokémon

> O que está na ficha de um Pokémon e como cada número é usado em jogo: **HP**, **Strength**, **Speed**, **Type Matchups**, **Stat Changes** (ATK/DEF), e como o **Tactics** do Treinador entra nos Moves. Para calcular estes valores a partir de uma espécie ver [[Construir um Pokémon]]; para os Moves ver [[Moves — Como Funcionam]]. Ver também: [[Ronda de Batalha]], [[Mecânica Central]], [[Progressão do Pokémon]].

## Resumo rápido
- **HP** = o mais alto entre base HP, base Defense e base Sp. Def (jogos) ÷ 10, arredondado para baixo; mínimo 3; teto 30 ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]], [[Pokémon Heroes Handbook v1.1.pdf#page=44|HB p.44]]).
- **Strength** (modificador global de dano) vem do mais alto entre base Attack e base Sp. Attack: +0 / +1 / +2 / +3 ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]).
- **Speed** não mexe na ordem de turno: dá **Plus Dice (+)** a todos os Moves: +0 / (+) / (++) ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]).
- O Pokémon não tem dados próprios: rola o **Tactics** do Treinador; Pokémon selvagens usam Tactics 1 ou 2 ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]).
- **Type Matchups** (defensivos): +1 fraco, −1 resistente, +3 duplamente fraco, −3 duplamente resistente, X imune ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]).
- **ATK** e **DEF** variam de −2 a +2; cada passo = ±1 de dano ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).

## A ficha campo a campo

A ficha-modelo está na [[Pokémon Heroes Handbook v1.1.pdf#page=40|HB p.40]] (igual em [[Pokémon Heroes Player's Guide v1.1.pdf#page=38|PG p.38]] e [[Pokémon Heroes Handbook v1.0.pdf#page=38|HB1.0 p.38]]). As folhas imprimíveis são [[Pokemon Heroes Pokemon Only.pdf|Pokemon Only]] (pp.1–3: duas fichas por página = 6 Pokémon; p.4: *Quick Reference Guide*) e [[Pokemon Heroes Partner Pokemon.pdf|Partner Pokemon]] (uma ficha).

| Campo | O que se escreve | Regra que o preenche |
|---|---|---|
| **Trainer Name** | Nome do Treinador (a tua personagem) | [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]] |
| **Pokémon Species** | Espécie (p. ex. "Mightyena") | [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]] |
| **Pokémon Nickname** | Alcunha — opcional | [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]] |
| Caixa de imagem (sem rótulo) | Imagem do Pokémon ("pictures are nice") | [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]], [[Pokémon Heroes Handbook v1.1.pdf#page=49\|HB p.49]] |
| **Type** | Tipo(s) do Pokémon | [[Pokémon Heroes Handbook v1.1.pdf#page=38\|HB p.38]] |
| **Ability** (nome + caixa de texto) | Nome da Ability e a sua tradução para regras Heroes | ver [[Moves — Como Funcionam#Abilities]] |
| **Held Item** (nome + caixa) | Item segurado | ver [[Held Items]] |
| **ATK** ↑□□ ↓□□ / **DEF** ↑□□ ↓□□ | Marcar subidas (seta vermelha) e descidas (seta azul) de estágio: 2 caixas cada = limite ±2 | [[#Stat Changes (ATK e DEF)]] |
| **HP** `__ / __` | HP actual / HP máximo | [[#HP]] |
| **Speed:** | +0, (+) ou (++) | [[#Speed]] |
| **Strength:** | +0 a +3 (mais bónus) | [[#Strength]] |
| **Moves** — 4 caixas: nome, caixa de efeito, **Type:**, **Power:**, **Acc:** | Um Move por caixa, copiado do [[Move Dex]] ou criado com a tabela | [[Moves — Como Funcionam]] |
| **Type Matchups** (coluna de 18 ícones) | +1 / −1 / +3 / −3 / X ao lado de cada tipo | [[#Type Matchups]] |

**Ordem dos ícones da coluna Type Matchups** (os ícones não têm legenda; ordem lida pelas cores/símbolos e confirmada pelas fichas preenchidas da Mightyena, [[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]], e dos iniciais do tutorial, [[The Runaway Pokeball Starters.pdf#page=1|Starters p.1]]): Normal, Fire, Water, Grass, Electric, Ice, **Rock, Ground, Flying, Bug, Fighting, Psychic, Poison**, Ghost, Dragon, Dark, Steel, Fairy.

> [!warning] Cuidado ao preencher
> A ordem da coluna da ficha **não** é a ordem da tabela de tipos da [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]] (que segue Normal, Fire, Water, Grass, Electric, Ice, Fighting, Poison, Ground, Flying, Psychic, Bug, Rock…). Lê sempre o ícone, não a posição.

### Variante: ficha Partner
A ficha [[Pokemon Heroes Partner Pokemon.pdf|Partner Pokemon]] tem os mesmos campos mas **6 caixas de Move**, uma caixa grande sem rótulo em baixo à esquerda (no lugar da imagem), e setas ATK/DEF sem caixas. Usa-se em vez da ficha normal pela classe **Soul-Bond**: o Partner recebe +2 HP que não contam para os 5 aumentos normais e pode aprender até 5 Moves (Bronze) e mais tarde até 6 ([[Pokémon Heroes Handbook v1.1.pdf#page=25|HB p.25]]; ver [[Classes de Treinador]]).

> [!danger] Discrepância — campo EXP
> O texto diz que "do lado direito da ficha estão os Type Matchups e **EXP**" ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Player's Guide v1.1.pdf#page=41|PG p.41]], [[Pokémon Heroes Handbook v1.0.pdf#page=41|HB1.0 p.41]]), mas nenhuma ficha de Pokémon (HB p.40, Pokemon Only, Partner) tem campo de EXP. O EXP é um único total do Treinador, gasto também nos Pokémon ([[Pokémon Heroes Handbook v1.1.pdf#page=44|HB p.44]]) — regista-o na licença do Treinador (ver [[Ranks e EXP]], [[Fichas e Trackers]]).

## HP
- **O que é:** quanto dano o Pokémon aguenta antes de desmaiar (**faint**); escala indicada de 3 a 25 ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]).
- **Cálculo:** pega no **mais alto** entre base HP, base Defense e base Special Defense dos jogos, divide por 10 e arredonda para baixo. Se der **2 ou menos, fica 3 HP** ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]). O glossário diz o mesmo como "corta o algarismo das unidades": base Defense 68 → 6; base HP 123 → 12 ([[Pokémon Heroes Handbook v1.1.pdf#page=9|HB p.9]]).
- **Porquê Defense/Sp. Def:** para Pokémon "tanques" com HP baixo — Toxapex (base HP 50, base Defense 152) fica com 15 HP e não 5 ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]).
- **Aumentar:** com EXP, +1 HP por compra, até 5 compras, teto 30 HP salvo regras especiais (p. ex. G-Max) — detalhe em [[Progressão do Pokémon#Aumentar HP]].
- **Bónus fora do EXP:** Ace Pokémon de Gym Leader têm 4–5 aumentos de HP sobre a base ([[Pokémon Heroes Handbook v1.1.pdf#page=93|HB p.93]]); features de classe de Ace dão +2 HP que podem passar do limite de +5 mas não de 30 HP ([[Pokémon Heroes Handbook v1.1.pdf#page=24|HB p.24]], [[Pokémon Heroes Handbook v1.1.pdf#page=33|HB p.33]]); Dynamax pode passar de 30 ([[Pokémon Heroes Handbook v1.1.pdf#page=59|HB p.59]], ver [[Fenómenos de Batalha]]).
- Na ficha escreve-se `actual / máximo`. Desmaio, cura e efeitos a 0 HP: [[Ronda de Batalha]], [[Medicamentos]].

## Strength
Modificador **global** de dano, somado a todos os Moves de dano: representa a capacidade ofensiva inerente ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]). Usa o **mais alto** entre base Attack e base Sp. Attack:

| Base ATK ou Sp. ATK | Heroes Strength |
|---|---|
| 1–89 | +0 |
| 90–119 | +1 |
| 120–149 | +2 |
| 150+ | +3 |

([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]], repetida em [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]; [[Pokémon Heroes Player's Guide v1.1.pdf#page=37|PG p.37]])

- Certos Pokémon têm Strength aumentado: Ace de Gym Leader +1 ([[Pokémon Heroes Handbook v1.1.pdf#page=93|HB p.93]]), Ace Pokémon de features de classe +1 ([[Pokémon Heroes Handbook v1.1.pdf#page=24|HB p.24]]), Shadow Pokémon +1 ([[Pokémon Heroes Handbook v1.1.pdf#page=60|HB p.60]]) e outros [[Fenómenos de Batalha]] ([[Pokémon Heroes Handbook v1.1.pdf#page=58|HB p.58]]). A evolução pode aumentar Strength ([[Pokémon Heroes Handbook v1.1.pdf#page=47|HB p.47]]).
- **Não** se soma Strength em Concursos ([[Pokémon Heroes Handbook v1.1.pdf#page=70|HB p.70]]; ver [[Concursos]]).

> [!danger] Discrepância — tabelas de Strength e Speed (v1.0 → v1.1)
> HB v1.0 usava limiares mais altos: Strength 1–99 = +0, 100–149 = +1, 150–179 = +2, 180+ = +3; Speed 1–99 = +0, 100–139 = (+), 140+ = (++) ([[Pokémon Heroes Handbook v1.0.pdf#page=37|HB1.0 p.37]]). O HB v1.1 (autoritativo) usa as tabelas acima e abaixo; o PG (v1.0 e v1.1) já tinha os valores novos ([[Pokémon Heroes Player's Guide v1.1.pdf#page=37|PG p.37]]). O exemplo da Mightyena ainda reflecte a regra antiga — ver [[Construir um Pokémon#Exemplo completo — Mightyena (HB pp.49–53)]].

## Speed
Em Heroes a ordem de turno vem da **Initiative** e não muda ronda a ronda; em vez disso a Speed base dá **Plus Dice (+)** aos Moves ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]):

| Base Speed | Heroes Speed |
|---|---|
| 1–79 | +0 |
| 80–110 | (+) |
| 111+ | (++) |

- Estes (+) entram no pool de cada Move ("(+) for Speed", [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]), sujeitos ao máximo de 4 Plus Dice e 4 Minus Dice por rolagem ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]; ver [[Mecânica Central]]).
- A Tag *Heavy Gravity* anula os (+) de Speed ([[Pokémon Heroes Handbook v1.1.pdf#page=85|HB p.85]]; ver [[Tags]]).
- Efeitos que mudam a Speed durante a batalha: ver [[Moves — Como Funcionam#Efeitos de Speed]].

## Tactics: quem rola os Moves
- O Pokémon **não** tem pool próprio: o Treinador rola o seu atributo **Tactics** + Plus/Minus Dice aplicáveis, salvo se o Move for de acerto garantido. Com pelo menos 1 **Success** o Move acerta e causa dano = Successes + Power do Move + Strength, mínimo 1 HP ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]). Procedimento completo em [[Moves — Como Funcionam#Resolver um Move de dano]] e [[Ronda de Batalha]].
- **NPC Trainers** também usam o seu Tactics. **Pokémon selvagens** são tratados como Tactics 1 ou 2, "except for rare situations" ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]), porque o Tactics Pool representa o laço Treinador–Pokémon ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]). A secção do Narrador diz antes "1 to 3d6" para selvagens normais ([[Pokémon Heroes Handbook v1.1.pdf#page=92|HB p.92]]) — ver [[Preparar Combates#Oponentes: números de referência]].
- Pokémon mais fortes podem usar pools maiores; é "completamente razoável" que lendários usem um pool até ou acima do máximo de jogador (6), ou d8 em vez de d6 ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

> [!info] Narrador decide
> O tamanho do pool de um Pokémon selvagem (1 ou 2, ou maior/ d8 para Pokémon fortes e lendários) é escolha do Narrador ([[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]).

## Type Matchups
Os Type Matchups descrevem o Pokémon **na defesa** contra um Move de cada tipo ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]):

| Marca na ficha | Significado | Efeito |
|---|---|---|
| **+1** | Fraco a esse tipo (**Super-Effective**) | +1 de dano ("Power +1 contra o teu Pokémon") |
| **+3** | Duplamente fraco | +3 de dano |
| **−1** | Resistente | −1 de dano |
| **−3** | Duplamente resistente | −3 de dano |
| **X** | Imune | ver Por resolver abaixo |
| (vazio) | Neutro | — |

([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]; X: [[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]; resumo do ciclo de batalha: [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]])

- **Como obter:** os tipos fracos/resistentes/imunes vêm da tabela de tipos dos jogos, impressa na [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]] (atacante na linha, defensor na coluna; 2 = super-eficaz, ½ = pouco eficaz, 0 = sem efeito; **transcrita em [[#Tabela de tipos (HB p.43)]]**), ou da página da espécie num site de referência ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]). Para dois tipos: fraco nos dois = +3; resistente nos dois = −3 (exemplo do livro: Swadloon, Grass/Bug, contra Flying = +3, [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]).
- **Mínimo:** dano de um Move que acerta nunca desce a 0 ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]); mínimo 1 HP ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]).
- Em *Inverse Battle* as relações invertem-se: ver [[Estilos de Batalha]].

> [!question] Interpretação — "+1 Power" vs "+1 dano"
> A p.43 diz que fraqueza dá "+1 ao Power do Move" e resistência "−1 to hitting your Pokémon"; a p.56 diz "deals 1 less Damage"/"treated as 1 more Damage" (e chama "Weak" ao Move resistido); o ciclo da p.63 lista "Add 1 Damage if target is Weak… Subtract 1 Damage if target is Resistance". Como Power se soma directamente ao dano, o resultado é igual: **ajuste de ±1/±3 no dano final, não no pool de dados**. A leitura "−1 to hitting" como Minus Die não é suportada pela p.63 ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).

> [!warning] Por resolver — Imunidade (X)
> O livro manda marcar a imunidade com **X** ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]) e a tabela de tipos mostra 0 ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]), mas **nenhum texto diz o efeito mecânico** de X (anula o Move? anula só o dano? e os efeitos secundários?). A regra de dano mínimo 1 não fala de imunidade. Indícios: a Tag *Heavy Gravity* diz "No Pokémon can be immune to Ground-type Moves" ([[Pokémon Heroes Handbook v1.1.pdf#page=85|HB p.85]]) e a Ability Levitate "protege" de Moves Ground ([[Ability Dex#Levitate]]), o que sugere que imunidade = o Move não afecta — mas não está escrito.

> [!danger] Discrepância — exemplo da Mightyena vs tabela de tipos
> No exemplo, a Mightyena (Dark) recebe −1 contra Dark e **X contra Ghost** ([[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]], ficha [[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]). A própria tabela da [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]] dá Ghost→Dark = ½ (resistência) e **Psychic→Dark = 0** (imunidade). Segue a tabela: o exemplo está errado nesse ponto.

### Tabela de tipos (HB p.43)
Transcrição da tabela gráfica impressa na [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]] (verificada célula a célula contra a imagem). **Linha = tipo do Move (Attacker); coluna = tipo do Pokémon que recebe (Defender).** O livro usa os símbolos dos jogos: **2** (verde), **½** (vermelho), **0** (preto); célula vazia = neutro.

| Símbolo na tabela | O que se escreve na ficha do defensor | Efeito no dano |
|---|---|---|
| **2** | **+1** (Weak) | +1 ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]) |
| **½** | **−1** (Resistance) | −1 ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]) |
| **0** | **X** (imunidade, [[Pokémon Heroes Handbook v1.1.pdf#page=49|HB p.49]]) | não definido — ver *Por resolver — Imunidade (X)* acima |
| (vazio) | nada | 0 |

Abreviaturas das colunas: Nor Normal · Fir Fire · Wat Water · Gra Grass · Ele Electric · Ice Ice · Fig Fighting · Poi Poison · Gro Ground · Fly Flying · Psy Psychic · Bug Bug · Roc Rock · Gho Ghost · Dra Dragon · Dar Dark · Ste Steel · Fai Fairy.

| Atacante ↓ / Defensor → | Nor | Fir | Wat | Gra | Ele | Ice | Fig | Poi | Gro | Fly | Psy | Bug | Roc | Gho | Dra | Dar | Ste | Fai |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Normal** |  |  |  |  |  |  |  |  |  |  |  |  | ½ | **0** |  |  | ½ |  |
| **Fire** |  | ½ | ½ | **2** |  | **2** |  |  |  |  |  | **2** | ½ |  | ½ |  | **2** |  |
| **Water** |  | **2** | ½ | ½ |  |  |  |  | **2** |  |  |  | **2** |  | ½ |  |  |  |
| **Grass** |  | ½ | **2** | ½ |  |  |  | ½ | **2** | ½ |  | ½ | **2** |  | ½ |  | ½ |  |
| **Electric** |  |  | **2** | ½ | ½ |  |  |  | **0** | **2** |  |  |  |  | ½ |  |  |  |
| **Ice** |  | ½ | ½ | **2** |  | ½ |  |  | **2** | **2** |  |  |  |  | **2** |  | ½ |  |
| **Fighting** | **2** |  |  |  |  | **2** |  | ½ |  | ½ | ½ | ½ | **2** | **0** |  | **2** | **2** | ½ |
| **Poison** |  |  |  | **2** |  |  |  | ½ | ½ |  |  |  | ½ | ½ |  |  | **0** | **2** |
| **Ground** |  | **2** |  | ½ | **2** |  |  | **2** |  | **0** |  | ½ | **2** |  |  |  | **2** |  |
| **Flying** |  |  |  | **2** | ½ |  | **2** |  |  |  |  | **2** | ½ |  |  |  | ½ |  |
| **Psychic** |  |  |  |  |  |  | **2** | **2** |  |  | ½ |  |  |  |  | **0** | ½ |  |
| **Bug** |  | ½ |  | **2** |  |  | ½ | ½ |  | ½ | **2** |  |  | ½ |  | **2** | ½ | ½ |
| **Rock** |  | **2** |  |  |  | **2** | ½ |  | ½ | **2** |  | **2** |  |  |  |  | ½ |  |
| **Ghost** | **0** |  |  |  |  |  |  |  |  |  | **2** |  |  | **2** |  | ½ |  |  |
| **Dragon** |  |  |  |  |  |  |  |  |  |  |  |  |  |  | **2** |  | ½ | **0** |
| **Dark** |  |  |  |  |  |  | ½ |  |  |  | **2** |  |  | **2** |  | ½ |  | ½ |
| **Steel** |  | ½ | ½ |  | ½ | **2** |  |  |  |  |  |  | **2** |  |  |  | ½ | **2** |
| **Fairy** |  | ½ |  |  |  |  | **2** | ½ |  |  |  |  |  |  | **2** | **2** | ½ |  |

([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]])

**Como ler para um defensor:** percorre a **coluna** do tipo do defensor de cima a baixo; cada **2** é uma fraqueza (+1 na ficha), cada **½** uma resistência (−1), cada **0** uma imunidade (X). Ex.: coluna *Gra* (Grass) → fraco a Fire, Ice, Poison, Flying, Bug; resiste a Water, Grass, Electric, Ground.

**Dois tipos** (regra publicada, [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]; repetida em [[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]):
- fraco aos dois tipos ("double Weak") → **+3** de dano (não +2). Exemplo do livro: Swadloon (Grass/Bug) contra Flying.
- resistente aos dois ("double Resistance") → **−3**.
- fraco a um e sem relação no outro → **+1**; resistente a um e neutro no outro → **−1** (é o que a coluna de um dos tipos dá sozinha).

> [!warning] Por resolver — combinações mistas em Pokémon de dois tipos
> O livro só dá os casos "double Weak" (+3) e "double Resistance" (−3) ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]). **Não diz** o que acontece quando um tipo é fraco e o outro resistente (ex.: Fire contra um Water/Bug, ou Ice contra um Water/Flying), nem quando um dos tipos é imune (0) e o outro fraco/resistente. A ficha tem **uma só marca por tipo** ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]), por isso a mesa tem de decidir o que escrever.

> [!question] Interpretação — combinações mistas
> Leituras possíveis: (a) fraco + resistente **anulam-se** → célula vazia (neutro); (b) escreve-se a soma das marcas (+1 −1 = 0, igual a (a)); (c) imune + qualquer outro → **X** (a imunidade prevalece), se a mesa adoptar "X = o Move não afecta". Nenhuma está escrita; (a)/(b) é a única que não cria valores novos na escala ±1/±3.

## Stat Changes (ATK e DEF)
([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]])
- Não há distinção Attack/Sp. Attack — ambos são **ATK**; Defense/Sp. Defense são **DEF**.
- ATK e DEF podem subir até **+2** ou descer até **−2**; marcam-se nas caixas ATK/DEF da ficha.
- Cada +1 ATK = o Pokémon causa +1 de dano; cada −1 ATK = −1 de dano.
- Cada +1 DEF = o Pokémon sofre −1 de dano; cada −1 DEF = sofre +1 de dano.
- Uma instância de dano **nunca** fica a 0 enquanto o Move acertar.
- Fontes típicas: Moves como Growl/Howl/Swords Dance ([[Moves Normal#Growl]], [[Moves Normal#Howl]], [[Moves Normal#Swords Dance]]) e Abilities como Intimidate ([[Ability Dex#Intimidate]]).

> [!warning] Por resolver — duração das Stat Changes
> O livro não diz se os estágios de ATK/DEF se perdem ao fazer **Switch Out** ou no fim da batalha (só as Condições "vermelhas" têm regra de persistência explícita, [[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]).

## Exemplos
> [!example] Exemplo (HB p.38) — Toxapex
> Base HP 50, base Defense 152 → usa 152 → 15 HP (em vez de 5).

> [!example] Exemplo (HB p.9) — glossário
> Base Defense 68 → 6 HP; base HP 123 → 12 HP.

> [!example] Exemplo (HB p.43) — Swadloon
> Swadloon é Grass/Bug; um Move Flying é super-eficaz contra os dois tipos → +3 de dano (na coluna da ficha: +3 no ícone Flying).

> [!example] Exemplo (Starters p.1, tutorial *The Runaway Pokeball*) — fichas preenchidas
> Turtwig: HP 6/6, Speed 0, Strength 0, Ability Overgrow; Matchups +1 Fire, Ice, Poison, Flying, Bug; −1 Water, Grass, Electric, Ground. Torchic: HP 5/5, Speed 0, Strength 0, Ability Blaze. Ver [[Aventura Tutorial]].

A ficha completa da Mightyena (Type, Ability, HP 10/10, Speed +0, Strength +0, três Moves) está em [[Construir um Pokémon#Exemplo completo — Mightyena (HB pp.49–53)]].

## Ligações
- [[Construir um Pokémon]] — calcular tudo isto para uma espécie
- [[Moves — Como Funcionam]] — Power, Accuracy, efeitos, Abilities
- [[Progressão do Pokémon]] — aumentar HP, novos Moves, evoluir
- [[Ronda de Batalha]] · [[Clashes]] · [[Condições]] · [[Captura]] · [[Fenómenos de Batalha]]
- [[Mecânica Central]] — Plus/Minus Dice, Successes, Failures
- [[Fichas e Trackers]] — todas as fichas
