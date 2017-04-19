# Histórico de Revisão



|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 18/04/2017 |   1.0  | Criação do Documento                 |Ícaro Oliveira e Ana Carolina |
| 18/04/2017 |   1.1  | Criação das classes de Equivalência e Análise de Resultados TC01-02 do UC01 | Ícaro Oliveira, Ana Carolina e Guilherme Lacerda |
| 19/04/2017 |   1.2  | Criação da classe de Equivalência e Análise de Resultados do TC-01 do UC04 | Guilherme Augusto |
| 19/04/2017 |   1.3  | Criação da Análise de Resultados do TC-03 do UC01 | Ícaro Oliveira |
| 19/04/2017 |   1.4  | Criação das classes de Equivalência e Análise de Resultados TC01-02-03 do UC02 | Weyler Almeida |
 

## Testes de Aceitação Automatizados

[Video dos testes Instrumentais](https://youtu.be/Qi3vgibY9yQ)

***
## UC01 - Cadastrar Usuário

### Classes de equivalência TC-01 e TC-02

| Caso de Teste | Entrada               | Classes de Equivalência Válidas                                                                              | Classes de  Equivalência Inválidas                                                                                |
|---------------|-----------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| TC01-02         | Nome                  | Número de caracteres de nomes entre 3 e 50 (A-Z).                                                            | Número de caracteres menores que 3,  maiores que 50 ou nulo.                                                      |
| TC01-02         | E-mail                | Número de caracteres de e-mail entre 5-50 (A-Z, 0-9  e caracteres especiais: ".", "-", "_").                 | Número de caracteres menores que 5,  maiores que 50 e com caracteres  inválidos (ex "!","&", "$") ou nulo.         |
| TC01-02         | Senha                 | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16 ou nulo.                                                       |
| TC01-02         | Confirmação  de Senha | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16, nulo e dados diferentes da senha inserida no campo anterior.  |

### Análise de resultados TC-01 e TC-02:

| Caso de Teste | Entrada       | Resultado Esperado                                                                                                        | Resultado Obtido                         | Status   |
|---------------|---------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------|----------|
| TC01-02_01       | Nome Válido   | Nome do usuário validado e cadastrado com sucesso.                                                                        | Nome do usuário cadastrado com sucesso.  | Sucesso  |
| TC01-02_02       | Nome Inválido | Sistema identifica, e  notifica o usuário de que o nome cadastrado está  inválido e solicita novo preenchimento do campo. | Notificação de nome inválido.            | Sucesso  |
| TC01-02_03       | Email Válido  | Email do usuário validado e cadastrado com sucesso.                                                                       | Email do usuário cadastrado com sucesso. | Sucesso  |
| TC01-02_04 | Email Inválido                |                  O sistema identifica o erro,  notifica o usuário e solicita o preenchimento  do campo novamente.                 |               Notificação de  email inválido. | Sucesso |
| TC01-02_05 | Senha Válida                  | Senha do usuário validada,confirmada e  cadastrada com sucesso.                                                                   | Senha do usuário cadastrada.                  | Sucesso |
| TC01-02_06 | Senha Inválida                | O sistema informa ao usuário que a senha digitada é inválida e solicita a digitação de uma nova senha.                              | Notificação de senha inválida.                | Sucesso |
| TC01-02_07 | Confirmação de  senha válida  | Senha confirmada e cadastrada com sucesso.                                                                                        | Senha confirmada e cadastrada.                | Sucesso |
| TC01-02_08 | Confirmação de senha inválida | O sistema compara as senhas digitadas e  informa ao usuário que a as senhas estão inválidas e solicita nova confirmação de senha. | Notificação de confirmação de senha inválida. | Sucesso |

****

### Classes de Equivalência TC-03

| Caso de Teste | Entrada | Classes de Equivalência Válidas                                         | Classes de  Equivalência Inválidas |
|---------------|---------|-------------------------------------------------------------------------|------------------------------------|
 TC03         | E-mail  | E-mail cadastrado no sistema.                                       | E-mail não cadastrado no sistema.      |
| TC03         | Senha   | Senha válida de acordo com as regras de negócio  citadas anteriormente. | Senha inválida ou nula.            |
### Análise de resultados TC-03
| Caso de Teste | Entrada                                                 | Resultado Esperado                                                              | Resultado Obtido                                                                | Status |
|---------------|---------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|--------|
| TC03-01       | E-mail não cadastrado no sistema                        | Aviso de dados inválidos.                                                       | Aviso de dados inválidos.                                                       | Sucesso     |
| TC03-02       | E-mail válido e cadastrado no sistema com  senha válida | Usuário é transferido para a tela principal após entrada realizada com sucesso. | Usuário é transferido para a tela principal após entrada realizada com sucesso. | Sucesso     |
| TC03-03       | Senha inválida com e-mail cadastrado no sistema.        | Aviso de dados inválidos                                                        | Aviso de dados inválidos                                                        | Sucesso     |

***
## UC02 - Gerenciar Login

### Classes de equivalência TC-01 e TC-02

| Caso de Teste | Entrada               | Classes de Equivalência Válidas                                                                              | Classes de  Equivalência Inválidas                                                                                |
|---------------|-----------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| TC01-02         | E-mail                | Número de caracteres de e-mail entre 5-50 (A-Z, 0-9  e caracteres especiais: ".", "-", "_").                 | Número de caracteres menores que 5,  maiores que 50 e com caracteres  inválidos (ex "!","&", "$") ou nulo.         |
| TC01-02         | Senha                 | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16 ou nulo.                                                       |

### Análise de resultados TC-01 e TC-02:

| Caso de Teste | Entrada       | Resultado Esperado                                                                                                        | Resultado Obtido                         | Status   |
|---------------|---------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------|----------|
| TC01-02_01       | Email Válido  | Usuário <i>logado</i> no sistema.                                                                       | Usuário é <i>logado</i> com sucesso. | Sucesso  |
| TC01-02_02 | Email Inválido                |                  O sistema identifica o erro,  notifica o usuário e solicita o preenchimento  do campo novamente.                 |               Notificação de  email inválido. | Sucesso |
| TC01-02_03 | Senha Válida                  | Usuário <i>logado</i> no sistema                                                                 | Usuário é <i>logado</i> com sucesso.                  | Sucesso |
| TC01-02_04 | Senha Inválida                | O sistema informa ao usuário que a senha digitada é inválida e solicita a digitação de uma nova senha.                              | Notificação de senha inválida.                | Sucesso |

***

### Classes de Equivalência TC-03
| Caso de Teste | Entrada | Classes de Equivalência Válidas               | Classes de  Equivalência Inválidas               |
|---------------|---------|-----------------------------------------------|--------------------------------------------------|
| TC03         | E-mail  | E-mail cadastrado no Facebook.                | E-mail não cadastrado no Facebook.                   |
| TC03         | Senha   | Senha válida relacionada à conta do Facebook. | Senha inválida relacionada  à conta do Facebook. |

### Análise de resultados TC-03
| Caso de Teste | Entrada                                                 | Resultado Esperado                                                              | Resultado Obtido                                                                | Status |
|---------------|---------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|--------|
| TC03-01       | E-mail e senha cadastrados no Facebook                       | O usuário é <i>logado</i> no sistema  | Usuário <i>logado</i> com sucesso         | Sucesso     |
| TC03-02       | E-mail ou senha não cadastrados no Facebook | O sistema informa o usuário que os dados inseridos não correspondem a nenhuma conta e pede o cadastro de uma nova conta. | Notificação de dados inválidos. | Sucesso     |

***
## UC04 - Gerenciar salas

### Classe de equivalência TC-01

| Caso de Teste | Entrada               | Classes de Equivalência Válidas                                                                              | Classes de  Equivalência Inválidas                                                                                |
|---------------|-----------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
|  TC-01  | Nome da sala | Número de caracteres de nome da sala sendo de 3 a 20 (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menor de que 3, maior do que 20 ou nulo. |
|  TC-01  | Nome da instituição | Campo vazio ou se preenchido com o número de caracteres de instituição sendo de 3 a 20 (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY).  | Número de caracteres menor que 3 ou maior que 20, com a condição de estar preenchido. |
|  TC-01  | Senha da sala | Número de caracteres de senha sendo entre 6 a 16 (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menor que 6 ou maior que 16 ou nulo. |
|  TC-01  | Nota de corte | Número maior do que zero. | Número zero ou campo vazio. |
|  TC-01  | Tamanho dos grupos | Número inteiro maior do que zero. | Número zero ou campo vazio. |
|  TC-01  | Acréscimo | Número maior do que zero. | Número zero ou campo vazio. |

### Análise de resultados TC-01

| Caso de Teste | Entrada       | Resultado Esperado                                                                                                        | Resultado Obtido                         | Status   |
|---------------|---------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------|----------|
|  TC-01  | Nome da sala válido | Nome da sala validado e cadastrado. | Nome da sala cadastrado com sucesso. | Sucesso |
|  TC-01  | Nome da sala inválido | Sistema identifica e notifica o usuário informando que o dado do campo do nome da sala está inválido, solicitando um novo preenchimento. | Notificação de nome da sala inválido. | Sucesso |
|  TC-01  | Nome da instituição válido | Nome da instituição validado e cadastrado. | Nome da instituição cadastrado com sucesso. | Sucesso |
|  TC-01  | Nome da instituição inválido | Sistema identifica e notifica o usuário informando que o dado do campo da instituição está inválido, solicitando um novo preenchimento. | Notificação de nome da instituição inválido. | Sucesso |
|  TC-01  | Senha válida | Senha validada e cadastrada. | Senha cadastrada com sucesso. | Sucesso |
|  TC-01  | Senha inválida | Sistema identifica e notifica o usuário informando que o dado do campo da senha está inválido, solicitando um novo preenchimento. | Notificação de senha inválida. | Sucesso |
|  TC-01  | Nota de corte válida | Nota de corte validada e cadastrada. | Nota de corte cadastrada com sucesso. | Sucesso |
|  TC-01  | Nota de corte inválida | Sistema identifica e notifica o usuário informando que o dado do campo da nota de corte está inválido, solicitando um novo preenchimento. | Notificação de nota de corte inválida. | Sucesso |
|  TC-01  | Tamanho válido | Tamanho dos grupos validado e cadastrado. | Tamanho dos grupos cadastrado com sucesso. | Sucesso |
|  TC-01  | Tamanho inválido | Sistema identifica e notifica o usuário informando que o dado do campo do tamanho dos grupos está inválido, solicitando um novo preenchimento. | Notificação de tamanho inválido. | Sucesso |
|  TC-01  | Acréscimo válido | Acréscimo validado e cadastrado. | Acréscimo validado e cadastrado com sucesso. | Sucesso |
|  TC-01  | Acréscimo inválido | Sistema identifica e notifica o usuário informando que o dado do campo do acréscimo está inválido, solicitando um novo preenchimento. | Notificação de acréscimo inválido. | Sucesso |





