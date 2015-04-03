## SelectPDO.class.php

Para usar essa classe, é necessário instancia-la em um objeto.

Está classe é responsável por realizar consultas de diversas formas no sql, até com relacionamento.!

Vamos começar!!

### 1. Método construtor.
Vamos começar pelo método construtor, onde recebe como único parâmetro o nome da tabela:

**`$consulta =  new SelectPDO( 'tbl_usuarios' );`**
> Nesse exemplo, instanciei o objeto e ao mesmo tempo adicionei o nome da tabela que irei trabalhar. Bem simples esse! 

### 2. Método "clausula"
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

**`$consulta->clausula( 'id' , "=" , 2 );`**

`$consulta->coluna( 'nome' );`

`$consulta->coluna( 'email' );`

`$consulta->coluna( 'email2' );`

`$resultado = $consulta->processarPDO();`

**Exemplo 2**

Linha SQL

`SELECT nome, email, email2 FROM tbl_usuarios WHERE id = ABS(-2);`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'tbl_usuarios' );`

**`$consulta->clausula( 'id' , "=" , 'ABS(-2)' , false );`**

`$consulta->coluna( 'nome' );`

`$consulta->coluna( 'email' );`

`$consulta->coluna( 'email2' );`

`$resultado = $consulta->processarPDO();`

**Exemplo 3**

Linha SQL

`SELECT * FROM Customers WHERE (City='Berlin' OR City='München') AND Country='Germany';`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'Customers' );`

`$consulta->coluna( );`

**`$consulta->clausula( 'City' , "=" , 'Berlin' );`**

**`$consulta->clausula( 'City' , "=" , 'München' );`**

**`$consulta->clausula( 'Country' , "=" , 'Germany' );`**

`$consulta->operadorClausula( "OR" );`

`$consulta->operadorClausula( );`

`$resultado = $consulta->processarPDO();`

> Observação: Notem que quando se trata com mais de 2 condições, a classe compara a primeira com a segunda e depois com a 3, matematicamente e logicamente falando, as condições ficarão assim **( x = 2 ou x = 3 ) & y = 4**. Quando se trata de 4 condições, a coisa muda pouca coisa **( x = 2 ou x = 3 ) & ( y = 4 ou y = 5 )**, caso seja 5 **( x = 2 ou x = 3 ) & ( y = 4 ou y = 5 ) & y = 4**, assim por diante, basta adaptar a lógica para a consulta.

### 3. Método "semLinhasRepeditas"
Método de uso opcional e sem parâmetros. Seu uso impede que tenham linhas duplicadas na consulta. Simples :D

Como ele é tão simples, reaproveitarei o exemplo anterior.

**Exemplo 1**

Linha SQL

`SELECT DISTINCT nome, email, email2 FROM tbl_usuarios WHERE id = 2;`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'tbl_usuarios' );`

`$consulta->clausula( 'id' , "=" , 2 );`

**`$consulta->semLinhasRepeditas( );`**

`$consulta->coluna( 'nome' );`

`$consulta->coluna( 'email' );`

`$consulta->coluna( 'email2' );`

`$resultado = $consulta->processarPDO();`

### 4. Método "clausulaPorIntervalo" 
Este método é responsável por realizar condições por busca em intervalo entre dois números ou duas datas. Ele possui 3 parâmetros. Caso esteja usando o método **"clausula"**, as condições realizada por esse método serão executadas após as do método **"clausula"**.

* 1º Parâmetro ( Coluna ) **Obrigatório** :  
> Este parâmetro recebe o nome da coluna no qual deseja buscar.

* 2º Parâmetro ( Valor Inicial ) **Obrigatório** :  
> Este parâmetro recebe o valor inicial do intervalo.

* 3º Parâmetro ( Valor Final ) **Obrigatório** :  
> Este parâmetro recebe o valor final do intervalo.

Vamos aos exemplos

**Exemplo 1:**

Linha SQL

`SELECT * FROM Products WHERE Price BETWEEN 10 AND 20;`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'Products' );`

**`$consulta->clausulaPorIntervalo( 'Price' , 10 , 20 );`**

`$consulta->coluna( );`

`$resultado = $consulta->processarPDO();`

**Exemplo 2:**

Linha SQL

`SELECT nome_completo, data_nascimento FROM usuarios WHERE data_nascimento BETWEEN 1990-01-01 AND 1999-12-31;`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'usuarios' );`

**`$consulta->clausulaPorIntervalo( 'data_nascimento' , '1990-01-01' , '1999-12-31' );`**

`$consulta->coluna( 'nome_completo' );`

`$consulta->coluna( 'data_nascimento' );`

`$resultado = $consulta->processarPDO();`

### 5. Método "operadorClausula" 
Este método é responsável por atribuir os operadores lógicos entre as condições, caso suas condições sejam apenas "AND", seu uso é opcional, entretanto se deseja usar "OR" ou "NOT", é necessário utilizar este método. 

* 1º Parâmetro ( Operador Lógico ) **Não obrigatório** : 

> Este parâmetro tem valor padrão **AND**, os valores aceitos são "AND" , "OR" , "NOT".

Vamos ao exemplo

**Exemplo 1:**

Linha SQL

`SELECT * FROM Customers WHERE City='Berlin' OR City='München';`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'Customers' );`

`$consulta->clausula( 'City' , "=" , 'Berlin' );`

`$consulta->clausula( 'City' , "=" , 'München' );`

**`$consulta->operadorClausula( "OR" );`**

`$consulta->coluna( );`

`$resultado = $consulta->processarPDO();`

> Observação: Notem que esse método é opcional, pode ser usado para as condições geradas por **"clausula"** e **"clausulaPorIntervalo"** , para cada condição após a primeira, você pode adicionar um operador lógico, caso contrário o AND é atribuído automaticamente.

### 6. Método "coluna" 
Este método é responsável por atribuir as colunas nas quais você deseja recebe as informações, esse método precisa ser chamado ao menos uma vez.

* 1º Parâmetro ( Nome da Coluna ) **Não obrigatório** :  

> Este parâmetro tem valor padrão **'*'** , que é responsável por mostrar todas as colunas da tabela. Os valores recebidos nesse parâmetro podem ser por exemplo 'username' ou '(user.username) as User_name', dependendo dá lógica, este segundo exemplo usamos geralmente no caso do inner join.

Vamos ao exemplo, aproveitando o exemplo anterior

**Exemplo 1:**

Linha SQL

`SELECT City, Country FROM Customers WHERE City='Berlin' OR City='München';`

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'Customers' );`

`$consulta->clausula( 'City' , "=" , 'Berlin' );`

`$consulta->clausula( 'City' , "=" , 'München' );`

`$consulta->operadorClausula( "OR" );`

**`$consulta->coluna( 'City' );`**

**`$consulta->coluna( 'Country' );`**

`$resultado = $consulta->processarPDO();`

### 7. Método "relacionamento" 
Este método é responsável por adicionar tabelas para realizar consultas relacionadas, se o usuário usar apenas 1 parâmetro, o sistema faz o relacionamento atráves do Natual Join, contudo se os outros 2 parâmetros estiverem preenchidos, o sistema usa o inner join.

* 1º Parâmetro ( Nome da Tabela para Relacionamento ) **Obrigatório** :  

> Este parâmetro recebe o nome da tabela no qual a consulta fará relacionamento, tanto para natural join, quando para inner join.

* 2º Parâmetro ( Nome da coluna da tabela atual para condição ) **Não obrigatório** : 

> Este parâmetro recebe o nome da coluna da tabela atual que deseja comparar com a coluna da tabela de relacionamento, usada apenas caso escolha inner join como relacionamento.

* 3º Parâmetro ( Nome da coluna da tabela de relacionamento para condição ) **Não obrigatório** : 

> Este parâmetro recebe o nome da coluna da tabela de relacionamento que deseja comparar com a coluna da tabela atual, usada apenas caso escolha inner join como relacionamento.

Vamos aos exemplos

**Exemplo 1: Natural Join**

Linha SQL

`SELECT id,aval1,cval1 FROM table111 NATURAL JOIN table113;` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'table111' );`

`$consulta->coluna( 'id' );`

`$consulta->coluna( 'aval1' );`

`$consulta->coluna( 'cval1' );`

**`$consulta->relacionamento( 'table113' );`**

`$resultado = $consulta->processarPDO();`

**Exemplo 2: Inner Join**

Linha SQL

`SELECT p.*, c.nome AS categoria FROM produtos AS p INNER JOIN categorias AS c ON p.categoria_id = c.id ORDER BY p.nome ASC;` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'produtos AS p' );`

`$consulta->coluna( 'p.*' );`

`$consulta->coluna( '(c.nome) AS categoria' );`

**`$consulta->relacionamento( 'categorias AS c' ,' p.categoria_id' ,' c.id' );`**

`$consulta->ordenacao( 'p.nome' );`

`$resultado = $consulta->processarPDO();`

> Observação: Notem que no segundo exemplo é necessário ter um pouco de atenção e de conhecimento de inner join para fazer uma comparação. A principio pode ser difícil, mas com o tempo é bem simples compreender, além de adicionar vários relacionamentos. rs

### 8. Método "ordenacao" 
Este método é responsável por adicionar uma ordenação por coluna em crescente ou decrescente.

* 1º Parâmetro ( Nome da coluna para ordenar ) **Obrigatório** :  

> Este parâmetro recebe o nome da coluna no qual deseja ordenação.

* 2º Parâmetro ( Tipo de ordenação ) **Não obrigatório** : 

> Este parâmetro tem como valor padrão **"ASC"**, os valores permitidos são "ASC" e "DESC". Este parâmetro armazena o tipo de ordenação que deseja à coluna.

Vamos aos exemplos

**Exemplo 1**

Linha SQL

`SELECT * FROM t1 WHERE key_part1 > constant ORDER BY key_part1 ASC;` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 't1' );`

`$consulta->clausula( 'key_part1' , ">" , 'constant' );`

`$consulta->coluna( );`

**`$consulta->ordenacao( 'key_part1' , 'ASC' );`**

`$resultado = $consulta->processarPDO();`

**Exemplo 2**

Linha SQL

`SELECT * FROM t1 ORDER BY key_part1 DESC, key_part2 ASC;` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 't1' );`

`$consulta->coluna( );`

**`$consulta->ordenacao( 'key_part1' , 'DESC' );`**

**`$consulta->ordenacao( 'key_part2' );`**

`$resultado = $consulta->processarPDO();`

### 9. Método "limite" 
Este método é responsável por adicionar um limite na quantidade de linhas da consulta.

* 1º Parâmetro ( Limite inicial ) **Obrigatório** :  

> Este parâmetro recebe o número do limite inicial.

* 2º Parâmetro ( Limite final ) **Obrigatório** : 

> Este parâmetro recebe o número do limite final.

Método bem simples, vamos aos exemplos para ficar mais claro.

**Exemplo 1**

Linha SQL

`SELECT * FROM noticias WHERE ativa = 1 ORDER BY data DESC LIMIT 0, 15` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'noticias' );`

`$consulta->clausula( 'ativa' , "=" , 1 );`

`$consulta->coluna( );`

`$consulta->ordenacao( 'data' , 'DESC' );`	

**`$consulta->limite( 0 , 15 );`**

`$resultado = $consulta->processarPDO();`

**Exemplo 2**

Linha SQL

`SELECT * FROM noticias WHERE ativa = 1 ORDER BY data DESC LIMIT 30, 15` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'noticias' );`

`$consulta->clausula( 'ativa' , "=" , 1 );`

`$consulta->coluna( );`

`$consulta->ordenacao( 'data' , 'DESC' );`	

**`$consulta->limite( 30 , 15 );`**

`$resultado = $consulta->processarPDO();`

### 10. Método "processarPDO" 
Este método mais importante da classe, é ele quem faz todo o processo e converte consulta para o pdo. Ele não tem parâmetros e seu retorno é um objeto do tipo **"PDO"** caso ocorra tudo bem, caso contrário ele retorna **"false"** . Ahhh, esse método só pode ser chamado após organizar sua consulta, recomendamos armazenar o retorno desse método em outra variável como podem ver nos exemplos. 

Vamos aos exemplos.

**Exemplo 1**

Linha SQL

`SELECT nome, email, email2 FROM tbl_usuarios WHERE id = 2;` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'tbl_usuarios' );`

`$consulta->clausula( 'id' , "=" , 2 );`

`$consulta->coluna( 'nome' );`

`$consulta->coluna( 'email' );`

`$consulta->coluna( 'email2' );`

**`$resultado = $consulta->processarPDO();`**

`if ( is_object($resultado) ) {`

`	echo "Esta consulta retornou " . $resultado->rowCount() . " linhas!\n\n"; `

`	foreach ( $resultado->fetchAll(PDO::FETCH_ASSOC) as $valor) `

`		echo "| Nome: {$valor[ 'nome' ]} | Email Principal: {$valor[ 'email' ]} | Email Opcional: {$valor[ 'email2' ]} \n"`

`} else {`

`	echo 'Ocorreu um erro e foi gerado um arquivo com o  erro encontrado para o administrador!' ;`

`}`

**Exemplo 2**

Linha SQL

`SELECT p.*, c.nome AS categoria FROM produtos AS p INNER JOIN categorias AS c ON p.categoria_id = c.id ORDER BY p.nome ASC;` 

Agora a mesma estrutura SQL como objeto:

`$consulta =  new SelectPDO( 'produtos AS p' );`

`$consulta->coluna( 'p.*' );`

`$consulta->coluna( '(c.nome) AS categoria' );`

`$consulta->relacionamento( 'categorias AS c' ,' p.categoria_id' ,' c.id' );`

`$consulta->ordenacao( 'p.nome' );`

**`$resultado = $consulta->processarPDO();`**

`if ( is_object($resultado) ) {`

`	echo "Esta consulta retornou " . $resultado->rowCount() . " linhas!\n\n"; `

`	foreach ( $resultado->fetchAll(PDO::FETCH_ASSOC) as $valor) `

`		echo "| Id: {$valor[ 'id' ]} | Categorias: {$valor[ 'categoria' ]} \n"`

`} else {`

`	echo 'Ocorreu um erro e foi gerado um arquivo com o  erro encontrado para o administrador!' ;`

`}`

Bom esses são os métodos disponíveis da classe SelectPDO, caso estejam com dificuldades, ou querendo uma ajuda com uma consulta, segue o link do meu G+ https://plus.google.com/u/0/+JhordanLima
