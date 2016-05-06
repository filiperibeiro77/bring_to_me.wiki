## **Especificação de caso de Uso - UC10 - Manter Anúncio**

###  ***Bring to Me***
   
#### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/05/2016| 1.0 |Elaboração do documento |Leandro Alves

#### 1. Caso de Uso: UC06 - Manter Anúncio

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário crie anúncio de viagem.

#### 2. Atores 

Viajante

#### 3. Fluxo de Eventos

##### 3.1 Fluxo Básico

1. O sistema apresenta a seguinte opção:

ii. Cadastrar anúncio de viagem.
 
2. O sistema solicita os campos necessários para preenchimento.[RN01]

3. O usuário preenche os campos e solicita a confirmação do cadastro de anúncio.[RN01][ME01]

4. O sistema realiza a validação dos dado preenchidos.[FE01][RN01]

5. O sistema registra o cadastro do anúncio, apresentando uma mensagem de confirmação.[ME02]

6. O caso de uso é encerrado.


##### 3.2 Fluxos Alternativos

###### 3.2.1 Alterar Anúncio

1. O usuário seleciona um anúncio
 
2. O sistema apresenta os campos necessários para preenchimento com as informações atuais.

3. O usuário preenche os campos e solicita a atualização do anúncio.[RN01][ME01]

4. O sistema realiza a validação dos dado preenchidos.[FE01][RN01]

5. O sistema atualiza o cadastro do anúncio, apresentando uma mensagem de confirmação.[ME02]

6. O caso de uso é encerrado.


###### 3.2.2 Excluir Anúncio

1. O usuário seleciona um anúncio
 
2. O sistema apresenta os campos necessários para preenchimento com as informações atuais.

3. O usuário seleciona opção "excluir anúncio".

4. O sistema apresenta mensagem de confirmação de exclusão.

5. O usuário confirma a exclusão.[ME03]

5. O sistema exclui o anúncio, apresentando uma mensagem de confirmação.[ME02]

6. O caso de uso é encerrado.

##### 3.3 Fluxo de Exceção

###### 1. [FE01] - Campos preenchidos incorretamente. 

Esse fluxo de exceção pode ser chamado pelo passo 3 do fluxo básico.

1. O sistema encontra algum erro no formato dos dados.[RN01]
 
2. O sistema apresenta uma mensagem de erro informando o campo incorreto.[ME01]

3. O caso de uso retorna ao fluxo de origem.

#### 4. Pré-Condições

Não existem pré-condições.

#### 5. Pós-Condições

1. Os dados de anúncio estarem devidamente guardados no sistema.

#### 6.  MENSAGENS

1. [ME01] – “Dados preenchidos incorretamente”. 

2. [ME02] – “Anúncio cadastrado com sucesso”.

2. [ME03] – “Tem certeza que deseja excluir anúncio?”.

#### 7. REGRAS DE NEGÓCIO

Atributo|Formato|Obrigatoriedade
----|---------|------------------------------------------------------
Nome|Texto|Sim
Origem|texto|Sim
Destino|texto|Sim
Data de ida|DD/MM/AAAA|Sim
Data de volta|DD/MM/AAAA|Sim