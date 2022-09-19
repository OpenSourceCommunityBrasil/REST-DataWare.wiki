[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Problemas Resolvidos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos) \> Unsuported Media Type
## Problema
> Unsuported Media Type

## Solução
Erro normalmente causado por valor inválido no Content-Type da requisição.
- Se for ao consumir uma API externa, garanta que no seu `.DefaultCustomHeader.Add` no DWClientREST você forneça corretamente o Content-Type da requisição.
- Se for ao consumir seu próprio servidor, se tiver usando o DWClientREST, defina no `.DefaultCustomHeader.Add` o Content-Type se tiver criando em runtime ou então na propriedade Content-Type se tiver em design.