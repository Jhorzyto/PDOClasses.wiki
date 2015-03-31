## SelectPDO.class.php

Para usar essa classe, é necessário instancia-la em um objeto.

Está classe é responsável por realizar consultas de diversas formas no sql, até com relacionamento.!

Vamos começar!!

### 1. Método construtor.
Vamos começar pelo método construtor, onde recebe como único parâmetro o nome da tabela:

`$consulta =  new SelectPDO( 'tbl_usuarios' );` 
> Nesse exemplo, instanciei o objeto e ao mesmo tempo adicionei o nome da tabela que irei trabalhar. Bem simples esse! 

### 2. Método "adicionarCondicoes"
Usado para adicionar comparações na consulta, ou os famosos where. É o ponto chave para uma consulta específica. Esse método possuí 4 parâmetros. Para cada condição, você precisará chamar esse método. 

* 1º Parâmetro ( Coluna ) **Obrigatório** : 
> Esse parâmetro recebe o nome da coluna da tabela no qual você deseja fazer a comparação com um valor.

* 2º Parâmetro ( Operador ) **Obrigatório** : 
> Esse parâmetro recebe o operador de comparação entre a tabela e o valor. Parâmetros aceitos "=", ">", ">=", "<", "<=", "<>", "LIKE", "NOT LIKE".
* 3º Parâmetro ( Valor ) **Obrigatório** : 
> Esse parâmetro recebe o valor para ser comparado à coluna.

* 4º Parâmetro ( Blindagem ) **Não obrigatório** : 
> Esse parâmetro tem valor padrão **false**, utilizamos ele quando precisamos usar alguma função no valor ou quando o valor é o nome de outra coluna. 

Agora que já expliquei os parâmetros, vamos aos exemplos:

**Exemplo 1**

Linha SQL

`SELECT nome, email, email2 FROM tbl_usuarios WHERE id = 2;`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'tbl_usuarios' );`

`$consulta->adicionarCondicoes( 'id' , "=" , 2 );`

`$consulta->adicionarColunas( 'nome' );`

`$consulta->adicionarColunas( 'email' );`

`$consulta->adicionarColunas( 'email2' );`

`$resultado = $consulta->processarPDO();`

**Exemplo 2**

Linha SQL

`SELECT nome, email, email2 FROM tbl_usuarios WHERE id = ABS(-2);`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'tbl_usuarios' );`

`$consulta->adicionarCondicoes( 'id' , "=" , 'ABS(-2)' , false );`

`$consulta->adicionarColunas( 'nome' );`

`$consulta->adicionarColunas( 'email' );`

`$consulta->adicionarColunas( 'email2' );`

`$resultado = $consulta->processarPDO();`

**Exemplo 3**

Linha SQL

`SELECT * FROM Customers WHERE (City='Berlin' OR City='München') AND Country='Germany';`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'Customers' );`

`$consulta->adicionarColunas( );`

`$consulta->adicionarCondicoes( 'City' , "=" , 'Berlin' );`

`$consulta->adicionarCondicoes( 'City' , "=" , 'München' );`

`$consulta->adicionarCondicoes( 'Country' , "=" , 'Germany' );`

`$consulta->adicionarComparador( "OR" );`

`$consulta->adicionarComparador( );`

`$resultado = $consulta->processarPDO();`

> Observação: Notem que quando se trata com mais de 2 condições, a classe compara a primeira com a segunda e depois com a 3, matematicamente e logicamente falando, as condições ficarão assim **( x = 2 ou x = 3 ) & y = 4**. Quando se trata de 4 condições, a coisa muda pouca coisa **( x = 2 ou x = 3 ) & ( y = 4 ou y = 5 )**, caso seja 5 **( x = 2 ou x = 3 ) & ( y = 4 ou y = 5 ) & y = 4**, assim por diante, basta adaptar a lógica para a consulta.