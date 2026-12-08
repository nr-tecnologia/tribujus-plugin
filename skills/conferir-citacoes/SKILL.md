---
name: conferir-citacoes
description: Confere, uma a uma, as citações de uma petição, recurso, parecer ou minuta (julgados, súmulas, temas, OJs e artigos de lei) no acervo TribuJus e devolve um relatório do que foi confirmado, do que precisa ser conferido e do que não deve ir para a peça. Use quando o advogado pedir para checar, auditar, revisar ou validar as citações ou a jurisprudência de um texto, inclusive um texto feito por IA.
---

# Conferir as citações de uma peça

Receita para auditar as citações de um texto jurídico antes do protocolo. O objetivo é achar citação errada, inexistente ou desatualizada, sem "consertar" nada de memória.

## Passo a passo

1. Leia o texto inteiro e liste cada citação verificável, numerando: julgado (tribunal, número, relator, data, trecho atribuído), súmula, súmula vinculante, tema repetitivo ou de repercussão geral, OJ, enunciado e artigo de lei. Copie exatamente como está no texto.
2. Chame `meu_consumo` (não consome consulta) e compare o saldo com o número de citações. Cada conferência gasta pelo menos uma consulta. Se o saldo não cobrir tudo, diga quantas dá para conferir e comece pelas que sustentam o pedido principal; liste no fim as que ficaram sem conferência.
3. Confira cada citação com a ferramenta certa:
   - Julgado: `buscar_jurisprudencia` no tribunal citado, com a tese e os dados do julgado na `query`. Se aparecer o julgado, abra com `ler_julgado` pelo `id` e procure o trecho atribuído no inteiro teor.
   - Súmula, tema, OJ ou tese de STF, STJ, TST ou TNU: `buscar_precedente` com `tribunal`, `tipo` e `numero`.
   - Artigo de lei: `buscar_legislacao` com a norma e o dispositivo.
4. Compare campo a campo: número, órgão, relator, data, tipo de decisão, trecho e situação (vigente, cancelada, superada, revogada).

## Classificação de cada citação

- **Confirmada**: a ferramenta devolveu o julgado ou o precedente, os dados batem e, para julgado, o trecho atribuído aparece no inteiro teor lido com `ler_julgado`. Vai com o `link_verificacao` clicável.
- **Conferir no link oficial**: a ferramenta achou, mas só com ementa (`teor_em_processamento: true` ou trecho não localizado no que foi lido), sem link, ou o tribunal está fora do acervo ou do período coberto (veja o `aviso_cobertura`). Pode entrar na peça só depois de o advogado conferir.
- **Não usar como está**: dado que contradiz o que a ferramenta devolveu (número, relator, data, órgão), trecho que não está no julgado, monocrática citada como acórdão, sentença citada como precedente, súmula cancelada ou superada, artigo revogado ou com redação diferente.
- **Não localizada no TribuJus**: a busca não trouxe. Isso não prova que a citação é falsa; diga que não foi achada no acervo e indique conferir no portal oficial do tribunal.

## Como entregar

1. Um resumo de uma linha: quantas citações, quantas confirmadas, quantas a conferir, quantas para não usar, quantas não localizadas e quantas ficaram sem conferência por saldo.
2. Uma tabela: número da citação, como está no texto, o que a ferramenta devolveu, classificação, link.
3. Para cada "não usar", o motivo em uma frase, com o dado que a ferramenta devolveu.
4. Quando houver julgado devolvido pela ferramenta que sirva no lugar de uma citação ruim, ofereça como sugestão, marcada como tal, com `link_verificacao`. Nunca reescreva a citação com dado que a ferramenta não devolveu.

## Regras que não mudam

- Nunca invente ou complete julgado, número, relator, data, órgão, ementa ou link. O que não veio da ferramenta fica "não consta".
- O link é o `link_verificacao`, exibido como link clicável em Markdown; nunca monte link.
- Use o `id` para se referir a um julgado: o mesmo número de processo pode ter vários julgados (acórdão, embargos, agravo).
- Respeite `tipo_decisao`, `tipo_rotulo` e `aviso_tipo`. Data de julgamento nula é "não consta"; nunca a deduza de outro campo.
- Não altere o texto da peça por conta própria. O relatório aponta; o advogado decide e assina.
- Se a ferramenta recusar por cota ou plano, repasse a mensagem dela como veio. Se uma chamada falhar, diga que aquela conferência não foi concluída, sem erro técnico, e siga com as outras.
