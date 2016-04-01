##  ***B2M***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
28/03/2016|1.0|Criação do documento|Leandro Alves

#### 1.                  Introdução
Esse documento apresenta uma visão geral acerca do projeto de desenvolvimento do B2M.

##### 1.1               Finalidade
A finalidade deste documento é definir o projeto em alguns aspectos comuns em projetos de desenvolvimento, para que todos os interessados tenham conhecimento desses aspectos em uma visão unificada.

##### 1.2               Escopo
Para este plano foram considerados os seguintes aspectos:
* Processo de desenvolvimento utilizado: Processo Unificado Ágil (AUP);
* Definições gerais de projeto;
* Visão do Sistema. 


##### 1.3               Definições, Acrônimos e Abreviações

[AUP - Agile Unified Process](http://www.ambysoft.com/unifiedprocess/agileUP.html): Processo de desenvolvimento de software baseado em princípios ágeis e voltado a construção de sistemas orientados a objetos.

[Agile modeler](http://www.ambysoft.com/unifiedprocess/aup11/html/roles.html): Papel do AUP responsável por elaborar modelos.

Para outras definições: Consultar [Glossário](Glossário).

##### 1.4               Referências

##### 1.5               Visão Geral
Os aspectos, presentes nesse documento, definidos para o projeto são:
* Visão geral do projeto;
* Organização do projeto;
* Processo de gerenciamento;
* Controle e monitoramento do projeto.

#### 2.                  Visão Geral do Projeto
##### 2.1               Finalidade, Escopo e Objetivos do Projeto
O projeto tem como objetivo desenvolver um sistema de vendas de produtos importados, fazendo a comunicação de um cliente interessado em um produto e um fornecedor interessado em vender. 

##### 2.2               Suposições e Restrições
* Restrição de prazo: tem uma data final determinada;

##### 2.3               Produtos Liberados do Projeto
Como entregáveis do projeto estão os seguintes artefatos:
* Documento de Visão;
* Regras de Negócio;
* Especificações de caso de uso;
* Planos de Iterações;
* Modelo de Domínio;
* Documento de Arquitetura;
* Diagrama de Sequência;
* Diagrama de Classes;

##### 2.4               Evolução do Plano de Desenvolvimento de Software
Esse plano será revisado e refinado, quando necessário, ao final de cada iteração.

#### 3.                  Organização do Projeto
##### 3.1               Estrutura Organizacional
A equipe de trabalho do projeto é estruturada de modo a permitir que todos do grupo trabalhem igualmente. Assim foi definido que a cada iteração terá uma dupla de gerentes que ficará responsável por planejar, acompanhar e verificar a iteração. Essa estrutura pode ser vista na imagem seguinte.


##### 3.2               Papéis e Responsabilidades
Pessoa|Papéis no AUP
------------ | -------------|
Filipe Ribeiro|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Leandro Alves|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Ruan Donato|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Victor Henrique|Agile Modeler, Gerente de Configuração, Escritor técnico, Desenvolvedor e Testador
Milene Serrano|Interessada

#### 4.                  Processo de Gerenciamento
Nessa seção estão descritos alguns tópicos em relação ao projeto, como estimativas do projeto, plano de fases, releases, marcos e iterações e também os recursos utilizados.	
##### 4.1               Estimativas do Projeto
Prazo|90 dias
-------|---------------|----
Data inicial:|07/03
Data final:| 06/07

#### 4.2               Plano do Projeto
O projeto está dividido em quatro fases de acordo com o processo utilizado,cada faze contem iterações quinzenais. As fases são: Concepção, Elaboração, Construção e Transição. Também foram determinadas Releases  e alguns marcos de verificação por parte de uma das interessadas no projeto.

##### 4.2.1          Plano de Fase
Iteração|Casos de Uso|Objetivos|Data de início|Data de Fim
-------|---------------|------------------------------------------------------------------------------------------|---------|----------
1|UC01 UC02 UC03 UC04|Produzir os artefatos da fase de Concepção e iniciar alguns artefatos da fase de Elaboração e Produzir incremento de software| 04/04

##### 4.2.2     Releases     

Release|Características|Data
-------|---------------|----
1| entrega | data
2| entrega | data


##### 4.2.4          Programação do Projeto
Marcos de verificação do projeto por parte da interessada Milene Serrano:
		
Descrição|Data
---------|-----
Marco 1| data
Marco 2| data
Marco 3| data
Entrega final| data
	
##### 4.2.5          Recursos do Projeto
 Os recursos humanos do projeto consistem em uma equipe é formada por quatro integrantes:

*  Leandro Alves
*  Filipe Ribeiro
*  Victor Henrique
*  Ruan Donato

Os recursos físicos serão os computadores pessoais  de cada membro da equipe.

##### 4.3               Controle e Monitoramento do Projeto
Nessa seção estão descritos os aspectos a serem monitorados e controlados no projeto.

**Gerenciamento de Requisitos:**

O gerenciamento de requisitos será realizado através do sistema de issues do GitHub, sua utilização está melhor explicada na gerência de configuração.

**Controle de Programação:** 

Para padronização do desenvolvimento do sistema, o código-fonte do sistema deve seguir a [folha de estilo](Folha-de-estilos) definida. 

O controle do desenvolvimento também será realizado através da gerência de configuração definida.

**Controle de Qualidade:**

A qualidade do código será controlada por meio de análise estática de código, com a coleta das seguintes métricas:

* Cobertura de código
* Flog
* Flay
* Reek
* Roodi
* Saikuro

O controle de qualidade do código também será feito através da cobertura de código, considerando um nível mínimo aceitável de 80%. Também serão realizados testes funcionais pelo cliente para validação de cada incremento.

*OBS.:* No final de uma iteração, caso seja detectado um nível de cobertura de código abaixo do nível mínimo definido e caso não seja possível alcançar o nível mínimo na iteração corrente, os respectivos testes poderão ser acrescentados no planejamento da iteração seguinte como débito técnico de teste, devidamente endereçados.

**Gerenciamento de Riscos:**

Classificação de probabilidade (Alta, Média, Baixa)|Classificação de impacto (Alto, Médio, Baixo)|Impacto e Descrição do Risco|Estratégia de Diminuição e/ou Plano de Contingência|Ação a ser tomada
-------------|-----------------|----------------|-----------------|-------------------
Baixa|Alto|Integrante da equipe sair do projeto|Motivar a equipe|Realocar equipe nas tarefas considerando o novo número de integrantes
Média|Alto|Falha no cumprimento dos prazos de entrega|Deixar um tempo (dias) na iteração de reserva para eventuais atrasos
Média|Médio|Mudança do escopo ao longo do desenvolvimento do projeto|Deixar um tempo (dias) na iteração de reserva para eventuais mudanças|Procurar revisar o escopo definido a cada iteração realizada para alocar da melhor forma possível o escopo adaptado nas próximas iterações.

**Gerenciamento de Configuração:**

A Gerência de configuração do projeto pode ser vista no [Plano de Gerenciamento da Configuração](Plano-de-Gerenciamento-da-Configuração).

**Ambiente:**

* Versão do Ruby: 2.3.0
* Versão do Rails: 4.2.6
* Teste: Rspec e Cucumber
* Banco de Dados: Sqclite 3
* Análise estática: Code Climate