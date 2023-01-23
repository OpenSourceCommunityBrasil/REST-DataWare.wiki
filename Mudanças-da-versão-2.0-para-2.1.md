[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Home) \> [Principais mudanças entre as versões](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Principais-mudan%C3%A7as-entre-as-vers%C3%B5es) \> 2.0 para 2.1

### Instalação
Os passos de instalação foram atualizados e você encontra [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Atualiza%C3%A7%C3%A3o)

### Novos recursos:
- Novo Service Pooler: `RESTDWIcsServicePooler`.
- Refatoração dos drivers com nova nomenclatura.
- Novos Drivers:
<table>
<thead>
  <tr>
    <th>Driver</th>
    <th>Delphi 7</th>
    <th>Delphi</th>
    <th>Lazarus Windows</th>
    <th>Lazarus Linux</th>
  </tr>
</thead>
  <tr>
    <td>RESTDWAnyDACDriver</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">N/A</td>
    <td align="center">N/A</td>
  </tr>
  <tr>
    <td>RESTDWApolloDBDriver</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">N/A</td>
    <td align="center">N/A</td>
  </tr>
  <tr>
    <td>RESTDWFireDACDriver</td>
    <td align="center">N/A</td>
    <td align="center">🟢</td>
    <td align="center">N/A</td>
    <td align="center">N/A</td>
  </tr>
  <tr>
    <td>RESTDWInterbaseDriver</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">N/A</td>
    <td align="center">N/A</td>
  </tr>
  <tr>
    <td>RESTDWLazarusDriver</td>
    <td align="center">N/A</td>
    <td align="center">N/A</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
  </tr>
  <tr>
    <td>RESTDWMyDACDriver</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">N/A</td>
    <td align="center">N/A</td>
  </tr>
  <tr>
    <td>RESTDWUniDACCDriver</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
  </tr>
  <tr>
    <td>RESTDWZeosDriver</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
    <td align="center">🟢</td>
  </tr>
</table>

- Novos ícones para todos os pacotes Delphi e Lazarus.
- Novo Memtable.
- Novas units dedicadas pra binário e JSON.
- Novo PhysLink para FireDAC, conectando as queries FireDAC diretamente ao servidor RDW.

### Impactos em sistemas existentes:
- **GETMIMEType**: A função é agora uma class function da classe `TRESTDWMIMETypes` presente na unit `uRESTDWMIMETypes`.
- **TRESTDWDriverFD**: todos os drivers foram renomeados e modificados, precisa remover o controle antigo e adicionar o novo no padrão RESTDW + componente DAC + Driver, por exemplo: `RESTDWFireDACDriver`, `RESTDWZeosDriver`.
- **PoolerList**: Dependende do motor de dados agora, seria `RESTDWIdPoolerList` ou `RESTDWIcsPoolerList`.
- Lazarus precisa modificar as dependências no pacote para o novo padrão, o Lazarus é case-sensitive e todos os pacotes foram renomeados e padronizados. Com isso vai dar erro de dependência, só remover a dependência anterior e adicionar o pacote com o nome certo.
  - restdatawarecomponents -> RESTDataWareComponents
  - RestDatawareIndySockets -> RESTDWIndySockets
  - RESTDWDriverZEOS -> RESTDWZeosDriver
  - RESTDWLazDriver -> RESTDWLazarusDriver
  - restdatawareshellservices -> RESTDWShellServices
  - restdatawaredriverunidac -> RESTDWUnidacDriver
- Units renomeadas:
  - uRESTDWLazDriver -> uRESTDWLazarusDriver
- ClientSQL: Várias propriedades do novo ClientSQL foram removidas ou renomeadas, se você utilizava comandos diretamente no componente, recomendável copiar as informações antes de abrir o projeto na nova versão, ou abrir o .dfm pelo notepad++ e guardar as informações do ClientSQL anteriores para analisar na nova versão onde inserir.

### Outras modificações
- Limpeza interna dos fontes pra reduzir total de linhas.
- Padronização de mensagens.
- Otimizações de código para novos recursos.
- Nomes padronizados em todas as units do pacote, tanto Lazarus quanto Delphi