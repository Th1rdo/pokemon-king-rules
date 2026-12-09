# Pokémon King — rules reference (Pokémon Heroes v1.1 + house rules)

The rules the Pokémon King table plays, as Markdown notes (written in Portuguese, exported from an Obsidian vault). Use this repo as the source of truth when building tools for the game.

- **System:** [Pokémon Heroes v1.1](https://underkhoalified.itch.io/pokemon-heroes-ttrpg) by underkhoalified, a d6 success-counting dice pool TTRPG. The author's originals (Handbook and Player's Guide v1.1 and v1.0, Trainer's License, Pokémon / Partner / Contest statblocks, Party Tracker, Quest Log, the Move and Ability Dex workbook, and the tutorial adventure with pregens) are his work and are not copied here: get them free from his [itch.io page](https://underkhoalified.itch.io/pokemon-heroes-ttrpg) or his [shared Google Drive](https://drive.google.com/drive/folders/10XUc6ap4H96XCA0PTcdEXSEJi3mGAzlG). The Move and Ability Dex content is already transcribed in [`Catálogo/`](Cat%C3%A1logo).
- **House rules:** [`Regras da Casa.md`](Regras%20da%20Casa.md). Where a house rule and the book disagree, the house rule wins.
- **Start here:** [`Start Here.md`](Start%20Here.md) has a task index ("how do I build a trainer", "how does a Move resolve", …).

## Where things are

| Folder / file | What it covers |
|---|---|
| `Núcleo/Mecânica Central.md` | Dice pool: d6 per Attribute, (+) d8, (−) d4, Successes, Failures, Critical |
| `Treinador/` | Trainer creation, Attributes and Skills, Classes, Natures, Ranks and EXP, Stress |
| `Pokémon/` | Building a Pokémon (HP / Strength / Speed from base stats), statblock, Moves, progression, Pokémon outside battle |
| `Batalha/` | Battle round, capture, Clashes, conditions, battle styles, Mega/Z/Dynamax/Tera, spectators |
| `Catálogo/` | **Move Dex** (index) and one file per type with every Move's Heroes Power, Accuracy and effect; **Ability Dex** |
| `Itens/` | Pokéballs, medicine, berries, held items, key items, evolution items, contest accessories (prices in Poké = ¥) |
| `Cenas/` | Scenes, Downtime actions, Tags (weather, terrain…) |
| `Narrador/` | Preparing scenes, combats (NPC Tactics, gym leaders, teams, rewards), regions and routes, quests and EXP, random item tables |
| `Concursos.md`, `Conquest Mode.md` | Contests; Conquest Mode (unfinished in the book) |
| `Glossário.md` | Glossary of official terms |
| `Discrepâncias de Edição.md`, `Fontes e Edição.md` | Where the books disagree and which version wins; source map |
| `Questões em Aberto.md` | Gaps the books leave open |
| `Fontes/Upcoming Changes for v1.1.md` | The author's v1.1 changelog |
| `Materiais/` | Sheets and trackers; the tutorial adventure |

## Reading the notes
- `[[Note name]]` and `[[Note#Section]]` are Obsidian links to another file in this repo (by file name).
- Links like `[[Pokémon Heroes Handbook v1.1.pdf#page=22|HB p.22]]` are page citations into the original books (HB = Handbook v1.1, PG = Player's Guide v1.1).
- Callouts: `[!example]` published example · `[!question]` our interpretation · `[!info] Narrador decide` left to the GM · `[!warning]` not covered by the books · `[!danger]` the books contradict each other.

## Quick numbers (house rules included)
- **Check:** roll d6 = Attribute (max 6), +1 (+)d8 per positive Skill point, (−)d4 for a Skill at −1; max 4 (+) and 4 (−). 4+ on d6/d8 = Success; 1 on d6/d4 = Failure (cancels a Success); d8 never fails, d4 never succeeds. Pass = ≥1 net Success. Critical = a d8 shows 8 and no die shows 1.
- **Trainer:** Heart (Body, Mind, Cool), Nimble (Catch, Dex, Str), Research (Bio, Lore, Search), Soul (Charm, Lead, Guile), Tactics (no Skills; rolls all Pokémon Moves). Start **4,3,2,2,1** (official v1.1), Skills four at 1 and two at −1, Stress threshold 3, ¥2000.
- **Ranks:** Bronze/Silver/Gold/Platinum/Diamond/Emerald/Master → Active Pokémon 3/4/5/6/6/6/6 → max Move level learnable 20/30/40/50/75/90/100.
- **Pokémon:** HP = max(base HP, Def, SpDef) ÷ 10 rounded down, min 3 (up to 5 increases, cap 30). Strength from max(Atk, SpAtk): 1–89 +0, 90–119 +1, 120–149 +2, 150+ +3. Speed from base Speed: 1–79 +0, 80–110 (+), 111+ (++). Up to 4 Moves, 1 Ability. No levels.
- **Damage:** net Successes + Power + Strength (min 1 with ≥1 Success); STAB = 1 Success already in the pool; type matchups +1/−1, double +3/−3, immune X; Critical +3.
- **Encounters:** Search for Wild Pokémon = Research + Search; +5 on the area's d100 per net Success (cap 100).
