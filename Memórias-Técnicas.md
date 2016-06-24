### 1. Descrição
Segundo Larman, registros das decisões arquiteturais, das alternativas de solução bem como das influência dos fatores, são chamadas de **memórias técnicas**. As mesmas, independem do método utilizado para análise dos requisitos de significância arquitetural.

### 2. Memórias técnicas do projeto

#### MT01 - Demanda para controle da edição do perfil por parte do usuário
**Fator de Significância Arquitertural:** No código relativo a edição de um perfil de usuário, que se encontra na view do mesmo, existem lógicas. Lógicas na view são vistas como más práticas no que se tange orientação a objetos. Desta forma, a preocupação do grupo é a criação de um novo algoritmo que continue permitindo que apenas os usuários logados editem o perfil, entretanto a lógica que permite a edição deve ser retirada da view relacionada (usuário) e transformada em um método de classe.

**Solução:** Sugere-se o uso do padrão de projeto **Decorator**. Sendo este padrão de categoria estrutural, introduzindo uma classe técnica Decorator, que instância a model usuário e decora a view permitindo a edição do perfil do usuário. Isto é realizado quando cria-se um método de classe que recebe dois parâmetros, os identificadores do usuário corrente e o id do usuário, compara-os e caso os parâmetros sejam iguais, a view é decorada, permitindo a edição do usuário. Para que o passo anterior aconteça, o método criado deve ser chamado na view no lugar da lógica que lá se encontrava.

**Pendências:** Não se aplica.

**Alternativas:** Não foram consideradas outras alternativas.

#### MT02 - Demanda para controle das sessões do usuário

**Fator de Significância Arquitertural:** No contexto relativo a criação de novas instâncias das classes gerenciadoras das sessões, observa-se que é possível que sejam criadas mais de uma instância referente ao login toda vez que a mesma funcionalidade for acionada. Porém, não faz sentido com que um usuário do sistema tenha acesso a mais de uma sessão dentro do sistema, e a propria aplicação deve prover mecanismos para que isso nunca ocorra.

**Solução:** Sugere-se o uso do padrão de projeto Singleton. Sendo este padrão de categoria criacional garante que a classe determinada será de instância única, ou seja, só existira uma. Essa abordagem consiste em uma verificação a nível de código onde se analisa se a instância atual é nula, caso seja, há o retorno de uma nova instâcia, caso a instância não seja nula deve ser desabilitada a funcionalidade de criar uma nova sessão e automaticamente habilitar a de exclusão da sessão.

**Pendências:** Não se aplica.

**Alternativas:** Não foram consideradas outras alternativas.


#### MT03 - Demanda para controle de notificações do usuário

**Fator de Significância Arquitertural:** No contexto da aplicação, observa-se que quando um usuário recebe uma nova mensagem, o mesmo deve ser notificado. A preocupação está em como alertar o objeto usuário quando uma nova instância de mensagem é criada.

**Solução:** Sugere-se o uso do padrão de projeto Observer. Sendo este padrão de categoria comportamental, ele garante que quando um objeto muda de estado, todos os seus dependentes sejam notificados, ou seja, quando uma nova instância de mensagem é criada, o objeto usuário a quem a mensagem se referia, é notificado.

**Pendências:** Não se aplica.

**Alternativas:** Não foram consideradas outras alternativas.


#### MT04 - Demanda para controle de envio de mensagens

**Fator de Significância Arquitertural:** No que se refere ao envio de mensagens, observa-se que quando se pretende enviar uma resposta, se deve centralizar a mensagem com as mensagens outrora enviadas pois há o risco de se perder informação ocorrendo um "telefone sem fio". Isso ocorre pois há a possibilidade de que mais de uma instância da classe chat ser criada, quebrando o host. A aplicação deve conter mecânismos que garantam que uma resposta seja enviada para a conexão que já foi estabelecida. 


**Solução:** Sugere-se o uso do padrão de projeto **Singleton**. Sendo este padrão de categoria criacional garante que a classe determinada será de instância única, ou seja, só existira uma. Essa abordagem consiste em uma verificação a nível de código onde se analisa se a instância atual é nula, caso seja, há o retorno de uma nova instâcia de chat, caso a instância não seja nula deve ser desabilitada.

**Pendências:** Não se aplica.

**Alternativas:** Não foram consideradas outras alternativas.