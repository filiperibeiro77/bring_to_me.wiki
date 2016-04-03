# **Especificação de caso de Uso - Consultar Perfil**

##  ***Bring to Me***

#### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|---------------------------------
02/04/2016| 1.0 |Elaboração do documento |Leandro Alves

#### 1. Caso de Uso: UC03 - Consultar Perfil

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário do sistema consulte perfis de usuários.

#### 2. Atores 

Viajantes 

Compradores

#### 3. Pré-Condições

Devem existir usuários cadastrados no sistema

#### 4. Fluxo de Eventos

##### 4.1 Fluxo Básico

1. O sistema apresenta caixa texto de consulta e botão de "OK"
 
2. O usuário insere a palavra-chave a ser buscada e envia a consulta clicando em "OK"

3. O sistema consulta no banco de dados todos usuários quem contenham a palavra-chave. [FE01]

4. O sistema exibe uma página com uma lista de todos os resultados da consulta.

5. O caso de uso é encerrado


##### 4.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 4.3 Fluxo de Exceção

###### 1. [FE01] - Busca não retorna nenhum resultado. 

Esse fluxo de exceção pode ser chamado pelo passo 3 do fluxo básico.

1. Não há resultados que contenham a palavra-chave

2. O sistema exibe uma página com mensagem de retorno de consulta.[ME01]

3. O caso de uso é encerrado.

#### 5. Pós-Condições

1. Os dados de usuário são exibidos

#### 6. MENSAGENS

1. [ME01] – “Nenhum usuário encontrado”. 

#### 7. REGRAS DE NEGÓCIO
* Nome do usuário
* Imagem de perfil
* Pontuação (reputação)