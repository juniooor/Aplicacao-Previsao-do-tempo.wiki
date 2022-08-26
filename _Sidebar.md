# **Funções detalhadas de cada script**

* ## TratarCsvToBD.py
> Uso a função With para abrir a planilha e adcionando os dados da tabela em uma lista, depois utilizo IF para verificar a opção escolhida pelo usuario de cadastro, alteração ou exclusão dos dados, e logo na opção de criar já verifico se o usuario já foi cadastrado consultando diretamente no banco de dados 

* ## opcrud.py 
> Cria o banco de dados no MySQL utilizando a Classe Cadastrar; 
> a função __init__ inicia o banco de dados, e as demais bem intuitivo "Criar", "Alterar_dados" e "Deletar"

* ## dadosbd.py
> Faz conexão com o servidor MySql e retorna as linhas da tabela podendo usar os dados como nome, email e cidade

* ## apiclimatempo.py
> Criei a função chamada api que recebe como parametro a cidade que o usuario escolheu e retorna as condiçoes de tempo e temperatura

* ## enviar.py
> Recebe o modulo dadosdb.py para enviar o email para cada usuario utilizando o o laço de repetição FOR onde dentro do laço eu passo a função API() com o nome da cidade e horario que foi realizado a consulta

