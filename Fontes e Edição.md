---
tags: [rule-system, pokemon-heroes, fontes]
aliases: [Sources, Source Map, Fontes, Edição, Edition, Como citar]
fontes: ["HB v1.1 pp.1-4, 41, 71, 99", "PG v1.1 pp.1-3", "HB1.0 pp.2-4", "Pokemon Heroes Move Dex.xlsx", "DECISÕES D179-D180"]
---
# Fontes e Edição

> Mapa de todas as fontes do **Pokémon Heroes** que existem no vault: o que é cada ficheiro, de onde veio, que versão é, que secções tem (com páginas) e **em que nota da referência está coberta cada secção**. Diz também qual é a edição que a mesa usa, como citar, e o que falta. Ver também: [[Start Here]], [[Discrepâncias de Edição]], [[Questões em Aberto]].

## Resumo
- **Edição da campanha: v1.1.** A mesa joga Pokémon Heroes (*"O sistema da mesa é o Pokémon Heroes (Tiago); a captura segue o Handbook v1.1"*, [[DECISÕES]] D179). Fonte primária: **Handbook v1.1** (HB). O **Player's Guide v1.1** (PG) é um subconjunto para jogadores; cita-se só onde acrescenta ou diverge.
- **Nenhum PDF tem número de versão impresso** (nem na capa, nem no texto, nem nos rodapés). A versão só existe no **nome do ficheiro**; as datas vêm dos metadados (tabela abaixo).
- As **folhas (sheets), o workbook, a aventura e os pregens são da era v1.0** (abril–maio de 2025). Só a folha *Partner Pokemon* foi feita com a v1.1 (junho de 2026). Por isso há diferenças entre folhas e livro: ver [[Discrepâncias de Edição]].
- O HB promete uma **Move Dex "no fim deste documento"**, mas o PDF acaba no mapa de exemplo (p.99); a Move Dex e a Ability Dex existem **só** no workbook `.xlsx`, que é anterior à v1.0.
- Todas as cópias foram verificadas byte a byte (MD5) contra os originais em `~/Downloads/Pokemon Heroes on itch.io/`: são idênticas.

## Como citar
- Regra ao lado de cada afirmação, como link clicável para a página do PDF:
  - HB v1.1: `([[Pokémon Heroes Handbook v1.1.pdf#page=42|HB p.42]])`
  - PG v1.1: `([[Pokémon Heroes Player's Guide v1.1.pdf#page=39|PG p.39]])`
  - v1.0: `([[Pokémon Heroes Handbook v1.0.pdf#page=40|HB1.0 p.40]])`, `([[Pokémon Heroes Player's Guide v1.0.pdf#page=26|PG1.0 p.26]])`
  - Folhas: `([[Pokemon Heroes Trainer's License.pdf#page=2|Trainer's License p.2]])`, `([[Pokemon Heroes Party Tracker.pdf|Party Tracker]])`
  - Aventura: `([[The Runaway Pokeball.docx|Runaway Pokeball]], Scene 2)`; pregens: `([[Ellie Challenger.pdf#page=1|Ellie p.1]])`
  - Workbook: `(Move Dex.xlsx › Move Dex › Flamethrower)`, `(Move Dex.xlsx › Ability Dex › Adaptability)`
- **Página do PDF = página impressa** no HB e no PG (a capa conta como p.1; o rodapé da p.2 diz "Table of Contents | 2").
- Nomeia a secção quando ajuda: "HB p.56, *Clashes!*".
- Em conflito: HB v1.1 > PG v1.1 > folhas/aventura > v1.0. Ver [[Discrepâncias de Edição]].

## Ficheiros

Todos em `rule system/Fontes/`. Original: `~/Downloads/Pokemon Heroes on itch.io/` (subpastas `v1.0 Materials/` e `Pokemon Heroes Tutorial Materials/`).

| Ficheiro (em `Fontes/`) | Versão declarada | Metadados (criado → modificado) | Págs | O que é | Coberto em |
|---|---|---|---|---|---|
| `Pokémon Heroes Handbook v1.1.pdf` | v1.1 (só no nome) | Word, 2026-06-06 | 99 | Livro completo (jogador + Narrador) | toda a referência; mapa abaixo |
| `Pokémon Heroes Player's Guide v1.1.pdf` | v1.1 (só no nome) | Word, 2026-06-06 | 63 | Livro do jogador (subconjunto do HB) | mapa abaixo |
| `v1.0/Pokémon Heroes Handbook v1.0.pdf` | v1.0 (só no nome) | Acrobat, 2025-05-27 | 95 | Edição anterior | [[Discrepâncias de Edição]] |
| `v1.0/Pokémon Heroes Player's Guide v1.0.pdf` | v1.0 (só no nome) | Acrobat, 2025-05-30 | 63 | Edição anterior | [[Discrepâncias de Edição]] |
| `Pokemon Heroes Trainer's License.pdf` | nenhuma | 2025-04-29 → 2025-05-27 | 6 | Ficha do Treinador + 6 Pokémon + Quick Reference | [[Fichas e Trackers]] |
| `Pokemon Heroes Partner Pokemon.pdf` | nenhuma | 2026-06-06 (era v1.1) | 1 | Statblock do Partner (classe Soul-Bond, 6 Moves) | [[Fichas e Trackers]] |
| `Pokemon Heroes Pokemon Only.pdf` | nenhuma | 2025-04-29 → 2025-05-26 | 4 | 6 statblocks de Pokémon + Quick Reference | [[Fichas e Trackers]] |
| `Pokemon Heroes Party Tracker.pdf` | nenhuma | 2025-05-30 | 1 | Folha do Narrador para 4 Treinadores | [[Fichas e Trackers]] |
| `Pokemon Heroes Quest Log.pdf` | nenhuma | 2025-05-29 | 5 | Registo de Quests + guia do Narrador sobre Quests | [[Fichas e Trackers]], [[Quests e EXP]] |
| `Pokemon Heroes Contest Statblock.pdf` | nenhuma | 2025-04-25 | 1 | Statblock de concurso (4 Moves + 4 Contest Moves) | [[Fichas e Trackers]], [[Concursos]] |
| `Upcoming Changes for v1.1.md` | — (Google Doc do autor) | 2025-06-20 | — | Changelog do autor: errata da v1.0 e mudanças planeadas para a v1.1 (inclui "Alter starting array: 4,3,2,2,1"). Cópia do texto, com os links do Drive | [[Upcoming Changes for v1.1]], [[Discrepâncias de Edição]] |
| `Pokemon Heroes Move Dex.xlsx` | nenhuma | 2025-04-07 → 2025-04-29 | 2 folhas | Move Dex (772 linhas) + Ability Dex (286) | [[Move Dex]], [[Ability Dex]], [[Moves — Como Funcionam]] |
| `Tutorial/The Runaway Pokeball.docx` | nenhuma | 2025-04-25 → 2025-05-27 (rev. 19; ~11 págs, 2437 palavras, 6 imagens) | — | Aventura de introdução (one-shot) | [[Aventura Tutorial]] |
| `Tutorial/The Runaway Pokeball Starters.pdf` | nenhuma | 2025-04-29 → 2025-05-27 | 4 | 5 starters prontos + Quick Reference | [[Aventura Tutorial]] |
| `Tutorial/Ellie Challenger.pdf`, `Daniel Enthusiast.pdf`, `Minh Coordinator.pdf`, `Ren Researcher.pdf` | nenhuma | 2025-04-24 → 2025-05-27 | 6 cada | Pregens (Trainer's License preenchida) | [[Aventura Tutorial]] |

Cópias e restos fora da pasta (não precisam de ser lidos):
- `~/Downloads/Pokemon Heroes on itch.io.zip`: os mesmos 14 ficheiros (zip de 2026-06-06), idênticos.
- `~/Downloads/Pokemon Heroes on itch.io/Pokemon Heroes Tutorial Materials.zip`: os mesmos 6 ficheiros do tutorial, idênticos.
- `~/Downloads/Pokémon Heroes Handbook v1.1.pdf`: cópia idêntica do HB v1.1.
- `~/Downloads/Pokémon Heroes Handbook v1.1.txt`: é exatamente a extração de texto (pdftotext) do HB v1.1, byte a byte. Não tem nada que o PDF não tenha e baralha as páginas a duas colunas: **não citar**.

> [!info] Datas como pista de versão
> O HB v1.1, o PG v1.1 e a folha *Partner Pokemon* foram gerados na mesma madrugada (2026-06-06, 03:13–03:39). O PG v1.0 (30/05/2025) já é posterior ao HB v1.0 (27/05/2025) e já tinha muitas das mudanças que só chegaram ao HB na v1.1 (Clash com Stress, tabelas novas de Strength/Speed, classe "Bonded"). O workbook é de 29/04/2025, **antes** de qualquer livro v1.0.

## Handbook v1.1 — secções e onde estão
Índice nas pp.2–4 (intervalos de página tirados do índice e confirmados nas páginas).

| Secção | HB p. | Nota da referência |
|---|---|---|
| Welcome: Foreword, Disclaimer, What Will You Need? | 5–6 | [[Start Here]], [[Mecânica Central]] (dados necessários) |
| Art Credits | 7 | — (sem regras) |
| Glossary | 8–10 | [[Glossário]] |
| **The Trainer License** | 11–37 | |
| · Trainer Attributes and Skills | 11–13 | [[Atributos e Perícias]] |
| · Dice Pool | 14 | [[Mecânica Central]] |
| · Trainer Ranks | 15 | [[Ranks e EXP]] |
| · Experience Points (EXP) | 16 | [[Ranks e EXP]] |
| · Stress (inclui Stress Moves) | 17–18 | [[Stress]] |
| · Features; Natures | 19–20 | [[Features e Natures]] |
| · Bag and your first Key Item | 21 | [[Criar um Treinador]], [[Key Items]] |
| · Trainer Class (Challenger 23, Type Specialist 23–24, Soul-Bond 25, Researcher 26, Breeder 27, Nurse 28, Enthusiast 29, Coordinator 30, Ranger 31, Archaeologist 32, Ex-Villain 33, Agent 34) | 22–34 | [[Classes de Treinador]] |
| · Design a Trainer | 35 | [[Criar um Treinador]] |
| · An Overview of the Game System | 36 | [[Mecânica Central]] |
| · The Core Dice Mechanic | 37 | [[Mecânica Central]] |
| **Pokémon Attributes** | 38–54 | |
| · The Pokémon Statblock; HP, Strength, and Speed | 38–40 | [[Statblock do Pokémon]] |
| · Pokémon Moves (tabela de conversão p.41, efeitos comuns p.42, Type Matchups e tabela de tipos p.43) | 41–43 | [[Moves — Como Funcionam]], [[Statblock do Pokémon]] |
| · Pokémon Outside of Battle | 44 | [[Pokémon Fora de Batalha]] |
| · Spending EXP on Pokémon; Learning New Moves; Evolving Pokémon | 44–48 | [[Progressão do Pokémon]] |
| · Building a Pokémon – In-Depth; – Quick Review | 49–54 | [[Construir um Pokémon]] |
| **Pokémon Battles** | 55–70 | |
| · Initiative and Top of the Round; Using Moves – On Your Turn | 55–56 | [[Ronda de Batalha]] |
| · Clashes! | 56 | [[Clashes]] |
| · Conditions | 57 | [[Condições]] |
| · Battle Phenomena (Mega 58, Z-Moves 58, Dynamax/G-Max 59, Tera 59, Shadow 60) | 58–60 | [[Fenómenos de Batalha]] |
| · Battle Styles (Double/Triple 61, Rotation 61, Inverse 62, Battle Royale 62) | 61–62 | [[Estilos de Batalha]] |
| · Battle Loop – A Review | 63 | [[Ronda de Batalha]] |
| · Spectators – The Power of Friendship | 64 | [[Espectadores]] |
| · Catching Pokémon | 64–65 | [[Captura]] |
| · Pokémon Contests (Themes 67, Rewards 67, Poffins 68, Competing Coordinators 69, Contest Loop 70) | 65–70 | [[Concursos]] |
| **Pokémon Conquest Mode (To-Do)** | 71 | [[Conquest Mode]] |
| **Items**: Berries 72, Medicines 73, Pokéballs 74, Held Items 75–76, Evolution Items 77–78, Key Items 79, Contest Accessories 80 | 72–80 | [[Berries]], [[Medicamentos]], [[Pokébolas]], [[Held Items]], [[Itens de Evolução]], [[Key Items]], [[Acessórios de Concurso]] |
| **Scenes and Tags**: Scenes and Downtime 81–82, Downtime Actions 83, Tags (Weather 84, Environment 85, Terrain/Area 86–87) | 81–87 | [[Cenas e Downtime]], [[Tags]] |
| **Information for the Narrator**: Towns/Cities/Regions 88, Routes/Wilderness/Nodes 89, Preparing Scenes 90, Quest System 91, Preparing Combats 92, Gym Battles 92–93, Evil Teams 94–95, Rewarding Poké 96, Horde 96, Totem 97, Random Item Tables 98 | 88–98 | [[Preparar Regiões e Rotas]], [[Preparar Cenas]], [[Quests e EXP]], [[Preparar Combates]], [[Tabelas de Itens Aleatórios]] |
| **Example Maps** (Kanto, Sevii Islands, Orange Archipelago) | 99 | [[Preparar Regiões e Rotas]] |

Anomalias de paginação (sem efeito nas regras): a p.71 (Conquest) tem rodapé "Items | 71"; a p.99 (Example Maps) tem rodapé **"Move Dex | 99"** — o cabeçalho da secção que devia vir a seguir e não existe. O HB v1.0 tem o mesmo resto na sua última página ("Move Dex | 95", [[Pokémon Heroes Handbook v1.0.pdf#page=95|HB1.0 p.95]]).

## Player's Guide v1.1 — secções e onde estão
Índice nas pp.2–3. O PG declara que só tem o necessário para criar personagens, ler fichas e aprender as mecânicas, e remete para o HB para Narrador, construção de Pokémon e Itens ([[Pokémon Heroes Player's Guide v1.1.pdf#page=4|PG p.4]]).

| Secção | PG p. | Equivale a (HB v1.1) | Nota |
|---|---|---|---|
| Welcome; Art Credits; Glossary | 4–9 | pp.5–10 | [[Glossário]] |
| **Make a Trainer in 10 Minutes!** | 10 | *Design a Trainer* p.35 (com outra tabela de Atributos!) | [[Criar um Treinador]] |
| The Core Mechanic | 11 | p.37 | [[Mecânica Central]] |
| Sorry, Review the Game Real Quick? | 12 | p.36 | [[Mecânica Central]] |
| The Trainer License (Attributes 13–15, Ranks 16, EXP 17, Stress 18–19, Features/Natures 20–21, Bag 22, Classes 23–35) | 13–35 | pp.11–34 (sem a secção *Dice Pool*) | notas de Treinador |
| Pokémon Attributes (Statblock 36–38, Moves 39–41, Outside 42, EXP 43, Moves 44, Evolving 45–46) | 36–46 | pp.38–48 | notas de Pokémon |
| **OK, so how does battling work?** | 47 | *Battle Loop* p.63 | [[Ronda de Batalha]] |
| Pokémon Battles (Initiative 48, Using Moves 49, Clashes 49, Conditions 50, Phenomena 51–53, Spectators 54, Catching 54–55) | 48–55 | pp.55–60, 64–65 | notas de Batalha |
| Pokémon Contests (Themes 57, Rewards 58, Poffins 58–59, Contest Loop 60) | 56–60 | pp.65–70 (sem *Competing Coordinators*) | [[Concursos]] |
| Scenes (Scenes and Tags 61–62, Downtime Actions 63) | 61–63 | pp.81–83 (sem a lista fixa de Tags) | [[Cenas e Downtime]] |

Fora do PG: Building a Pokémon, Battle Styles, Competing Coordinators, Conquest, Itens, lista de Tags, toda a secção do Narrador e os mapas.

## Edições v1.0 (só para comparar)
- **HB v1.0** (95 pp., índice pp.2–4): 11 classes (sem Soul-Bond; o índice só lista 9 — Type Specialist e Breeder estão no texto mas não no índice), *Bag* em vez de *Bag and your first Key Item*, *A Review of Designing a Trainer* (p.34), *A Simple Overview* (p.35), *Building a Pokémon* antes de *Spending EXP* (pp.42–47), sem *Core Dice Mechanic*, sem *Conquest*, mapas na p.95.
- **PG v1.0** (63 pp.): mesmo índice do PG v1.1, com a classe chamada **Bonded** em vez de Soul-Bond.
- Todas as diferenças com efeito em [[Discrepâncias de Edição]].

## Workbook `Pokemon Heroes Move Dex.xlsx`
Sem número de versão (propriedades: autor Anthony Nguyen, criado 2025-04-07, modificado 2025-04-29; sem título/descrição). Duas folhas visíveis, sem comentários nem células fundidas.

**Folha "Move Dex"** — `A1:E773`: cabeçalho + **772 linhas** de dados (771 nomes distintos).

| Coluna | Conteúdo | Valores |
|---|---|---|
| `Name` | nome do Move | 771 distintos; **"Aura Wheel" duplicado** (linha 103, Electric, Power 5, exclusivo de Morpeko; linha 169, Fighting, Power 3, *"This Move cannot miss."* — pelo efeito parece ser o Aura Sphere, que não existe na folha); **"Brine "** com espaço final (linha 736) |
| `Type` | tipo | 18 tipos; linhas agrupadas por tipo, em ordem alfabética de tipo (Bug → Water) e, dentro de cada tipo, por nome (não é uma lista A–Z única) |
| `Power` | Power em Heroes | números `0`–`6` (535 células numéricas) e texto: `S` 215, **`S `** (com espaço; Belly Drum l.428, Wish l.581) 2, **`X`** 12, **`+X`** 8, e **`8`** 1 (Explosion, l.458 — fora da escala 0→+6 da tabela de conversão, [[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]) |
| `Accuracy ` (nome da coluna com espaço final) | dados de precisão | `0` 599; `(-)` 96; `(--)` 56; `(---)` 5; `(--F)` 7; `(-FF)` 1; `(FFF)` 4; **`X`** 4 (False Surrender, Feint Attack, Hyperspace Fury, Kowtow Cleave — todos *"cannot miss"*) |
| `Additional Effects` | texto do efeito | 497 textos distintos; **65 vazios** |

Linhas com `X`: Dragon Rage, Fissure, Sheer Cold, Crush Grip, Frustration, Guillotine, Horn Drill, Population Bomb, Return, Sonic Boom, Spike Cannon, Splash. Com `+X`: Beat Up, Comeuppance, Dragon Energy, Electro Ball, Counter, Final Gambit, Reversal, Magnitude. Significado dos valores especiais: [[Moves — Como Funcionam]].

> [!note] `(---)` não é anomalia
> As tabelas do HB escrevem a coluna *Minus Dice Added* com algarismos nas três primeiras bandas — `1` (90–95), `2` (75–85), **`3` (60–70)** — e só passam a símbolos em `(--F)`, `(-FF)`, `(FFF)` ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]], [[Pokémon Heroes Handbook v1.1.pdf#page=46|HB p.46]], [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]], verificado nas imagens das páginas). O workbook escreve as mesmas bandas como `(-)`, `(--)`, `(---)`: **`(---)` = 3 Minus Dice = banda 60–70**, valor normal da tabela (5 Moves, p.ex. [[Moves Electric#Thunder]], [[Moves Psychic#Hypnosis]]). Ver [[Moves — Como Funcionam#Accuracy]].

> [!warning] Por resolver — Power `8`
> O Power `8` do Explosion não tem linha na tabela de conversão (máximo +6, [[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]). Nenhuma fonte explica. Ver [[Moves — Como Funcionam#Valores especiais do workbook]].

**Folha "Ability Dex"** — `A1:B287`: cabeçalho (`Name`, `Ability`) + **286 linhas**, 286 nomes distintos (Adaptability → Zero to Hero). 270 textos distintos: 16 pares de Abilities partilham o mesmo texto (p.ex. Air Lock/Cloud Nine, Insomnia/Vital Spirit, Huge Power/Pure Power, Clear Body/Full Metal Body). O HB chama-lhe "Ability Dex" e diz que mostra como os autores definiram as Abilities ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]], [[Pokémon Heroes Handbook v1.1.pdf#page=50|HB p.50]]).

> [!question] Interpretação — o workbook é v1.0 ou v1.1?
> Não há versão. É de 29/04/2025, anterior ao HB v1.0, e não foi atualizado com a v1.1. Os valores da aventura e dos starters batem com ele (Tackle 1, Feint Attack 2, Wake-up Slap 2…). Trata-o como a Move Dex oficial (o HB manda consultá-la, [[Pokémon Heroes Handbook v1.1.pdf#page=54|HB p.54]]), sabendo que pode não refletir a v1.1.

## Fontes em falta (e o que bloqueiam)

> [!warning] Por resolver — o que não existe nas fontes
> 1. **Move Dex "no fim deste documento"** ([[Pokémon Heroes Handbook v1.1.pdf#page=41|HB p.41]]): o PDF acaba na p.99 (mapas) com o rodapé "Move Dex | 99"; a Move Dex só existe no `.xlsx` de abril de 2025. **Bloqueia:** saber se há uma Move Dex v1.1 (com Powers revistos para a tabela de conversão nova) e resolver as anomalias do workbook (Aura Sphere em falta — o Fighting "Aura Wheel" da linha 169 parece ser ele; Power `8` do Explosion). (`(---)` **não** é anomalia: é a banda "3" da tabela do HB, ver acima.)
> 2. **Conquest Mode (To-Do)** ([[Pokémon Heroes Handbook v1.1.pdf#page=71|HB p.71]]): só a introdução. Os novos stats (**Move Speed**) e a mecânica de **Range** não estão definidos. **Bloqueia:** jogar em Conquest Mode. Ver [[Conquest Mode]].
> 3. **Itens de evolução referidos mas não descritos:** o *Cable Link* (substitui a troca) e a *Alolan Pouch* ([[Pokémon Heroes Handbook v1.1.pdf#page=48|HB p.48]]), apesar de a p.48 dizer que "All Evolution Items are described in their section below"; não estão nas pp.77–78. **Bloqueia:** preço/Rank destes itens.
> 4. **TMs:** aparecem na ficha (caixa *TMs*), na feature *Move Tutor* do Researcher (o TM "parte" depois de ensinar, [[Pokémon Heroes Handbook v1.1.pdf#page=26|HB p.26]]), nos prémios de concurso ([[Pokémon Heroes Handbook v1.1.pdf#page=67|HB p.67]]) e nas tabelas aleatórias ([[Pokémon Heroes Handbook v1.1.pdf#page=98|HB p.98]]), mas **não há regra de TMs** (preço, Rank, se ignoram o limite de nível por Rank, quantas vezes se usam). **Bloqueia:** venda e uso de TMs.
> 5. **Campo de EXP do Pokémon:** o HB diz que "On the right side of the sheet are Type Matchups and EXP" ([[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]]), mas nenhum statblock (nem o exemplo da p.40) tem campo de EXP. Provavelmente resto de uma ficha antiga; a EXP é um pool do Treinador ([[Pokémon Heroes Handbook v1.1.pdf#page=44|HB p.44]]).
> 6. **Folhas, pregens e aventura v1.1:** não há. A Trainer's License e os pregens continuam com a Quick Reference antiga (Down + B +2, sem Clash!) e com a distribuição de Atributos 4/3/3/3/2. Ver [[Discrepâncias de Edição]].
> 7. ~~**Changelog v1.0 → v1.1:** não existe nas fontes.~~ Encontrado a 2026-12-09: o Google Doc do autor *Upcoming Changes for v1.1* (20/06/2025), na pasta pública do Drive ligada no itch.io → [[Upcoming Changes for v1.1]]. É curto (errata + lista de planos); as diferenças em [[Discrepâncias de Edição]] continuam a vir da comparação de texto.
> 8. **Poké Flute** (usada na aventura, Scene 2): não está nos Key Items do HB ([[Pokémon Heroes Handbook v1.1.pdf#page=79|HB p.79]]).
> 9. **Example Maps:** só há um mapa (Kanto + Sevii + Orange), apesar do título no plural ([[Pokémon Heroes Handbook v1.1.pdf#page=99|HB p.99]]).
> 10. **Dados de cada Pokémon:** não estão nas fontes *por desenho*: o livro assume acesso à internet (Bulbapedia, Serebii) para consultar Pokémon ([[Pokémon Heroes Handbook v1.1.pdf#page=6|HB p.6]]), e usa os stats base dos jogos para HP/Strength/Speed ([[Pokémon Heroes Handbook v1.1.pdf#page=38|HB p.38]]). Isto **é** a regra publicada, não uma lacuna. (A **tabela de tipos**, essa, está impressa como gráfico na [[Pokémon Heroes Handbook v1.1.pdf#page=43|HB p.43]] — transcrita em [[Statblock do Pokémon#Tabela de tipos (HB p.43)]].)

Referências internas que apontam para nomes errados (não falta nada, só o nome mudou): "A Review of Designing a Trainer" ([[Pokémon Heroes Handbook v1.1.pdf#page=11|HB p.11]]) = *Design a Trainer* (p.35); "Catching Tutorial" ([[Pokémon Heroes Handbook v1.1.pdf#page=55|HB p.55]], p.63) = *Catching Pokémon* (pp.64–65); "Bonded" na lista de classes ([[Pokémon Heroes Handbook v1.1.pdf#page=22|HB p.22]]) = *Soul-Bond* (p.25).

## Ligações
[[Start Here]] · [[Discrepâncias de Edição]] · [[Fichas e Trackers]] · [[Aventura Tutorial]] · [[Regras da Casa]] · [[Move Dex]] · [[Ability Dex]] · [[Questões em Aberto]]
