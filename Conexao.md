## Conexao.class.php

Está classe é instanciada automaticamente dentro das outras classes, contudo é necessário fazer um require_once dela. Essa página não vai explicar como fazer essa parte, acredito que todos aqui sabem fazer um require ou include , rs.

Configurando as informações do banco de dados:

1. Inserindo o host do Mysql: Linha 36 ( **const HOST_NOME = "localhost";** ) .
1. Inserindo o nome do usuário do Mysql: Linha 37 ( **const HOST_USUARIO = "root";** ) .
1. Inserindo a senha do usuário do Mysql: Linha 38 ( **const HOST_SENHA = "";** ).
1. Inserindo a porta do Mysql: Linha 39 ( **const HOST_PORTA = "3306";** ).
1. Inserindo o nome do banco do Mysql que sua aplicação está executando: Linha 40 ( **const DB_NOME = "dbnameee";** ).

como podem ver, a configuração é simples, acho que não precisarei explicar nada aqui! :D 