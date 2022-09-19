[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Problemas Resolvidos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos) \> Type mismatch for field
## Problema
> Erro: Type mismatch for field XXXX, expecting BCD actual FMTBcdField

## Solução
Erro comum em sistemas RAD com componentes, datasource e fields adicionados ao dataset com o uso do Binary Request.<br>
Ao ativar o binary request, é necessário apagar os fields e adicionar novamente pois o formato do binary é diferente do formato sem ele. Toda vez que modificar essa propriedade precisa readicionar os fields ao componente senão dispara esse erro ou outro erro de "Type mismatch for field"