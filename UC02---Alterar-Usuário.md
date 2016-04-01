# **Especificação de caso de Uso - Alterar Usuário**

##  ***Bring to Me***
   
### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
31/03/2016| 1.0 |Elaboração do documento |Ruan Donato

#### 1. Caso de Uso: UC01 - Alterar Usuário

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário do sistema altere seu próprio perfil.

##### 2. Atores 

Viajantes 

Compradores

#### 3. Pré-Condições

O usuário deve estar cadastrado no sistema

#### 4. Fluxo de Eventos

##### 4.1 Fluxo Básico

1. O sistema apresenta a seguinte opção:

ii. Alterar cadastro.
 
2. O usuário escolhe a opção de alterar cadastro.

3. O sistema exibe os dados atuais para alteração.
 
4. O usuário preenche os campos que deseja alterar. [RN01][ME01]

5. O sistema realiza a validação dos dados preenchidos. [FE01][RN01]

7. O sistema registra a alteração do cadastro do usuário, apresentando uma mensagem de confirmação de cadastro. [ME02]

7. O caso de uso é encerrado.

##### 4.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 4.3 Fluxo de Exceção

###### 1. [FE01] - Campos preenchidos incorretamente. 

Esse fluxo de exceção pode ser chamado pelo passo 3 do fluxo básico.

1. O sistema encontra algum erro no formato dos dados.[RN01]
 
2. O sistema apresenta uma mensagem de erro informando o campo incorreto.[ME01]

3. O caso de uso retorna ao fluxo de origem.

##### 5. Pós-Condições

1. Os dados dos usuários foram devidamente atualizados

###### 6. MENSAGENS

1. [ME01] – “Dados preenchidos incorretamente”. 

2. [ME02] – “Usuário cadastrado com sucesso”.

###### 7. REGRAS DE NEGÓCIO

Atributo|Formato|Obrigatoriedade
----|---------|------------------------------------------------------
Nome|Texto|Sim
Telefone|(X)(XXX)XXX-XXXX|Não
E-mail|texto@texto.texto|Sim
Endereço|Texto|Sim
Senha|-|Sim