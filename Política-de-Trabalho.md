## Índice

----

## 1. Política de Branch

### 1.1 Branch master

A branch master é considerada como a branch de produção, dessa forma, ela deve conter a versão mas estável possível da aplicação. 

Para garantir a estabilidade da branch, a mesma deve ser protegida, de forma que não seja possível dar ```git push```.

### 1.2 Branch developer

A branch developer tem a função de juntar todas as funcionalidades desenvolvidas durante a iteração. Assim que esta branch estiver estável, deve-se realizar um merge desta branch com a [master](#11-branch-master) para fins de atualização.

```Commits``` e ```pushes``` na branch developer são permitidos para consertos pontuais da aplicação

### 1.2 Branches de funcionalidade

#### 1.2.1 Caso de Uso

As branchs para desenvolvimento dos casos de uso devem ser criadas a partir da branch developer e quando a implementação for finalizada, deve ser realizado merge com a branch [developer]().

Os nomes das branches de caso de uso devem segui o seguinte padrão: ```UCID-NomeDoCasoDeUso```. Por exemplo: a branch do caso de uso que possui ID 01 e nome "Cadastrar Usuário" deverá ser: ```UC01-CadastrarUsuario```.

