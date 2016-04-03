#### 1. Introdução
Esse documento apresenta uma visão acerca da arquitetura de software que será empregada para que o desenvolvimento da aplicação _Bring to Me_ apresente resultados satisfatórios.

##### 1.1 Finalidade
Este documento apresenta uma visão geral da Arquitetura do software a ser produzido de modo a estabelecer um padrão de projeto que possibilite os desenvolvedores do Bring to Me terem uma melhor noção da arquitetura a ser desenvolvida além de demonstrar ao grande público aspectos relevantes da aplicação.

##### 1.2 Escopo

##### 1.3 Visão Geral
Nesse documento é apresentada a representação da arquitetura, suas metas e restrições. No fim do mesmo, há um comparativo das diferentes visões referentes a parte técnica (visão de casos de uso, a visão lógica e a visão de implementação)

-----------
#### 2. Representação da Arquitetura
O _Bring to Me_ possui uma proposta de arquitetura desenvolvida em três camadas: _Model, View_ e _Controller_

* A camada _Model_ (Modelo): Essa camada é a que possui os primeiros pensamentos referentes solução do problema a ser resolvido, apresentando informações pré-estabelecidas, tais como as atributos inerentes a cada classe.

* A camada _Controller_ (Controladora): Essa camada é responsável por gerenciar a maneira que se comunicarão as camadas _View_ e _Model_. Essa comunicação é feita por meio de solicitações dos usuários, as quais são efetuadas na camada _View_. A _controller_ faz todas as operações necessárias para retornar o resultado desejado ao usuário.

* A camada _View_ (Visão): Essa camada têm a função de exibir, de forma gráfica, tudo que o usuário precisa saber para usar a aplicação da melhor forma, não havendo necessidade de entrar em contato com o código-fonte e com uma visão mais técnica.

Na imagem abaixo pode ser vista a estrutura de comunicação estabelecida entre as camadas.

![](http://csharpcorner.mindcrackerinc.netdna-cdn.com/UploadFile/3d39b4/Asp-Net-mvc-introduction/Images/MVC-Introduction2.jpg)

-----------
#### 3. Metas e Restrições de Arquitetura
O produto possui algumas restrições referentes a arquitetura, restrições essas criadas pela equipe de desenvolvimento de forma que melhor atenda as necessidades tanto da aplicação como da equipe. As restrições são:

* Será desenvolvido na linguagem de programação Ruby on Rails, Ruby 2.3.0 e Rails 4.2.6;
* Deve utilizar um Banco de Dados do tipo relacional, sqlite3;
* Por se tratar de uma aplicação web, quando o produto atingir um certo grau de maturidade ele sera publicado na rede, de modo que o usuário só terá acesso ao mesmo quando estiver online.
* O emprego do padrão MVC (_Model, View_ e _Controller_) é uma meta de desenvolvimento do _Bring to Me_. Essa abordagem
prevê a produção do software frente a três camadas que possuem comunicação pré definida. Utilizando o MVC, há uma garantia de que o código seja melhor modularizado, o que torna o desenvolvimento mais fácil e organizado, evitando possíveis _overheadas_.

-----------
#### 4. Visão Lógica
A aplicação _Bring to Me_ terá como base a estrutura MVC, isso significa que o usuário só terá contato com a _view_. fará a ligação entre ele e o software. A partir dessa interação, o resultado da mesma servirá de insumo para que as controllers tomem conta dos devidos procedimentos, as chamadas ações lógicas que resultarão em alterações na camada _model_ que por sua vez, servirá para o retorno de informações.

##### 4.1 Visão Geral
Como já foi citado, a estrutura utilizada MVC, sendo que na imagem abaixo é possível obter uma visão geral do projeto como um todo a partir de suas camadas. As três principais camadas stão dentro da pasta app são elas: _model, view_ e _controller_, que corresponde ao desenvolvimento e produção do software. Os outros pacotes são gerados a partir da forma de trabalho _default_ da plataforma Ruby on Rails, como a de teste. No pacote db o subpacote e arquivos de _migrate_ responsáveis por gerar as migrações da aplicação, ou seja, inserir as devidas colunas nas tabelas do banco de dados. No pacote _config_ têm-se o arquivo _route_ que fará os redirecionamentos, ou seja, gerenciar as rotas da aplicação como um todo, no que tange as urls. O pacote lib tem como função alocar as bibliotecas serão construídos conforme o desenvolvimento do projeto.

![](http://i65.tinypic.com/32zstwz.png)

##### 4.2 Pacotes no Ponto de Vista da Arquitetura
IMAGEM PACK VIEW

###### 4.2.1 _Model_
IMAGEM PACK MODEL

###### 4.2.2 _Controller_
IMAGEM PACK CONTROLLER

###### 4.2.3 _View_
IMAGEM PACK VIEW

###### 4.2.4 _Database_
Este pacote têm como característica de subpacote mais importante o _migrate_, que como já dito, conterá os arquivos que promoverão as mudanças da aplicação no banco de dados.
![](http://i64.tinypic.com/15f59xk.png)

###### 4.2.5 _Test_
No pacote _test_, como o nome sugere, são alocados os arquivos de testes, organizados por subpacotes similares aos contidos na pasta app, porém sem um pacote para _views_. Os testes para _models_ são chamados unitários, já os testes das _controllers_ são chamados de testes funcionais.
![](http://i68.tinypic.com/124tq9t.png)

-----------
#### 5. Visão de Casos de Uso
Os casos de uso que servem para dar uma melhor visão da arquitetura são:
* [UC01 Efetuar Cadastro](https://github.com/filiperibeiro77/bring_to_me/wiki/UC01---Efetuar-Cadastro)
* [UC02 Alterar Perfil](https://github.com/filiperibeiro77/bring_to_me/wiki/UC02---Alterar-Perfil)
* [UC03-Consultar Perfil](https://github.com/filiperibeiro77/bring_to_me/wiki/UC03-Consultar-Perfil)
* [UC04-Excluir Perfil](https://github.com/filiperibeiro77/bring_to_me/wiki/UC04-Excluir-Perfil)
* [UC05-Manter Sessão](https://github.com/filiperibeiro77/bring_to_me/wiki/UC05-Manter-Sess%C3%A3o)

-----------
#### 7. Visão de Dados

-----------