Bem como nem todos usam linux, resolvemos fazer essa wiki para ajudar a galera da "Janela".

Vamos iniciar o tutorial supondo que você já tenha instalado o MongoDb.

**1 -** Criar as seguintes pastas ( tem que ser as mesmas porque vamos seguir o padrão do mongodb. )

> C:\data\db

**2 -** Startar o MongoDb ( no meu caso foi instalado o x64 ) executar o seguinte comando:

> C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe

**3 -** Instalar o RoboMongo ( facil é só dar next next next )

**4 -** Conectar o RoboMongo ao MongoDb

> Abrir o RoboMongo clicar no icone MongoDB Connections
> Create
> Name: UltimaPHP
> Host: Localhost
> Port: 27017( porta default )

**5 -** Criando Banco de Dados

> Clicar com o botão direito na conexão UltimaPHP e depois a opção "Create Database"
> Nome do banco de dados: ultimaphp 

**6 -** Criando as Collections ( no SQL chamamos tb de tabelas )

> Expandir o DB ultimaphp
> Clicar com botão direito em collections 
> Opção "Create Collection"

 Criaremos 3 collections:

> accounts, players e server_starting_locations

**7 -** Importando as Collections

Dentro da pasta do UltimaPHP iremos encontrar as collections no seguinte diretorio:

> C:\UltimaPHP\tools\Mongo Database

de volta ao RoboMongo: 

>clique com botoão direito em cada collection e escolhe a opção "Insert Document" apague as {}
>copie todo conteudo da collection escolhida e cole nessa janela e de OK.

Faça esse procedimento nessas 3 collections e pronto resolvido o problema.

