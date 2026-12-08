# TribuJus

Jurisprudência brasileira com inteiro teor e jurimetria real dentro do Claude. O plugin junta o conector TribuJus a receitas prontas para o trabalho do advogado: fundamentar a sua peça com o voto vencedor dos acórdãos, pesquisar julgados, ver a taxa de provimento de um tribunal, conferir as citações de uma petição e consultar súmulas e temas com a situação informada pela fonte oficial.

Publicado por NR Tecnologia · TribuJus.

## Instalar

1. No Claude (web, desktop ou celular), abra a página Plugins, procure **TribuJus** e adicione.
2. Na aba Conectores do plugin, conecte o TribuJus e entre com o e-mail da sua conta TribuJus (ou crie a conta na hora; o plano gratuito tem 5 consultas por mês). Quem já usa o conector TribuJus continua com a mesma conta, o mesmo plano e o mesmo saldo.
3. No Claude Code: `/plugin install tribujus`.

Depois é só pedir a tarefa em português, que o Claude aciona a receita certa. As receitas também podem ser chamadas pelo nome, com o prefixo `tribujus:`.

## O que vem dentro

| Receita | Para que serve |
|---|---|
| `fundamentar-peca` | Lê a sua minuta, acha os acórdãos de cada tese, separa o voto vencedor do vencido e insere a fundamentação com trecho literal do voto vencedor e link oficial. |
| `pesquisar-jurisprudencia` | Acha julgados para uma tese e entrega um quadro com trecho literal e link oficial de cada um. |
| `jurimetria-tribunal` | Mostra a taxa de provimento e a distribuição de resultados de um tribunal, com todos os avisos de base e cobertura. |
| `conferir-citacoes` | Confere uma a uma as citações de uma peça e diz o que está confirmado, o que precisa ser conferido e o que não deve ir para o texto. |
| `sumulas-e-temas` | Traz o texto literal e a situação de súmulas, temas, OJs e teses do STF, STJ, TST e TNU. |
| `primeiros-passos` | Explica o que dá para pedir e mostra o plano e o saldo de consultas. |

## Regras que valem para todas as receitas

- Nenhum julgado, número, relator, data ou link é citado sem ter vindo da ferramenta. O que a fonte não informa aparece como "não consta".
- O link de cada julgado é o link de verificação devolvido pelo TribuJus.
- Decisão monocrática não é tratada como acórdão; sentença não é tratada como precedente.
- A jurimetria conta só acórdãos e vem sempre com os avisos. Taxa histórica não é probabilidade do caso concreto.
- Não encontrar um julgado no acervo não significa que ele não exista: o Claude diz isso e indica o portal oficial.
- O Claude rascunha; quem revisa, assina e protocola é o advogado.

## O que o plugin executa e acessa

- O plugin é só texto (receitas) e a referência ao conector remoto `https://www.tribujus.com.br/api/mcp`. Não tem hooks, scripts nem servidor local.
- As perguntas de pesquisa (tese, tribunal, filtros, números de súmula ou de artigo) e os ids dos julgados abertos vão para o TribuJus pelo conector, com login OAuth na sua conta TribuJus.
- Cada pesquisa, leitura de inteiro teor, consulta de súmula ou de lei consome uma consulta do seu plano. Consultar o saldo não consome.
- A fundamentação da peça e a conferência de citações enviam ao TribuJus só os dados de cada citação (tribunal, número, tese), não o texto inteiro da peça; a minuta é lida na sua sessão do Claude. Evite pôr nome de cliente ou de parte nas perguntas.
- O TribuJus registra o uso da própria ferramenta para cobrança e suporte, pelo prazo de 6 meses, conforme a política de privacidade em https://www.tribujus.com.br/privacidade. O TribuJus não tem acesso ao restante das suas conversas no Claude.

## Privacy / Privacidade

[Privacy policy / Política de privacidade](https://www.tribujus.com.br/privacidade)

## Suporte

https://www.tribujus.com.br/suporte

## Licença

CC BY-NC 4.0.
