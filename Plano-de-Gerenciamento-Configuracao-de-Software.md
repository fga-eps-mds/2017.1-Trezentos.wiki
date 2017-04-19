### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|26/03/2017| 1.0 | Adicionando os tópicos do documento | Elmar Roberto |
|26/03/2017| 1.1 | Todos os tópicos | Elmar Roberto |

-----

[1. Introdução](#1-introdução)      
[2. Gerenciamento da Configuração de _Software_](#2-gerenciamento-da-configuração-de-software)    
[3. Ferramentas](#3-ferramentas)

* [3.1 <i>Travis CI</i>](#31-travis-ci)
* [3.2 <i>Git/GitHub</i>](#32-git/github)

[4. _Deployment_](#4-deployment)    
[5. Referências Bibliográficas](#5-referências-bibliográficas)      

-----

### 1. Introdução

<p align="justify">&emsp;&emsp;Este documento faz um detalhamento completo sobre as ferramentas que manterão o desenvolvimento do código padronizado, organizado, armazenado e com qualidade, com base nas métricas definidas. Aqui será falado também sobre as técnicas e padrões para manter o projeto organizado, manutenível e também, a forma que ele será disponibilizado continuamente.</p>

### 2. Gerenciamento da Configuração de <i>Software</i>

<p align="justify">&emsp;&emsp;Com base nas experiências de equipe e nos estudos comparativos e avaliativos pesquisados, buscando sempre, em acordo com as diretrizes do PmBok, a garantia de qualidade e de melhoria de processo, foram escolhidas ferramentas para versionamento de código, integração contínua, análise estática, cobertura de código e padrão de desenvolvimento.
Será adotado também, na gerência de configuração, algumas regras básicas, mas muito importantes, no quesito de manter o projeto organizado, que são as políticas de versionamento.</p>

### 3. Ferramentas   
#### 3.1 _Travis CI_   

<p align="justify">&emsp;&emsp;O Travis CI é uma plataforma que promove serviços de integração contínua, onde sua gratuidade é um dos grandes pontos que leva desenvolvedores a usarem em projetos <i>open source</i> que estão hospedados.</p>

##### 3.1.1 Justificativa de Uso

* Integração com o GitHub
* Suporta linguagem Java
* Notificações por email
* Verificação contínua e rápida de defeitos a cada commit
* Fácil configuração para uso

##### 3.1.2 Políticas

* Aceitação de funcionalidade entregue apenas se a plataforma der sinal verde

#### 3.2 _Git_/_GitHub_  

<p align="justify">&emsp;&emsp;Segundo o próprio site, Git é um sistema de controle de versão distribuído, gratuito e de código aberto, projetado para lidar desde projetos pequenos a muito grandes, com velocidade e eficiência.</p>

##### 3.2.1 Repositórios do projeto

<p align="justify">&emsp;&emsp;O projeto possuíra apenas um repositório oficial remoto, em que nele será realizada todo desenvolvimento ao mesmo tempo revisões periódicas pela equipe.</p>

##### 3.2.2 Política de _branches_.

<p align="justify">&emsp;&emsp;O repositório possuirá uma <i>branch</i> para cada caso de uso com seu respectivo nome e seus respectivos <i>commits</i>, que jamais deverão aparecer diretamente na <i>master</i>. Cada caso de uso ou <i>user storie</i>, finalizado, deverá ser integrado primeiramente na branch <i>devel</i>, em que seu ponto principal é organizar todos os conflitos de <i>merge</i>, e ao final, o projeto será lançado nas <i>master</i> que é o ponto principal do repositório. A <i>branch master</i> ficará aberta apenas para o seguintes integrantes do grupo de gerência: Gabriel Clímaco, Elmar Roberto e Julio César, procurando evitar erros de acesso.</p>

<p align="justify">&emsp;&emsp;Para nomeação das <i>branchs</i>, deverão ser seguidas as seguintes regras:</p> 

        * Em português iniciando com letra maiúscula todas as palavras do nome
        * UC< numeração >-< nome do caso de uso >. 
        * Exemplo: UC01-CadastrarUsuário.

<p align="justify">&emsp;&emsp;A única regra que será diferente para a metodologia ágil é o escopo de nomeação, que no caso sera:

        * US< numeração >-< nome do caso de uso >.
        * Exemplo: US02-GerenciarLogin.

##### 3.2.3 _Commits_

<p align="justify">&emsp;&emsp;É definido que cada desenvolvedor deve realizar um <i>commit</i> após ter construído um componete completo da funcionalidade. As mensagens devem seguir o seguinte padrão:</p>

        * As mensagens devem ser escritas na língua inglesa.
        * [Assunto da funcionalidade em maiúsculo] Descrição da atividade.
        * Exemplo: [CRUD] Creating LoginActivity.

##### 3.2.4 Política de aprovação do código

<p align="justify">&emsp;&emsp;Logo após integrar todo o código contido nas <i>branchs</i> de desenvolvimento na <i>devel</i>, a equipe deve avaliar a estabilidade e usabilidade do programa para então, se estiver tudo dentro dos parâmetros buscados em quesito de entrega, subir o código para a <i>branch master</i>.</p>

### 4. _Deployment_

O aplicativo deverá estar disponível na <i>Google Play</i> até a data prevista para a primeira entrega do projeto, recebendo atualizações contínuas ao longo do desenvolvimento. O executável será comprimido em <i>Android Package</i> para assim, ser feito o <i>deploy</i>.

### 5. Referências bibliográficas

* Git. Disponível em: <https://git-scm.com/>. Acessado em: 26 de Abril de 2017
* Wikiversidade, Travis CI. Disponível em: <https://pt.wikiversity.org/wiki/Travis-CI>
* Wikiversidade, Travis CI. Disponível em: <https://pt.wikiversity.org/wiki/Travis_CI_-_GitHub>
* Travis CI, Docs. Disponível em: <https://docs.travis-ci.com/>