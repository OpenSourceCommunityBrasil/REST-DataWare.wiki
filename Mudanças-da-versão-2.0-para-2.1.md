[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Home) > Mudanças da versão 2.0 para 2.1

### Instalação
Os passos de instalação foram atualizados e você encontra [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Atualiza%C3%A7%C3%A3o)

### Novos recursos:
- Novo Service Pooler: `RESTDWIcsServicePooler`.
- Novos Drivers: `RESTDWFireDACDriver`, `RESTDWZeosDriver`, `RESTDWUniDACDriver`, `RESTDWAnyDACDriver`, `RESTDWInterbaseDriver`, `RESTDWApolloDBDriver`, `RESTDWMyDACDriver`, `RESTDWLazarusDriver.
- Novos ícones para todos os itens.
- Novo Memtable.
- Novas units dedicadas pra binário e JSON.
- Novo PhysLink para FireDAC, conectando as queries FireDAC diretamente ao servidor RDW.

### Impactos em sistemas existentes:
- **GETMIMEType**: A função é agora uma class function da classe `TRESTDWMIMETypes` presente na unit `uRESTDWMIMETypes`.
- **TRESTDWDriverFD**: todos os drivers foram renomeados e modificados, precisa remover o controle antigo e adicionar o novo no padrão RESTDW + componente DAC + Driver, por exemplo: `RESTDWFireDACDriver`, `RESTDWZeosDriver`.
- **PoolerList**: Dependende do motor de dados agora, seria `RESTDWIdPoolerList` ou `RESTDWIcsPoolerList`.

### Outras modificações
- Limpeza interna dos fontes pra reduzir total de linhas.
- Padronização de mensagens.
- Otimizações de código para novos recursos.