[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Problemas Resolvidos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos) \> Gerar .dcr
## Problema
> [Error] File not found: 'xxxxxx.dcr'

## Solução
DCR é um arquivo de recurso usado para os ícones do Delphi7, em algum momento se ele se perder basta gerar novamente utilizando um comando no CMD, para isso localize a instalação do seu Delphi7, na pasta Bin você encontrará um executável chamado `brcc32.exe`, copie todo o caminho desse executável e então, na pasta do RDW onde se encontra o .dpk abra um terminal (shift + clique direito na parte branca da pasta > abrir cmd aqui) e nele digite o comando:
```
CAMINHO_DO_DELPHI7\Bin\brcc32.exe ARQUIVO_DE_RECURSO.rc -fo ARQUIVO_FALTANTE.dcr
```
Abaixo um exemplo genérico de uma instalação do 'driverRDW':
```
C:\Program Files(x86)\Borland\Delphi 7\Bin\brcc32.exe RESTDWDriverRDWResource.rc -fo RESTDWDriverRDW.dcr
```