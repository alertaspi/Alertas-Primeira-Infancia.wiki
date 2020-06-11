content

**1º PASSO:  Mapear os SISTEMAS DE ORIGEM que possuem cadastros de PESSOAS.**
Realizar levantamento prévio dos sistemas que possuem cadastros de crianças, gestantes e cuidadores, por exemplo:
* Cadastro Único;
* Sistema de Saúde Municipal;
* Nascimentos Maternidade;
* Alunos das unidades escolares;
* Cadastros de IPTU;
* Cadastros de Programas de Atenção a Primeira Infância;
* Cadastros de Programas de distribuição de alimentação, 

**2º PASSO: Extração** 
Realizar a extração dos dados e armazenamento em base temporária da forma como estão.
2.1 A extração de cadastros de PESSOAS em um SISTEMA DE ORIGEM é considerada válida quando:
Cada registro possui pelo de 3 a 6 campos que identificam um indivíduo:
* Nome da pessoa
* Data de nascimento
* Nome da mãe
* Número CPF
* Número CNS
* Número PIS

b)	Contém um ID DO SISTEMA DE ORIGEM, identificador ÚNICO da pessoa dentro do sistema de origem do cadastro
Este identificador pode ser composto por número ou letras e em alguns casos já evidenciamos números e letras, ou hash.
 Exemplos, No Cadastro Único esse número é o PIS, nos sistemas de IPTU é o código do contribuinte, nos sistema de atenção básico é o código do prontuário, já nos sistemas hospitalares o código do paciente.
Caso prático: CNS (Cadastro Nacional de Saúde), em alguns casos os cidadãos possuem dois números, portanto evitem adotá-lo como identificador ÚNICO.
 
2.2A extração dos dados pode ser feita de algumas formas:
a)	Através dos relatórios fornecidos pelos sistemas em formato .csv ou .xls;
b)	Download de arquivos disponibilizados pelos sistemas por competência (mês e ano de atualização), esse método é comum para bases de dados geridas pelo Governo Federal como Cadastro Único;
c)	Coleta direta nos bancos de dados, algo que tecnicamente é simples, mas mal visto pelos desenvolvedores dos sistemas por conta dos riscos de segurança. Nesse caso indicamos que a extração seja feita pelo gestor do sistema.
2.3 Serão extraídos de cada SISTEMA DE ORIGEM, a maior quantidade possível de dados dos tipos IDENTIFICADOR, COMUM E COMPLEMENTAR, conforme tabela a seguir.
Neste momento não importa a forma como os dados serão fornecidos pelo SISTEMAS DE ORIGEM, a estratégia é que os sistemas mantenham seu modelo de dados.

Tipo Campo	Descrição	Dados
Identificador	São os campos mais importantes para a integração dos dados, através destes será feita a comparação entre os cadastros das pessoas para identificar duplicidades.

Toda vez que for extrair os cadastros de um sistema para integração os registros devem possuir pelo menos 3 campos completos de cada um doa 6 dados. Quanto mais campos completos, melhor a capacidade de integração e redução das duplicidades	1.	Nome da pessoa
2.	Data de nascimento
3.	Nome da mãe
4.	Número CPF
5.	Número CNS
6.	Número PIS
Comum	Campo comum entre os sistemas 	1.	id pessoa origem
2.	Competência 	
Complementar	Informações que irão qualificar o cadastro de uma pessoa dentro da base de dados e servirão para gerar os Indicadores e Alertas de Risco baseados no perfil das pessoas. Sexo, faixa etária, bairro...	1.	sexo
2.	rg
3.	nome do pai
4.	número telefone
5.	e-mail
6.	cep
7.	endereço
8.	número endereço
9.	referência - complemento
10.	bairro
11.	cidade
12.	uf
13.	Data atualização
14.	Data cadastro
Padronizado	Campos internos do que serão preenchidos durante as operações de importação dos dados	1.	Código sistema no DW
2.	Nome
3.	Data info

Ao final converta todos os arquivos em .csv, e crie um índice para os SISTEMAS DE ORIGEM, por exemplo:
1.	Cadastro Único;
2.	Sistema de Saúde Municipal;
3.	Nascimentos Maternidade;
4.	Alunos das unidades escolares;
5.	Cadastros de IPTU;
6.	Cadastros de Programas de Atenção a Primeira Infância;
7.	Cadastros de Programas de distribuição de alimentação, 
4º PASSO: Criação do Banco de dados
Escolha o banco de dados que mais convém ao Desenvolvedor e crie as tabelas abaixo, de acordo com modelo de dados sugerido em https://github.com/alertaspi/Alertas-Primeira-Infancia/wiki/Back-End:-Banco-de-Dados-com-Estrutura-de-Tabelas
TABELAS	DESCRIÇÃO
PESSOAS	Armazena os cadastros das pessoas 
PESSOAS_CONTATOS	Armazena o histórico de contato das pessoas
PESSOAS_ALERTAS	Armazena pessoas que foram identificados em um alerta
PESSOAS_ALERTAS_ACOES	Armazena qual foi a ação atribuída as pessoas com alertas identificados
ALERTA_STATUS	Descreve os alertas
ENTIDADES	Registra as Instituições vinculadas as atividades
EVENTOS	Armazena os registros de atividades.
REGISTROS_DAS__IMPORTACOES_EVENTO	Registra as importações de eventos
REGISTROS_DAS__IMPORTACOES	Registra as importações de pessoas
INDICE_IMC	Tabela de registro das informações para cálculo do IMC
IMUNIZAÇÃO	Registra as informações de vacinas
FATOS	Tabela que utiliza as métricas aditivas
FATOS_DADOS	Registra os fatos cruzando os indicadores dos dados relacionado ao cidadão e o evento.
FATOS_DADOS_TIPOS	Tabela de registro de modelo de importação de pessoas
PESSOAS_SITUACAO	Representa a dimensão que acompanha o atendimento do cidadão.
PESSOAS_SITUACAO_TIPO	Armazena o estado do atendimento do cidadão. Ex: Em atendimento, concluído etc.
PESSOAS_SISTEMAS	Informações do cidadão no sistema de origem
SISTEMAS	Armazena os sistemas dos programas
TEMPO	Representa a dimensão tempo, e lista os períodos de acordo com o desejado. Ex: Trimestre, semestre etc.
TABELAS TEMPORÁRIAS	DESCRIÇÃO
PESSOAS_IMPORT	Amazena pessoas que são cadastradas manualmente no sistema
PESSOAS_PESSOAS_IMPORT	Tabela de controle para processamento
IMPORT_DADOS	Armazena os últimos dados importados do cidadão


Caso prático: O Município de Boa Vista com aproximadamente 400mil habitantes utiliza um banco de dados SQL em um Servidor local Servidor de marca DELL, modelo POWER EDGE T-340, contendo um processador Xeon E-2124 de 3.30 Ghz, memória Ram de 16 Gb, dois HD SATA de 01 Tb cada, Fonte redundante, Sistema operacional Windows Server Standard. Já no Distrito Federal com 3 milhões de habitantes utiliza banco NoSQL em nuvem, com 64Gb de Ram e 2Tb de armazenamento. Em ambos os casos a infraestrutura é suficiente comparada a demanda. 
5º PASSO: Padronização dos dados
Neste passo desenvolva os scripts de padronização dos dados também conhecido como “DE- PARA”.
Os campos dos dados coletados nos SISTEMAS DE ORIGEM têm um padrão de dados diferente do sugerido, por exemplo: Data de Nascimento, no modelo referencial deve ser adotado YYYY-MM-DD (ano-mês-dia), já nos sistemas de origem essa dado pode estar como  YYYY-MM-DD hh:mm:ss, ou DD-MM-YYYY.
Padrão de dados sugerido: https://github.com/alertaspi/Alertas-Primeira-Infancia/wiki/Modelo-de-Dados-Importa%C3%A7%C3%A3o
Dica: Armazene os dados brutos em uma base temporária caso ocorra algum problema durante o próximo passo.
6º PASSO: Identificação das duplicidades
Neste momento o desenvolvedor do sistema deve optar por alguma ferramenta de BI, a plataforma Alertas da Primeira Infância, utiliza o PENTAHO como solução (https://pt.wikipedia.org/wiki/Pentaho), porem existem outras como Elastic Search (https://pt.wikipedia.org/wiki/Elasticsearch) ou Qlik (https://en.wikipedia.org/wiki/Qlik) que também podem desempenhar as atividades de forma satisfatória.
Dentro da ferramenta selecionada comece a construir os processos:
a)	O primeiro deve ser executado a limpeza, para remoção de cadastros de contenham nomes de pessoas como:
•	INDEFINIDO
•	NÃO INFORMADO
•	NOME DE FRUTAS
•	NOME DE CIDADES
•	APENAS NOME SEM SOBRENOME
Entenda: Essa “sujeira” nasce por duas razões principais:
1)Parte dos colaboradores não imaginam que os campos de preenchimento do cadastro servem para algo no futuro, então digitam qualquer informação para completar os campos obrigatório. Cabe como ação complementar nessa etapa identificar os usuários responsáveis pela inserção dos cadastros que geram essa sujeira. Demonstre com oficinas de análise de dados, que a partir de agora eles são parte importante para o desenvolvimento da primeira infância no município.
2) Atendimento a Indígenas e pessoas sem identificação nas unidades de saúde. Neste caso o melhor a fazer é instruir que as unidades de saúde identifiquem todos com apenas um nome, por exemplo SEM IDENTIFICAÇÃO e INDIGENA SEM IDENTIFICAÇÃO, isso facilita a limpeza.
  
b)	Logo em seguida crie um processo de comparação dos campos de IDENTIFICAÇÃO com uma lógica simples que já será um bom passo inicial, construa as estratégias de Machine Learning, se necessário for, como melhoria.

PESSOAS NO BANCO DE DADOS	PESSOAS IMPORTAÇÃO SISTEMA DE ORIGEM	RESULTADO FOI POSITIVO?
Nome da pessoa	Nome da pessoa	
Data de nascimento	Data de nascimento	
Nome da mãe	Nome da mãe	
Número CPF	Número CPF	
Número CNS	Número CNS	
Número PIS	Número PIS	

Este processo deve gerar 4 gatilhos de acordo com o resultado dos encontros POSITIVOS:
1.	Salvar a cadastro importado na tabela de PESSOAS do banco de dados;
2.	Quando 2 campos ou menos não tiveram resultado POSITIVO é atribuído um número sequencial chamado IDP (INDICE PRONTURARIO) – Esse INDICE quer dizer que aquele é o cadastro principal do cidadão e dos demais que foram encontrados não receberam IDP, mas serão relacionados a um IDP. 
3.	As relações entre IDP e Cadastros da Tabela Pessoas são realizadas em outra tabela que chamamos de Pessoas_Sistemas. Nesta tabela teremos o ID do banco e ID DE ORIGEM SISTEMA e o ID SISTEMA. Essa tabela será utilizada para vincular as pessoas as atividades posteriormente.
 
4.	Se 3 campos ou mais tiveram resultado positivo trata-se da mesma pessoa, quando isso ocorre é adicionado a relação desse cadastro com o IDP do indivíduo, na tabela PESSOAS_SISTEMAS 
Dica: Quando realizar o primeiro processamento, escolha o SISTEMA DE ORIGEM com dados mais confiáveis que possui maior número de cadastros, e compare ele com ele mesmo para iniciar a contagem do IDP. 
Caso prático: Na plataforma Alertas de Risco Primeira que o adota o Pentaho como ferramenta, apresentamos abaixo um exemplo do processo completo de importação + identificação de duplicidades. 
  


Caso prático: Na base de cadastros do Governo do Distrito Federal existiam 15milhoes de cadastros, no processamento simples os cadastros foram unificados e reduzidos a 5.7milhoes pessoas únicas, porém com a adoção de Machine Learning e novas regras de comparação descobriu-se que se tratava de 3.8milhoes de pessoas únicas com acuracidade de 92% dos resultados. 
Isso foi alcançado após a inclusão de duas etapas no processo, a primeira antes do processamento da identificação que “ajustava” os nomes digitados de forma incorreta (referência https://brasil.io/dataset/genero-nomes/nomes/ ) e outra no final com a validação dos registros no Cadastro Nacional de Saúde e Receita Federal. Para projetos com menor volume de dados isso pode ser feito ao longo do tempo manualmente pelas próprias equipes nos sistemas de origem.

Caso prático: A implantação do Machine Learning melhora a encontro dos registros, pois trata casos como estes que são comuns, principalmente nos sistemas de saúde. São situações onde 3 campos foram positivos, mas existe campos adicionais com conflitos de informações. No modelo simples preserve o registro mais atual no cadastro com IDP.





 

Após realizar o tratamento de todos os cadastros passiveis de integração teremos as tabelas SISTEMAS, PESSOAS e PESSOAS_SISTEMAS totalmente preenchidas.
Dica: Execute testes por amostragem verificando a tabela pessoas do banco com os arquivos de importação originais, para assegurar que os scripts e processos estão operando corretamente.
PASSO 7: Mapear as ATIVIDADES que irão compor os Indicadores e Alertas de Risco
Previamente o grupo responsável por desenvolver os Indicadores e Alertas deve definir os métodos de cálculo e atividades vinculadas a cada INDICADOR e ALERTA DE RISCO conforme orientação da publicação INDICADORES PRIMEIRA INFANCIA.
Neste passo é necessário criar um índice para cada tipo de atividade relacionando ao ID do SISTEMA DE ORIGEM, na tabela EVENTOS, por exemplo:
INDICE	ID SISTEMA	NOME SISTEMA	ATIVIDADE
1	1	Cadastro Único	Bolsa Família
2	2	Cadastro Único	Visita Criança Feliz
3	2	Sistema de Saúde Municipal	Consulta pré-natal
4	2	Sistema de Saúde Municipal	Vacina
5	2	Sistema de Saúde Municipal	Abertura Gestação
6	4	Alunos Unidades Escolares	Matrícula 
7	6	Programa Primeira Infância Municipal	Inscrição Programa
8	6	Programa Primeira Infância Municipal	Participação encontro gestantes


PASSO 8: Extração das atividades 
8.1Na extração, uma ATIVIDADE é considerado válida quando:
A)	Contém um ID DO SISTEMA DE ORIGEM, identificador ÚNICO da pessoa dentro do sistema vinculado a atividade
Este identificador pode ser composto por número ou letras e em alguns casos já evidenciamos números e letras, ou hash.
 Exemplos, No Cadastro Único esse número é o PIS, nos sistemas de IPTU é o código do contribuinte, nos sistema de atenção básico é o código do prontuário, já nos sistemas hospitalares o código do paciente.
 
8.2A extração dos dados pode ser feita de algumas formas:
b)	Através dos relatórios fornecidos pelos sistemas em formato .csv ou .xls;
c)	Download de arquivos disponibilizados pelos sistemas por competência (mês e ano de atualização), esse método é comum para bases de dados geridas pelo Governo Federal como Cadastro Único;
d)	Coleta direta nos bancos de dados, algo que tecnicamente é simples, mas mal visto pelos desenvolvedores dos sistemas por conta dos riscos de segurança. Nesse caso indicamos que a extração seja feita pelo gestor do sistema.

8.3 Será extraído de cada SISTEMA DE ORIGEM, a maior quantidade possível de dados da ATIVIDADE os tipos IDENTIFICADOR, COMUM E COMPLEMENTAR, conforme tabela a seguir.
Neste momento não importa a forma como os dados serão fornecidos pelo SISTEMAS DE ORIGEM, a estratégia é que os sistemas mantenham seus modelos de dados.

Tipo Campo	Descrição	Dados
Identificador	São os campos mais importantes para a integração dos dados, através destes será feita a comparação entre os cadastros das pessoas para identificar duplicidades.

	1.	nome
2.	cns
3.	cpf
4.	pis/nis
5.	data de nascimento
6.	nome da mãe
Comum	Campos comuns entre todos os sistemas de origem 	7.	id pessoa origem
8.	data evento
9.	competência 
10.	id do evento na origem	
Específico	Campos adicionais relacionados aos indicadores.
Exemplo: Para cálculo do atraso em atendimento de pré-natal é necessário saber a idade gestacional, portanto essa informação deve ser fornecida na importação da atividade Gestação.	11.	Status
12.	Data inativação programa
13.	Gestação
14.	peso
15.	altura
16.	dum
17.	dpp
18.	semana gestacional
19.	local
20.	profissional
Padronizado	Campos internos do que serão preenchidos durante as operações de importação dos dados	21.	índice atividade no banco
22.	nome
23.	sistema
24.	data importação

Ao final converta todos os arquivos em .csv, e identifique com o índice das atividades da tabela de EVENTOS.
9º PASSO: Padronização dos dados
Neste passo desenvolva os scripts de padronização dos dados também conhecido como “DE PARA”.
Os campos dos dados coletados nos SISTEMAS DE ORIGEM têm um padrão de dados diferente do sugerido para automatização, por exemplo: Data de Nascimento, no modelo referencial deve ser adotado YYYY-MM-DD (ano-mês-dia), já nos sistemas de origem essa dado pode estar como  YYYY-MM-DD hh:mm:ss, ou DD-MM-YYYY.
Padrão de dados sugerido: https://github.com/alertaspi/Alertas-Primeira-Infancia/wiki/Modelo-de-Dados-Importa%C3%A7%C3%A3o 
Complete os campos classificados como obrigatórios antes de passar para próximo passo
10º PASSO: Importação
Na importação das ATIVIDADES é o momento onde começa a seleção dos dados que serão tratados como INDICADORES, dos que serão ALERTAS DE RISCO.
Um mesmo conjunto de dados pode servir para INDICADORES e ALERTAS DE RISCO, quando isso ocorre, este registro irá passar por mais de um script, pois um deles irá analisar o conjunto de dados como insumo na perspectiva de indicador e o outro como alerta de risco.
10.1 Construa o script de importação na plataforma de BI selecionada, ele deve:
•	Receber uma ATIVIDADE de acordo com seu INDICE que irá determinar quais campos são importantes para cada tipo de atividade;
•	Alimentar o campo de DATA DA IMPORTAÇÃO;
•	Registrar cada atividade importada da tabela FATOS_DADOS com seus devidos atributos;
•	Disparar execução das views dos ALERTAS DE RISCO, apenas para as atividades que possuem relação com ALERTA DE RISCO.
10.2 Construa as VIEWS dos ALERTAS DE RISCO
•	Durante a importação das atividades é feita a verificação das pessoas que estão dentro dos parâmetros de classificação como um Alerta de Risco.
Para cada indivíduo identificado dentro de determinado parâmetro é feito um registro nas tabelas PESSOAS_ALERTAS, ALERTA_STATUS e PESSOAS_ALERTAS_ACOES .
Dica: Comece por ALERTAS sem relação com frequência, por exemplo, Gestantes inscritas no Bolsa família e depois crie alertas com frequência, como Gestantes inscritas no Bolsa família em atraso com pré-natal. 
Para alguns ALERTAS de frequência será necessário desenvolver tabelas auxiliares, isso ocorre principalmente quando atividades são analisadas com parâmetros pré-definidos como, curva de crescimento da criança, pré-natal, imunização, participação em atividades nos programas de primeira infância.
10.3 Importe os arquivos padronizados utilizando o script de importação de ATIVIDADES.
11º PASSO: Consultas indicadores
As consultas para visualização dos indicadores serão construídas utilizando as tabelas PESSOAS e FATO_DADOS para isso o desenvolvedor deverá se atentar a tabela EVENTOS.
Para cada indicador será construída uma consulta, seguindo o método de cálculo definido pela equipe de INDICADORES.
Caso prático: Indicador % de Gestantes Adolescentes
TABELA FATOS_DADOS: Identificação de todas as atividades com ID da tabela de EVENTOS (Início Gestação) sem registro de ID da tabela de EVENTOS (Encerramento Gestação) exceto ID da tabela de eventos com mais de 42 semanas da data de registro da atividade no SISTEMA DE ORIGEM.
Com o resultado dessa consulta foi possível identificar todas as GESTAÇÕES EM ABERTO.
A partir deste resultado é feita a consulta da tabela PESSOAS, para quantificar os IDP que possuem menos de 18 anos e 365dias contados a partir do campo DATA DE NASCIMENTO.
Neste momento temos o total de gestações em aberto e o total de Gestações em aberto de Adolescentes para realizar o cálculo percentual.
 
12º PASSO: Consulta alertas
Diferente dos indicadores que são dependentes uma consulta para gerar resultados, os Alertas de Risco nascem no momento da importação de determinadas atividades, portanto a consulta dos alertas é mais simples.
Todos os alertas identificados estarão na tabela PESSOAS_ALERTAS e os tipos de alertas na tabela ALERTAS_STATUS, assim para listar
Alertas vinculados a uma pessoa: Na tabela PESSOAS_ALERTAS indique qual IDP deseja visualizar e serão apresentados todos os ID DE ALERTA vinculados a essa pessoa, consulte a tabela ALERTAS_STATUS para apresentador o nome do alerta.
Alertas por tipo e pessoas identificadas: Na tabela PESSOAS_ALERTAS indique qual ID DE ALERTA deseja visualizar se serão apresentados todos os IDP de pessoas que receberam esse alerta, consulte a tabela PESSOAS e aplique filtros por faixa etária, bairro ou outros campos do modelo de dados.
No modelo de dados sugerido os alertas podem gerar histórico e status, que por sua vez se tornam indicadores de monitoramento dos casos de risco. Desta forma é possível monitorar se as pessoas que mais precisam dos serviços de atenção a primeira infância estão sendo atendidas e suas recorrências de alertas.

INTERFACE PARA OS USUARIOS
Após a construção de toda a estrutura de extração, processamento e identificação dos indicadores e alertas é hora de facilitar o acesso aos resultados para os usuários que atuam em campo.


 
Os resultados podem ser apresentados em três formatos distintos que irão facilitar o acesso as informações consolidadas e definição das políticas de acesso.
Perfil do Cidadão: Dados pessoais do Cidadão e seus registros nos Sistemas externos
Dashboards: Telas onde são apresentados os resultados dos indicadores através de representações gráficas
Alertas: Lista de pessoas identificadas em cada Alerta de Risco
