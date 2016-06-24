### 1. Descrição
Segundo Larman, registros das decisões arquiteturais, das alternativas de solução bem como das influência dos fatores, são chamadas de **memórias técnicas**. As mesmas, independem do método utilizado para análise dos requisitos de significância arquitetural.

### 2. Memórias técnicas do projeto

#### MT01 - Demanda para controle da edição do perfil por parte do usuário
**Fator de Significância Arquitertural:** No código relativo a edição de um perfil de usuário, que se encontra na view do mesmo, existem lógicas. Lógicas na view são vistas como más práticas no que se tange orientação a objetos. Desta forma, a preocupação do grupo é a criação de um novo algoritmo que continue permitindo que apenas os usuários logados editem o perfil, entretanto a lógica que permite a edição deve ser retirada da view relacionada (usuário) e transformada em um método de classe.

**Solução:** Sugere-se o uso do padrão de projeto **Decorator**. Sendo este padrão de categoria estrutural, introduzindo uma classe técnica Decorator, que instância a model usuário e decora a view permitindo a edição do perfil do usuário. Isto é realizado quando cria-se um método de classe que recebe dois parâmetros, os identificadores do usuário corrente e o id do usuário, compara-os e caso os parâmetros sejam iguais, a view é decorada, permitindo a edição do usuário. Para que o passo anterior aconteça, o método criado deve ser chamado na view no lugar da lógica que lá se encontrava.

**Pendências:** Não se aplica.

**Alternativas:** Não foram consideradas outras alternativas.

#### MT02 - 

**Fator de Significância Arquitertural:**

**Solução:**

**Pendências:**

**Alternativas:**

#### MT03 - 

**Fator de Significância Arquitertural:**

**Solução:**

**Pendências:**

**Alternativas:**

#### MT04 - 

**Fator de Significância Arquitertural:**

**Solução:**

**Pendências:**

**Alternativas:**

