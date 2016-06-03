# **Especificação de caso de Uso - Enviar Mensagem**

##  ***Bring to Me***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
25/05/2016| 1.0 |Elaboração do documento |Victor Fernandes

#### 1. Caso de Uso: UC06 - Efetuar Cadastro

##### 1.2 Breve Descrição

Este caso de uso irá permitir que um comprador envie uma mensagem a um viajante, e vice-versa.

#### 2. Atores 

Viajante

Comprador

#### 3. Fluxo de Eventos

##### 3.1 Fluxo Básico

O caso de uso se inicia quando um comprador seleciona "Enviar Mensagem" na página de determinado anúncio.

1. O sistema apresenta um campo para preenchimento da mensagem[RN01].
2. O usuário preenche o campo.
3. O usuário confirma o envio da mensagem.
4. O sistema valida a mensagem enviada.
5. O caso de uso é encerrado.

##### 3.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 3.3 Fluxo de Exceção

###### 1. [FE01] - Campo preenchidos incorretamente. 

Esse fluxo de exceção pode ser chamado pelo passo r do fluxo básico.

1. O sistema encontra o campo em branco.[RN01]
 
2. O sistema apresenta uma mensagem de erro informando o campo incorreto.[ME01]

3. O caso de uso retorna ao fluxo de origem.

#### 4. Pré-Condições

Estar cadastrado e logado no sistema

#### 5. Pós-Condições

1. A mensagem é enviada ao seu destinatário.

#### 6.  MENSAGENS

1. [ME01] – “Campo em branco”. 


#### 7. REGRAS DE NEGÓCIO

Atributo|Formato|Obrigatoriedade
----|---------|------------------------------------------------------
Descrição|Texto|Sim
