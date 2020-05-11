Descrição da Arquitetura do Sistema APP ALERTA Primeira Infância.

Import de Atividades/Eventos:
![](https://github.com/alertaspi/Alertas-Primeira-Infancia/blob/master/Arquitetura_1.jpg)

Geral:
1 - Frontend em Adiant
2 - Base temporária
3 - Pentaho
4 - Base de produção em SQL

Específico:
5 - Import feito no frontend e inserção na base temporária.
6 - Pentaho recupera os dados da base temporária para realizar o tratamento.
7 - Insere os dados tratados na base de produção.
8 - Dados são apresentados no frontend como: Perfil do Cidadão, Alertas de risco e Indicadores.

Import Cadastro de Pessoa:
![](https://github.com/alertaspi/Alertas-Primeira-Infancia/blob/master/Arquitetura_2.jpg)

Geral:
1 - Frontend Adiant
2 - Base temporária
3 - Pentaho
4 - Base de produção em SQL

Específico:
5 - Import feito no frontend e inserção nas tabelas X,Y, Z da base temporária.
6 - Pentaho recupera os dados da base temporária para realizar o tratamento segundo regra dos scripts com os 5 campos(Nome, CPF, Data de Nascimento, CNS, Nome da Mãe).
8 - Dados são apresentados no frontend como: Perfil do Cidadão.