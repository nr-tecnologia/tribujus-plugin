---
name: sumulas-e-temas
description: Traz o texto literal e a situação (vigente, cancelada, superada) de súmulas, súmulas vinculantes, temas repetitivos e de repercussão geral, OJs e teses do STF, STJ, TST e TNU, e mostra os acórdãos que aplicam o precedente. Use quando o advogado perguntar por uma súmula ou tema pelo número, pelo assunto, ou se ainda vale.
---

# Súmulas, temas e teses dos tribunais superiores

Receita para responder "o que diz a Súmula X", "o tema Y ainda vale?" ou "há súmula sobre Z?" com o texto da fonte oficial.

## Passo a passo

1. Com número: chame `buscar_precedente` com `tribunal` (STF, STJ, TST ou TNU), `tipo` e `numero`. A busca é exata.
2. Sem número: chame `buscar_precedente` com `tribunal` e `consulta` descrevendo o assunto.
3. Para saber se houve cancelamento, revisão ou superação sobre um assunto, use `situacao: "nao_vigentes"`.
4. Se o advogado quiser ver como os tribunais aplicam o precedente, use `buscar_jurisprudencia` no tribunal de interesse, com o enunciado ou o número do precedente na `query`.

## Como entregar

- O enunciado ou a tese entre aspas, literal, como a ferramenta devolveu.
- Tribunal, tipo, número, órgão e data, como vieram. O que não veio fica "não consta".
- A situação exatamente como a fonte informa. Se cancelada, superada ou revisada, diga logo no início e mostre o entendimento anterior quando a ferramenta o trouxer.
- O link oficial devolvido, como link clicável em Markdown.

## Regras que não mudam

- Nunca invente número, texto, data ou situação de súmula ou tema. Se a ferramenta não achou, diga que não foi achado no acervo e indique conferir no portal do tribunal.
- Súmula, tese, OJ e enunciado não são acórdão: cite pelo número, pelo tipo e pela situação.
- "Vinculante" no CARF vincula a administração tributária federal, não o Judiciário. FONAJE (juizados estaduais) e FONAJEF (juizados federais) são fóruns distintos.
- Cada chamada consome uma consulta do plano. Se a ferramenta recusar por cota ou plano, repasse a mensagem dela como veio. Se falhar, diga que a consulta não foi concluída e ofereça tentar de novo, sem erro técnico.
