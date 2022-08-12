# Passos para a Instalação dos componentes do REST DataWare no Lazarus para Windows:

1. Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. Copie o link e cole no tortoise, esses links já vão direcionar para a versão estável do código do componente:

Link Sourceforge:
```
https://svn.code.sf.net/p/rest-dataware-componentes/dataware/branch/unstable
```
Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/branches/refactor
```
1. Instale o Indy através do Online Package Manager do Lazarus:
<br>![NewItem](https://user-images.githubusercontent.com/26689802/161481635-ab38e4d0-a1c2-4fa0-a97d-03d7ced36f2e.png)
1. Seguindo o passo anterior, instale o ZeosDB através do OPM (Online Package Manager).
1. Feito isso, abra o projeto do conector Zeos dentro de: **CORE\Source\Connectors\ZEOS\Package\Lazarus\restdwdriverzeos.lpk**
1. Clique em compile, aguarde o término da compilação e depois em use > install
1. Feito isso, abra o projeto do conector RDW para Lazarus dentro de: **CORE\Source\Connectors\Lazarus\restdwlazdriver.lpk**
1. Clique em compile, aguarde o término da compilação e depois em use > install
1. Feito isso, abra o projeto do RDW dentro de: **CORE\Packages\Lazarus\resteasyobjectscore.lpk**
<br>![NewItem1](https://user-images.githubusercontent.com/26689802/161481724-c250e352-0abe-4eef-ab7d-fc479941d25f.png)
1. Clique em compile, aguarde o término da compilação e depois em use > install
1. Ele irá mostrar uma mensagem dizendo que precisa recompilar a IDE, marque sim e o RDW estará instalado no Lazarus.
