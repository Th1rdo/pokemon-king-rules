---
tags: [rule-system, pokemon-heroes]
aliases: [Conditions, Status Conditions, Condições, Estados, Poison, Badly Poisoned, Paralysis, Burn, Frostbitten, Wet, Asleep, Confused, Infatuated, Charged, Taunted, Non-Volatile]
fontes: ["HB v1.1 p.57", "HB v1.1 p.63", "HB v1.1 p.42", "HB v1.1 pp.72-73", "HB v1.1 pp.85-86", "PG v1.1 p.50", "HB v1.0 p.54"]
---
# Condições

> Todas as **Conditions** (condições de estado) de Pokémon Heroes: efeito exato, quando se aplica, quanto dura, como se cura e quem é imune. Usa esta nota sempre que um Move, Ability ou Item inflige ou cura uma condição. Ver também: [[Ronda de Batalha]] · [[Moves — Como Funcionam]] (chance de condição: d8 = 8) · [[Medicamentos]] · [[Berries]]

## Resumo rápido
- Moves com chance de condição: depois do dano, rola **d8; com 8, a condição é infligida**; Moves só de condição têm Power **S** (acertam sempre) ou **+0** (com ≥1 Sucesso inflige) ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]).
- **Vermelhas = Non-Volatile**: Poison, Badly Poisoned, Paralysis, Burn, Frostbitten, Wet, Asleep. Um Pokémon só pode ter **uma** vermelha; ficam **depois da batalha** e **depois de Switch Out** ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]).
- **Brancas (voláteis)**: Confused, Infatuated, Charged, Taunted.
- Momentos: **Top of the Round** (Paralysis, Confused, Infatuated), **fim da ronda** (Poison, Badly Poisoned, Burn, Wet, Asleep), **sempre** (Burn e Wet dão (−); Frostbitten mexe na Initiative; Asleep impede ações; Taunt limita Moves).
- Cada condição vermelha no alvo dá **+1 Sucesso** à captura ([[Captura]]).

## Regra geral
"Some Pokémon Moves have a chance to inflict a **Condition**." "If a Condition is in red, it is **Non-Volatile**; it cannot be inflicted onto a Pokémon that already has another red condition, and remains even after a Battle has ended or the Pokémon has Switched Out" ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]). O Glossário diz que as condições podem ser infligidas "onto Pokémon (or Trainers)" e que "a Pokémon can only have one" red condition ([[Pokémon Heroes Handbook v1.1.pdf#page=9|HB p.9]]).

## Tabela de condições (HB p.57)
| Condição | Tipo | Quando | Efeito exato | Fim / cura própria | Imunes |
|---|---|---|---|---|---|
| **Poison** | Vermelha | Fim de cada ronda | Sofre **1 HP** de dano. | Itens (abaixo). | Poison-type e Steel-type |
| **Badly Poisoned** | Vermelha | Fim de cada ronda | Sofre **1d4 HP** de dano. | Itens. | Poison-type e Steel-type ("cannot be Poisoned") |
| **Paralysis** | Vermelha | Top of the Round | Rola **d4; com 1, não pode fazer Moves** nessa ronda. | Itens. | Ground-type e Electric-type |
| **Burn** | Vermelha | Fim de cada ronda + sempre | Sofre **1 HP**; **(−) em todos os Moves**. Se for atingido por um Move **Water** ou **Ice**, sofre **+2 de dano** e a Burn desaparece. | Ser atingido por Water/Ice; itens. | Fire-type |
| **Frostbitten** | Vermelha | Sempre | **Desce para o último turno da Initiative** e não beneficia de aumentos de Speed ou de Initiative. Se for atingido por um Move **Fire**, sofre **+2 de dano** e a condição desaparece. | Ser atingido por Fire; itens. | Ice-type |
| **Wet** | Vermelha | Sempre + fim da ronda | **(−) em todos os Moves.** No fim da ronda rola **d4**: se ≤ n.º de turnos que está Wet, seca. Se for atingido por um Move **Electric**, sofre **+2 de dano** e a condição desaparece. | d4 no fim da ronda; Electric; itens. | Water-type |
| **Asleep** | Vermelha | Sempre + fim da ronda | **Não pode fazer nenhuma Ação.** No fim da ronda rola **d4**: se ≤ n.º de turnos adormecido, acorda. | d4 no fim da ronda; itens. | — |
| **Confused** | Branca | Top of the Round | Rola **d4: com 1, sofre 1d4 de dano e não faz mais Ações; com 4, a condição desaparece já.** Desaparece sozinha "after 2 turns". | d4 = 4; ao fim de 2 turnos; itens. | — |
| **Infatuated** | Branca | Top of the Round | Rola **d4; com 1, não pode usar um Move.** | Desaparece se a fonte da Infatuation **desmaia**, **atinge** o Pokémon Infatuated, ou **sai do campo**; itens. | — |
| **Charged** | Branca | Próximo Move Electric | O próximo Move **Electric** que acerte, usado pelo Pokémon Charged, ganha **+2 Power**; depois a condição desaparece. | Ao usar esse Move. | — |
| **Taunted** | Branca | Sempre | Só pode usar **Moves que causem dano**. | Não indicado. | — |

Fonte de toda a tabela: [[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]] (= [[Pokémon Heroes Player's Guide v1.1.pdf#page=50|PG p.50]]). O Battle Loop repete os momentos: Top of the Round 2.f (Paralysis, Infatuation, Confusion) e fim do turno 3.d (Poison, Badly Poisoned, Burn, Sleep/Wet) ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]).

## Curas por item, Move, Tag e Feature
| Condição | Itens que curam | Outras formas |
|---|---|---|
| Poison | Pecha Berry, **Antidote** | — |
| Badly Poisoned | (ver Interpretação) | — |
| Paralysis | Cheri Berry, **Paralyze Heal** | — |
| Burn | Rawst Berry, **Burn Heal** | Ser atingido por Water/Ice (+2 dano) |
| Frostbitten | **Warming Tonic**; Aspear Berry ("Cure frozen") | Ser atingido por Fire (+2 dano); [[Moves Fire#Flame Wheel]] e [[Moves Fire#Burn Up]] "clears the Frostbitten condition" |
| Wet | Cheely Berry | d4 no fim da ronda; ser atingido por Electric (+2 dano) |
| Asleep | Chesto Berry, **Awakening** | d4 no fim da ronda; [[Moves Fighting#Wake-up Slap]] |
| Confused | Persim Berry | d4 = 4; após 2 turnos |
| Infatuated | **Heartbreak** | Fonte desmaia / atinge / sai |
| Qualquer | **Lum Berry** ("any status condition"), **Full Heal** ("any condition"), **Full Restore** (HP total + qualquer condição) | [[Moves Normal#Heal Bell]] (aliados); Feature **Restorative Bonds**: no fim do teu turno, rola Lead; com ≥1 Sucesso limpa a condição ([[Pokémon Heroes Handbook v1.1.pdf#page=29|HB p.29]]) |

Itens: [[Pokémon Heroes Handbook v1.1.pdf#page=72|HB p.72]] (Berries — acionam-se sozinhas se seguradas, quando a condição se cumpre), [[Pokémon Heroes Handbook v1.1.pdf#page=73|HB p.73]] (Medicines). Ver [[Berries]], [[Medicamentos]].

**Prevenção:** Tag **Misty** — nenhum Pokémon no chão pode receber condições; Tag **Charged** — Pokémon no chão não podem adormecer ([[Pokémon Heroes Handbook v1.1.pdf#page=85|HB p.85]], [[Pokémon Heroes Handbook v1.1.pdf#page=86|HB p.86]]; [[Tags]]). Held Item **Mental Herb** — a primeira vez na batalha que seria afetado por uma condição, ignora-a ([[Pokémon Heroes Handbook v1.1.pdf#page=76|HB p.76]]). **Totem Pokémon** tentam limpar qualquer condição que possa acabar "every time on its turn" ([[Pokémon Heroes Handbook v1.1.pdf#page=97|HB p.97]]). Abilities (Insomnia, Own Tempo, Oblivious, Magma Armor…) em [[Ability Dex]].

## Casos-limite e interpretações
> [!question] Interpretação — condições brancas e Switch Out
> O texto só diz que as **vermelhas** ficam depois da batalha e de Switch Out. Por contraste, as **brancas** (Confused, Infatuated, Charged, Taunted) acabam quando o Pokémon faz Switch Out ou a batalha termina — leitura do contraste, não regra escrita ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]).

> [!question] Interpretação — "n.º de turnos" em Wet e Asleep
> "If the result is equal to or less than the number of turns that the Pokémon has been wet/asleep". Leitura: conta-se a ronda atual; no fim da 1.ª ronda só cura com 1 (25%), na 2.ª com 1–2 (50%), na 4.ª é certo. A Ability **Early Bird** ("can only be Asleep for one Round") confirma que a escala é em rondas ([[Ability Dex#Early Bird]]).

> [!question] Interpretação — duração da Confusion
> Tabela: "clears on its own after 2 turns"; loop: "If this is the third turn that the Pokémon is confused, clear the condition" ([[Pokémon Heroes Handbook v1.1.pdf#page=63|HB p.63]]). Compatível: o Pokémon rola a Confusion no Top of the Round de 2 rondas; no Top of the Round da 3.ª, a condição desaparece sem rolar.

> [!question] Interpretação — Confused "no further Actions"
> Com 1, o Pokémon sofre 1d4 e "no further Actions": perde o Move dessa ronda. Como as condições se resolvem no passo 2.f do Top of the Round, depois das ações de Treinador (itens, Switch Out, 2.a–e), o Treinador ainda pode usar um item ou trocar antes de a Confusion se resolver (mas isso já lhe custa o turno).

> [!question] Interpretação — Badly Poisoned e curas de "poison"
> Antidote e Pecha Berry dizem "Cure poison". Badly Poisoned é uma forma de Poison (partilha a imunidade "cannot be Poisoned"), por isso a leitura é que também a curam. Não está escrito.

> [!question] Interpretação — Aspear Berry "Cure frozen"
> Não existe condição "Frozen" em Pokémon Heroes; a única condição de gelo é **Frostbitten**, por isso a Aspear Berry cura Frostbitten ([[Pokémon Heroes Handbook v1.1.pdf#page=72|HB p.72]]).

> [!question] Interpretação — Burn/Wet e (−) no limite
> As (−) de Burn e de Wet contam para o máximo de 4 (−) por rolagem ([[Pokémon Heroes Handbook v1.1.pdf#page=37|HB p.37]]). Burn e Wet são ambas vermelhas, por isso nunca coexistem.

> [!warning] Por resolver
> - **Taunted** não tem duração nem cura própria (nenhum item a refere, exceto os de "any condition").
> - **Charged** não tem duração se o Pokémon nunca usar um Move Electric.
> - "Flinch": o Dynamax diz que o Pokémon "cannot be … flinched" ([[Pokémon Heroes Handbook v1.1.pdf#page=59|HB p.59]]), mas Flinch **não é uma condição** da tabela; no Move Dex aparece como efeito de Move (ex. [[Moves Normal#Fake Out]]: "Target cannot use a Move this Round").
> - **Seeded** existe só como efeito de [[Moves Grass#Leech Seed]] ("During Top of the Round, target takes 1d4 damage. User heals 1 HP") — sem cor/volatilidade definida.
> - Como as condições se aplicam a **Treinadores** (Glossário, HB p.9) — nada mais é dito.
> - Se o +2 de dano de Burn/Frostbitten/Wet se aplica também a Moves de Power S/+0 que "não causam dano".
> - **Condição num alvo que acabou de desmaiar.** O d8 de Condição de um Move de dano rola-se "after the damage is resolved" ([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]]); se esse dano deixou o alvo a 0 HP, o livro não diz se ainda se rola/aplica. Importa nas **vermelhas**, que "remain even after a Battle has ended" ([[Pokémon Heroes Handbook v1.1.pdf#page=57|HB p.57]]) e continuariam depois de um Revive ("Heal a Pokémon from fainted to half its HP", [[Pokémon Heroes Handbook v1.1.pdf#page=73|HB p.73]] — não fala de condições). Ex.: Thunder deixa o Torchic a 0 HP e o d8 dá 6+ ([[Moves Electric#Thunder]]). Nenhuma fonte trata condições em Pokémon desmaiados.

## Exemplos
> [!example] Exemplo (ilustração, não do livro)
> Um Pokémon Burned usa um Move com Accuracy (−): rola Tactics + (−) (Accuracy) + (−) (Burn). No fim da ronda sofre 1 HP. Se depois for atingido por um Water Gun, sofre o dano normal +2 e deixa de estar Burned.

## Discrepâncias
> [!danger] Discrepância — Confusion: tabela vs loop
> Tabela (HB p.57): "clears on its own after 2 turns". Loop (HB p.63): "If this is the third turn that the Pokémon is confused, clear the condition". Igual em HB v1.0 (p.54, p.60) e PG v1.1 (p.47, p.50). Ver Interpretação acima.

> [!danger] Discrepância — momento das condições de fim de ronda
> Tabela: "at the end of each round" / "At the end of the Round". Loop (HB p.63, 3.d) e Trainer's License ("4. Resolve Conditions" dentro de "On Your Turn", [[Pokemon Heroes Trainer's License.pdf#page=2|Trainer's License p.2]]): no turno do jogador. Ver [[Ronda de Batalha#5. Fim do turno / fim da ronda]].

A tabela de condições é **idêntica** em HB v1.0 ([[Pokémon Heroes Handbook v1.0.pdf#page=54|HB1.0 p.54]]), HB v1.1 e PG v1.1.

## Ligações
[[Ronda de Batalha]] · [[Moves — Como Funcionam]] · [[Captura]] · [[Medicamentos]] · [[Berries]] · [[Held Items]] · [[Tags]] · [[Move Dex]] · [[Ability Dex]] · [[Questões em Aberto]]
