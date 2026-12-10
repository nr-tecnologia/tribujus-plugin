# Privacidade — plugin TribuJus

Este arquivo resume como o plugin TribuJus trata dados. O texto completo, que prevalece, é a Política de Privacidade e Proteção de Dados (LGPD) publicada na página Privacidade do site do TribuJus.

Controlador: NR Tecnologia e Soluções Jurídicas Ltda.

## O que o plugin é

Seis receitas em texto e a ligação com o conector remoto do TribuJus. O plugin não executa nenhum código no computador de quem usa.

## O que vai para o TribuJus

- O login da conta TribuJus e os dados de cadastro da conta.
- As perguntas de pesquisa (tese, tribunal, filtros, número de súmula ou de artigo) e os ids dos julgados abertos. A minuta do advogado é lida na sessão do Claude; as receitas enviam só os dados de cada citação, não o texto inteiro da peça.

## O que o TribuJus guarda

- Não guarda o conteúdo das consultas: o texto da pesquisa é processado no momento da busca e descartado ao fim da requisição.
- Guarda os metadados de uso do conector (ferramenta chamada, tribunal, número de resultados, data e hora, aplicativo conectado), para controle de cota e segurança.
- Guarda os registros de acesso (endereço IP e identificação do aplicativo) por 6 meses, conforme o art. 15 do Marco Civil da Internet, e depois apaga.
- O TribuJus não tem acesso ao restante das suas conversas no Claude.

## Responsabilidade do advogado

O advogado é o controlador dos dados dos seus clientes. Evite pôr nome de cliente ou de parte nas perguntas de pesquisa.

## Contato

Pedidos sobre dados pessoais (art. 18 da LGPD) vão para o encarregado indicado na página Privacidade do site do TribuJus, ou por uma issue neste repositório.
