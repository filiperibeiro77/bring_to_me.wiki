## **Especificação de caso de Uso - UC10 Visualizar Anúncio**

###  ***Bring to Me***
   
#### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/05/2016| 1.0 |Elaboração do documento |Leandro Alves

#### 1. Caso de Uso: UC10 - Visualizar Anúncio

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário visualize anúncio de viagem.

#### 2. Atores 

* Viajante
* Combrador

#### 3. Fluxo de Eventos

##### 3.1 Fluxo Básico

1. O usuário seleciona um anúncio.

2. O sistema exibe as informações de anúncio.[FE01]

3. O caso de uso é encerrado.

##### 3.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 3.3 Fluxo de Exceção

###### 1. [FE01] - Não existem anúncios cadastrados. 

Esse fluxo de exceção pode ser chamado pelo passo 2 do fluxo básico.

1. O sistema não encontra nenhum anúncio cadastrado.
 
2. O sistema apresenta uma mensagem de erro.[ME01]

3. O caso de uso retorna ao fluxo de origem.


#### 4. Pré-Condições

Anúncios devem estar cadastrados.

#### 5. Pós-Condições

Não existem pré-condições.

#### 6.  MENSAGENS

1. [ME01] – “Não há nenhum anúncio disponível”. 

#### 7. REGRAS DE NEGÓCIO

Atributo|Formato|Obrigatoriedade
----|---------|------------------------------------------------------
Nome|Texto|Sim
Origem|texto|Sim
Destino|texto|Sim
Data de ida|DD/MM/AAAA|Sim
Data de volta|DD/MM/AAAA|Sim