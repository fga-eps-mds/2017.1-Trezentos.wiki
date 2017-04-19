# Histórico de Revisão



|    Data    | Versão |                                         Alteração                                        |               Autor               |
|:----------:|:------:|:----------------------------------------------------------------------------------------:|:---------------------------------:|
| 18/04/2017 |   1.0  | Criação do Documento                 |Ícaro Oliveira e Ana Carolina |
| 18/04/2017 |   1.1  | Criação das classes de Equivalência e Análise de Resultados do UC01 | Ícaro Oliveira e Guilherme Lacerda |
 

***
## UC01 - Cadastrar Usuário

| Caso de Teste | Entrada               | Classes de Equivalência Válidas                                                                              | Classes de  Equivalência Inválidas                                                                                |
|---------------|-----------------------|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| CT001         | Nome                  | Número de caracteres de nomes entre 3 e 16 (A-Z).                                                            | Número de caracteres menores que 3,  maiores que 16 ou nulo.                                                      |
| CT001         | E-mail                | Número de caracteres de e-mail entre 5-50 (A-Z, 0-9  e caracteres especiais: ".", "-", "_").                 | Número de caracteres menores que 5,  maiores que 50 e com caracteres  iválidos (ex "!","&", "$") ou nulo.         |
| CT001         | Senha                 | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16 ou nulo.                                                       |
| CT001         | Confirmação  de Senha | Número de caracteres de senha entre 6-16  (A-Z, 0-9 e todos os caracteres especiais do teclado tipo QWERTY). | Número de caracteres menores que 6, maiores que 16, nulo e dados diferentes da senha inserida no campo anterior.  |