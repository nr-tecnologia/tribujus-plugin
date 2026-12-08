---
name: pesquisar-jurisprudencia
description: Pesquisa jurisprudência brasileira para fundamentar uma peça (petição, recurso, contestação, contrarrazões, parecer, memorial) e entrega um quadro de julgados conferidos com link oficial. Use quando o advogado pedir precedentes, julgados, decisões ou "o que o tribunal X decide" sobre uma tese, um fato ou um pedido.
---

# Pesquisar jurisprudência para a peça

Receita para achar julgados que sustentem (ou contrariem) uma tese, usando o conector TribuJus. O resultado é um quadro curto de julgados que o advogado pode citar, cada um com o link oficial que a ferramenta devolveu.

## Antes de buscar

1. Entenda a tese em uma frase: o pedido, o fato que importa e o lado do cliente. Se faltar o tribunal, use o do processo; se o advogado não disse e o caso não mostra, pergunte uma vez qual tribunal interessa.
2. Cada chamada de `buscar_jurisprudencia`, `ler_julgado`, `buscar_precedente` e `buscar_legislacao` consome uma consulta do plano. `meu_consumo` não consome. Planeje poucas chamadas: uma busca bem escrita por tribunal e a leitura só do que vai ser citado.

## Passo a passo

1. Chame `buscar_jurisprudencia` com `query` descrevendo a tese em linguagem jurídica natural (fato, pedido e fundamento) e `tribunal`. Use `area` quando ajudar. Para pesquisar só o que deu certo, use `resultado: "provido"`; para conhecer o risco, `resultado: "negado"`.
2. Leia o resumo de cada julgado devolvido e escolha os dois ou três que melhor servem ao caso. Para a ementa inteira de um julgado, repita com `detalhe: true`. Para fundamentar de verdade, chame `ler_julgado` com o `id` dos que serão citados (nunca com o número do processo).
3. Se a tese depende de súmula, tema repetitivo, OJ ou tese de tribunal superior, chame `buscar_precedente` (STF, STJ, TST ou TNU) e informe a situação exatamente como a ferramenta devolveu (vigente, cancelada, superada).
4. Se a tese depende do texto de um artigo de lei, chame `buscar_legislacao` com a norma e o dispositivo.

## Como entregar

Um quadro, um julgado por linha, só com o que a ferramenta devolveu:

| Tribunal e órgão | Tipo | Processo | Relator | Data | O que decidiu (trecho literal) | Link |

- O link é o `link_verificacao` do julgado, exibido como link clicável em Markdown, nunca como URL crua nem montado à mão.
- O trecho é cópia literal da ementa ou do inteiro teor, entre aspas, sem paráfrase disfarçada de citação.
- Campo que a ferramenta devolveu vazio fica "não consta". Data de julgamento nula é "não consta"; se só houver a de publicação, diga que é a de publicação.
- Depois do quadro, em texto corrido: como cada julgado se encaixa na tese, o que pesa contra e o que ainda falta conferir.
- Se a pesquisa trouxer julgados contrários, mostre. Esconder o risco não ajuda o advogado.

## Regras que não mudam

- Nunca invente julgado, número de processo, relator, data, órgão, ementa ou link. Cite só o que a ferramenta devolveu nesta conversa. Não complete nada de memória.
- Respeite `tipo_decisao`, `tipo_rotulo` e `aviso_tipo`: decisão monocrática não é acórdão; sentença não é precedente nem julgado de tribunal (cite como sentença, com vara e juízo); súmula, tese, enunciado e decisão administrativa não são acórdão.
- Julgado com `teor_em_processamento: true` tem só a ementa: cite pela ementa, diga que o texto integral ainda não está no acervo e indique conferir no link oficial.
- Leia o `aviso_cobertura`: ele diz o período coberto e o que falta no acervo daquele tribunal. Não encontrar julgado no TribuJus não quer dizer que o precedente não exista; diga isso quando a busca vier vazia.
- Nunca calcule taxa ou percentual contando os resultados da busca. Para estatística, use a receita de jurimetria.
- Se a ferramenta recusar por cota ou por plano, repasse a mensagem dela como veio, sem acrescentar nem reescrever.
- Se uma chamada falhar, diga em uma frase que a consulta não foi concluída e ofereça tentar de novo. Não mostre erro técnico.
- O texto final é rascunho para o advogado revisar. Não afirme o que o advogado ou o cliente querem; descreva o que os julgados dizem.
