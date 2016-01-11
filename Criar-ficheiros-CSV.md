# Criar ficheiros .CSV

Ficheiros CSV estão separados por vírgulas (**C**omma-**S**eparated **V**alues) e são úteis porque são formatos universais de leitura. Qualquer programa de análise (R, Stata, Matlab, Scilab, Octane, ...) aceitam a leitura destes tipos de ficheiros.

## Exportar como .CSV com o Google Spreadsheets

Acedendo ao menu "Ficheiro", a opção de exportar como .csv encontra-se dentro do sub-menu "Transferir como". A imagem abaixo especifica melhor o processo.

[Imgur](http://i.imgur.com/cMqnCHc.png?1)

## Exportar como .CSV em Excel


## Exportar/Criar ficheiros .CSV pelo R

Embora este software possa não ser o predilecto por muitos utilizadores, o processo de retirar colunas ou modificar as labels dos vectores para uniformizar o novo dataset com todos outros requer que seja gravado um novo ficheiro em formato .CSV. 

Em R, a tarefa é simples:

`write.csv(DATAFRAME, file="nomedonovocsv.csv")`

Este comando irá gravar um novo ficheiro csv na directoria de trabalho. 