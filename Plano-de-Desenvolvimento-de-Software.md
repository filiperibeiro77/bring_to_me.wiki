##  ***B2M***
   
### **Versão 1.2**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
28/03/2016|1.0|Criação do documento|Leandro Alves
31/03/2016|1.1|Requisitos de ambiente desenvolvimento|Victor Henrique
01/04/2016|1.2|Atualização das datas de entrega|Leandro Alves
03/04/2016|1.3|Refinamento do documento|Victor Henrique

#### 1.                  Introdução
Esse documento apresenta uma visão geral sobre o desenvolvimento do projeto B2M (Bring to me).

##### 1.1               Finalidade
A finalidade deste plano de desenvolvimento de software é definir conceitos e estratégias importantes do desenvolvimento do projeto, afim de entregar de forma satisfatória os produtos de software aos stakeholders.

##### 1.2               Escopo
Para elaboração deste plano, foi considerado o seguinte material de entrada:
* Processo de desenvolvimento utilizado: Processo Unificado Ágil (AUP);
* Visão do Sistema. 


##### 1.3               Definições, Acrônimos e Abreviações

[AUP - Agile Unified Process](http://www.ambysoft.com/unifiedprocess/agileUP.html): Processo de desenvolvimento de software baseado em princípios ágeis e voltado a construção de sistemas orientados a objetos.

[Agile modeler](http://www.ambysoft.com/unifiedprocess/aup11/html/roles.html): Papel do AUP responsável por elaborar modelos.

Para outras definições, vide [Glossário](Glossário).

##### 1.4               Referências
[Documento de Visão](https://github.com/filiperibeiro77/bring_to_me/wiki/Documento-de-vis%C3%A3o)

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
Ao final de cada iteração, este plano será revisado e refinado, caso necessário.

#### 3.                  Organização do Projeto
##### 3.1               Estrutura Organizacional
A organização do time se baseia em alocar cada integrante em sua área de melhor competência, porém de forma que o conhecimento circule e a execução dos processos não fique viciada. Dessa forma, todos assumirão todos os papéis de forma igual, ao longo do projeto, sendo alocado de acordo com a necessidade da iteração.


##### 3.2               Papéis e Responsabilidades
Pessoa|Papéis no AUP
------------ | -------------|
Filipe Ribeiro|Analista de sistemas, Testador, Desenvolvedor, Gerente de projeto
Leandro Alves|Analista de sistemas, Testador, Desenvolvedor, Gerente de projeto
Ruan Donato|Analista de sistemas, Testador, Desenvolvedor, Gerente de projeto
Victor Henrique|Analista de sistemas, Testador, Desenvolvedor, Gerente de projeto
Milene Serrano|Stakeholder

#### 4.                  Processo de Gerenciamento
Nessa seção estão descritos alguns tópicos em relação ao projeto, como estimativas do projeto, plano de fases, releases, marcos e iterações e também os recursos utilizados.	
##### 4.1               Estimativas do Projeto
Prazo|94 dias
-------|---------------|----
Data inicial:|21/03
Data final:| 24/06

#### 4.2               Plano do Projeto
O projeto está dividido em quatro fases, de acordo com o processo utilizado, cada fase contem iterações quinzenais. As fases são: Concepção, Elaboração, Construção e Transição. Também foram determinadas Releases e alguns marcos de verificação por parte de uma das interessadas no projeto.

##### 4.2.1          Plano de Fase
Iteração|Casos de Uso|Objetivos|Data de início|Data de Fim
-------|---------------|------------------------------------------------------------------------------------------|---------|----------
1|UC01 UC02 UC03 UC04 UC05|Produzir os artefatos da fase de Concepção e iniciar alguns artefatos da fase de Elaboração e Produzir incremento de software| 21/03| 04/04

##### 4.2.2     Releases     

Release|Características|Data
-------|---------------|----
1| Gerenciamento de usuários, Gerenciamento de produtos, Gerenciamento de compras | 30/05
2| Gerenciamento de Relacionamentos | 24/06


##### 4.2.4          Programação do Projeto
Marcos de verificação do projeto por parte da interessada Milene Serrano:
		
Descrição|Data
---------|-----
Marco 1| 04/04
Marco 2| 06/05
Marco 3| 30/05
Entrega final| 24/06
	
##### 4.2.5          Recursos do Projeto

Os recursos físicos serão os computadores pessoais  de cada membro da equipe.

##### 4.3               Controle e Monitoramento do Projeto
Nessa seção estão descritos os aspectos a serem monitorados e controlados no projeto.

**Gerenciamento de Requisitos:**

O gerenciamento de requisitos será realizado utilizando a ferramenta Basecamp 3.0.

**Controle de Programação:** 

Para padronização do desenvolvimento do sistema, o código-fonte do sistema deve seguir a [folha de estilo](Folha-de-estilos) definida. 

O controle do desenvolvimento também será realizado através da gerência de configuração definida.

**Controle de Qualidade:**

A qualidade do código será controlada por meio de análise estática de código, utilizando as seguintes ferramentas:

* **Rspec** - Exibe a cobertura de teste.

* **Code Climate** - Mede a complexidade, a duplicação e a segurança do código.
 
* **MetricFu Flog** - Gera um score baseado na complexidade do código

* **MetricFu Flay** - Analisa duplicidade de código.

* **MetricFu Reek** - Analisa estruturas no código que possivelmente irão dar problemas. 

* **MetricFu Saikuro** - Mede a complexidade ciclomática do código.


O controle de qualidade do código também será feito por meio da cobertura de código, considerando um nível mínimo aceitável de 85%.

*OBS.:* No final de uma iteração, caso seja detectado um nível de cobertura de código abaixo do nível mínimo definido e caso não seja possível alcançar o nível mínimo na iteração corrente, os respectivos testes poderão ser acrescentados no planejamento da iteração seguinte como débito técnico de teste, devidamente endereçados.

**Gerenciamento de Riscos:**

Classificação de probabilidade (Alta, Média, Baixa)|Classificação de impacto (Alto, Médio, Baixo)|Impacto e Descrição do Risco|Estratégia de Diminuição e/ou Plano de Contingência|Ação a ser tomada
-------------|-----------------|----------------|-----------------|-------------------
Baixa|Alto|Integrante da equipe sair do projeto|Motivar a equipe|Realocar equipe nas tarefas considerando o novo número de integrantes
Média|Alto|Falha no cumprimento dos prazos de entrega|Deixar um tempo (dias) na iteração de reserva para eventuais atrasos
Média|Médio|Mudança do escopo ao longo do desenvolvimento do projeto|Deixar um tempo (dias) na iteração de reserva para eventuais mudanças|Procurar revisar o escopo definido a cada iteração realizada para alocar da melhor forma possível o escopo adaptado nas próximas iterações.

**Gerenciamento de Configuração:**

A Gerência de configuração do projeto pode ser vista no documento [Política de utilização do git.] (https://github.com/filiperibeiro77/bring_to_me/wiki/Pol%C3%ADtica-de-Utiliza%C3%A7%C3%A3o-do-Git)

**Ambiente:**

* Versão do Ruby: 2.3.0
* Versão do Rails: 4.2.6
* Teste: Rspec e Cucumber
* Banco de Dados: Sqlite 3
