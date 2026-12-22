# Relatório de auditoria — Portal Dark Souls (PS4)
Data: 15/11/2026. Método: o guia embutido de cada jogo foi decodificado, lido por inteiro e comparado com as fontes listadas no pedido. Fontes que bloquearam acesso automático (PlayStationTrophies, Steam) foram substituídas por equivalentes e estão indicadas abaixo.

## 1. Situação por guia
| Jogo | Situação antes | Situação agora |
|---|---|---|
| DS1 Remastered | Quase completo; 1 erro de contagem, 3 lacunas de detalhe | Corrigido + aba nova com os 41 troféus |
| DS2 SotFS | Completo nos 38 troféus e nas listas de magias; faltava detalhe de origem | Corrigido; origem de cada uma das 106 magias; tabela de trocas do Straid |
| DS3 | Fraco: 39 de 43 troféus, listas genéricas, erros em missões | Reconstruído no layout do DS1/DS2 |

## 2. Troféus conferidos
DS1: 41/41 (todos já tinham requisito no guia). DS2: 38/38. DS3: 43/43 (4 estavam ausentes da conferência: Enkindle, Embrace the Flame, Untended Graves, Archdragon Peak).

## 3. Categorias completas
- DS1: 24 feitiçarias, 19 piromancias, 23 milagres (nomes batem 1 a 1 com a Fextralife), 9 pactos, 10 troféus de arma, chefes, finais.
- DS2: 31 feitiçarias, 28 milagres, 24 piromancias, 23 maldições, 20 gestos, 9 pactos, 38 troféus (wiki.gg e Fextralife).
- DS3: 18 chefes, 8 pactos, 15 infusões, estrutura 70+21+16 = 107 anéis.

## 4. Categorias incompletas (antes)
- DS1: checklist de troféus inexistente; origem de Resist Curse errada.
- DS2: origem das magias ausente; Benhart com chefes incompletos; Soothing Sunlight sem origem.
- DS3: sem lista de anéis, gestos com nomes duplicados em dois idiomas, sem plano de ciclos.

## 5. Erros encontrados
1. DS1: o guia dizia que o Firekeeper lista 47 armas do Knight's Honor. O Firekeeper lista 49 (inclui Gargoyle Tail Axe e Izalith Catalyst); a Fextralife lista 47; a Steam 50. Texto corrigido.
2. DS1: Resist Curse atribuído a "drop de Pisaca". A wiki só lista a compra com Ingward.
3. DS1: Leeroy sem condições de invasão (humano, Lordvessel, Nito vivo).
4. DS2: Benhart sem Giant Lord e Nashandra como chefes elegíveis; Throne Watcher/Defender não contam.
5. DS3: prazo de Yoel ("antes das Catacumbas") estava errado; o certo é antes dos Vigilantes do Abismo.
6. DS3: ritual de Anri apontado em "túmulo em Anor Londo"; o local é a sala circular antes do elevador de Anor Londo.
7. DS3: o texto dizia que variantes +3 de anéis ficam fora; o Life Ring +3 do NG++ conta.
8. DS3: faltava o conflito Sirris x Proper Bow, a regra de nunca contar a Anri onde Horace está, e o requisito de 8 Dark Sigils.
9. DS3: "Deep Soul e Great Deep Soul" como recompensa de pacto; só Great Deep Soul (Aldrich Faithful rank 1).

## 6. Perdíveis
Confirmados e documentados: DS1 Dusk (Broken Pendant), Leeroy/Grant/Sanctus, Seath (cauda), Kaathe (Lordvessel). DS2 Gathering of Exiles (Licia), Benhart, Lucatiel. DS3: Yoel (5 escolhas), Anri/Horace, Peregrino, Sirris x Heysel, Yuria, 6 anéis (Untrue Dark/White, Silvercat e 3 trocas de alma por jornada).
Observação: o portal detecta perdíveis por palavras-chave (heurística). Itens novos usam essas palavras, mas revise o contador.

## 7. Alterações
- DS1: textos corrigidos no lugar (ordem e ids preservados, progresso salvo continua válido) + aba "Troféus (41)".
- DS2: textos corrigidos; arrays de magias agora com origem; tabela Straid; alternativa online às 3 magias de Wellager.
- DS3: guia novo, mesmo layout do DS2, 10 abas; 96 magias nominais, 107 anéis, 33 gestos e 43 troféus como itens marcáveis.
- Portal: removido o CSS especial que só o DS3 recebia.
**Atenção:** o progresso do DS3 anterior não migra (a estrutura mudou por completo). Se já marcou algo, exporte antes de substituir e remarque.

## 8. Pendências (terceira rodada: todas fechadas)
Nenhum item do guia está mais marcado como "pendente de verificação". O que foi decidido:
- DS3 pactos: Sacred Oath (Guerreiro da Luz Solar rank 1, 10 medalhas), Great Lightning Spear (rank 2, 30), Darkmoon Blade (Lâminas da Lua Negra rank 2, 30 Proof of a Concord Kept), Warmth (Criadores de Montes rank 2, 30 Vertebra Shackles), Great Deep Soul (Devotos de Aldrich rank 1). Fontes: Prima, TrueTrophies, Fextralife, FandomSpot.
- DS3 piromancias: 27. O datamine lista 28, mas Combustion existe sem nenhuma origem no jogo. Esta reconciliação é uma inferência (28 menos 1 sem origem = 27 das fontes), por isso a nota no guia a explica.
- DS3 Hunter's Ring: topo da cúpula do Grande Arquivo (datamine + Gamerguides).
- DS2 McDuff: 14.000 almas em reforços bastam (relatos Steam e PSN); um site antigo cita 50.000. O guia diz para continuar gastando se não sair.
- DS1 Leeroy: humano, Lordvessel posta no altar de Firelink, Nito vivo (Fextralife, Dark Souls Wiki, Giant Bomb).
- DS1 Knight's Honor: as fontes concordam no total (47) mas não nos itens. Regra segura adotada: obter os 50 (cobre Gargoyle Tail Axe, Izalith Catalyst e Demon's Catalyst).
- Ressalva de fonte: locais de magias e anéis do DS3 vêm do datamine do randomizer Archipelago (descrições em inglês); contagens batem com Game Checklists e TrueAchievements.

## 8b. Auditoria das brasas do DS1 (pedido do Diego, 16/11/2026)
- Eram 10 brasas na lista, todas corretas, mas a rota só citava 5. Faltavam na rota: Enchanted Ember (Darkroot Garden), Dark Ember (Painted World, Annex Key), Large Divine Ember (Tomb of the Giants) e Chaos Flame Ember (Demon Ruins). Todas foram acrescentadas à fase certa.
- Erros corrigidos: a rota dizia para pegar a Large Flame Ember depois de Ceaseless Discharge, mas ela fica no caminho esquerdo antes do fog gate (a que vem depois do chefe é a Chaos Flame Ember). A Very Large Ember estava antes de drenar New Londo, mas só é acessível depois de baixar a água. A Large Magic Ember está no baú da arena de Seath (não "Crystal Cave").
- Cada troféu de aprimoramento agora lista as brasas que exige e o ferreiro. A Lightning Weapon não usa brasa.
- Observação da Fextralife: as brasas não passam para o NG+.
- Fonte: Fextralife (Embers), Giant Bomb, RPG Site e GamesRadar para conferência cruzada.

## 9. Fontes usadas
- DS1: Fextralife (troféus, Knight's Honor, Wisdom of a Sage, Bond of a Pyromancer, Prayer of the Maiden), Firekeeper (guia e Knight's Honor), Fextralife (invasores/Paladin set).
- DS2: Fextralife (troféus), wiki.gg Spells e Gestures, Fextralife (Old Souls).
- DS3: Game Checklists (troféus, finais, missables, anéis), Fextralife (troféus, gestos), TrueAchievements (34 feitiçarias), datamine Archipelago (magias, anéis NG+/NG++, shards), Gamerguides e giga.de.
- Não acessadas (bloqueio): PlayStationTrophies, Steam, PSN Tracker (parcial).

## 10. Reauditoria de dezembro/2026 — DS2 e DS3 no mínimo de runs

Data: 22/12/2026. Pedido: conferir se os checklists do DS2 e do DS3 (versões de PS4 jogadas no PS5) estão 100% corretos para platinar no mínimo de runs possível, e dar cara nova ao portal no padrão do guia de platina de Phantom Blade Zero. O DS1 já estava platinado pelo autor e só recebeu o visual novo, sem mexer no conteúdo. Relatórios completos: `Auditoria_DS2.md` e `Auditoria_DS3.md`.

### Veredito
As listas estavam certas nome a nome nos dois jogos (DS2: 38 troféus, magias 31/28/24/23 com DLC do Scholar, 20 gestos, 9 pactos; DS3: 43 troféus, magias 34/27/35, 107 anéis 70/21/16, 33 gestos, 15 infusões, 8 pactos). O problema era a rota: itens impossíveis na ordem escrita e passos obrigatórios faltando, com risco real de run extra. Foram aplicadas 22 correções no DS2 e 18 no DS3, todas com texto pronto dos relatórios.

### Correções mais graves aplicadas
- DS2: quest do Navlaan com os 4 pedidos sem matar ninguém (e conclusão só após mapa completo + Aged Feather); Curious Map com as 8 chamas (a 8ª é Throne Watcher/Defender no Scholar); aviso de não falar com Lucatiel em Aldia's Keep antes das 3 vitórias; nova fase 11 com Giant Lord, Throne, Nashandra, Aldia e limpeza pós-créditos; Lost Sinner e invocação da Lucatiel na rota; Souls of a Giant listadas antes do Vendrick; Token of Fidelity/Spite e Petrified Egg nos lugares e tempos reais; chaves das 3 DLCs; farm offline de Sunlight Medals e Mad Warrior; atalho do Shrine of Winter com 3.000.000 de almas no NG++.
- DS3: Mound-makers antes de o Greatwood quebrar o chão; Orbeck com 10 de Inteligência e pergaminho antes dos Vigilantes; Aldrich inserido na rota; McDonnell/Yorshka depois de Pontiff; Sirris termina após Aldrich e equipar Rosaria's Fingers também quebra a linha dela; Proper Bow com a invasão prévia da Heysel; linha do Leonhard completa (Obscuring Ring com 10 Pale Tongues, Bountiful Sunlight); conflito Stray Demon distribuído (NG Havel's Ring, NG+ Boulder Heave); Siegward libertado antes de Yhorm; tabela de farming offline de pactos; locais de pergaminhos/tomos (sombrios só para Karla), coals e aviso de não trocar Undead Bone Shard com o corvo; Yuria invocada é opcional, não requisito.

### Planos de runs mínimas confirmados
- DS2: **2,5 runs** — NG completo com todos os perdíveis, NG+ completo pelas 4 almas antigas e término do jogo, NG++ só até o Wellager no Castelo de Drangleic (Bonfire Ascetic não libera o estoque dele).
- DS3: **exatamente 3 runs** — NG Usurpação + Sirris completa + Havel's Ring; NG+ The End of Fire + Proper Bow + Boulder Heave + 21 anéis; NG++ To Link the First Flame + 16 anéis. Nada força uma 4ª run com as correções.

### Portal
- Cara nova no padrão Phantom Blade: hero com arte oficial de cada jogo (embutida no arquivo, continua offline e em arquivo único), estatísticas (troféus, mínimo de runs, % do checklist, perdíveis pendentes), abas com progresso e guias internos harmonizados.
- Perdíveis deixaram de ser detectados por palavra-chave: agora é lista explícita por jogo (DS1 32 itens, DS2 30, DS3 43).
- Progresso preservado: nenhum ID de checkbox foi removido ou deslocado; textos foram corrigidos no lugar e itens novos entraram no fim das fases/listas (DS2 295 → 303 itens; DS3 394 → 404). Exportar/importar JSON e chaves de `localStorage` inalterados.
- Testes: sintaxe JS, renderização dos três guias (335/303/404 itens, IDs únicos), troca de abas e hero, contagem de perdíveis com a lista nova e conferência de que o guia do DS1 embutido ficou byte a byte igual. A validação visual final é do autor no aparelho dele.
