[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Problemas Resolvidos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos) \> Invalid Server Context
## Problema
> Invalid Server Context

## Solução
Se você estiver migrando uma aplicação que utilizava uma versão antiga do RDW para uma versão atual, é porque no seu RESTServicePooler existe algum valor escrito no campo ServerContext, basta limpar essa propriedade que o erro some.