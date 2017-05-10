O PHP por padrão não vem com o mongodb.dll instalado, então daremos uma explicação bem rapida e simples de como deve ser realizada a instalação.

1 - Baixar o DLL do site oficial 

[MongoDb Drive](http://pecl.php.net/package/mongodb)

2 - Clicar no link DLL ( aonde tem um icone do windows 10 )

3 - Baixar de acordo com a versao do seu PHP, tanto faz com ou sem thread.

4 - Extrair o .dll para a pasta ext do PHP, no meu caso é:

> C:\PHP\ext

5 - Adicionar no php.ini a seguinte linha:

> extension=php_mongodb.dll

Com isso basta startar o serviço do php novamente. E abrir o UltimaPHP. 

Espero que tenha ajudado.