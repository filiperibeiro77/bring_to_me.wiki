#### 1. Introdução
Esse documento apresenta uma visão acerca da arquitetura de software que será empregada para que o desenvolvimento da aplicação _Bring to Me_ apresente resultados satisfatórios.

##### 1.1 Finalidade

##### 1.2 Escopo

##### 1.3 Visão Geral

-----------
#### 2. Representação da Arquitetura

-----------
#### 3. Metas e Restrições de Arquitetura
O produto possui algumas restrições referentes a arquitetura, restrições essas criadas pela equipe de desenvolvimento de forma que melhor atenda as necessidades tanto da aplicação como da equipe. As restrições são:

* Será desenvolvido na linguagem de programação Ruby on Rails, Ruby 2.3.0 e Rails 4.2.6;
* Deve utilizar um Banco de Dados do tipo relacional, sqlite3;
* Por se tratar de uma aplicação web, quando o produto atingir um certo grau de maturidade ele sera publicado na rede, de modo que o usuário só terá acesso ao mesmo quando estiver online.
* O emprego do padrão MVC (Model, View e Controller) é uma meta de desenvolvimento do _Bring to Me_. Essa abordagem
prevê a produção do software frente a três camadas que possuem comunicação pré definida. Utilizando o MVC, há uma garantia de que o código seja melhor modularizado, o que torna o desenvolvimento mais fácil e organizado, evitando possíveis _overheadas_
* O software será codificado com a utilização de padrões e métricas com o intuito de facilitar a manutenção do código. Além disso, o programa terá que apresentar estabilidade de conexão durante período integral para não causar nenhuma inconveniência ao usuário do software.

-----------
#### 4. Visão Lógica

##### 4.1 Visão Geral

##### 4.2 Pacotes no Ponto de Vista da Arquitetura

###### 4.2.1 _Model_

###### 4.2.2 _Controller_

###### 4.2.3 _View_

###### 4.2.4 _Database_

###### 4.2.5 _Test_

-----------
 