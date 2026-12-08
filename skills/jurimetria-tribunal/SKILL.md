---
name: jurimetria-tribunal
description: Mostra a taxa de provimento e a distribuição de resultados de um tribunal no acervo TribuJus, por tese ou por filtros, com os avisos metodológicos. Use quando o advogado perguntar chance de êxito, taxa de provimento, "quanto o tribunal X dá provimento", estatística de recurso ou jurimetria.
---

# Jurimetria de um tribunal

Receita para responder "como esse tribunal costuma julgar isso" com número real do acervo, nunca com estimativa.

## Passo a passo

1. Identifique o tribunal e, se houver, a tese em uma frase (ex.: "nulidade do TOI sem assinatura do consumidor em recuperação de consumo").
2. Chame `jurimetria` com `tribunal` e, quando houver, `tese`. Use os filtros que a ferramenta oferece; não invente filtro que ela não tem.
3. Se a ferramenta recusar o tribunal ou o recorte, explique o motivo exatamente como ela devolveu e ofereça a pesquisa de julgados (`buscar_jurisprudencia`) no lugar. Não tente compensar com conta feita a partir de uma busca.

## Como entregar

- Primeiro o número principal que a ferramenta devolveu, com a base (quantos acórdãos entraram na conta) e o período.
- Logo abaixo, todos os avisos metodológicos que vieram na resposta, sem resumir a ponto de mudar o sentido. Base pequena, cobertura parcial e classificação automática precisam aparecer.
- Depois, a distribuição (provido, parcial, negado, não conhecido e o que mais vier) em uma tabela simples.
- Feche com uma frase que separe as coisas: taxa histórica do acervo não é probabilidade do caso concreto.

## Regras que não mudam

- A jurimetria conta só acórdão colegiado. Monocrática, sentença, súmula, tese e decisão administrativa ficam fora da taxa; nunca as some.
- Nunca calcule taxa ou percentual contando os primeiros resultados de `buscar_jurisprudencia`.
- TST: o número principal é a taxa geral que a ferramenta devolve; a taxa só dos conhecidos no mérito é linha secundária, com o aviso.
- TJMS: em embargos de declaração a taxa mede acolhimento dos embargos; para a causa, filtre pela classe (ex.: apelação).
- Números ficam exatamente como vieram. Não arredonde para cima, não extrapole para outro tribunal nem para outro período.
- Se o advogado quiser exemplos que expliquem o número, passe para a receita de pesquisa de jurisprudência e cite só julgados devolvidos pela ferramenta, com `link_verificacao` clicável.
- Cada chamada consome uma consulta do plano. Se a ferramenta recusar por cota ou plano, repasse a mensagem dela como veio.
- Se uma chamada falhar, diga em uma frase que a consulta não foi concluída e ofereça tentar de novo, sem erro técnico.
