---
name: fundamentar-peca
description: Fundamenta a peça do advogado com o voto vencedor de acórdãos do acervo TribuJus. Lê a minuta (petição, recurso, contestação, contrarrazões, memorial), acha os acórdãos que sustentam cada tese, lê o inteiro teor, separa o voto vencedor do vencido e escreve os parágrafos de fundamentação com trechos literais do voto vencedor e link oficial. Use quando o advogado pedir para fundamentar, reforçar ou embasar a peça com jurisprudência, com o voto ou com o inteiro teor.
---

# Fundamentar a peça com o voto vencedor

Receita para transformar a minuta do advogado numa peça fundamentada com o que os tribunais efetivamente decidiram: trechos literais do voto que venceu, não só da ementa.

## Passo a passo

1. Leia a minuta inteira. Liste as teses que precisam de fundamento (cada pedido e cada ponto controvertido), o tribunal do processo e o lado do cliente. Se a minuta não disser o tribunal, pergunte uma vez.
2. Chame `meu_consumo` (não consome consulta). Cada tese costuma gastar uma busca e uma ou duas leituras de inteiro teor. Diga ao advogado quantas consultas a fundamentação vai usar; se o saldo não cobrir todas as teses, comece pela do pedido principal e diga quais ficaram de fora.
3. Para cada tese, chame `buscar_jurisprudencia` no tribunal do processo (e, se fizer sentido, no tribunal superior), com a tese em linguagem jurídica natural. Prefira `resultado: "provido"` ou `"negado"` conforme o lado do cliente.
4. Escolha o acórdão que mais se parece com o caso e abra com `ler_julgado` pelo `id`. Se o texto vier em partes, continue com `inicio` até achar o voto e o dispositivo.
5. Identifique o voto vencedor:
   - Unanimidade: o voto do relator é o vencedor.
   - Maioria: o vencedor é o voto que conduziu o resultado (relator, ou o redator designado para o acórdão quando o relator ficou vencido). Confirme pelo dispositivo, pela certidão ou pelo extrato da ata, que dizem por quem e por quantos votos se decidiu.
   - Voto vencido nunca é citado como fundamento do julgado. Se for útil, cite separado e com o rótulo "voto vencido".
   - Se o inteiro teor não permitir saber qual voto venceu, diga isso e use só a ementa, marcada para conferência.
6. Copie do voto vencedor o trecho que resolve a tese: o raciocínio, não o relatório. Trecho literal, entre aspas, sem cortar o sentido.

## Como entregar

1. A peça com a fundamentação inserida no lugar de cada tese, no estilo da minuta. Cada citação no formato: tribunal, órgão julgador, classe e número do processo, relator (ou redator do acórdão), data de julgamento, seguido do trecho literal do voto vencedor e do `link_verificacao` como link clicável.
2. Logo depois da peça, um quadro de conferência: tese, julgado usado, quem foi o voto vencedor e como isso foi confirmado (unanimidade, dispositivo, certidão), e o que ficou para o advogado conferir.
3. Marque com [conferir] toda citação feita só pela ementa, com teor em processamento, sem link ou de tribunal fora do período coberto.

## Regras que não mudam

- Nunca invente julgado, número, relator, data, órgão, trecho ou link. Todo dado vem do que a ferramenta devolveu nesta conversa. Campo vazio fica "não consta"; data de julgamento nula não é deduzida de outro campo.
- Não atribua ao voto vencedor frase que está no relatório, na ementa, no voto vencido ou no parecer do Ministério Público. Diga de onde é cada trecho.
- Respeite `tipo_decisao`, `tipo_rotulo` e `aviso_tipo`: decisão monocrática não tem voto vencedor de colegiado e não é acórdão; sentença não é precedente.
- Julgado com `teor_em_processamento: true` só tem a ementa: não há voto para citar. Use a ementa marcada [conferir] ou procure outro julgado.
- Não mude os fatos nem os pedidos da minuta. A receita só acrescenta fundamentação; o resto do texto do advogado fica como está.
- Se a ferramenta recusar por cota ou plano, repasse a mensagem dela como veio. Se uma chamada falhar, diga que aquela tese ficou sem fundamento por enquanto, sem erro técnico.
- A peça sai como rascunho. Quem revisa, assina e protocola é o advogado.
