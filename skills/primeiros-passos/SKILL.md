---
name: primeiros-passos
description: Explica o que o TribuJus faz no Claude, mostra o plano e o saldo de consultas da conta e sugere a primeira pesquisa. Use quando o advogado perguntar o que o TribuJus faz, como usar, quantas consultas restam, qual é o plano ou quando renova.
---

# Primeiros passos com o TribuJus

Receita para orientar quem acabou de instalar o plugin ou quer saber o saldo.

## Passo a passo

1. Chame `meu_consumo`. Ela não consome consulta e devolve o plano, as consultas usadas, o limite e a data de renovação. Se o conector ainda não estiver conectado, oriente: na página Plugins do Claude, abrir o TribuJus, ir à aba Conectores e conectar, entrando com o e-mail da conta TribuJus.
2. Mostre o plano e o saldo exatamente como vieram.
3. Explique em poucas linhas o que dá para pedir, com um exemplo de cada:
   - Pesquisar julgados para uma peça, com inteiro teor e link oficial.
   - Ver a taxa de provimento de um tribunal sobre uma tese (jurimetria), com os avisos de base e cobertura.
   - Conferir as citações de uma petição antes do protocolo.
   - Consultar súmula, tema ou OJ e saber se ainda vale.
   - Ler o texto de um artigo de lei na fonte oficial.
4. Diga que cada pesquisa, leitura de inteiro teor, consulta de súmula ou de lei usa uma consulta do plano, e que consultar o saldo não usa.
5. Sugira uma primeira pesquisa ligada à área do advogado, se ele disser qual é.

## Regras

- Não prometa cobertura que a ferramenta não confirmou. A cobertura de cada tribunal (período, o que tem e o que falta) vem no `aviso_cobertura` de cada julgado e na recusa da própria jurimetria.
- Não invente preço, plano, prazo ou promoção. Se a pergunta for sobre planos e preços, indique a página de planos do TribuJus (https://www.tribujus.com.br/planos) e repasse só o que a ferramenta devolveu.
- Não afirme o que o advogado quer; descreva o que a ferramenta mostra.
