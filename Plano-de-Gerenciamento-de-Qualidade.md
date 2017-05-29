

# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 06/04/2017 |  1.0   |  Estrutura de Tópicos e definição da Metodologia   | Júlio Xavier |
| 13/04/2017 | 1.1 | Atualização e introdução sobre PSM | Júlio Xavier |
| 14/04/2017 | 1.2 | Tabela de métricas e ferramentas | Cecilia Dib  e Júlio Xavier |
| 18/04/2017 | 1.3 | Processo de Qualidade | Júlio Xavier |
| 19/04/2017 | 1.4 | Referências e Revisão do documento | Cecilia Dib |
| 10/05/2017 | 1.5 | Métricas e Referências | Elmar Roberto |


----

# Índice

[1. Metodologia](#1-metodologia)

[2. PSM](#2-psm)

[3. Ferramentas](#3-ferramentas)

[4. Métricas](#4-métricas)

[5. Processo de Qualidade](#5-processo-de-qualidade)

[6. Referências](#6-referências)


# 1. Metodologia

<p align="justify">&emsp;&emsp; É necessário para a realização do monitoramento e controle de qualidade a coleta de dados relevantes e alinhados à realidade do projeto, possibilitando que os gerentes tracem estratégias e tomem ações para manter o projeto dentro do tempo, custo e escopo planejados. </p>
<p align="justify">&emsp;&emsp; Segundo Mills, um melhor uso de <i>métricas de software</i> contribui diretamente para uma gerência de processos mais eficaz, que por sua vez, auxilia na melhoria das estimativas de prazo e custo, qualidade do software e produtividade.  </p>
<p align="justify">&emsp;&emsp; As métricas de software proporcionam uma maneira quantitativa de avaliar a qualidade dos atributos internos do produto, possibilitando avaliar a qualidade antes que ele seja criado. As métricas proporcionam as informações necessárias para criar requisitos eficazes e modelos de projeto, código sólido e testes completos. (Pressman, 2011) </p>
<p align="justify">&emsp;&emsp;  Para ser útil na prática, uma métrica de software deve ser simples e computável, persuasiva, consistente e objetiva. Ela deve ser independente da linguagem de programação e fornecer um retorno eficaz. (Pressman, 2011) </p>
<p align="justify">&emsp;&emsp;   </p>

# 2. PSM

<p align="justify">&emsp;&emsp; Practical Software and Systems Measurement (PSM) é uma abordagem que surgiu a partir de uma iniciativa do Departamento da Defesa norte-americano, é destinada aos gerentes de projetos de software e utilizada para o gerenciamento a partir de fatos. Tem como alvo especificar uma série de práticas, ferramentas e serviços. </p>
<p align="justify">&emsp;&emsp; Segundo Barry Boehm, o PSM é baseado em décadas de experiência de dezenas de organizações, no aprendizado da melhor forma de implementação de um programa de medição de software. Seus princípios e práticas tem sido usados, com sucesso, em uma ampla variedade de projetos com ênfase em software. </p>
<p align="justify">&emsp;&emsp; O PSM é um guia de implementação para ISO/IEC 15939 e Medição e Análise nos níveis 2/3 da CMMI. Ele é suportado por dois fortes alicerces: </p>

* Definição estrutural das medidas que serão utilizadas;
* Política de medição e análise.

<p align="justify">&emsp;&emsp; As atividades principais do PSM são: planejar, executar, avaliar e, por fim, institucionalizar e manter comprometimento. </p>

<p align="justify">&emsp;&emsp; O PSM pode ser dividido em três níveis: Categorias de Informação, Conceitos Mensuráveis e Medidas de Software. Sendo assim, ele organiza as necessidades de informação através dos atributos do produto ou do processo a serem medidos (BURGOS, 2009). Portanto, a utilização desta abordagem é mais adequada para projetos ainda em nível de desenvolvimento.</p>


# 3. Ferramentas

## 3.1 SonarQube 
<p align="justify">&emsp;&emsp; SonarQube é uma plataforma <i>open-source</i> utilizada para gerenciar a qualidade do código-fonte, possibilitando um grande número de métricas de software, e ainda apontando uma série possível de <i>bugs</i>.</p>

## 3.2 Google Sheets
<p align="justify">&emsp;&emsp; Ferramenta utilizada para criar planilhas utilizadas para auxiliar o acompanhamento do trabalho dos membros da equipe em horas. </p>

# 4. Métricas

<p align="justify">&emsp;&emsp;Muitos dos fatores que compõem um bom <i>software</i> podem ser percebidos no código-fonte e alguns são exclusivos dele (Moraes et al., 2013) e o código-fonte ganha ainda mais importância com o sucesso dos Métodos Ágeis (Marchesi et al., 2003) já que suas características são mais voltadas à características de cógido. Então, seguindo as definições apresentadas e a certeza das abordagens usadas, é perceptível que o código é um dos objetivos mais importantes de avaliação de qualidade do produto. Partindo da afirmação, segundo o artigo de métricas no sistema <i>Android</i> (Ronaldo et al., 2015), geralmente, as principais categorias, tem-se métrica de <b>tamanho</b>, <b>complexidade</b>, <b>acoplamento</b> e <b>coesão</b>.</p> 
<p align="justify">&emsp;&emsp;Em relação a tamanho, no próprio estudo é descrito que duas ou mais métricas, dependendo do escopo do projeto, é um ótimo intervalo de valor para esse objetivo. No contexto atual, por ser um trabalho relativamente pequeno, foram definidas 3 métricas, a <u>AMLOC</u>, <u>LOC</u> e <u>NOM</u>. Em relação a complexidade, o sistema por ser feito em linguagem orientada à objeto, tem-se a necessidade da verificação de coesão e acoplamento. As métricas CK são definidas para esse tipo de necessidade de acordo com o estudo de R.Basili, Briand e Melo (1995). Partindo então, dos princípios descritos nesse estudo, foram definidas o controle das seguintes métricas, baseando a escolha no  slide fornecido pela UFMG sobre CK, <u>CBO</u> e <u>LCOM</u>. 
<p align="justify">&emsp;&emsp;A complexidade é uma característica de software que pode impactar diretamente na compreensão e manutenibilidade, sendo assim, além das métricas de coesão e acomplamento que, segundo o estudo de Paulo Meirelles (2013), multiplicadas fornecem a complexidade estrutural, foi escolhida também a <u>ACCM</u> que mede a complexidade do programa.</p>
<p align="justify">&emsp;&emsp;Para complementar o controle de qualidade, utilizando das características e subcaracterísticas das normas da ISO/IEC 25000, mais especificamente dentro da Qualidade do Produto, a Manutenibilidade foi o ponto principal escolhido para controle interno e externo de qualidade. Logo abaixo será descrito como cada tópico será abordado, atendido e a justificativa de sua escolha.</p>

* **Manutenibilidade**
>* **Justificativa:** Segundo o estudo do site TI Especialistas [8], uma modificação consiste, por exemplo, em uma correção do produto ou da adaptação a mudanças de requisitos, e essas descrições são fundamentais para o sucesso do projeto.
>* **Subcaracterísticas:** Abaixo estão listadas as escolhidas para atendimento das necessidades impostas.
>>1. Testabilidade: é a capacidade do software de ser testado após alterações. 
>>2. Analisabilidade: é a capacidade do software de passar por diagnósticos em busca de deficiências ou origens de falhas, ou para a identificação de pares que devem ser alteradas.
>>3. Estabilidade: é a capacidade do software de evitar efeitos inesperados em decorrência de alterações. 
>>4. Reusabilidade: capacidade da oportunidade de reusar código.
>>5. Modificabilidade: grau de facilidade do sistema ser modificado.

<p align="justify">&emsp;&emsp;Com base nas medidas sugeridas pelo PSM e nas características e subcaracterísticas definidas pelas normas SQuaRE, <b>tamanho</b>, <b>complexidade</b>, <b>acoplamento</b> e <b>coesão</b> entram na Manutenibilidade, então a tabela de métricas fica da seguinte forma.</p>

<table class="tg">
  <tr>
    <th class="tg-wsnc">Características</th>
    <th class="tg-wsnc">Subcaracterísticas</th>
    <th class="tg-wsnc">Áreas</th>
    <th class="tg-wsnc">Métricas</th>
  </tr>
  <tr>
    <td class="tg-e3zv" rowspan="5">Manutenibilidade</td>
    <td class="tg-031e">Testabilidade</td>
    <td class="tg-yw4l">Complexidade</td>
    <td class="tg-yw4l">ACCM</td>
  </tr>
  <tr>
    <td class="tg-031e">Analisabilidade</td>
    <td class="tg-yw4l">Tamanho<br>Coesão</td>
    <td class="tg-yw4l">AMLOC<br>LCOM4</td>
  </tr>
  <tr>
    <td class="tg-031e">Estabilidade</td>
    <td class="tg-yw4l">Acomplamento<br>Complexidade</td>
    <td class="tg-yw4l">Bugs<br>Cobertura de Código</td>
  </tr>
  <tr>
    <td class="tg-031e">Reusabilidade<br></td>
    <td class="tg-yw4l">Coesão<br>Tamanho</td>
    <td class="tg-yw4l">NOM</td>
  </tr>
  <tr>
    <td class="tg-031e">Modificabilidade</td>
    <td class="tg-yw4l">Acoplamento</td>
    <td class="tg-yw4l">ACC<br>CBO</td>
  </tr>
</table>

<br><br>

<table class="tg">
  <tr>
    <th class="tg-wsnc">Métricas</th>
    <th class="tg-wsnc">Descrição</th>
    <th class="tg-wsnc">Indicadores</th>
    <th class="tg-wsnc">Respostas</th>
  </tr>
  <tr>
    <td class="tg-e3zv">AMLOC</td>
    <td class="tg-yw4l">Média de números de linhas de código por método.</td>
    <td class="tg-yw4l">Até 10 (bom); entre 10 e 13 (regular); de 13 em diante (ruim).</td>
    <td class="tg-yw4l">Refatoração.</td>
  </tr>
  <tr>
    <td class="tg-031e">NOM</td>
    <td class="tg-031e">Número de Métodos por Classe</td> 
    <td class="tg-031e">Até 10 (bom); entre 10 e 15 (regular); de 15 em diante (ruim);</td>
    <td class="tg-031e">Refatoração.</td>
  </tr>
  <tr>
    <td class="tg-031e">ACC<br></td>
    <td class="tg-031e">Conexões aferentes de uma classe.</td>
    <td class="tg-031e">Até 2 (bom); entre 2 e 20 (regular); de 20 em diante (ruim).</td>
    <td class="tg-031e">.</td>
  </tr>
  <tr>
    <td class="tg-9hbo">ACCM</td>
    <td class="tg-yw4l">Média da Complexidade Ciclomática por método</td>
    <td class="tg-yw4l">Máximo 10.</td>
    <td class="tg-yw4l">Seguir as recomendações da ferramenta</td>
  </tr>
  <tr>
    <td class="tg-9hbo">LCOM4</td>
    <td class="tg-yw4l">Ausência de coesão em métodos</td>
    <td class="tg-yw4l">Até 2 (bom); entre 2 e 5 (regular); de 5 em diante (ruim).</td>
    <td class="tg-yw4l">.</td>
  </tr>
  <tr>
    <td class="tg-9hbo">CBO</td>
    <td class="tg-yw4l">Acomplamento entre objetos</td>
    <td class="tg-yw4l">até 4 (bom); entre 4 e 7 (regular); de 7 em diante (ruim).</td>
    <td class="tg-yw4l">.</td>
  </tr>
  <tr>
    <td class="tg-9hbo"><i>Bugs</i></td>
    <td class="tg-yw4l">Quantidade de <i>bugs</i> por classe.</td>
    <td class="tg-yw4l">Até 2 (bom); entre 2 e 4 (regular); de 5 em diante (ruim).</td>
    <td class="tg-yw4l">Seguir as recomendações da ferramenta.</td>
  </tr>
  <tr>
    <td class="tg-9hbo">Cobertura de  Código</td>
    <td class="tg-yw4l">Porcentagem testada de código.</td>
    <td class="tg-yw4l">Mínimo 90%.</td>
    <td class="tg-yw4l">TS de aplicação de testes.</td>
  </tr>
</table>

# 5. Processo de qualidade

## 5.1 Qualidade do produto
<p align="justify">&emsp;&emsp; O processo a seguir foi definido como forma de avaliar e propor melhorias acerca da qualidade do produto: </p>

![Qualidade do produto](images/produto.png "Qualidade do produto")

<p align="justify">&emsp;&emsp; <b>Realizar Medições:  </b>Coletar métricas definidas com relação ao produto, utilizando a ferramenta proposta.</p>
<p align="justify">&emsp;&emsp; <b>Elaborar relatório: </b> Documentar métricas e indicadores obtidos a fim de observação da qualidade do produto.</p>
<p align="justify">&emsp;&emsp; <b>Revisar código e funcionalidade: </b> A equipe de gestão é responsável pela revisão do código-fonte e do desempenho da funcionalidade implementada. </p>
<p align="justify">&emsp;&emsp; <b>Propor melhorias: </b>Baseando-se na revisão do código, das funcionalidades e observação das métricas, são propostas melhorias, caso necessário.</p>

## 5.2 Desempenho do processo
<p align="justify">&emsp;&emsp; O processo a seguir foi definido como forma de avaliar e propor melhorias acerca do desempenho do processo: </p>

![Desempenho de processo](images/artefatos.png "Desempenho de processo")

<p align="justify">&emsp;&emsp; <b>Produzir Artefatos: </b>Tem por finalidade a elaboração dos Planos de Gerenciamento, feitos pela equipe de gestão do projeto, bem como demais artefatos do RUP. Os artefatos do RUP devem ser baseados em modelos definidos pela IBM e os Planos de Gerenciamento devem estar alinhados às sugestões de tópicos do PMBOK.</p>
<p align="justify">&emsp;&emsp; <b>Verificar Qualidade dos artefatos: </b>Revisão dos artefatos produzidos, tendo como responsáveis a equipe de gerenciamento e coaches.</p>
<p align="justify">&emsp;&emsp; <b>Propor Melhorias: </b>Serão feitas propostas de melhorias, caso seja necessário, após a verificação da qualidade dos artefatos.</p>

# 6. Referências

><p align="justify">[1] BURGOS, OCTAVIO. Modelo de Processo para medição e análise em desenvolvimento de software baseado no CMMI. Dissertação de Mestrado. Curitiba, 2009. </p>
><p align="justify">[2] PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013. </p>
><p align="justify">[3] PRESSMAN, Roger S. Engenharia de Software: uma abordagem profissional. 7. ed. São Paulo: Pearson Makron Books, 2011. </p>
><p align="justify">[4] SonarQube Blog Oficial. Disponível em: https://umovme.cc/2013/09/02/analise-de-codigo-utilizando-sonarqube/ </p>
><p align="justify">[5] MEIRELLES, P. R. M. Monitoramento de métricas de código-fonte em projetos de software livre. São Paulo, 2013.</p>
><p align="justify">[6] UFMG - Professor Eduardo Figueiredo, Métricas CK. Disponível em: http://homepages.dcc.ufmg.br/~figueiredo/disciplinas/aulas/metricas-ck_v01.pdf. Acessado em 27 de Abril de 2017.</p>
><p align="justify">[7] JÚNIOR, M. R. P. Estudo de métricas de código fonte no sistema Android e seus aplicativos. Brasília, 2018</p>
><p align="justify">[8] TI Especialistas, Métricas de Qualidade de Software. Diponpivel em: http://www.tiespecialistas.com.br/2016/01/metricas-de-qualidade-de-software/. Acessado em 27 de Abril de 2017.</p>
><p align="justify">[9] R.  Basili,  Lionel  Briand and  Walcélio  L.  Melo Victor A VALIDATION OF OBJECT-ORIENTED DESIGN METRICS AS QUALITY INDICATORS. Maryland, 1995.</p>
><p align="justify">[10] C. Morais O. F. Kalibro: interpretação de métricas de código-fonte. São Paulo, 2013.</p>