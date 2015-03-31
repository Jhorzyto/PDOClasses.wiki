## Bem-vindo ao PDOClasses wiki!

Como já foi descrito no readme, esse conjunto de classes tem como objetivo executar tarefas sql como objeto, melhorando a manutenção da sql e o 'dinamismo'.

Antes, irei apresentar as classes.: 

* [Conexao.class.php](https://github.com/Jhorzyto/PDOClasses/wiki/Conexao) : Classe responsável por configurar o banco de dados, o meu está configurado para o MySql, fiquem a vontade para configurar outro banco. 
* [SelectPDO.class.php](https://github.com/Jhorzyto/PDOClasses/wiki/SelectPDO) : Classe responsável para realizar consultas sql.
* [InsertPDO.class.php](https://github.com/Jhorzyto/PDOClasses/wiki/InsertPDO) : Classe responsável para realizar inserções sql.
* [UpdatePDO.class.php](https://github.com/Jhorzyto/PDOClasses/wiki/UpdatePDO) : Classe responsável para realizar atualizações sql.
* [DeletePDO.class.php](https://github.com/Jhorzyto/PDOClasses/wiki/DeletePDO) : Classe responsável para realizar exclusões sql.

Classes opcionais : 

* [Log.class.php](https://github.com/Jhorzyto/PDOClasses/blob/master/Log.class.php) : Classe para armazenar log em caso de erros, por violação, tabela invalida ou qualquer erro relacionado a ação. O método inserirLog está vazio pois está a critério de cada um, alguns armazenam em arquivos, outros armazenam no próprio banco, então deixei vazio.

Bom, são estas!!