##Operações

###CO 01 - Nova Mensagem
**Nome da Operação**: novaMensagem()

**Referência Cruzada**: [[UC06- Enviar Mensagem]]

**Pré-condições**:
* O viajante ou comprador deve estar devidamente autenticado no sistema.
* O viajante deve possuir uma viagem cadastrada no sistema.
* O viajante deve ter criado uma instância de anúncio.

**Pós-condições**:
* Uma nova instância de Mensagem é criada com o conteúdo da mensagem.
* A nova instância é associada ao viajante ou comprador que a criou e também ao ator a recebeu.
* Uma nova instância de Chat é criada.

###CO 03 - Excluir Mensagem
**Nome da Operação**: ExcluirMensagem()

**Referência Cruzada**: [[UC08- Excluir Mensagem]]

**Pré-condições**:
* O viajante ou comprador deve estar devidamente autenticado no sistema.
* O viajante possui uma viagem cadastrada no sistema.
* O viajante deve ter criado uma instância de anúncio.
* Deve existir uma instância de Chat criada.

**Pós-condições**:
* A referente instância da mensagem é removida junto do seu conteúdo.
* O chat é atualizado sem conter a mensagem removida.

###CO 04 - Listar Mensagens
**Nome da Operação**: listarMensagens()

**Referência Cruzada**: [[UC07- Visualizar Mensagem]]

**Pré-condições**:
* O viajante, ou comprador estar devidamente autenticado no sistema.
* O viajante deve ter criado uma instância de anúncio.
* Deve existir uma instância de Chat criada.

**Pós-condições**:
* Não se aplica.