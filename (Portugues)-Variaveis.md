# Variáveis

Como foi explicado na pagina inicial, uma variável pode ter 3 valores **simultaneamente**, sendo eles:

- valor numérico (float)

- valor de texto (string)

- valor de outra variável (indica o **nome** de outra variável no código)

## Como inicializar uma variável e mudar o tipo dela:

### is the brother

ao usar o comando `is the brother`, a variável estará usando o valor numérico

exemplo: 

`Chico is the brother`

### is the sister

ao usar o comando `is the sister`, a variável estará usando o valor de texto.

exemplo:

`Chico is the sister`

### is good

ao usar o comando `is good`, o programa irá **mostrar o nome da variável que está armazenado na tela**

exemplo:

`Chico is good` -> imprime na tela o nome da variável armazenada em Chico

-----

# Operações com variáveis

## Atribuir um valor a uma variável:

### vale nada

ao usar o comando `vale nada`, o valor numérico da variável fica igual a 0 (zero)

exemplo:

`Chico vale nada`

### vale tudo

ao usar o comando `vale tudo`, o valor numérico da variável fica igual a 1 (um)

exemplo:

`Chico vale tudo`

### vale \<nmr\>

ao usar o comando `vale \<nmr\>`, o valor numérico da variável fica igual ao \<nmr\> informado

exemplo:

`Chico vale 42`

### \<x\> vamos procurar viver em igualdade com \<y\>

ao usar o comando `\<x\> vamos procurar viver em igualdade com \<y\>`, o valor numérico de \<x\> fica igual ao valor numérico de \<y\>

exemplo:

```
Chico is the brother
Chico vale 6

Birina is the brother
Birina, vamos procurar viver em igualdade com Chico
``` 

-----

## Outras operações:

### disse: \<frase\>

ao usar o comando `disse: \<frase\>`, o valor de texto da variável é igual à \<frase\> informada, pode conter espaços

obs: use \n para quebrar a linha, seria como apertar a tecla Enter no teclado ao digitar

[espaço] pode ser usado como um espaço em branco

exemplo:

`Chico disse: Bom dia :)`

### pergunta: \<frase\>

ao usar o comando `pergunta: \<frase\>`, o programa pede para o usuário inserir um valor, o valor que será inserido, depende do tipo da variável no momento, a \<frase\> será exibida ao usuário, informando-o do que digitar, a \<frase\> é opcional.

exemplo:

`Chico is the sister` muda a variável para valor de texto
`Chico pergunta: Insira seu nome:` a frase "insira seu nome" será exibida para o usuario, o valor que ela escrever será armazenado como valor de texto na variável Chico

### respondeu

ao usar o comando `respondeu`, o programa ira imprimir na tela o valor da variável, o valor que ele irá imprimir dependerá do tipo de variável no momento

exemplo:

`Chico is the sister`  -> muda o tipo de variável para texto

`Chico disse: ola`

`Chico respondeu`    Imprime "ola" na tela

`Chico vale tudo`

`Chico is the brother`  -> muda o tipo de variável para numérico 

`Chico respondeu`    Imprime 1 na tela

### \<x\> e \<y\> é igual ao que, \<z\>?

Ao usar o comando `\<x\> e \<y\> é igual ao que, \<z\>?`, o programa irá somar as variáveis x e y e armazenar o resultado em z

exemplo:

```
Chico is the brother
Birina is the brother

Chico vale 40
Birina vale 2

Melancia is the brother

Chico e Birina é igual ao que, Melancia?
```
Melancia termina com o valor 42

### \<x\> entre \<y\> e \<z\>, qual é a diferença?

ao usar o comando `\<x\> entre \<y\> e \<z\>, qual é a diferença?`, o programa subtrai as variáveis \<y\> e \<z\> e armazena o valor do resultado em \<x\>

exemplo:

```
Chico is the brother
Birina is the brother
Melancia is the brother

Chico vale 44
Melancia vale 2

Melancia, entre Chico e Birina, qual é a diferença?
```
Melancia termina com valor numérico igual a 42

-----

## Comparações de variáveis

### \<x\> what is the brother \<y\> ou \<z\>?

Ao usar o comando `\<x\> what is the brother \<y\> ou \<z\>?`, o programa verifica se y é maior que z

caso y>z:

  - X fica com valor numérico 1

  - X fica com nome de variável Y

caso y<z:

  - X fica com valor numérico 0

  - X fica com nome de variável Z

exemplo:

```
Birina is the brother
Chico is the brother
maior is the brother
Chico vale 25
Birina vale 5

maior what is the brother Chico ou Birina?
maior respondeu
maior is good
```
maior respondeu -> imprime o valor 1

maior is good -> imprime o nome da maior variável (Chico)

### \<x\> what is the sister \<y\> ou \<z\>?

Ao usar o comando `\<x\> what is the sister \<y\> ou \<z\>?`, o programa verifica se y é menor que z

caso y<z:

  - X fica com valor numérico 1

  - X fica com nome de variável Y

caso y>z:

  - X fica com valor numérico 0

  - X fica com nome de variável Z

exemplo:

```
Birina is the brother
Chico is the brother
maior is the brother
Chico vale 25
Birina vale 5

maior what is the sister Chico ou Birina?
maior respondeu
maior is good
```
maior respondeu -> imprime o valor 0

maior is good -> imprime o nome da menor variável (Birina)

### \<x\> fale o que quiser com \<y\>

ao usar esse comando, o valor textual é comparado entre x e y, caso seja igual, o valor numérico de x fica 1, caso seja falso, o valor numérico fica 0