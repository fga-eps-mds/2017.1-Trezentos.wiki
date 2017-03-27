## Índice

[1. Política de Branch](#1-política-de-branch)

[1.1 Branch master](#11-branch-master)

[1.2 Branch developer](#12-branch-developer)

[1.3 Branches de funcionalidade](#13-branches-de-funcionalidade)

[1.3.1 Caso de Uso](#131-caso-de-uso)

[2. Política de commit](#2-política-de-commit)

[2.1 Mensagem de commit](#21-mensagem-de-commit)

----

## 1. Política de Branch

### 1.1 Branch master

A branch master é considerada como a branch de produção, dessa forma, ela deve conter a versão mas estável possível da aplicação. 

Para garantir a estabilidade da branch, a mesma deve ser protegida, de forma que não seja possível dar ```git push```.

### 1.2 Branch developer

A branch developer tem a função de juntar todas as funcionalidades desenvolvidas durante a iteração. Assim que esta branch estiver estável, deve-se realizar um merge desta branch com a [master](#11-branch-master) para fins de atualização.

```Commits``` e ```pushes``` na branch developer são permitidos para consertos pontuais da aplicação

### 1.3 Branches de funcionalidade

#### 1.3.1 Caso de Uso

As branchs para desenvolvimento dos casos de uso devem ser criadas a partir da branch developer e quando a implementação for finalizada, deve ser realizado merge com a branch [developer]().

Os nomes das branches de caso de uso devem segui o seguinte padrão: ```UCID-NomeDoCasoDeUso```. Por exemplo: a branch do caso de uso que possui ID 01 e nome "Cadastrar Usuário" deverá ser: ```UC01-CadastrarUsuario```.

## 2. Política de commit

### 2.1 Mensagem do commit

A mensagem do commit deve ser escrita em inglês e deve respeitar o seguinte padrão:

```Shell
[FEATURE] Relevat message
```

Onde feature diz respeito ao cunho do commit. Exemplo: um commit que trata o evento do botão que cria o usuário deve possuir a seguinte mensagem

```
[CRUD] Handles the click event of the register button
```