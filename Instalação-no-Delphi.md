# Passos para a Instalação dos componentes do REST DataWare no Delphi (todas as versões):

1. Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. Copie o link e cole no tortoise, esses links já vão direcionar para a versão estável do código do componente:

Link Sourceforge:
```
https://svn.code.sf.net/p/rest-dataware-componentes/dataware/branch/unstable
```
Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/branches/refactor
```
2. Abra sua IDE, vá no menu Tools > Options.
3. Na próxima tela, navegue até Language > Delphi > Library
4. Nesse próximo passo, você precisa repeti-lo para todas as plataformas em que for utilizar os componentes RDW, mas é bem simples. Vamos fazer um exemplo com a plataforma Windows 32-bit:
<br>![Imagem1](https://user-images.githubusercontent.com/26689802/161483825-2ab39aed-d928-4ad8-b89e-6fa704d6df97.png)

5. Clique no local indicado pela seta e navegue através do ícone da pasta amarela até os seguintes diretórios dentro da pasta onde você baixou os arquivos do REST DataWare e adicione ao projeto pelo botão Add:
```
* libPaths obrigatórios para a instalação:
CORE\Source\Includes

* libPaths obrigatórios para conseguir usar os componentes:
CORE\Source
CORE\Source\Basic
CORE\Source\Basic\Crypto
CORE\Source\Basic\Dialogs
CORE\Source\Basic\Mechanics
CORE\Source\Consts
CORE\Source\libs
CORE\Source\libs\JSON
CORE\Source\Plugins\DMDados
CORE\Source\Plugins\Memdataset

* libPath próprio do motor do pooler:
CORE\Source\Sockets\Indy

* libPath próprio do motor de DBWare (RESTDWDataBase): ESCOLHA SOMENTE O QUE ESTIVER INSTALADO
CORE\Source\Database_Drivers\FireDAC
CORE\Source\Database_Drivers\Zeos

* libPath de CGI
CORE\Source\ShellTools\Delphi
```
6. Feito isso, clique em OK, repita esse passo 5 para todas as plataformas que você for utilizar os componentes REST DataWare, depois clique em Save.
7. Reinicie a IDE.
8. Abra o projeto de instalação dos componentes localizado na pasta: `\CORE\Packages\RESTDataWareComponents.groupproj`
9. Ao abrir o grupo do projeto, instale na ordem:
   1. **RESTDWCore.bpl**
   2. **RESTDWSocketIndy.bpl**
   - (Opcional, somente se utilizar DBWare FireDAC) **RESTDWDriverFD.bpl**
   - (Opcional, somente se utilizar ZeosLib) **RESTDWDriverZEOS.bpl**
   - (Opcional, somente se for usar CGI) **RESTDWShellServices.bpl**
   - (Opcional, somente se quiser os guias rápidos) **RESTDWWizards.bpl**

10. Após instalar, as seguintes mensagens irão aparecer na tela, confirmando que tá tudo certo:
<br>![Imagem2](https://user-images.githubusercontent.com/26689802/161484105-ac19d971-595f-4607-8da9-7cedfeb4dd16.png)
![Imagem3](https://user-images.githubusercontent.com/26689802/161484112-4dddcb75-b815-4a5c-9204-f83a6b101adb.png)

11. Agora basta fechar tudo, não precisa salvar, reinicie a IDE e você está pronto para utilizar o RDW nas suas aplicações!
12. Se achou algum erro, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/mobius1qwe/REST-DataWare/wiki/Problemas-Resolvidos).
