# Histórico de Revisão



|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 18/04/2017 |   1.0  | Criação do Documento                 |Ícaro Oliveira e Ana Carolina |
| 18/04/2017 |   1.1  | Criação das classes de Equivalência e Análise de Resultados do UC01 | Ícaro Oliveira e Guilherme Lacerda |
 

***
## UC01 - Cadastrar Usuário

### Classes de equivalência TC-01 e TC-02

| Caso de Teste | Entrada               | Classes de Equivalência Válidas                                                                              | Classes de  Equivalência Inválidas                                                                                |
|---------------|-----------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| TC001         | Nome                  | Número de caracteres de nomes entre 3 e 16 (A-Z).                                                            | Número de caracteres menores que 3,  maiores que 16 ou nulo.                                                      |
| TC001         | E-mail                | Número de caracteres de e-mail entre 5-50 (A-Z, 0-9  e caracteres especiais: ".", "-", "_").                 | Número de caracteres menores que 5,  maiores que 50 e com caracteres  iválidos (ex "!","&", "$") ou nulo.         |
| TC001         | Senha                 | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16 ou nulo.                                                       |
| TC001         | Confirmação  de Senha | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16, nulo e dados diferentes da senha inserida no campo anterior.  |

### Análise de resultados TC-01 e TC-02:

| Caso de Teste | Entrada       | Resultado Esperado                                                                                                        | Resultado Obtido                         | Status   |
|---------------|---------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------|----------|
| CT01_01       | Nome Válido   | Nome do usuário validado e cadastrado com sucesso.                                                                        | Nome do usuário cadastrado com sucesso.  | Sucesso  |
| CT01_02       | Nome Inválido | Sistema identifica, e  notifica o usuário de que o nome cadastrado está  inválido e solicita novo preenchimento do campo. | Notificação de nome inválido.            | Sucesso  |
| CT01_03       | Email Válido  | Email do usuário validado e cadastrado com sucesso.                                                                       | Email do usuário cadastrado com sucesso. | Sucesso  |
| TC01_04 | Email Inválido                |                  O sistema identifica o erro,  notifica o usuário e solicita o preenchimento  do campo novamente.                 |               Notificação de  email inválido. | Sucesso |
| TC01_05 | Senha Válida                  | Senha do usuário validada,confirmada e  cadastrada com sucesso.                                                                   | Senha do usuário cadastrada.                  | Sucesso |
| TC01_06 | Senha Inválida                | O sistema informa ao usuário que a senha digita é inválida e solicita a digitação de uma nova senha.                              | Notificação de senha inválida.                | Sucesso |
| TC01_07 | Confirmação de  senha válida  | Senha confirmada e cadastrada com sucesso.                                                                                        | Senha confirmada e cadastrada.                | Sucesso |
| TC01_08 | Confirmação de senha inválida | O sistema compara as senhas digitadas e  informa ao usuário que a as senhas estão inválidas e solicita nova confirmação de senha. | Notificação de confirmação de senha inválida. | Sucesso |

****

### Classes de Equivalência TC-03

| Caso de Teste | Entrada | Classes de Equivalência Válidas                                         | Classes de  Equivalência Inválidas |
|---------------|---------|-------------------------------------------------------------------------|------------------------------------|
| TC003         | Nome    | Nome válido de acordo com as regras de negócio citadas anteriormente.   | Nome inválido ou nulo.             |
| TC003         | E-mail  | E-mail não cadastrado no sistema.                                       | E-mail cadastrado no sistema.      |
| TC003         | Senha   | Senha válida de acordo com as regras de negócio  citadas anteriormente. | Senha inválida ou nula.            |

***
### Classes de Equivalência TC-04

***
### UC03 - Gerenciar Login
