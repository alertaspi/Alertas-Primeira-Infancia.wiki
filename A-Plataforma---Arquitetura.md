Descrição da Arquitetura do Sistema APP ALERTA Primeira Infância.

Import Cadastro de Pessoa:
![](https://github.com/alertaspi/Alertas-Primeira-Infancia/blob/master/Arquitetura_2.jpg)

Geral:
1. Front-end Adiant
2. Base temporária
3. Pentaho
4. Base de produção em SQL

Específico:

5. Import feito no front-end e inserção nas tabelas X,Y, Z da base temporária.

6. Pentaho recupera os dados da base temporária para realizar o tratamento segundo regra dos scripts com os 5 campos(Nome, CPF, Data de Nascimento, CNS, Nome da Mãe, PIS).

7. Dados são apresentados no front-end como: Perfil do Cidadão.

Import de Atividades/Eventos:
![](https://github.com/alertaspi/Alertas-Primeira-Infancia/blob/master/Arquitetura_1.jpg)

Geral:
1. Front-end em Adiant
2. Base temporária
3. Pentaho
4. Base de produção em SQL

Específico:

5. Import feito no front-end e inserção na base temporária.

6. Pentaho recupera os dados da base temporária para realizar o tratamento.

7. Insere os dados tratados na base de produção.

8. Dados são apresentados no front-end como: Perfil do Cidadão, Alertas de risco e Indicadores.