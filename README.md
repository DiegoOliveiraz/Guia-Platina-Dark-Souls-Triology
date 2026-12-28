# Dark Souls — Trilogia de Platina (I, II e III)

Portal com os guias de platina de **Dark Souls Remastered**, **Dark Souls II: Scholar of the First Sin** e **Dark Souls III** — versões de PS4, jogáveis no PS5 por retrocompatibilidade — tudo em um único arquivo HTML, sem instalação, servidor ou conexão com a internet. São **122 troféus** no total (41 + 38 + 43), cada guia no mínimo de runs possível:

- **Dark Souls Remastered:** 41 troféus, platina em 2,5 runs (NG, NG+ e o começo do NG++ pelas almas de Sif).
- **Dark Souls II: Scholar of the First Sin:** 38 troféus, platina em **2,5 runs** (NG completo, NG+ completo pelas almas antigas e NG++ só até comprar as 3 magias do Wellager no Castelo de Drangleic).
- **Dark Souls III:** 43 troféus, platina em **exatamente 3 runs** (um final com troféu por jornada e os anéis +1/+2/Life Ring +3).

## Funcionalidades

- **Três guias em um só lugar:** troque de jogo pelas abas, cada uma com a cor, a arte oficial e o progresso do jogo.
- **Hero com capa oficial** de cada jogo, troféus, mínimo de runs, porcentagem do checklist e perdíveis pendentes.
- **Só o que falta:** botão que esconde os itens já marcados e as fases completas.
- **Perdíveis:** lista explícita por jogo (não é mais detecção por palavra-chave), com destaque, filtro próprio e contador de pendentes.
- **Selo de Platina:** ao chegar a 100% do guia, a aba ganha o selo e aparece uma tela de comemoração.
- **Progresso salvo no navegador** (`localStorage`), separado por jogo. As correções de dezembro/2026 preservaram os IDs existentes: quem já tinha progresso marcado não perde nada (itens novos entram no fim das fases).
- **Exportar e importar JSON** por jogo, para backup ou troca de navegador.
- **Busca**, **imprimir / PDF** e layout **responsivo** para celular.
- **Aba Top 10 armas** em cada jogo: armas top tier de PvE no teto de dano, com a build pronta (onde pega, build e por que é top), classe inicial recomendada, presente e o veredito sobre começar de Deprived (o pelado). É lista informativa, sem checkbox, então não mexe no progresso.
- **Tudo em português:** lugares, chefes, itens, armas, magias, anéis, pactos, gestos e troféus com os nomes oficiais da localização PT-BR dos jogos (dezembro/2026), para acompanhar jogando em português.
- **Ícone do site:** fogueira com espada fincada nas cinzas, em SVG embutido.

## Auditorias

- **Novembro/2026:** os três guias conferidos contra as listas de troféus e fontes comunitárias; o guia do DS3 foi refeito no layout do DS1/DS2. Detalhes em `Relatorio_Auditoria.md`.
- **Dezembro/2026:** reauditoria completa do DS2 e do DS3 item a item, focada em platinar no mínimo de runs. As listas estavam certas nome a nome, mas a rota tinha itens impossíveis na ordem escrita e passos faltando (DS2: 22 correções; DS3: 18 correções) — todas aplicadas. Relatórios completos em `Auditoria_DS2.md` e `Auditoria_DS3.md`, resumo no fim de `Relatorio_Auditoria.md`. Na mesma leva, o portal ganhou a cara nova no padrão do guia de platina de Phantom Blade Zero.

## Como usar

1. Abra o arquivo `index.html` (cópia idêntica de `Portal_Dark_Souls_Platina.html`).
2. Abra no navegador.

Online: https://diegooliveiraz.github.io/Guia-Platina-Dark-Souls-Triology/

## Observações

- O progresso fica salvo no navegador e no endereço em que o arquivo foi aberto. Outro navegador, outro endereço ou dados limpos começam do zero, então use **Exportar JSON** para backup.
- O 100% do portal é do checklist do guia, não do troféu real do jogo. Confira a lista de troféus do console antes de dar a platina como fechada.
- No DS2 Scholar, as magias das DLCs **contam** para os troféus de magia. No DS1 e no DS3, DLC não tem troféu nem entra nas coleções.

## Tecnologias

HTML, CSS e JavaScript puros, sem dependências e sem etapa de build. As artes oficiais dos três jogos vão embutidas no arquivo.

## Aviso

Projeto de fã, sem vínculo com FromSoftware ou Bandai Namco. Dark Souls, os nomes relacionados e as artes oficiais pertencem aos seus respectivos donos.
