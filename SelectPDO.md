## SelectPDO.class.php

Para usar essa classe, é necessário instancia-la em um objeto.

Está classe é responsável por realizar consultas nas tabelas do banco de dados relacional compatível com PDO!!

Vamos começar!!

### 1. Método construtor.
Vamos começar pelo método construtor, onde recebe como único parâmetro o nome da tabela:

**`$consulta =  new SelectPDO( 'tbl_usuarios' );`**
> Nesse exemplo, instanciei o objeto e ao mesmo tempo adicionei o nome da tabela que irei trabalhar. Bem simples esse! 

### 2. Método "clausula"
Usado para adicionar cláusula à classe, ou o famoso WHERE. É o ponto chave para realizar uma consulta bem específica. Este método possuí 4 parâmetros. Lembre-se para cada cláusula será preciso chamar esse método novamente. 

* 1º Parâmetro ( Coluna ) **Obrigatório** : 
> Este parâmetro recebe o nome da coluna da tabela escolhida.

* 2º Parâmetro ( Operador ) **Obrigatório** : 
> Este parâmetro recebe o operador matemático para cláusula. Valores aceitos "=", ">", ">=", "<", "<=", "<>", "LIKE", "NOT LIKE".

* 3º Parâmetro ( Valor ) **Obrigatório** : 
> Este parâmetro recebe o valor da cláusula.

* 4º Parâmetro ( Antiblindagem ) **Não obrigatório** : 
> Este parâmetro não é obrigatório, seu valor padrão é **false**. Recomendado usar quando o valor têm uma função do banco de dados. 

Exemplos:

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

> Observação: Notem que quando há mais de 2 cláusulas, a classe compara a primeira e/ou a segunda e depois com e/ou a terceira, matematicamente falando, as cláusulas serão tratadas assim: **( x = 2 ou x = 3 ) & y = 4**. Quando se trata de 4 cláusulas, comparamos a primeira e/ou a segunda com a terceira e/ou quarta, vejam:  **( x = 2 ou x = 3 ) & ( y = 4 ou y = 5 )**, já com 5 cláusulas a estrutura fica assim: **( x = 2 ou x = 3 ) & ( y = 4 ou y = 5 ) & y = 4**, acho que da para entender como irá ficar com mais cláusulas , basta adaptar a lógica à consulta.

### 3. Método "semLinhasRepeditas"
Usado para impedir linhas repetidas nos resultados. Além de simples, seu uso é opcional.

Aproveitando o exemplo anterior:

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
Usado para adicionar cláusula por intervalos à classe, ou o famoso BETWEEN. É bastante usado para realizar consultas por intervalo entre dois números ou duas datas. Este método possuí 3 parâmetros. Lembre-se caso esteja usando o método **"clausula"** neste objeto, as cláusulas por intervalos serão realizadas após todas as cláusulas simples, e para cada cláusula por intervalos será preciso chamar esse método novamente. 

* 1º Parâmetro ( Coluna ) **Obrigatório** :  
> Este parâmetro recebe o nome da coluna da tabela escolhida.

* 2º Parâmetro ( Valor Inicial ) **Obrigatório** :  
> Este parâmetro recebe o valor inicial do intervalo.

* 3º Parâmetro ( Valor Final ) **Obrigatório** :  
> Este parâmetro recebe o valor final do intervalo.

Exemplos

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
Usado para escolher os operadores lógicos entre as cláusulas, caso contrário, as cláusulas receberam operadores "AND" por padrão. Seu uso é opcional.

* 1º Parâmetro ( Operador Lógico ) **Não obrigatório** : 

> Este parâmetro recebe o operador lógico, os valores aceitos são "AND" , "OR" , "NOT". Ele tem como valor padrão **AND**.

Exemplo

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

> Observação: Notem que esse método é opcional, pode ser usado para as cláusulas geradas pelos métodos **"clausula"** e **"clausulaPorIntervalo"** , para cada cláusula após a primeira, você pode adicionar um operador lógico.

### 6. Método "coluna" 
Usado para escolher quais colunas você deseja recebe as informações. Este método precisa ser chamado ao menos uma vez por objeto.

* 1º Parâmetro ( Coluna ) **Não obrigatório** :  

> Este parâmetro recebe o nome da coluna. Ele tem como valor padrão **'*'** .

Exemplo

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
Usado para relacionamento entre tabelas. Este método possuí 3 parâmetros, se usado apenas 1 parâmetro, a classe faz o relacionamento atráves do Natual Join, contudo se os outros 2 parâmetros forem usados, a classe usa faz o relacionamento atráves do Inner Join.

* 1º Parâmetro ( Nome da Tabela para Relacionamento ) **Obrigatório** :  

> Este parâmetro recebe o nome da tabela , tanto para Natural Join, quanto para Inner Join.

* 2º Parâmetro ( Nome da coluna da tabela atual ) **Não obrigatório** : 

> Este parâmetro recebe o nome da coluna da tabela atual que deseja comparar com a coluna da tabela de relacionamento, usada apenas caso escolha Inner Join como relacionamento.

* 3º Parâmetro ( Nome da coluna da tabela de relacionamento para condição ) **Não obrigatório** : 

> Este parâmetro recebe o nome da coluna da tabela de relacionamento que deseja comparar com a coluna da tabela atual, usada apenas caso escolha Inner Join como relacionamento.

Exemplos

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

> Observação: Notem que no segundo exemplo é necessário ter um pouco de atenção e de conhecimento de que deseja para fazer uma comparação. A príncipio pode parecer confuso, mas com um pouco de atenção eke pode ser compreensivo rs.

### 8. Método "ordenacao" 
Usado para escolher uma coluna para ordenar ou classificar em crescente ou decrescente. Método de uso opcional.

* 1º Parâmetro ( Coluna ) **Obrigatório** :  

> Este parâmetro recebe o nome da coluna.

* 2º Parâmetro ( Tipo de ordenação ) **Não obrigatório** : 

> Este parâmetro recebe o tipo de ordenação, os valores aceitáveis são são "ASC" e "DESC". Seu valor padrão é  **"ASC"**.

Exemplo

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
Usado para adicionar limite a quantidade de linhas retornadas. Este método possuí 2 parâmetros. Método de uso opcional.

* 1º Parâmetro ( Limite inicial ) **Obrigatório** :  

> Este parâmetro recebe o número do limite inicial.

* 2º Parâmetro ( Limite final ) **Obrigatório** : 

> Este parâmetro recebe o número do limite final.

Exemplo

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
Este método mais importante da classe, é ele quem faz todo o processo e converte consulta para o PDO. Ele não tem parâmetros e seu retorno é um objeto do tipo **"PDO"** caso ocorra tudo bem, caso contrário ele retorna **"false"** . Ahhh, esse método só pode ser chamado após organizar sua consulta, recomendamos armazenar o retorno desse método em outra variável como podem ver nos exemplos. 

Exemplos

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
