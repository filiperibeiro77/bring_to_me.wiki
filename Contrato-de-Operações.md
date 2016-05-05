## Histórico de Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/05/2016|1.0|Criação do documento| Filipe Ribeiro
04/05/2016|1.1|Inclusão das Operações| Filipe Ribeiro
04/05/2016|1.2|Inserção de detalhamento das Operações| Filipe Ribeiro

##Operações

###CO 01 - Anunciar Viagem
**Nome da Operação**: AnunciarViagem()

**Referência Cruzada**: [UC06 - Manter anúncios](https://github.com/filiperibeiro77/bring_to_me/wiki/UC06--Manter-An%C3%BAncios)

**Pré-condições**:
* O viajante está devidamente autenticado no sistema.

**Pós-condições**:
* Uma nova instância de Viagem é criada com suas informações básicas.
* A nova instância é associada ao viajante que a criou

###CO 02 - Editar Informações de Viagem
**Nome da Operação**: EditarViagem()

**Referência Cruzada**: [UC06 - Manter anúncios](https://github.com/filiperibeiro77/bring_to_me/wiki/UC06--Manter-An%C3%BAncios)

**Pré-condições**:
* O viajante está devidamente autenticado no sistema.
* O viajante possui uma viagem cadastrada no sistema

**Pós-condições**:
* A instância de Viagem é editada com as novas informações inseridas.

###CO 03 - Excluir Viagem
**Nome da Operação**: ExcluirViagem()

**Referência Cruzada**: [UC06 - Manter anúncios](https://github.com/filiperibeiro77/bring_to_me/wiki/UC06--Manter-An%C3%BAncios)

**Pré-condições**:
* O viajante está devidamente autenticado no sistema.
* O viajante possui uma viagem cadastrada no sistema

**Pós-condições**:
* A referente instância de viagem é removida junto com suas informações.
* É impossível outros usuários visualizarem informações referentes a viagem
* A instância removida, perde todas as suas associações com o viajante que a criou

###CO 04 - Visualizar Viagem
**Nome da Operação**: VisualizarViagem()

**Referência Cruzada**: [UC07 - Visualizar anúncios](https://github.com/filiperibeiro77/bring_to_me/wiki/UC07--Visualizar-An%C3%BAncios)

**Pré-condições**:
* O viajante, ou comprador está devidamente autenticado no sistema.

**Pós-condições**:
* Não se aplica.