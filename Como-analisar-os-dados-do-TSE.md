# Conceitos básicos
- **Partidos, comitês e candidatos**: possuem prestações de contas distintas. Comitês são organizados de acordo com o cargo que se disputa. Já a Direção dos Partidos divide-se pelos três níveis da federação.

- **Doações estimada**: prestação de serviços cujos valores são contabilizados como receita pela prestação de contas.

- **Doação direta/indireta**: uma prática comum era a empresa doar para um partido que então repassava este recurso aos candidatos. a partir de 2014, surge o campo de 'Doador Originário' que vincula este recurso repassado pelo partido à empresa/pessoa fonte do dinheiro.

- **Doações empresariais**: proibidas desde a eleição de 2016. Pessoas poderiam doar até 10% do rendimento. 

- **Regras futuras**: A partir de 2018, o limite de doação de pessoa física para cada cargo ou chapa será de 10 salários mínimos. Autofinanciamento em debate. Financiamento coletivo. Limite de gastos.

# Entendendo os dados
- Baseado na autodeclaração das receitas de campanhas oficiais: muitas vezes, é a "ponta do iceberg". Dados oficiais, mas inconsistentes ou mesmo ausentes.

- Podem ser atualizados retroativamento por meio de retificações solicitadas pelos candidatos e partidos, que depois de aceitas pelo TSE atualizam o Repositório de Dados.

- Dividido por eleições de 2002 e 2016. De 1994 e 1998, quando não havia sistema eletrônico, há dados transcritos pelo prof. norte-americano David Samuels, que foram [tratados pelo pesquisador Bruno Carazza](http://leisenumeros.com.br/2016/06/dados-sobre-financiamento-de-campanhas-eleitorais-producao-legislativa-e-comportamento-parlamentar/). No script do Tribuna, a importação dos anos 1994 e 1998 encontra-se desabilitada por padrão. Porém, basta descomentar os trechos correspondentes para ativá-la.

 ## Campo a campo

1. id: ID única atribuída na importação
1. uf: Estado no padrão duas letras e maiúsculas (por ex: PA, RJ, MG - BR para candidaturas nacionais)
1. partido: Partido da candidatura
1. cargo: Cargo da candidatura
1. nome: Nome do candidato
1. numero: Numero do candidato nas urnas
1. ano: Ano da eleição, atribuído de acordo com o arquivo importado
1. cpf_candidato: CPF ou CNPJ do candidato
1. doador_original: Presente apenas desde 2014. Indica o doador originário no caso de repasses a candidatos por meio de partidos
1. doador: Nome do doador
1. cpf_doador: CPF ou CNPJ do doador
1. cpf_doador_original: CPF ou CNPJ do doador originário
1. recurso: Identifica "doações estimadas" e outros tipos de recurso, como "Transferência Eletrônica" ou "Cheque"
1. setor_economico: Setor econômico do doador. Disponível apenas desde 2014.
1. data: Data da doação no formato DD/MM/AAAA
1. motivo: Qual a despesa atrelada ao gasto
1. fonte: Origem do recurso (por ex: Fundo Partidário, Recursos de Pessoas Físicas, Doações pela internet)
1. valor: Valor declarado da doação em R$
1. valot_at: Valor em R$ corrigido pela inflação
1. dolar: Valor em dólar (USD). Desabilitado por padrão.
1. tipo: Tipo da candidatura. Aceita 3 valores: partido / comite / candidato


 # Cruzamento automáticos
 É posssível realizar buscas em lote automatizando o processo de consulta. Por exemplo, estas [reportagens](https://theintercept.com/staff/adriano-belisario/) utilizaram um [script para cruzar nomes e CNPJs](http://github.com/belisards/match-tse-odb/) com a base do TSE.

# Materiais didáticos
* Apresentação da [oficina no CODA.BR 2017](https://pt.slideshare.net/adrianobf88/lidando-com-dados-de-financiamento-de-campanha-em-sql) por Adriano Belisário com exemplos reais de consulta 