# **Especificação de caso de Uso - Excluir Mensagem**

##  ***Bring to Me***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
25/05/2016| 1.0 |Elaboração do documento |Victor Fernandes

#### 1. Caso de Uso: UC06 - Excluir Mensagem

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário exclua uma mensagem enviada ou recebida.

#### 2. Atores 

Viajante

Comprador

#### 3. Fluxo de Eventos

##### 3.1 Fluxo Básico

O caso de uso se inicia quando o usuário visualizar uma mensagem

1. O usuário seleciona a opção excluir mensagem.
2. O sistema exibe uma mensagem de confirmação.[ME01]
3. O usuário confiram a operação.
4. O sistema excluir a mensagem.
5. O caso de uso é encerrado.

##### 3.2 Fluxos Alternativos

###### 1. [FE04] - Cancelamento na mensagem de confirmação.

1. O usuário seleciona a opção cancelar na opção de confirmação.
2. O caso de uso retorna ao início da operação.

##### 3.3 Fluxo de Exceção

Não há fluxos de exceção.

#### 4. Pré-Condições

Estar cadastrado e logado no sistema

#### 5. Pós-Condições

1. A mensagem é excluída

#### 6.  MENSAGENS

1. [ME01] – “Deseja excluir esta mensagem ?”

#### 7. REGRAS DE NEGÓCIO

Não há regras de negócio.
