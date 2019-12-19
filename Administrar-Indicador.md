Administração dos Indicadores, são os dashboards dos dados cruzados na base de dados. Os indicadores estão disponíveis para a área Educação, Saúde, Social e UBB.

O procedimento é:

Primeiramente identificar um possível dashboard de amostra de dados.

Exemplo: Criar dashboard do indicador A11 - Acompanhamento Pré natal.

1. Fato gerador: Identificar todas as gestantes inscritas no sistema SISPRENATAL com menos de 18 anos e comparar resultado (utilizando CNS como chave) com as que estão no programa UBB. Como resultado Listar apenas aquelas que constam no SISPRENATAL e NÃO estão no UBB.

2. Tabelas do banco de dados correlacionados: pessoas, fatos, sistema, eventos e tempo

3. Criação da View (Lógica de identificação do alerta no item 1): View são consideradas pseudo-tables, ou seja, elas são usadas junto a instrução SELECT para apresentar subconjuntos de dados presentes em tabelas reais.

4. Classe: Construção de uma classe (Uma classe é uma estrutura que abstrai um conjunto de objetos com características similares. Uma classe define o comportamento de seus objetos - através de métodos - e os estados possíveis destes objetos - através de atributos.), criada na linguagem de programação do framework adianti dentro da estrutura model da pasta do framework.

5. Criação da Tela: Desenvolver na linguagem de programação do framework adianti as telas de apresentação dos gráficos e da listagem com as pessoas identificadas pela lógica aplicada na verificação do alerta, conforme exemplo, A23 - Gestantes adolecentes fora do UBB.

![](https://github.com/alertaspi/Alertas-Primeira-Infancia/blob/master/ADM_Alertas_Exemplo1.png)

Também disponibiliza a lista de pessoas existente que fazem parte do alerta:

![](https://github.com/alertaspi/Alertas-Primeira-Infancia/blob/master/ADM_Alertas_Exemplo2.png)

Notas:

* Todos os indicadores seguem o mesmo padrão.
* Para a melhor acuracidade dos indicadores, é necessário fazer os imports de pessoas e eventos de acordo com a planilha de imports.