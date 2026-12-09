---
tags: [rule-system, pokemon-heroes]
aliases: [Battle Round, Battle Loop, Pokémon Battles, Initiative, Top of the Round, Ronda de Batalha, Iniciativa, Combate, Batalha Pokémon, Loop de Batalha]
fontes: ["HB v1.1 pp.55-56", "HB v1.1 p.63", "HB v1.1 pp.37-43", "HB v1.1 pp.96-97", "PG v1.1 pp.47-49", "Trainer's License p.2", "HB v1.0 pp.52-53, 60"]
---
# Ronda de Batalha

> Como corre uma **Pokémon Battle** do início ao fim: quem age, **Initiative** (iniciativa), a fase **Top of the Round**, o que se faz no teu turno, desmaios, fim da batalha e diferenças entre batalha contra selvagens e contra treinadores. Usa esta nota para conduzir qualquer combate e decidir quem faz o quê e quando.
> Ver também: [[Moves — Como Funcionam]] (dano, Power, Accuracy, prioridade) · [[Statblock do Pokémon]] (HP, Strength, Speed) · [[Clashes]] · [[Condições]] · [[Captura]] · [[Fenómenos de Batalha]] · [[Estilos de Batalha]] · [[Espectadores]] · [[Mecânica Central]]

## Resumo rápido
- No início, cada Treinador participante rola **1d6 de Initiative** (não é Nimble); o Narrador rola 1d6 pelos Pokémon de treinadores NPC e pelos selvagens. A ordem fica fixa para a batalha toda. PCs ganham empates a NPCs; entre PCs desempata Nimble → Tactics → vantagem de tipo → "vibes" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]).
- Cada ronda começa com o **Top of the Round**: quem quiser **Use an Item**, **Attempt a Catch**, **Switch Out** ou **Run Away** fá-lo aqui **em vez** do seu turno normal; também aqui se libertam Pokémon novos após desmaio (sem perder o turno), se resolvem as condições de início de ronda, se ativa Mega/Dynamax/Tera e se usam Moves com prioridade ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).
- Depois, por ordem de Initiative (da mais alta para a mais baixa), cada Treinador que não usou o Top of the Round manda o seu Pokémon usar **um Move**: pool = **Tactics** (d6) + (+) da **Speed** e Tags favoráveis + (−)/(F) da Accuracy, Burn e Tags desfavoráveis (máx. 4 de cada); STAB = 1 Sucesso já no pool. Com ≥1 Sucesso: dano = Sucessos + Power + Strength (mín. 1) ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).
- Fim do turno/ronda: dano de Poison (1), Badly Poisoned (1d4) e Burn (1); testes de d4 para Sleep/Wet ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]) — momento exato: ver §5.
- A batalha acaba quando todos os oponentes de um lado foram derrotados, capturados ou fugiram; contra um Treinador, o Narrador dá Poké = 100 × d4/d6/d8/d10 ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).

---

## 1. Quem participa e quem age
- **Treinadores (PCs e NPCs)** são quem tem lugar na Initiative. "On a Trainer's turn, their Pokémon can perform a **Move**" — o Pokémon age no turno do seu Treinador ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]).
- O dado que se rola para os Moves é o **Tactics** do Treinador (o 5.º Atributo, sem Skills, "used for rolling for your Pokémon's Moves") ([[Pokémon Heroes Handbook v1.1.pdf#page=12|HB p.12]]). Ver [[Atributos e Perícias]].
- **Treinadores NPC** também usam o seu Tactics; **Pokémon selvagens** contam como Tactics 1 ou 2, salvo situações raras ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]]) — ver §9 (há uma discrepância).
- Cada Treinador tem normalmente **um Active Pokémon** em campo (batalhas "1-on-1"; em Pokémon Heroes as batalhas de grupo são a norma "as each Trainer controls a Pokémon in the fight") ([[Pokémon Heroes Handbook v1.1.pdf#page=61|HB p.61]]). Para 2–3 Pokémon por Treinador ver [[Estilos de Batalha]].
- Jogadores sem Pokémon em campo (ou cujos Pokémon desmaiaram todos) são **Spectators** — ver [[Espectadores]].

> [!question] Interpretação — quem rola Initiative
> O texto diz que "all participating Trainers roll Initiative" e que "the Narrator also rolls 1d6 for any Trainer Pokémon or Wild Pokémon present" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]); o Battle Loop diz "all participating Trainers and Pokémon roll 1d6" ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]). Leitura: **um PC = um lugar na Initiative** (o seu Pokémon age no turno dele); o Narrador rola um d6 **por cada lado NPC** (treinador NPC com o seu Pokémon, ou cada Pokémon selvagem). Apoios: em Double/Triple "all Pokémon belonging to a Trainer act on the same Trainer's Initiative" ([[Pokémon Heroes Handbook v1.1.pdf#page=61|HB p.61]]); na aventura tutorial os três Murkrow selvagens "will all act on the same roll" ([[The Runaway Pokeball.docx|Runaway Pokeball, Combat 1]]) e as Hordes rolam uma só Initiative ([[Pokémon Heroes Handbook v1.1.pdf#page=96|HB p.96]]).

## 2. Início da batalha — Initiative
**Procedimento** ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]):
1. Os Treinadores libertam o primeiro Pokémon **em simultâneo** (loop 1.a).
2. Cada Treinador participante rola **1d6** — "simply just 1d6 for each involved individual – **not Nimble**". O Narrador rola 1d6 pelos Pokémon de treinadores NPC e pelos selvagens.
3. **Empates**: PCs ganham a NPCs. Entre PCs: maior **Nimble**, depois maior **Tactics**, depois "type advantages", depois "vibes".
4. O Narrador anuncia as **Tags** presentes (ver [[Tags]]) e estabelece a ordem.
5. A ordem mantém-se: o loop volta sempre ao Top of the Round, não à rolagem (loop passo 4) — **não se rola Initiative de novo a cada ronda**.

**O que mexe na Initiative**
| Fonte | Efeito | Fonte |
|---|---|---|
| Nature **Hasty** | Usa 1d8 em vez de 1d6 para Initiative | [[Pokémon Heroes Handbook v1.1.pdf#page=20|HB p.20]] ([[Features e Natures]]) |
| Condição **Frostbitten** | Desce para o último turno da Initiative e não beneficia de aumentos de Speed ou Initiative | [[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]] ([[Condições]]) |
| Moves que mudam Speed (ex. String Shot, Flame Charge) | Por defeito, estes efeitos "should be removed"; **se** o grupo os quiser usar, recomenda-se limitá-los à próxima ronda (alvo joga em último / utilizador joga em primeiro) | [[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]] ([[Moves — Como Funcionam]]) |
| Abilities duradouras (ex. Speed Boost) | Pequenos bónus à Initiative; recomendado **no máximo +1 de qualquer fonte** | [[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]] |
| Tag **Webbed** | Pokémon que tocam o chão: −1 à Initiative | [[Pokémon Heroes Handbook v1.1.pdf#page=85|HB p.85]] |
| Tag **Tricky** | A Initiative corre em ordem inversa | [[Pokémon Heroes Handbook v1.1.pdf#page=85|HB p.85]] |
| Held Item **Full Incense** | Joga sempre em último | [[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]] ([[Held Items]]) |
| Held Item **Zoom Lens** | Joga sempre em último e não sai desse lugar (o Move liga sempre: 0 + Power + Strength, mín. 1) | [[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]] |
| **Totem Pokémon** | Joga duas vezes, nas Initiatives 6 e 3 (ganha empates); se preciso, terceira vez na 1 | [[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]] ([[Preparar Combates]]) |
| **Horde** | Uma só Initiative (d6) para o grupo todo | [[Pokémon Heroes Handbook v1.1.pdf#page=96|HB p.96]] |
| Pokémon que **entram a meio** (ex. chamados por um Totem) | Rolam Initiative, mas só agem a partir do Top of the Round seguinte | [[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]] |

> [!question] Interpretação — "Speed" e Initiative
> A **Speed** do Pokémon **não** mexe na ordem: "we sought to avoid constantly changing the Turn Order every Round to account for Speed"; em vez disso dá (+) aos Moves (80–110 → (+); 111+ → (++)) ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]). Ver [[Statblock do Pokémon]].

> [!warning] Por resolver
> Empates **entre NPCs** (ou entre dois lados NPC) não têm regra; e não se diz como "type advantages" e "vibes" se aplicam a empates entre PCs ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]).

## 3. Top of the Round
"A special phase of Initiative … which begins every Round. The Narrator will call out that the Top of the Round has begun, and ask for any Actions" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]).

**Regra-chave:** quem faz uma Ação no Top of the Round **não faz o seu turno normal** nessa ronda ("instead of taking your normal Turn in Initiative"; loop 2.j; Glossário: "Anyone who uses an Action during Top of the Round forfeit their later turn in that same Round") ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]], [[Pokémon Heroes Handbook v1.1.pdf#page=9|HB p.9]]).

**Exceções (não custam o turno):**
- Libertar um Pokémon novo porque o anterior **desmaiou na ronda anterior** (ou porque não tinha nenhum em campo): "This does *not* remove them from the Initiative Order that round, and they may use a Move as normal"; "this does not count as Switching Out" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], loop 2.e).
- Ativar **Mega Evolution**: "does not remove you from a later Move" ([[Pokémon Heroes Handbook v1.1.pdf#page=58|HB p.58]]). Ver [[Fenómenos de Batalha]].
- Em **Rotation Battles**, trocar de Pokémon no Top of the Round não tira a Initiative nem o Move ([[Pokémon Heroes Handbook v1.1.pdf#page=61|HB p.61]]).

**Ordem dentro do Top of the Round** (Battle Loop, passo 2, [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]):
| Passo | O quê | Regra |
|---|---|---|
| a | **Use Items** | Ex.: curar com Potion. Ver [[Medicamentos]], [[Berries]]. Não existem Battle Items tipo X Attack ([[Pokémon Heroes Handbook v1.1.pdf#page=72|HB p.72]]). |
| b | **Attempt a Catch** | Só a Pokémon selvagem. Rola Nimble (Catch) + bónus da Ball ≥ Catching Difficulty. Ver [[Captura]]. |
| c | **Switch Out** | Troca o Active Pokémon (custa o turno). Efeitos de "não pode trocar" vêm de Moves/Abilities/Items (ex. [[Moves Normal#Mean Look]], Ability Shadow Tag/Arena Trap; Held Item Shed Shell ignora-os) — ver [[Move Dex]], [[Held Items]]. |
| d | **Run Away** | Só de batalhas com selvagens. O PC com **maior Nimble** que foge rola o seu pool de **Nimble**; precisa de ≥1 Sucesso; recebe **(+) por cada outra pessoa** que foge com ele. "In some special cases, you will not be able to Run Away, even from Wild Pokémon" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]). |
| e | **Libertar Pokémon** | Quem não tem Pokémon em campo ou cujo Pokémon desmaiou na ronda anterior pode libertar um (não é Switch Out, não custa o turno). |
| f | **Condições de Top of the Round** | Paralysis (d4: 1 = sem Ação), Infatuation (d4: 1 = sem Ação), Confusion (d4: 1 = 1d4 de dano e sem Ação; 4 = cura; 3.º turno confuso = cura). Ver [[Condições]]. Outros efeitos de Top of the Round: Leftovers (+2 HP), Life Orb (1d4 de dano) ([[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]]); Curse, Seeded, Ingrain ([[Move Dex]]). |
| g | **Mega Evolution, Dynamax, Terastallize** | O Treinador pode ativar uma. Ver [[Fenómenos de Batalha]]. |
| h | **Max Priority Moves** | Moves com prioridade "+2 or greater in the games" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], [[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Ex.: [[Moves Normal#Fake Out]], [[Moves Normal#Extreme Speed]]. |
| i | **+1 Priority Moves** | "*After all other above conditions have been checked*". Ex.: [[Moves Fighting#Mach Punch]]. |
| j | Quem usou o Top of the Round **não joga** o seu turno nessa ronda. |  |

A ficha **Trainer's License** resume a mesma fase assim: 1) Use Items / Attempt a Catch / Switch Out / Run Away; 2) Resolve Conditions; 3) Max Priority Moves, "PCs win ties"; 4) +1 Priority Moves, "PCs win ties" ([[Pokemon Heroes Trainer's License.pdf#page=2|Trainer's License p.2]]).

> [!question] Interpretação — usar um Move de prioridade custa o turno
> Um Pokémon que usa um Move de prioridade no Top of the Round **usa aí o seu Move da ronda** e não joga depois (loop 2.j; Glossário: "use Priority Moves. Anyone who uses an Action during Top of the Round forfeit their later turn") ([[Pokémon Heroes Handbook v1.1.pdf#page=9|HB p.9]]).

> [!question] Interpretação — ordem dentro do Top of the Round
> O loop é uma lista (a–j) e a ficha numera 1–4; leitura: resolve-se pela ordem listada (ações de Treinador → condições → fenómenos → Max Priority → +1 Priority). Dentro do mesmo passo e entre Moves de prioridade, **PCs ganham empates** ([[Pokemon Heroes Trainer's License.pdf#page=2|Trainer's License p.2]]); entre outros, segue-se a ordem de Initiative (não escrito).

> [!warning] Por resolver
> - **Dynamax e Terastallize** estão no mesmo passo que Mega (2.g), mas só a Mega diz explicitamente que não tira o Move posterior. Se ativar Dynamax/Tera custa o turno não está escrito ([[Pokémon Heroes Handbook v1.1.pdf#page=59|HB p.59]], [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).
> - **Run Away falhado**: não se diz a consequência além de não fugir (e de, por ser Ação do Top of the Round, perder o turno). Também não se diz o que acontece se só parte do grupo quer fugir.
> - Se o pool de Run Away usa a Skill (ex. Dex ou Str, que são Skills de Nimble) — o texto só diz "Nimble pool".

> [!danger] Discrepância — o Glossário lista a Mega Evolution entre as Ações que custam o turno
> O Glossário (HB p.9) diz que no Top of the Round se pode "activate a Mega Evolution, and use Priority Moves. Anyone who uses an Action during Top of the Round forfeit their later turn". A secção da Mega (HB p.58) diz que ativá-la "does not remove you from a later Move". O texto específico (HB p.58) deve prevalecer.

## 4. O teu turno — Using Moves
"Turns then progress as normal, skipping anyone who used the Top of the Round" ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]). Por ordem da Initiative mais alta para a mais baixa:

1. **Declara um Move e um alvo** (se aplicável) (loop 3.a).
2. **Constrói o pool** (loop 3.b; [[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]):
   - **Tactics** do Treinador em d6;
   - **(+)** pela **Speed** do Pokémon ((+) a 80–110 de base Speed; (++) a 111+) ([[Pokémon Heroes Handbook v1.1.pdf#page=39|HB p.39]]) e por Tags favoráveis (ex. clima);
   - **(−)/(F)** pela Accuracy do Move, pela condição **Burn**, e por Tags desfavoráveis (loop, [[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]); a condição **Wet** também "adds (−) to all Moves" — não está no loop da p.63, vem da tabela de condições ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]);
   - **máximo 4 (+) e 4 (−)** ([[Pokémon Heroes Handbook v1.1.pdf#page=37|HB p.37]]);
   - **STAB**: se o tipo do Move é o do Pokémon, começa com **1 Sucesso** já no pool.
3. **Rola.** Com **≥1 Sucesso** o Move acerta: **dano = Sucessos + Power + Strength (mín. 1)**; ± ATK/DEF (1–2), +1/+3 se o alvo é Weak/double Weak, −1/−3 se Resistant/double Resistant; **Critical Hit** (algum (+) com 8 e nenhum 1 em todo o pool) = +3 de dano (loop 3.c). Detalhes (Power S/+0, multi-hit, crit ratio, chance de condição d8, multi-alvo): [[Moves — Como Funcionam]].
4. **Outras ações aplicáveis** (loop 3.d): Poison (1 HP) / Badly Poisoned (1d4); Burn (1 HP); rolar para curar Sleep ou Wet (1d4 ≤ n.º de turnos com a condição). Ver §5.

**Movimento e cenário.** O Pokémon pode manipular o ambiente — fechar distância, saltar entre plataformas, ativar efeitos do cenário que alteram as Tags — em "theater of the mind"; deve poder aproximar-se ou afastar-se razoavelmente, "unless the Narrator or any Scene Tags deem otherwise" ([[Pokémon Heroes Handbook v1.1.pdf#page=56|HB p.56]]). Ver [[Tags]].

**Alternativas ao Move no teu turno:**
- **Stress Moves** (Persevere, Call Out, Down + B, Handy Backpack, Clash!): "at any point, as an action or in place of commanding a Pokémon to use a Move, you may incur one Stress" ([[Pokémon Heroes Handbook v1.1.pdf#page=18|HB p.18]]). Ver [[Stress]].
- **Skill Check narrativo**: o loop do PG acrescenta "OR undertake a Skill Check in the narrative" ([[Pokémon Heroes Player's Guide v1.1.pdf#page=47|PG p.47]]) — ver Discrepância abaixo. O HB mostra isto na prática com Totem Pokémon: "Instead of commanding their Pokémon, PCs can use their turn to instead attempt to flip the heavy crank…, making Strength checks" ([[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]]).
- **Reação fora do turno — Clash** (regra opcional): ao ser alvo de um Move de dano, gastar 1 Stress e contra-atacar, abdicando do turno futuro. Ver [[Clashes]].
- Feature **Intimate Strength** (classe com Partner): se o Treinador faz outra ação que não o Move do Partner, o Partner ainda pode usar um Move com (−) ([[Pokémon Heroes Handbook v1.1.pdf#page=25|HB p.25]]). Outras Features de batalha (Perseverance, Proficient Battler, Strong Friendship, Restorative Bonds, Gentle…) em [[Classes de Treinador]] e [[Features e Natures]].

> [!question] Interpretação — "If the Move deals damage, roll Tactics"
> O loop só fala de rolar para Moves de dano; mas Moves de Power **+0** (status que podem falhar) também rolam e precisam de ≥1 Sucesso; Moves de Power **S** não rolam e acertam sempre ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]], [[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]). Ver [[Moves — Como Funcionam]].

## 5. Fim do turno / fim da ronda
- **Poison**: 1 HP; **Badly Poisoned**: 1d4 HP; **Burn**: 1 HP — "at the end of each round".
- **Wet** e **Asleep**: "at the end of the Round, roll a d4"; se ≤ n.º de turnos com a condição, cura ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]).
- Tag **Lush**: Pokémon no chão curam 1 HP no fim da ronda ([[Pokémon Heroes Handbook v1.1.pdf#page=85|HB p.85]]).
- Feature **Restorative Bonds**: "at the end of your turn in Battle", rola Lead para limpar uma condição ([[Pokémon Heroes Handbook v1.1.pdf#page=29|HB p.29]]).

> [!question] Interpretação — fim do turno vs fim da ronda
> A tabela de condições diz "at the end of each round" ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]), mas o loop põe esses danos dentro do turno do jogador (3.d) e a Trainer's License põe "4. Resolve Conditions" no fim de "On Your Turn" ([[Pokemon Heroes Trainer's License.pdf#page=2|Trainer's License p.2]]). Leitura prática: cada efeito aplica-se **uma vez por ronda** a cada Pokémon afetado — no fim do turno do seu Treinador; se esse Treinador não teve turno (usou o Top of the Round), aplica-se no fim da ronda. **Pokémon selvagens** não têm Treinador mas têm o seu próprio lugar na Initiative (o Narrador rola 1d6 "for any Trainer Pokémon or Wild Pokémon present", [[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]): pela mesma leitura, aplica-se no fim do **turno do próprio selvagem** (ou no fim da ronda, se não agiu). Ver [[Condições]].

## 6. Desmaio (Fainting)
- HP é "how much damage a Pokémon can take before it faints" ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]): a **0 HP o Pokémon desmaia**.
- O Treinador cujo Pokémon desmaiou **liberta outro no Top of the Round seguinte**; isso não conta como Switch Out e ele **mantém o turno** nessa ronda ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]).
- Quando todos os Pokémon de um Treinador desmaiaram e ele já não pode participar, passa a **Spectator** ([[Pokémon Heroes Handbook v1.1.pdf#page=64|HB p.64]]).
- Um Pokémon desmaiado **não pode ser capturado** ([[Pokémon Heroes Handbook v1.1.pdf#page=65|HB p.65]]).
- Evitar o desmaio (ficar a 1 HP): Stress Move **Call Out** (não funciona se o Pokémon já estava a 1 HP) ([[Pokémon Heroes Handbook v1.1.pdf#page=18|HB p.18]]); Key Item **Heart Charm** (1×/sessão) ([[Pokémon Heroes Handbook v1.1.pdf#page=21|HB p.21]]); Feature **Strong Friendship** (1×/batalha) ([[Pokémon Heroes Handbook v1.1.pdf#page=29|HB p.29]]); **Focus Sash** (a partir de HP cheio) ([[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]]); [[Moves Normal#Endure]].
- Reanimar: **Revive** (metade do HP, arredondado para baixo) e **Max Revive** (HP total) ([[Pokémon Heroes Handbook v1.1.pdf#page=73|HB p.73]]) — usados como Item no Top of the Round.

> [!warning] Por resolver
> Se o Pokémon desmaia **antes** do turno do seu Treinador nessa ronda, o Treinador não tem Pokémon até ao Top of the Round seguinte — o texto não prevê libertar um substituto a meio da ronda, por isso esse turno perde-se (leitura). O que acontece aos fenómenos ativos (Mega, Dynamax) quando o Pokémon desmaia também não está escrito.

## 7. Fim da batalha
- "The Battle ends if all opponents on one side are defeated, caught, or flee; otherwise, begin again at the Top of the Round" (loop 4) ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).
- **Poké** (só batalha contra Treinador): o Narrador dá a todos os PCs **100 × d4, d6, d8 ou d10** (loop 4.a). Detalhe em [[Preparar Combates]]: o dado depende da dificuldade e riqueza do perdedor (treinador iniciante d4; Gym Leaders sempre d8 ou d10; pode-se subir a base, ex. 500 × d10); **se um PC perde, paga com d4** salvo decisão do Narrador ([[Pokémon Heroes Handbook v1.1.pdf#page=96|HB p.96]]). Held Item **Amulet Coin**: +100 × d6 ([[Pokémon Heroes Handbook v1.1.pdf#page=75|HB p.75]]).
- As condições **vermelhas** (Non-Volatile) mantêm-se depois da batalha ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]).

> [!danger] Discrepância — dado de Poké
> HB v1.1 (p.63) e HB v1.0 (p.60): "100 * d4,6,8,or **10**"; o PG v1.1 (p.47) diz "100 * d4,6,8,or **12**". HB p.96 confirma d4–d10. Vale o HB.

## 8. Selvagem vs Treinador
| | Contra Pokémon selvagem | Contra Treinador NPC |
|---|---|---|
| Pool do oponente | Tactics 1 ou 2 (HB p.43, p.53); 1–3d6 (HB p.92); lendários maiores, até além de 6 ou com d8 (HB p.53) | Tactics do NPC: comum 2–4d6, Gym Leader/Boss 4–6d6 (HB p.92); Grunts 2–3, Admins 4–5, Bosses 6–7 (HB p.95) |
| Attempt a Catch | Sim (se não for declarado incapturável) | Não — só "Wild Pokémon" ([[Pokémon Heroes Handbook v1.1.pdf#page=64|HB p.64]]) |
| Run Away | Sim (salvo casos especiais) | Não — "Run Away from Wild Pokémon battles" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]]) |
| Poké no fim | Não | Sim, 100 × d4–d10 |
| Particularidades | Hordes, Totem ([[Preparar Combates]]) | Shadow Pokémon não entram em lutas oficiais ([[Fenómenos de Batalha]]) |

## 9. Tactics dos NPC e dos selvagens
| Quem | Tactics | Fonte |
|---|---|---|
| Pokémon selvagem normal | 1 ou 2 ("as the Tactics Pool represents the bond between Trainer and Pokémon") | [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]], [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]] |
| Pokémon selvagem normal | 1 a 3d6 | [[Pokémon Heroes Handbook v1.1.pdf#page=92|HB p.92]] |
| Selvagem mais forte / lendário | Pool maior, "up to or even past the player maximum of 6", ou d8 em vez de d6 | [[Pokémon Heroes Handbook v1.1.pdf#page=53|HB p.53]] |
| Totem | 4+ (escolha do Narrador) | [[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]] |
| Treinador comum | 2 a 4d6 | [[Pokémon Heroes Handbook v1.1.pdf#page=92|HB p.92]] |
| Gym Leader / Team Boss | 4 a 6d6 (HB p.92); Team Boss 6 ou 7 (HB p.95) | [[Pokémon Heroes Handbook v1.1.pdf#page=92|HB p.92]], [[Pokémon Heroes Handbook v1.1.pdf#page=95|HB p.95]] |
| Team Admin / Grunt | 4–5 / 2–3 | [[Pokémon Heroes Handbook v1.1.pdf#page=95|HB p.95]] |

"Since PCs are the only ones who make rolls, NPCs generally need no other stats other than Tactics" ([[Pokémon Heroes Handbook v1.1.pdf#page=92|HB p.92]]).

> [!danger] Discrepância — Tactics de selvagens
> HB v1.1 p.43 e p.53: selvagens = Tactics **1 ou 2**. HB v1.1 p.92: selvagens normais "should always use **1 to 3d6**". Também Team Boss: 4–6d6 (p.92) vs 6–7 (p.95). Ambos são v1.1; o Narrador escolhe dentro destes intervalos (são orientações de preparação — ver [[Preparar Combates]]).

## 10. Battle Loop – A Review (HB p.63, reproduzido)
Reprodução fiel da lista do livro ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]; idêntica em [[Pokémon Heroes Player's Guide v1.1.pdf#page=47|PG p.47]] "OK, so how does battling work?", salvo as diferenças assinaladas):

1. Todos os Treinadores e Pokémon participantes rolam **1d6 de Initiative**, e o Narrador estabelece a ordem de Initiative.
   1. Os Treinadores libertam o primeiro Pokémon *em simultâneo*.
   2. Os jogadores ganham empates a NPCs na ordem de turnos.
   3. Entre PCs, desempata o maior **Nimble**, depois o maior **Tactics**.
2. **Top of the Round**
   1. Os jogadores podem **Use Items**.
   2. Os jogadores podem **Attempt a Catch** (ver Catching):
      1. Rola **Catching** e soma Sucessos + bónus da Ball.
         1. Se vários Treinadores tentam, ganha a rolagem mais alta.
      2. Compara com a **Catching Difficulty**; se for maior ou igual, a captura tem sucesso.
   3. Os jogadores podem **Switch Out** o seu Pokémon.
   4. Os jogadores podem tentar **Run Away**:
      1. O maior Nimble rola **Nimble + um Plus Die por cada aliado que foge**; se tiver sucesso, fogem da batalha.
   5. Jogadores sem Pokémon em campo, ou cujo Pokémon desmaiou na ronda anterior, podem lançar um Pokémon; isto não conta como Switch Out.
   6. Ocorrem as **Conditions** ligadas ao Top of the Round:
      1. Paralysis — rola 1d4; com 1, não faz Ação.
      2. Infatuation — rola 1d4; com 1, não faz Ação.
      3. Confusion — rola 1d4; com 1, sofre 1d4 de dano; com 4, a Confusion acaba. Se for o terceiro turno confuso, a condição acaba.
   7. Um Treinador pode ativar a Mega Evolution, o Dynamax ou a Terastallization de um Pokémon.
   8. Usam-se os Moves de **Max Priority**.
   9. *Depois de verificadas todas as condições acima*, podem usar-se Moves de **+1 Priority**.
   10. Quem usou o Top of the Round não joga o seu turno nessa ronda.
3. O turno de cada jogador, da Initiative mais alta para a mais baixa:
   1. No teu turno, declara um Move e um alvo, se aplicável. *(PG p.47 acrescenta: "OR undertake a Skill Check in the narrative".)*
   2. Se o Move causa dano, rola **Tactics** + Plus/Minus Dice aplicáveis, **máximo 4 de cada**:
      1. (+) pela Speed ou Tags favoráveis;
      2. (−)/(F) pela Accuracy do Move, condição Burned, ou Tags desfavoráveis;
      3. 1 Sucesso começa no pool se tiveres STAB.
   3. Com pelo menos 1 Sucesso, dano = **Sucessos + Power do Move + Strength (mín. 1)**:
      1. +1–2 de dano por aumentos de ATK e/ou descidas de DEF do alvo;
      2. +1 se o alvo é Weak, +3 se double Weak;
      3. −1–2 por descidas de ATK e/ou aumentos de DEF do alvo;
      4. −1 se o alvo é Resistant, −3 se double Resistant;
      5. Se saiu pelo menos um 8 e nenhum 1: **Critical Hit**, +3 de dano.
   4. Outras ações aplicáveis:
      1. Dano de Poison (1 HP) ou Badly Poisoned (1d4);
      2. Dano de Burn (1 HP);
      3. Rolar para curar Sleep ou Wet — 1d4; se ≤ n.º de turnos com a condição, cura.
4. A batalha acaba se todos os oponentes de um lado foram derrotados, capturados ou fugiram; senão, volta ao Top of the Round.
   1. Se foi contra um Treinador, o Narrador dá Poké a todos os PCs: 100 × d4, d6, d8 ou d10. *(PG p.47: "…or 12".)*

> [!question] Interpretação — "Roll Catching"
> No loop "Catching" está a amarelo, a cor que o livro usa para Nimble; a secção de captura diz "roll your Nimble stat" e a Trainer's License diz "Catch + Ball Bonuses". Leitura: Nimble (d6) + (+)/(−) pela Skill **Catch**. Ver [[Captura]].

> [!danger] Discrepância — Strength no dano
> O texto corrido de *Using Moves* (p.56) **não inclui Strength** ("add the Move's Power to the number of Successes achieved"), enquanto o loop (p.63), HB p.43 e a Trainer's License incluem **+ Strength**. Vale o cálculo com Strength (aparece em três sítios, incluindo a explicação dedicada em HB p.43). A aventura tutorial também calcula sem Strength ("Successes + Peck's Power") ([[The Runaway Pokeball.docx|Runaway Pokeball]]). Ver [[Moves — Como Funcionam]].

## Exemplos
> [!example] Exemplo (Aventura tutorial *The Runaway Pokeball*, Combat 1: Vs. Murkrow)
> Três Murkrow selvagens. Todos os Treinadores rolam d6 de Initiative (empates: maior Nimble); os Murkrow rolam **uma** Initiative e agem todos nessa. Cada Murkrow usa só Peck no Pokémon mais próximo: o Narrador rola **1d6 (Tactics 1)** com 1 Sucesso de STAB e, se tiver sucesso, causa Sucessos + Power de Peck (1). Os PCs rolam d6 = Tactics, +1 Sucesso se o Move tem o tipo do Pokémon ([[The Runaway Pokeball.docx|Runaway Pokeball]]).

> [!example] Exemplo (*The Runaway Pokeball*, Combat 2: Vs. Snorlax)
> O Snorlax ataca os Treinadores antes de haver batalha (Body check; quem falha sofre 1 Stress); só depois se libertam os Pokémon e se rola Initiative. O Snorlax usa **2d6** de Tactics, tem Catching Difficulty 5 e vai-se embora ao fim de 3 turnos ([[The Runaway Pokeball.docx|Runaway Pokeball]]).

> [!example] Exemplo (*The Runaway Pokeball*, Combat 3: Totem Zoroark)
> Totem: incapturável, joga duas vezes (Initiative 6 e 3), (+) em todos os Moves. Em vez de comandar o Pokémon, um PC pode usar o turno para roubar as Sitrus Berries ou distrair o Zoroark com Dex checks; sem as bagas, o Zoroark perde o turno da Initiative 3 ([[The Runaway Pokeball.docx|Runaway Pokeball]]; regra em [[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]]).

> [!example] Exemplo (HB p.82, cena de exemplo)
> Numa cena, a Whitley liberta o Piplup e usa Bubble para o ar, sem Initiative; o Mightyena interpreta isso como ataque e "It might go to Initiative" — a passagem de cena para batalha é decisão do Narrador ([[Pokémon Heroes Handbook v1.1.pdf#page=82|HB p.82]]). Ver [[Cenas e Downtime]].

## Discrepâncias de edição (resumo)
> [!danger] Discrepância — PG v1.1 vs HB v1.1 no Battle Loop
> PG p.47 (3.a) permite "OR undertake a Skill Check in the narrative" no turno; o HB p.63 não. PG p.47 (4.a) usa d4/6/8/**12** para Poké; HB usa d4/6/8/**10**. O HB v1.0 (p.60) é igual ao HB v1.1. A secção de Initiative/Top of the Round/Using Moves é igual nas duas edições do HB ([[Pokémon Heroes Handbook v1.0.pdf#page=52|HB1.0 p.52]], [[Pokémon Heroes Handbook v1.0.pdf#page=53|HB1.0 p.53]]).

> [!danger] Discrepância — Stress Moves como ação
> HB v1.1 p.18: Stress Moves usam-se "at any point, **as an action or in place of commanding a Pokémon to use a Move**". HB v1.0 p.18: só "at any point, you may incur one Stress". Na v1.1 gastar Stress pode ocupar o turno; reações explícitas (Call Out "when one of your Pokémon faints", Clash "when targeted") continuam a ser disparadas pelo seu gatilho. Ver [[Stress]].

## Ligações
- [[Moves — Como Funcionam]] · [[Statblock do Pokémon]] · [[Mecânica Central]] · [[Atributos e Perícias]] · [[Stress]]
- [[Clashes]] · [[Condições]] · [[Captura]] · [[Fenómenos de Batalha]] · [[Estilos de Batalha]] · [[Espectadores]]
- [[Tags]] · [[Preparar Combates]] · [[Held Items]] · [[Medicamentos]] · [[Berries]] · [[Key Items]]
- [[Fichas e Trackers]] (a Party Tracker regista Nimble, Tactics e Stress de cada Treinador — útil para desempates de Initiative e Run Away: [[Pokemon Heroes Party Tracker.pdf|Party Tracker]])
- [[Discrepâncias de Edição]] · [[Questões em Aberto]] · [[Exemplos Resolvidos]]
