---
tags: [rule-system, pokemon-heroes]
aliases: [Start Here, Começar aqui, Regras, Rules, Pokémon Heroes, Sistema de regras]
fontes: ["HB v1.1", "PG v1.1", "Move Dex.xlsx", "fichas e tutorial"]
---
# Start Here — Pokémon Heroes (regras da mesa)

> Referência das regras do **Pokémon Heroes**, o sistema que a mesa do Pokémon King joga (decisão D179 em [[DECISÕES]], nota fora desta pasta: `Arquivo/Loop/DECISÕES.md` — "O sistema da mesa é o Pokémon Heroes; a captura segue o Handbook v1.1"). Edição: **Handbook v1.1 + Player's Guide v1.1** (2026), com o workbook **Move Dex** (folhas *Move Dex* e *Ability Dex*). A v1.0 só serve para comparação. Fontes, versões e como citar: [[Fontes e Edição]]. Os originais estão em `rule system/Fontes/`.

## Como usar isto (para o Claude e para o Narrador)
1. Encontra a pergunta na tabela de baixo e abre a nota indicada. Cada mecânica tem **uma** nota principal; as outras só resumem e ligam.
2. Segue as ligações até à regra exata e **cita a fonte** que está ao lado da regra (link clicável para a página do PDF, ou workbook › folha › linha).
3. Lê os rótulos: `[!example]` = exemplo publicado · `[!question] Interpretação` = leitura nossa · `[!info] Narrador decide` = o livro deixa ao Narrador · `[!warning] Por resolver` = as fontes não dizem · `[!danger] Discrepância` = as fontes discordam (vale o **HB v1.1**, salvo indicação). Regras do Pokémon King: só em [[Regras da Casa]].
4. **Nunca preenchas buracos com os jogos de vídeo ou com outro RPG.** Os únicos sítios onde se consultam os jogos são os que o próprio livro manda (tabela de tipos, stats base para construir um Pokémon, alvos de Moves de área — ver [[Construir um Pokémon#O que o livro manda consultar fora (regra publicada)]]). Se não houver resposta, diz que está em [[Questões em Aberto]].

## Como se joga (em 1 minuto)
- **Papéis:** os jogadores são **Treinadores** (PCs); o **Narrador** é o mestre ([[Glossário]]).
- **Dados:** para tudo o que pode falhar há um **Check**: rolas tantos **d6** quanto o **Attribute** (Heart, Nimble, Research, Soul, Tactics), juntas **(+) d8** pela **Skill** e pela situação, e **(−) d4** por penalizações. **4+ = Success**, **1 = Failure** (anula um Success); o d8 não falha, o d4 não acerta. Passas com **≥1 Success** líquido, salvo se o Narrador pedir mais. Um (+) com **8** e nenhum **1** no pool = **Critical**. Máx. 6d6, 4(+), 4(−) → [[Mecânica Central]].
- **Treinador:** 5 Attributes, 12 Skills, uma **Nature**, um **Key Item**, uma **Trainer Class** com Features por **Trainer Rank** (Bronze → …), **Stress** (Threshold 3; o 4.º Stress = Knocked Out), **EXP** → [[Criar um Treinador]].
- **Pokémon:** não rolam atributos próprios. Têm **HP**, **Strength** (dano extra), **Speed** (dá (+)), tipos, até 4 **Moves** e uma **Ability**. Os Moves usam o **Tactics do Treinador** → [[Statblock do Pokémon]], [[Moves — Como Funcionam]].
- **Batalha:** Initiative 1d6 por Treinador → em cada ronda há o **Top of the Round** (itens, captura, trocar, fugir, prioridade) → depois cada Treinador manda um Move por ordem. Um Move acerta com ≥1 Success; **dano = Successes + Power + Strength** (mín. 1), mais ajustes de tipo → [[Ronda de Batalha]].
- **Fora de batalha:** o jogo é uma série de **Scenes** com **Tags** (clima, ambiente, terreno); entre cenas há **Downtime Actions** (Forage, Train, Rest…). A EXP vem de **Quests** → [[Cenas e Downtime]], [[Quests e EXP]].

## Índice por tarefa

### Criar e evoluir personagens
| Pergunta | Vai a |
|---|---|
| "Como construo um Treinador?" | [[Criar um Treinador]] (passos + ficha) → [[Atributos e Perícias]], [[Features e Natures]], [[Classes de Treinador]], [[Criar um Treinador#Passo 4 — Primeiro Key Item]] |
| Que faz a minha Class / quando ganho a próxima Feature? | [[Classes de Treinador]] (secção por Class) · [[Ranks e EXP]] |
| Subir de Rank, ganhar e gastar EXP do Treinador | [[Ranks e EXP]] · fim de sessão: [[Quests e EXP]] |
| Stress: sofrer, recuperar, Knocked Out, Stress Moves (Call Out, Down + B, Clash!…) | [[Stress]] |
| Construir um Pokémon (HP, Strength, Speed, Moves, Ability) | [[Construir um Pokémon]] → [[Statblock do Pokémon]] |
| Desenhar um **Pokémon original (fakemon)** do Pokémon King | [[Construir um Pokémon#Usar para Pokémon originais (fakemon)]] |
| Gastar EXP no Pokémon, aprender Moves, evoluir | [[Progressão do Pokémon]] · [[Itens de Evolução]] |
| Preencher uma ficha / que campo é este? | [[Fichas e Trackers]] |

### Num turno de batalha
| Pergunta | Vai a |
|---|---|
| "Que pode este Pokémon fazer no seu turno?" | [[Ronda de Batalha#4. O teu turno — Using Moves]] (e [[Ronda de Batalha#3. Top of the Round]] para itens, captura, trocar, fugir, prioridade) |
| Ordem da ronda, Initiative, empates, desmaios, fim da batalha | [[Ronda de Batalha]] (o Battle Loop oficial está na secção 10) |
| "Como se resolve este Move?" | entrada exata em [[Move Dex]] → `[[Moves <Type>#<Move>]]` → regra geral em [[Moves — Como Funcionam]] → o texto do Move ganha à regra geral |
| Power `S`, `X`, `+X`, Accuracy `(--F)`, prioridade, multi-hit, crit, chance de condição | [[Moves — Como Funcionam]] |
| Que faz esta Ability? | [[Ability Dex]] · regras gerais: [[Moves — Como Funcionam#Abilities]] |
| Fraquezas/resistências, ATK/DEF ±2 | [[Statblock do Pokémon#Type Matchups]] · [[Statblock do Pokémon#Stat Changes (ATK e DEF)]] |
| Responder a um ataque com outro ataque | [[Clashes]] |
| Burn, Paralysis, Sleep, Confusion… | [[Condições]] |
| Mega, Z-Move, Dynamax, Tera, Shadow | [[Fenómenos de Batalha]] |
| Double/Triple, Rotation, Inverse, Battle Royale | [[Estilos de Batalha]] |
| Quem está a assistir pode ajudar? | [[Espectadores]] |
| Capturar um Pokémon | [[Captura]] · [[Pokébolas]] |
| Depois da captura: ficha, HP, Moves, onde fica o Pokémon | [[Construir um Pokémon]] (o Narrador faz a ficha) · [[Captura#Casos especiais]] · limite de Active Pokémon em [[Ranks e EXP#Trainer Ranks]] |
| Tabela de tipos (fraquezas/resistências, tipo duplo +3/−3) | [[Statblock do Pokémon#Tabela de tipos (HB p.43)]] |
| Usar itens em batalha / Held Items | [[Medicamentos#Regras gerais dos itens]] · [[Held Items]] · [[Berries]] |

### Fora de batalha
| Pergunta | Vai a |
|---|---|
| Pedir um Check (qual Attribute/Skill, quantos Successes) | [[Mecânica Central]] · [[Atributos e Perícias]] |
| Cenas, Downtime Actions (Forage, Search for Wild Pokémon, Shop, Heal Up, Rest, Train, Increase HP, Learn a Move, Travel) | [[Cenas e Downtime]] |
| Clima, ambiente, terreno | [[Tags]] |
| Concursos (Contests), Poffins | [[Concursos]] · [[Acessórios de Concurso]] |
| Pokémon fora de combate (uso no mundo) | [[Pokémon Fora de Batalha]] |
| Comprar/vender, preços | [[Medicamentos]], [[Pokébolas]], [[Held Items]], [[Berries]], [[Key Items]] |

### Para o Narrador
| Pergunta | Vai a |
|---|---|
| "Como preparo uma sessão de exploração?" | [[Preparar Regiões e Rotas#Como preparar uma sessão de exploração (checklist)]] → [[Preparar Cenas]] → [[Tags]] → [[Cenas e Downtime]] |
| Cidades, rotas, Nodes, mapas | [[Preparar Regiões e Rotas]] |
| Quests e quanto EXP dar | [[Quests e EXP]] |
| Preparar combates: NPCs, Gym Leaders, Evil Teams, Horde, Totem, recompensas em Poké | [[Preparar Combates]] |
| Loot aleatório (d100) | [[Tabelas de Itens Aleatórios]] |
| Correr a aventura introdutória | [[Aventura Tutorial]] |
| Conquest Mode | [[Conquest Mode]] (o livro deixou-o por fazer) |

### Fontes, dúvidas e campanha
| Pergunta | Vai a |
|---|---|
| Que ficheiro diz o quê, que versão, como citar | [[Fontes e Edição]] |
| As fontes contradizem-se | [[Discrepâncias de Edição]] |
| O livro não responde / o Narrador decide | [[Questões em Aberto]] |
| Exemplos completos passo a passo (criação, turno de combate, Downtime) | [[Exemplos Resolvidos]] |
| Regras próprias do Pokémon King (Safari, encontros por rota, santuários…) e conflitos com o Heroes | [[Regras da Casa]] |
| Termos oficiais | [[Glossário]] |

## Desenhar conteúdo do Pokémon King que funcione com o sistema
- **Fakemon:** segue [[Construir um Pokémon]] e marca o que o Narrador tem de decidir (stats base, Moves por Rank, custo de evolução). Moves novos: usa a tabela de conversão e os efeitos comuns de [[Moves — Como Funcionam]]; mantém Power 0→+6.
- **Encontros e rotas:** [[Preparar Regiões e Rotas]] + [[Captura]] (Catching Difficulty por fase de evolução) + as regras da casa de [[Regras da Casa#2. Exploração e captura]].
- **Combates de história (Gyms, vilões, Totems):** [[Preparar Combates]].
- **Recompensas e economia:** preços nas notas de [[Medicamentos|Itens]], Poké de batalha em [[Preparar Combates#Rewarding Poké]]. Atenção: notas antigas do vault usam níveis de Pokémon e ¥ numa escala dos jogos — ver [[Regras da Casa#7. Conflitos com o sistema (lista)]].

## Mapa da pasta
- `Núcleo/` dados · `Treinador/` personagens · `Pokémon/` Pokémon e Moves · `Batalha/` combate e captura · `Cenas/` exploração · `Narrador/` preparação · `Itens/` · `Catálogo/` Move Dex (por tipo) e Ability Dex · `Materiais/` fichas e tutorial · `Fontes/` PDFs e workbook originais.
- Notas soltas: [[Concursos]], [[Conquest Mode]], [[Glossário]], [[Fontes e Edição]], [[Discrepâncias de Edição]], [[Regras da Casa]], [[Questões em Aberto]], [[Exemplos Resolvidos]].
