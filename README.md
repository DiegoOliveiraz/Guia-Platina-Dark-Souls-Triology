# Portal de Platina — Dark Souls I, II e III

Portal com os guias de platina de **Dark Souls Remastered**, **Dark Souls II: Scholar of the First Sin** e **Dark Souls III**, tudo em um único arquivo HTML. Cada jogo tem sua própria aba, cor e ilustração. Não precisa de instalação, servidor ou conexão com a internet.

## Funcionalidades

- **Três guias em um só lugar:** troque de jogo pelas abas coloridas ou pelo seletor.
- **Tema por jogo:** dourado/âmbar (DS1), verde-azulado (DS2) e laranja/vermelho (DS3), com ilustrações em SVG.
- **Progresso nas abas:** porcentagem de cada jogo sempre visível.
- **Só o que falta:** botão que esconde os itens já marcados e as fases completas.
- **Perdíveis:** itens que podem ser perdidos ganham destaque, com filtro próprio e contador de pendentes. A detecção é feita por palavras-chave do texto, então revise os resultados.
- **Selo de Platina:** ao chegar a 100% do guia, a aba ganha o selo e aparece uma tela de comemoração.
- **Progresso salvo no navegador** (`localStorage`), separado por jogo.
- **Exportar e importar JSON** por jogo, para backup ou troca de navegador.
- **Busca**, **imprimir / PDF** e layout **responsivo** para celular.

## Auditoria (novembro/2026)

Os três guias foram conferidos contra as listas de troféus e fontes comunitárias. O resultado, as correções e as fontes estão em `Relatorio_Auditoria.md`. O guia do DS3 foi refeito no mesmo layout do DS1 e DS2 (o progresso antigo do DS3 não migra).

## Como usar

1. Abra o arquivo `index.html` (cópia idêntica de `Portal_Dark_Souls_Platina.html`).
2. Abra no navegador.

Para publicar online, ative o **GitHub Pages** em *Settings → Pages* e use o arquivo como `index.html`.

## Observações

- O progresso fica salvo no navegador e no endereço em que o arquivo foi aberto. Outro navegador, outro endereço ou dados limpos começam do zero, então use **Exportar JSON** para backup.
- O 100% do portal é do checklist do guia, não do troféu real do jogo. Confira a lista de troféus do console antes de dar a platina como fechada.
- O guia do DS3 cobre só o jogo base. As DLCs não têm troféus.

## Tecnologias

HTML, CSS e JavaScript puros, sem dependências e sem etapa de build.

## Aviso

Projeto de fã, sem vínculo com FromSoftware ou Bandai Namco. Dark Souls e os nomes relacionados pertencem aos seus respectivos donos.
