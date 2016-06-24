#### 1. Introdução
Esse documento apresenta uma visão acerca da arquitetura de software que será empregada para que o desenvolvimento da aplicação _Bring to Me_ apresente resultados satisfatórios.

##### 1.1 Finalidade
Este documento apresenta uma visão geral da Arquitetura do software a ser produzido de modo a estabelecer um padrão de projeto que possibilite os desenvolvedores do Bring to Me terem uma melhor noção da arquitetura a ser desenvolvida além de demonstrar ao grande público aspectos relevantes da aplicação.

##### 1.2 Escopo
Neste documento serão explicitadas as principais partes da arquitetura proposta para o desenvolvimento da aplicação web denominada Bring to Me. A arquitetura é apresentada a partir de uma série de paradigmas que são formas de ver a arquitetura, seja essa visão lógica, por caso de uso ou por modelo de dados, todas irão dar visões diferentes do que se espera do desenvolvedor para a construção do software. O documento de arquitetura também serve como base para eventuais decisões que causarão grande impacto ao projeto.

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

![](http://i.imgur.com/hEcZqkD.png)

##### 4.2 Pacotes no Ponto de Vista da Arquitetura

###### 4.2.1 _Model_
O pacote da _model_ serve para fornecer as características iniciais de cada entidade do software. Cada _model_ possuirá uma _controller_ que fará com que os atributos inicialmente inseridos dentro do contexto da _model_ sejam manipulados, além dos próprios atributos servirem de insumo para operações mais lógicas dentro da aplicação.


![](http://i.imgur.com/eQ4xiIC.png)

###### 4.2.2 _Controller_
O pacote da _controller_ terá a responsabilidade de executar as decisões lógicas do software. Cada _controller_ deve ser ligada a uma _model_, e seus métodos precisam ter o nome exatamente igual a _view_ que ele é associado.


![](http://i.imgur.com/pzwFOlC.png)

###### 4.2.3 _View_
Como dito anteriormente, a camada de visão é responsável por estabelecer uma interação com o usuário final. Com isso, a _view_ acaba sendo um dos pacotes mais importantes de nossa arquitetura, além de pertencer a uma das três camadas principais da aplicação. No padrão da plataforma usada (rails) cada _model_ possui um subpacote dentro do pacote de _views_ sendo que as controllers fazem os devidos procedimentos para cada interação.

![](http://i.imgur.com/Tq5NeGV.png)

###### 4.2.4 _Database_
Este pacote têm como característica de subpacote mais importante o _migrate_, que como já dito, conterá os arquivos que promoverão as mudanças da aplicação no banco de dados.Há também um arquivo _seed_ que têm como principal objetivo persistir alguns objetos no banco de dados, serve como um pequeno _parser_

![](http://i.imgur.com/elzN4Ju.png)

###### 4.2.5 _Test_
No pacote _test_, como o nome sugere, são alocados os arquivos de testes, organizados por subpacotes similares aos contidos na pasta app, porém sem um pacote para _views_. Os testes para _models_ são chamados unitários, já os testes das _controllers_ são chamados de testes funcionais.


![](http://i68.tinypic.com/124tq9t.png)

-----------
#### 5. Visão de Casos de Uso
Os casos de uso que servem para dar uma melhor visão da arquitetura são:
* [UC01 - Efetuar Cadastro](https://github.com/filiperibeiro77/bring_to_me/wiki/UC01---Efetuar-Cadastro)
* [UC02 - Alterar Perfil](https://github.com/filiperibeiro77/bring_to_me/wiki/UC02---Alterar-Perfil)
* [UC03 - Consultar Perfil](https://github.com/filiperibeiro77/bring_to_me/wiki/UC03-Consultar-Perfil)
* [UC04 - Excluir Perfil](https://github.com/filiperibeiro77/bring_to_me/wiki/UC04-Excluir-Perfil)
* [UC05 - Manter Sessão](https://github.com/filiperibeiro77/bring_to_me/wiki/UC05-Manter-Sess%C3%A3o)
* [UC06 - Enviar Mensagem](https://github.com/filiperibeiro77/bring_to_me/wiki/UC06--Enviar-Mensagem)
* [UC07 - Visualizar Mensagem](https://github.com/filiperibeiro77/bring_to_me/wiki/UC07--Visualizar-Mensagem)
* [UC08 - Excluir Mensagem](https://github.com/filiperibeiro77/bring_to_me/wiki/UC08--Excluir-Mensagem)
* [UC09 - Manter Anúncios](https://github.com/filiperibeiro77/bring_to_me/wiki/UC09---Manter-An%C3%BAncio)
* [UC10 - Visualizar Anúncios](https://github.com/filiperibeiro77/bring_to_me/wiki/UC10--Visualizar-An%C3%BAncio)
* [UC11 - Manter Categorias](https://github.com/filiperibeiro77/bring_to_me/wiki/UC11-Manter-categorias)
* [UC12 - Filtrar Anúncios por Categoria](https://github.com/filiperibeiro77/bring_to_me/wiki/UC12---Filtrar-por-Categoria)


-----------
#### 7. Visão de Dados
Neste modelo é apresentado um modelo que representa as entidades e relacionamentos no banco de dados. Ao longo das iterações, conforme o produto é evoluido esse modelo se tornará mais complexo e robusto

![](http://imgur.com/wkVW6zp.png)

[**Modelo de Banco de Dados**](https://github.com/filiperibeiro77/bring_to_me/wiki/Modelo-de-Banco-de-Dados---4%C2%AA-Itera%C3%A7%C3%A3o)


-----------
#### 8. Visão de Implementação
A aplicação será executada em um computador pessoal operando o Sistema Operacional Debian Jessie. Como aplicação Rails, será utilizado uma máquina virtual Vagrant como ambiente de execução da aplicação, onde será executado um arquivo .deb contendo a aplicação.

Para executar o arquivo .deb no computador, deve ser criado um pacote contendo o código que iniciará a aplicação e automatizará a instalação. 

Para a utilização do banco de dados pela aplicação, deve ser instalado o Banco de Dados SQlite e executado o script para a criação do banco de dados e popular as entidades.

A Figura abaixo mostra a visão de implantação descrita:

![](http://i.imgur.com/T8FmMVv.png)