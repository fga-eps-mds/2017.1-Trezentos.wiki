

# Histórico de Revisão

|    Data    | Versão |        Descrição        |       Autor     |
|:----------:|:------:|:-----------------------:|:---------------:|
| 06/04/2017 |  1.0   |  Estrutura de Tópicos e definição da Metodologia   | Júlio Xavier |
| 13/04/2017 | 1.1 | Atualização e introdução sobre PSM | Júlio Xavier |
| 14/04/2017 | 1.2 | Tabela de métricas e ferramentas | Cecilia Dib  e Júlio Xavier |
| 18/04/2017 | 1.3 | Processo de Qualidade | Júlio Xavier |
| 19/04/2017 | 1.4 | Referências e Revisão do documento | Cecilia Dib |


----

# Índice

[1. Metodologia](#1-metodologia)

[2. PSM](#2-psm)

[3. Ferramentas](#3-ferramentas)

[4. Métricas](#4-métricas-de-código)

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
	
<p align="justify">&emsp;&emsp;   Com base nas medidas sugeridas pelo PSM, foram listados indicadores que serão medidos no projeto, apresentados na Tabela 1. Os indicadores foram definidos no <a href="https://github.com/fga-gpp-mds/2017.1-Trezentos/wiki/Relat%C3%B3rio-de-M%C3%A9tricas">Relatório de Métricas</a>.</p>

<table class="tg">
  <tr>
    <th class="tg-wsnc">Categorias de Informação</th>
    <th class="tg-wsnc">Conceitos Mensuráveis</th>
    <th class="tg-wsnc">Medidas de Software</th>
  </tr>
  <tr>
    <td class="tg-e3zv" rowspan="6">Qualidade do produto</td>
    <td class="tg-031e">Com relação às funcionalidades</td>
    <td class="tg-yw4l">1. Defeitos<br>2. Código duplicado</td>
  </tr>
  <tr>
    <td class="tg-031e">Suportabilidade e manutenibilidade</td>
    <td class="tg-yw4l">3. Complexidade ciclomática</td>
  </tr>
  <tr>
    <td class="tg-031e">Portabilidade</td>
    <td class="tg-yw4l">4. Aderência a padrões</td>
  </tr>
  <tr>
    <td class="tg-031e">Eficiência<br></td>
    <td class="tg-yw4l">5. Tempo<br>6. Desempenho técnico</td>
  </tr>
  <tr>
    <td class="tg-031e">Dependência e confiabilidade</td>
    <td class="tg-yw4l">7. <i>Bugs</i><br>8. <i>Public API</i><br>9. Cobertura de código</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Documentação</td>
    <td class="tg-yw4l">10. Linhas comentadas</td>
  </tr>
  <tr>
    <td class="tg-9hbo" rowspan="2">Desempenho de processo</td>
    <td class="tg-yw4l">Eficiência</td>
    <td class="tg-yw4l">11. Produtividade</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Efetividade</td>
    <td class="tg-yw4l">12. Retrabalho</td>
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

><p align="justify">BURGOS, OCTAVIO. Modelo de Processo para medição e análise em desenvolvimento de software baseado no CMMI. Dissertação de Mestrado. Curitiba, 2009. </p>
><p align="justify">PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013. </p>
><p align="justify">PRESSMAN, Roger S. Engenharia de Software: uma abordagem profissional. 7. ed. São Paulo: Pearson Makron Books, 2011. </p>
><p align="justify">SonarQube Blog Oficial. Disponível em: https://umovme.cc/2013/09/02/analise-de-codigo-utilizando-sonarqube/ </p>