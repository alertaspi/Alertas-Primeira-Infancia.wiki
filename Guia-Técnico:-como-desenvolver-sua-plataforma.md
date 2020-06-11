## 1º PASSO: Mapear os SISTEMAS DE ORIGEM que possuem cadastros de PESSOAS.

Realizar levantamento prévio dos sistemas que possuem cadastros de crianças, gestantes e cuidadores, por exemplo:

    • Cadastro Único;
    • Sistema de Saúde Municipal;
    • Nascimentos Maternidade;
    • Alunos das unidades escolares;
    • Cadastros de IPTU;
    • Cadastros de Programas de Atenção a Primeira Infância;
    • Cadastros de Programas de distribuição de alimentação, 

## 2º PASSO: Extração

Realizar a extração dos dados e armazenamento em base temporária da forma como estão.

2.1 A extração de cadastros de PESSOAS em um SISTEMA DE ORIGEM é considerada válida quando:

a) Cada registro possui pelo de 3 a 6 campos que identificam um indivíduo:

    • Nome da pessoa
    • Data de nascimento
    • Nome da mãe
    • Número CPF
    • Número CNS
    • Número PIS

b) Contém um ID DO SISTEMA DE ORIGEM, identificador ÚNICO da pessoa dentro do sistema de origem do cadastro. Este identificador pode ser composto por número ou letras e em alguns casos já evidenciamos números e letras, ou hash.

Exemplos, No Cadastro Único esse número é o PIS, nos sistemas de IPTU é o código do contribuinte, nos sistema de atenção básico é o código do prontuário, já nos sistemas hospitalares o código do paciente.

Caso prático: CNS (Cadastro Nacional de Saúde), em alguns casos os cidadãos possuem dois números, portanto evitem adotá-lo como identificador ÚNICO.
 
2.2 A extração dos dados pode ser feita de algumas formas:

a) Através dos relatórios fornecidos pelos sistemas em formato .csv ou .xls;

b) Download de arquivos disponibilizados pelos sistemas por competência (mês e ano de atualização), esse método é comum para bases de dados geridas pelo Governo Federal como Cadastro Único;

c) Coleta direta nos bancos de dados, algo que tecnicamente é simples, mas mal visto pelos desenvolvedores dos sistemas por conta dos riscos de segurança. Nesse caso indicamos que a extração seja feita pelo gestor do sistema.

2.3 Serão extraídos de cada SISTEMA DE ORIGEM, a maior quantidade possível de dados dos tipos IDENTIFICADOR, COMUM E COMPLEMENTAR, conforme tabela a seguir.

Neste momento não importa a forma como os dados serão fornecidos pelo SISTEMAS DE ORIGEM, a estratégia é que os sistemas mantenham seu modelo de dados.

![Tabela 01](https://drive.google.com/uc?export=view&id=1JVi0rbEqhpCXrGmSc2t819hRE6l87QTM)


Ao final converta todos os arquivos em .csv, e crie um índice para os SISTEMAS DE ORIGEM, por exemplo:

    1. Cadastro Único;
    2. Sistema de Saúde Municipal;
    3. Nascimentos Maternidade;
    4. Alunos das unidades escolares;
    5. Cadastros de IPTU;
    6. Cadastros de Programas de Atenção a Primeira Infância;
    7. Cadastros de Programas de distribuição de alimentação.

## 4º PASSO: Criação do Banco de dados

Escolha o banco de dados que mais convém ao Desenvolvedor e crie as tabelas abaixo, de acordo com modelo de dados sugerido em https://github.com/alertaspi/Alertas-Primeira-Infancia/wiki/Back-End:-Banco-de-Dados-com-Estrutura-de-Tabelas

![Tabela 02](https://drive.google.com/uc?export=view&id=/1CkuW9ULEPFuepwKy2ATvISgXxGq9bWM9)


Caso prático: O Município de Boa Vista com aproximadamente 400 mil habitantes utiliza um banco de dados SQL em um Servidor local Servidor de marca DELL, modelo POWER EDGE T-340, contendo um processador Xeon E-2124 de 3.30 Ghz, memória Ram de 16 Gb, dois HD SATA de 01 Tb cada, Fonte redundante, Sistema operacional Windows Server Standard. Já no Distrito Federal com 3 milhões de habitantes utiliza banco NoSQL em nuvem, com 64Gb de Ram e 2Tb de armazenamento. Em ambos os casos a infraestrutura é suficiente comparada a demanda.

## 5º PASSO: Padronização dos dados

Neste passo desenvolva os scripts de padronização dos dados também conhecido como “DE- PARA”.
Os campos dos dados coletados nos SISTEMAS DE ORIGEM têm um padrão de dados diferente do sugerido, por exemplo: Data de Nascimento, no modelo referencial deve ser adotado YYYY-MM-DD (ano-mês-dia), já nos sistemas de origem essa dado pode estar como  YYYY-MM-DD hh:mm:ss, ou DD-MM-YYYY.

Padrão de dados sugerido: https://github.com/alertaspi/Alertas-Primeira-Infancia/wiki/Modelo-de-Dados-Importa%C3%A7%C3%A3o
Dica: Armazene os dados brutos em uma base temporária caso ocorra algum problema durante o próximo passo.

## 6º PASSO: Identificação das duplicidades.

Neste momento o desenvolvedor do sistema deve optar por alguma ferramenta de BI, a plataforma Alertas da Primeira Infância, utiliza o PENTAHO como solução (https://pt.wikipedia.org/wiki/Pentaho), porem existem outras como Elastic Search (https://pt.wikipedia.org/wiki/Elasticsearch) ou Qlik (https://en.wikipedia.org/wiki/Qlik) que também podem desempenhar as atividades de forma satisfatória.

Dentro da ferramenta selecionada comece a construir os processos:

a) O primeiro deve ser executado a limpeza, para remoção de cadastros de contenham nomes de pessoas como:

    • INDEFINIDO
    • NÃO INFORMADO
    • NOME DE FRUTAS
    • NOME DE CIDADES
    • APENAS NOME SEM SOBRENOME

Entenda: Essa “sujeira” nasce por duas razões principais:

1. Parte dos colaboradores não imaginam que os campos de preenchimento do cadastro servem para algo no futuro, então digitam qualquer informação para completar os campos obrigatório. Cabe como ação complementar nessa etapa identificar os usuários responsáveis pela inserção dos cadastros que geram essa sujeira. Demonstre com oficinas de análise de dados, que a partir de agora eles são parte importante para o desenvolvimento da primeira infância no município.

2. Atendimento a Indígenas e pessoas sem identificação nas unidades de saúde. Neste caso o melhor a fazer é instruir que as unidades de saúde identifiquem todos com apenas um nome, por exemplo SEM IDENTIFICAÇÃO e INDÍGENA SEM IDENTIFICAÇÃO, isso facilita a limpeza.
  
b) Logo em seguida crie um processo de comparação dos campos de IDENTIFICAÇÃO com uma lógica simples que já será um bom passo inicial, construa as estratégias de Machine Learning, se necessário for, como melhoria.

![Tabela 03](https://drive.google.com/uc?export=view&id=1kBlNHmtPl3PDnb-IJ_J_vrFQo81bvN1t)

Este processo deve gerar 4 gatilhos de acordo com o resultado dos encontros POSITIVOS:

1. Salvar a cadastro importado na tabela de PESSOAS do banco de dados;

2. Quando 2 campos ou menos não tiveram resultado POSITIVO é atribuído um número sequencial chamado IDP (INDICE PRONTURARIO) – Esse ÍNDICE quer dizer que aquele é o cadastro principal do cidadão e dos demais que foram encontrados não receberam IDP, mas serão relacionados a um IDP. 

3. As relações entre IDP e Cadastros da Tabela Pessoas são realizadas em outra tabela que chamamos de Pessoas_Sistemas. Nesta tabela teremos o ID do banco e ID DE ORIGEM SISTEMA e o ID SISTEMA. Essa tabela será utilizada para vincular as pessoas as atividades posteriormente.

4. Se 3 campos ou mais tiveram resultado positivo trata-se da mesma pessoa, quando isso ocorre é adicionado a relação desse cadastro com o IDP do indivíduo, na tabela PESSOAS_SISTEMAS.

Dica: Quando realizar o primeiro processamento, escolha o SISTEMA DE ORIGEM com dados mais confiáveis que possui maior número de cadastros, e compare ele com ele mesmo para iniciar a contagem do IDP.

Caso prático: Na plataforma Alertas de Risco Primeira que o adota o Pentaho como ferramenta, apresentamos abaixo um exemplo do processo completo de importação + identificação de duplicidades.

![Figura 01](https://drive.google.com/uc?export=view&id=1NUbIFNunqHtaE4HDd3V705WBv2aUg68Q)

![Figura 02](https://drive.google.com/uc?export=view&id=1qNtovksuJVbjm6m1ixsi71kutnHPXbnj)

Caso prático: Na base de cadastros do Governo do Distrito Federal existiam 15 milhões de cadastros, no processamento simples os cadastros foram unificados e reduzidos a 5.7 milhões pessoas únicas, porém com a adoção de Machine Learning e novas regras de comparação descobriu-se que se tratava de 3.8 milhões de pessoas únicas com acuracidade de 92% dos resultados. 

Isso foi alcançado após a inclusão de duas etapas no processo, a primeira antes do processamento da identificação que “ajustava” os nomes digitados de forma incorreta (referência https://brasil.io/dataset/genero-nomes/nomes/ ) e outra no final com a validação dos registros no Cadastro Nacional de Saúde e Receita Federal. Para projetos com menor volume de dados isso pode ser feito ao longo do tempo manualmente pelas próprias equipes nos sistemas de origem.

Caso prático: A implantação do Machine Learning melhora a encontro dos registros, pois trata casos como estes que são comuns, principalmente nos sistemas de saúde. São situações onde 3 campos foram positivos, mas existe campos adicionais com conflitos de informações. No modelo simples preserve o registro mais atual no cadastro com IDP.

![Figura 03](https://drive.google.com/uc?export=view&id=1JzNYHXqEmHAyyfmVCvCIQ5wl7DjsMUfZ)

Após realizar o tratamento de todos os cadastros passiveis de integração teremos as tabelas SISTEMAS, PESSOAS e PESSOAS_SISTEMAS totalmente preenchidas.

Dica: Execute testes por amostragem verificando a tabela pessoas do banco com os arquivos de importação originais, para assegurar que os scripts e processos estão operando corretamente.

## PASSO 7: Mapear as ATIVIDADES que irão compor os Indicadores e Alertas de Risco

Previamente o grupo responsável por desenvolver os Indicadores e Alertas deve definir os métodos de cálculo e atividades vinculadas a cada INDICADOR e ALERTA DE RISCO conforme orientação da publicação INDICADORES PRIMEIRA INFÂNCIA.

Neste passo é necessário criar um índice para cada tipo de atividade relacionando ao ID do SISTEMA DE ORIGEM, na tabela EVENTOS, por exemplo:

![Tabela 04](https://drive.google.com/uc?export=view&id=1YFmwES7juWIOpY0wRuTeXptvYIEtOfzw)

## PASSO 8: Extração das atividades 

8.1 Na extração, uma ATIVIDADE é considerado válida quando:

a) Contém um ID DO SISTEMA DE ORIGEM, identificador ÚNICO da pessoa dentro do sistema vinculado a atividade. Este identificador pode ser composto por número ou letras e em alguns casos já evidenciamos números e letras, ou hash. 

Exemplos, No Cadastro Único esse número é o PIS, nos sistemas de IPTU é o código do contribuinte, nos sistema de atenção básico é o código do prontuário, já nos sistemas hospitalares o código do paciente.
 
8.2 A extração dos dados pode ser feita de algumas formas:

b) Através dos relatórios fornecidos pelos sistemas em formato .csv ou .xls.

c) Download de arquivos disponibilizados pelos sistemas por competência (mês e ano de atualização), esse método é comum para bases de dados geridas pelo Governo Federal como Cadastro Único.

d) Coleta direta nos bancos de dados, algo que tecnicamente é simples, mas mal visto pelos desenvolvedores dos sistemas por conta dos riscos de segurança. Nesse caso indicamos que a extração seja feita pelo gestor do sistema.

8.3 Será extraído de cada SISTEMA DE ORIGEM, a maior quantidade possível de dados da ATIVIDADE os tipos IDENTIFICADOR, COMUM E COMPLEMENTAR, conforme tabela a seguir.

Neste momento não importa a forma como os dados serão fornecidos pelo SISTEMAS DE ORIGEM, a estratégia é que os sistemas mantenham seus modelos de dados.

![Tabela 05](https://drive.google.com/uc?export=view&id=1jitB_TVy9HvfZgskb7isPTsV0VacX3hp)

Ao final converta todos os arquivos em .csv, e identifique com o índice das atividades da tabela de EVENTOS.

## 9º PASSO: Padronização dos dados

Neste passo desenvolva os scripts de padronização dos dados também conhecido como “DE PARA”.

Os campos dos dados coletados nos SISTEMAS DE ORIGEM têm um padrão de dados diferente do sugerido para automatização, por exemplo: Data de Nascimento, no modelo referencial deve ser adotado YYYY-MM-DD (ano-mês-dia), já nos sistemas de origem essa dado pode estar como YYYY-MM-DD hh:mm:ss, ou DD-MM-YYYY.

Padrão de dados sugerido: https://github.com/alertaspi/Alertas-Primeira-Infancia/wiki/Modelo-de-Dados-Importa%C3%A7%C3%A3o 

Complete os campos classificados como obrigatórios antes de passar para próximo passo

## 10º PASSO: Importação

Na importação das ATIVIDADES é o momento onde começa a seleção dos dados que serão tratados como INDICADORES, dos que serão ALERTAS DE RISCO.

Um mesmo conjunto de dados pode servir para INDICADORES e ALERTAS DE RISCO, quando isso ocorre, este registro passará por mais de um script, pois um deles analisará o conjunto de dados como insumo na perspectiva de indicador e o outro como alerta de risco.

10.1 Construa o script de importação na plataforma de BI selecionada, ele deve:

    • Receber uma ATIVIDADE de acordo com seu INDICE que determinará quais campos são importantes para cada tipo de atividade;
    • Alimentar o campo de DATA DA IMPORTAÇÃO;
    • Registrar cada atividade importada da tabela FATOS_DADOS com seus devidos atributos;
    • Disparar execução das views dos ALERTAS DE RISCO, apenas para as atividades que possuem relação com ALERTA DE RISCO.
      
10.2 Construa as VIEWS dos ALERTAS DE RISCO

Durante a importação das atividades é feita a verificação das pessoas que estão dentro dos parâmetros de classificação como um Alerta de Risco.

Para cada indivíduo identificado dentro de determinado parâmetro é feito um registro nas tabelas PESSOAS_ALERTAS, ALERTA_STATUS e PESSOAS_ALERTAS_ACOES.

**Dica:** Comece por ALERTAS sem relação com frequência, por exemplo, Gestantes inscritas no Bolsa família e depois crie alertas com frequência, como Gestantes inscritas no Bolsa família em atraso com pré-natal. 

Para alguns ALERTAS de frequência será necessário desenvolver tabelas auxiliares, isso ocorre principalmente quando atividades são analisadas com parâmetros pré-definidos como, curva de crescimento da criança, pré-natal, imunização, participação em atividades nos programas de primeira infância.

10.3 Importe os arquivos padronizados utilizando o script de importação de ATIVIDADES.

## 11º PASSO: Consultas indicadores

As consultas para visualização dos indicadores serão construídas utilizando as tabelas PESSOAS e FATO_DADOS para isso o desenvolvedor deverá se atentar a tabela EVENTOS.

Para cada indicador será construída uma consulta, seguindo o método de cálculo definido pela equipe de INDICADORES.

Caso prático: Indicador % de Gestantes Adolescentes

`TABELA FATOS_DADOS: Identificação de todas as atividades com ID da tabela de EVENTOS (Início Gestação) sem registro de ID da tabela de EVENTOS (Encerramento Gestação) exceto ID da tabela de eventos com mais de 42 semanas da data de registro da atividade no SISTEMA DE ORIGEM.`

Com o resultado dessa consulta foi possível identificar todas as GESTAÇÕES EM ABERTO.

A partir deste resultado é feita a consulta da tabela PESSOAS, para quantificar os IDP que possuem menos de 18 anos e 365 dias contados a partir do campo DATA DE NASCIMENTO.
Neste momento temos o total de gestações em aberto e o total de Gestações em aberto de Adolescentes para realizar o cálculo percentual.
 
## 12º PASSO: Consulta alertas

Diferente dos indicadores que são dependentes uma consulta para gerar resultados, os Alertas de Risco nascem no momento da importação de determinadas atividades, portanto a consulta dos alertas é mais simples.

Todos os alertas identificados estarão na tabela PESSOAS_ALERTAS e os tipos de alertas na tabela ALERTAS_STATUS, assim para listar.

Alertas vinculados a uma pessoa: Na tabela PESSOAS_ALERTAS indique qual IDP deseja visualizar e serão apresentados todos os ID DE ALERTA vinculados a essa pessoa, consulte a tabela ALERTAS_STATUS para apresentador o nome do alerta.

Alertas por tipo e pessoas identificadas: Na tabela PESSOAS_ALERTAS indique qual ID DE ALERTA deseja visualizar se serão apresentados todos os IDP de pessoas que receberam esse alerta, consulte a tabela PESSOAS e aplique filtros por faixa etária, bairro ou outros campos do modelo de dados.

No modelo de dados sugerido os alertas podem gerar histórico e status, que por sua vez se tornam indicadores de monitoramento dos casos de risco. Desta forma é possível monitorar se as pessoas que mais precisam dos serviços de atenção a primeira infância estão sendo atendidas e suas recorrências de alertas.

## INTERFACE PARA OS USUÁRIOS

Após a construção de toda a estrutura de extração, processamento e identificação dos indicadores e alertas é hora de facilitar o acesso aos resultados para os usuários que atuam em campo.

![Figura 04](https://drive.google.com/uc?export=view&id=1jk_4hfRFvd_LSfkaVGc3cF54-fpOuvhE)

Os resultados podem ser apresentados em três formatos distintos que facilitarão o acesso as informações consolidadas e definição das políticas de acesso.

**Perfil do Cidadão:** Dados pessoais do Cidadão e seus registros nos Sistemas externos

**Dashboards:** Telas onde são apresentados os resultados dos indicadores através de representações gráficas
Alertas: Lista de pessoas identificadas em cada Alerta de Risco