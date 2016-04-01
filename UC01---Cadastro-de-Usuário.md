# **Especificação de caso de Uso - Cadastrar Usuário**

##  ***Bring to Me***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
31/03/2016| 1.0 |Elaboração do documento |Ruan Donato

#### 1. Caso de Uso: UC01 - Cadastrar Usuário

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário crie seu perfil no sistema.

##### 2. Atores 

Viajantes 

Compradores

#### 3. Fluxo de Eventos

##### 3.1 Fluxo Básico

1. O sistema apresenta a seguinte opção:

ii. Cadastrar-se.
 
2. O sistema solicita os campos necessários para preenchimento.[RN01]

3. O usuário preenche os campos e solicita a confirmação do cadastro.[RN01][ME01]

4. O sistema realiza a validação dos dado preenchidos.[FE01][RN01]

5. O sistema gera uma senha e um login para o usuário. 

6. O sistema registra o cadastro o cadastro do usuário, apresentando uma mensagem de confirmação de cadastro.[ME02]

7. O caso de uso é encerrado.


##### 3.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 3.3 Fluxo de Exceção

###### 1. [FE01] - Campos preenchidos incorretamente. 

Esse fluxo de exceção pode ser chamado pelo passo 3 do fluxo básico.

1. O sistema encontra algum erro no formato dos dados.[RN01]
 
2. O sistema apresenta uma mensagem de erro informando o campo incorreto.[ME01]

3. O caso de uso retorna ao fluxo de origem.

#### 4. Pré-Condições

Não existem pré-condições.

#### 5. Pós-Condições

1. Os dados do usuários estarem devidamente guardados no sistema.

#### 6.  MENSAGENS

1. [ME01] – “Dados preenchidos incorretamente”. 

2. [ME02] – “Usuário cadastrado com sucesso”.

#### 7. REGRAS DE NEGÓCIO

Atributo|Formato|Obrigatoriedade
----|---------|------------------------------------------------------
Nome|Texto|Sim
Telefone|(X)(XXX)XXX-XXXX|Não
E-mail|texto@texto.texto|Sim
Endereço|Texto|Sim
Senha|-|Sim