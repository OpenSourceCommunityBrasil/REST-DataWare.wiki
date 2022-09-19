[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Problemas Resolvidos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos) \> Ponto de entrada não encontrado
# Problema:
```Delphi
---------------------------
bds.exe - Ponto de entrada não encontrado
---------------------------
Não foi possível localizar o ponto de entrada do procedimento 
@$xp$37Urestdwcomponentbase@TRESTDWComponent na biblioteca 
de vínculo dinâmico C:\Users\Public\Documents\Embarcadero\Studio\XX\Bpl\RESTDWCoreDesign.bpl. 
---------------------------
OK   
---------------------------
```

# Solução:
Problema típico de várias versões do Delphi instaladas no computador, cada versão instalada define no path do `environment variables` a pasta da bpl da versão própria, nisso podem ocorrer conflitos ao instalar algum componente. Para resolver é só seguir os passos:

1) Entre na IDE de cada Delphi instalado em sua máquina
2) Vá no menu Tools > Options > Environment Variables
3) Procure na lista "System Variables" a opção "Path" e clique em "Add Override" ou "Add System Override"
<br>![image](https://user-images.githubusercontent.com/26689802/183734877-486a6db7-2824-4d6c-8cc3-18ac7057a0ac.png)
4) Copie o texto dessa caixa suspensa e remova os paths de versões do Delphi, diferentes da atual que você utiliza. Não se preocupe pois isso não vai afetar as variáveis de ambiente do próprio windows, só vai reajustar para a sua versão atual do Delphi.
5) Feito isso só clicar em Save e tá resolvido.