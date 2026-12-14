# AGENTS.md · Campana, o design system da So+ma

Leia isto primeiro. Vale para qualquer IA (Claude, Claude Design, IA do Figma, Claude Code), para quem está começando e para qualquer produto do ecossistema So+ma: o Campana é white label, com um núcleo que não depende de produto e módulos opcionais por funcionalidade.

## Ordem de leitura

1. Este arquivo.
2. `tokens.json`: a única fonte de cor, espaço, raio, tamanho e texto. Nenhum valor cru fora dele.
3. `decision-map.md`: ache a necessidade da tela e o componente que a resolve.
4. `components/<Nome>/README.md` do componente que for usar: leia **Usar para**, **Nunca** e **Verificado por** antes de tudo.
5. `8-para-qualquer-produto.md`: as camadas (fundamentos, núcleo, módulos) e como adotar em um produto novo.
6. `1-gerar-telas-com-ia.md` (processo e índice) e `2-padroes-de-tela.md` (como cada tela fecha).
7. `7-regras-e-verificacoes.md`: regras com ID, o que o script confere e o que ainda é revisão humana.

## Regras de tela (04/12)

- Espaçamento entre blocos: 8, 16, 24 ou 32; o 4 só entre título e linha de apoio.
- Botão grande 56 de altura, médio 48, 24 nas laterais. Dois lado a lado dividem a largura.
- Texto nunca passa por baixo de ícone: quebra em até duas linhas e a linha cresce.
- Traço de ícone nas telas: 1,25 até 12 px; 1,5 até 24 px; 1,75 acima.
- Sem ícone em botão com texto, título de cartão ou como enfeite.
- Item indisponível: cartão a 45% de opacidade, sem toque e sem etiqueta.

## Regras de composição

- **CMP-01** Só use componentes que têm contrato (README com Usar para, Nunca e Verificado por).
- **CMP-02** Não crie variante. Se a necessidade não cabe nas variantes que existem, é peça nova (CMP-03).
- **CMP-03** Peça nova entra rotulada `##Nome##` com quatro dados: nome, tarefa que resolve, motivo de não caber no que existe e origem (tela do Figma ou pedido). Sem os quatro, não entra.
- **CMP-04** Não mude o desenho de um componente por `className` ou `style`: cor, raio, altura e espaço vêm das props e dos tokens.
- **CMP-05** Toda tela tem um só cabeçalho (`Header`): título centralizado, mesma altura, voltar em círculo à esquerda e, à direita, só a ajuda (`?`) no Início e nas telas do cadastro; nas demais telas não há ação à direita. Título grande à esquerda não existe.
- **CMP-06** Ícone em lista aparece uma vez, no título da seção, e não em cada item. Se todos os itens teriam o mesmo ícone ou um escolhido sem critério, não use; mantenha só quando o desenho diferencia o item (materiais). Seta de linha só quando a linha inteira leva a outra tela. Passou de 5 ícones de conteúdo na tela, revise.
- **CMP-07** Cada contexto tem uma folga fixa, igual dos quatro lados: tela 20, folha 20, cartão 16, campo e busca 20 nas laterais, chip 12 (16 em chip de status), barra de abas 8. Texto nunca tem folga diferente à esquerda e à direita nem encosta na borda. Texto que não cabe quebra em outra linha (largura do bloco fixa, altura automática). Rótulo e valor de campo alinham à esquerda, na mesma margem. Título de folha usa o estilo de 22px.
- **CMP-08** Espaço entre elementos, na base de 4 e 8: título → subtítulo 8; rótulo → valor do campo 4; itens dentro de cartão 8 a 12; título da folha → primeiro cartão 8 a 12; entre blocos 16 (24 entre seções da tela); cabeçalho → formulário 32. Subtítulo nunca encosta no cabeçalho.
- **CMP-09** Campanha de pontos aparece uma vez, num aviso no topo da lista, com o prazo ("Campanha do vidro: 2× pontos até 12 de dez"). Não repita selo de campanha em cada cartão nem em cada linha. Filtro de categoria do catálogo é só texto.
- Prefira o núcleo. Use um módulo de produto só quando o produto tem a funcionalidade dele. Nome de peça nova vem da tarefa, nunca do produto.

## Valores que se conferem

| Regra | Valor |
|---|---|
| Margem lateral da tela | 20px (`space-xsmall`) |
| Botão | 56px, pílula, largura total (`size-button`) |
| Campo de texto | 68px, rótulo flutuante (`size-input`) |
| Bloco de ação fixo | termina 12px acima da barra inferior; nunca fica sob ela |
| Título de bloco → conteúdo | 8px (`space-nano`) |
| Rótulo → valor do campo | 4px (`space-xnano`) |
| Itens dentro de cartão | 8 a 12px (`space-nano` a `space-micro`) |
| Título da folha → primeiro cartão | 8 a 12px |
| Cabeçalho → formulário (cadastro) | 32px (`space-medium`) |
| Entre blocos da tela | 24px (`space-small`) |
| Escala de espaço | 4 · 8 · 12 · 16 · 20 · 24 · 32 · 40 · 48 (meios-passos de 6, 10, 14 e 18 só dentro de componentes) |
| Escala de texto | 12 · 14 · 15 · 16 · 17 · 18 · 22 · 28 · 32 · 48px, em 16 estilos (só `tab-label` tem 11px). Tracking acompanha o tamanho. |
| Raios | 8 · 12 · 16 · 20 · 24 · 28 · 32 · 36 · pílula |
| Alvo de toque | 44px de altura e de largura |
| Contraste | 4,5:1 para texto, 3:1 para ícone e borda de controle. Exceção documentada da v2: campo de texto (rótulo sempre visível e sombra) e interruptor/caixa laranjas (o estado também aparece na posição ou na marca) |
| Botão `loud` | um por tela |
| Largura de desenho | 390px (de 360 a 430: margem fixa, conteúdo estica) |
| Fonte | Lexend |

## O que NÃO usar

Telas marcadas `ATUAL` (produção) ou `PROPOSTA` (caso de borda sem confirmação) em um handoff do Figma. O sistema segue a versão 2 do app (as telas marcadas `NOVO`).

## Antes de entregar

Rode `checks/run.sh` (ou `python3 checks/ds_checks.py .`). Falha cita o ID da regra e o arquivo. Exceção só entra em `checks/excecoes.json` com motivo.
