# Política de Utilização do Git

## 1. Repositório

 Optou-se pela utilização do GitHub como sistema distribuído de controle de versão do código produzido no projeto Bring to Me. Entre as vantagens de se utilizar essa ferramenta em um projeto de desenvolvimento de software estão a hospedagem gratuita para projetos de código aberto, usabilidade da ferramenta e disponibilidade de guias e manuais de utilização/instalação.

## 2. Comandos Principais

##### 2.1 Criar cópia de trabalho em repositório local:
  
``git clone /caminho/para/o/repositório.git``

##### 2.2 Criação de uma nova branch:

 ``git checkout -b nomeBranch``

##### 2.3 Mudar para uma branch existente:

 ``git checkout nomeBranch``

##### 2.4 Conferir branch local:

 ``git branch``

##### 2.5 Atualizar repositório local:

 ``git pull origin nomeBranch``

##### 2.6 Verificar alterações realizadas:

 ``git status``

##### 2.7 Adicionar alterações realizadas em um commit:

 ``git add arquivos.rb``

##### 2.8 Adicionar mensagem no commit:

 ``git commit -m "Creating models" --author autor@email.com``

##### 2.9 Adicionar commit no repositório remoto:

 ``git push origin nomeBranch``

## 3. Política de Branches

 O repositório Bring to Me será dividido em duas branchs principais e n branchs de funcionalidades. A branch mais estável é a denominada master onde estará a versão testada e com qualidade aceitável da aplicação. Em seguida, há a branch approval que objetiva-se armazenar o código integrado já construído para avaliação da cobertura de testes e qualidade do código. Caso esteja aceitável, após a revisão o código da master será atualizado com o da approval. As branchs de funcionalidades serão abertas com um objetivo específico e, após sua elaboração, o código produzido deverá ser atualizado na approval para revisão.

![](http://i.imgur.com/QAvK1yU.png)

## 4. Padrão de nomenclatura

* Os commits devem estar escritos em inglês e começados por letra minúscula, como segue o exemplo abaixo:

`git commit -m 'first commit'`