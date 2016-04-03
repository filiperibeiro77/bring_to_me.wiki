# **Especificação de caso de Uso - Excluir Perfil**

##  ***Bring to Me***

#### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|---------------------------------
02/04/2016| 1.0 |Elaboração do documento |Leandro Alves

#### 1. Caso de Uso: UC04 - Excluir Perfil

##### 1.2 Breve Descrição

Este caso de uso irá permitir que o usuário do sistema exclua seu próprio perfil.

#### 2. Atores 

Viajantes 

Compradores

#### 3. Pré-Condições

O usuário deve estar cadastrado no sistema

#### 4. Fluxo de Eventos

##### 4.1 Fluxo Básico

1. O sistema apresenta a seguinte opção:

  * Excluir cadastro.
 
2. O usuário seleciona a opção de excluir cadastro.

3. O sistema exibe mensagem pedindo confirmação. [ME01]

4. O sistema exibe as seguintes opções:

  * Sim

  * Não [FE01]

5. O usuário seleciona a opção "sim".

6. O sistema realiza a exclusão do cadastro do usuário, apresentando uma mensagem de confirmação de exclusão. [ME02]

7. O sistema encerra a sessão.

8. O sistema redireciona o usuário para a página inicial.

9. O caso de uso é encerrado.

##### 4.2 Fluxos Alternativos

Não há fluxos alternativos.

##### 4.3 Fluxo de Exceção

###### 1. [FE01] - Usuário seleciona a opção "não". 

Esse fluxo de exceção pode ser chamado pelo passo 4 do fluxo básico.

1. O usuário seleciona "não".[RN01]

2. Pergunta de confirmação de exclusão desaparece.

3. O caso de uso é encerrado.

#### 5. Pós-Condições

1. Os dados dos usuários foram apagados do banco de dados

#### 6. MENSAGENS

1. [ME01] – “Tem certeza que deseja encerrar a conta?”. 

2. [ME02] – “Usuário excluido com sucesso”.

#### 7. REGRAS DE NEGÓCIO
