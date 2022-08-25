## DESCRIÇÃO

### O script funciona da seguinte forma:
### - Recebe o arquivo CSV que foi extraido da consulta do formulário do google forms;
### - O arquivo " TratarCSVToBD.py" pega os dados do arquivo CSV e importa para o banco de dados usando a função "OPCRUD.py";
### - "OPCRUD.py" tem como função uma classe que acessa o banco de dados mysql e cadastra os usuarios com nome, email e cidade;
### - "apiclimatempo.py" recebe como argumento a função API() Que faz uma requisição da API Open Weather com a variavel cidade que é informada na hora que envia o email ao usuario;
### - "dadosdb.py" faz conexão com o mysql e retorna todas as linhas da tabela
### - "Enviar.py" usa a função dadosbd.py para enviar email para cada usuario cadastrado na tabela


