[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst) \> Outras Versões
# Passos para a Instalação dos componentes do REST DataWare no Delphi (todas as versões):

## 1) Baixar o código fonte:
1. Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. Copie o link e cole no TortoiseSVN, esses links já vão direcionar para a versão estável do código do componente:

Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/trunk
```
Link Sourceforge:
```
https://svn.code.sf.net/p/rest-dataware-componentes/dataware/trunk
```
⚠ Se você não usa controle de versão, pode baixar os arquivos abaixo:
* [Última versão estável](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/releases/latest)
* [Repositório](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/archive/refs/heads/master.zip)

## 2) Configurar os paths de instalação:
2. Abra sua IDE, vá no menu Tools > Options.
3. Na próxima tela, navegue até Language > Delphi > Library
4. Nesse próximo passo, você precisa repeti-lo para todas as plataformas em que for utilizar os componentes RDW, mas é bem simples. Vamos fazer um exemplo com a plataforma Windows 32-bit:
<br>![Imagem1](https://user-images.githubusercontent.com/26689802/161483825-2ab39aed-d928-4ad8-b89e-6fa704d6df97.png)

5. Clique no local indicado pela seta e navegue através do ícone da pasta amarela até os seguintes diretórios dentro da pasta onde você baixou os arquivos do REST DataWare e adicione ao projeto pelo botão Add:

* libPaths obrigatórios para a instalação:
```
CORE\Source\Includes
```
* libPaths obrigatórios para conseguir usar os componentes:
```
CORE\Source
CORE\Source\Basic
CORE\Source\Basic\Crypto
CORE\Source\Basic\Dialogs
CORE\Source\Basic\Mechanics
CORE\Source\Consts
CORE\Source\utils
CORE\Source\utils\JSON
CORE\Source\Plugins\DMDados
CORE\Source\Plugins\JSONViewer
CORE\Source\Plugins\Memdataset
CORE\Source\Plugins\SQLEditor
```
6. Feito isso, clique em OK, repita esse passo 5 para todas as plataformas que você for utilizar os componentes REST DataWare, depois clique em Save.
7. Reinicie a IDE.

## 3) Instalação dos pacotes:
8. Abra o projeto de instalação dos componentes localizado na pasta: `\CORE\Packages\RESTDataWareComponents.groupproj`
9. Ao abrir o grupo do projeto, instale na ordem:
### 3.1) Núcleo do componente Obrigatório
   1. Compilar somente: **RESTDWCore.bpl**
   2. Compilar e Instalar: **RESTDWCoreDesign.bpl**

### 3.2) Motor de dados Obrigatório (Escolha o que for usar)
### Indy
 1. Adicionar o Libpath do motor Indy para todas as plataformas que for usar:
```
CORE\Source\Sockets\Indy
```
 1. Compilar somente: **RESTDWSocketIndy.bpl**
 1. Vai pedir pra incluir 3 arquivos do Indy, só clicar OK e continuar a instalação.
 1. Compilar e Instalar: **RESTDWSocketIndyDesign.bpl**

### (2.1) ICS
 1. Baixar e instalar o pacote seguindo as instruções aqui: http://wiki.overbyte.eu/wiki/index.php/ICS_Download
 2. Adicionar os libpaths do ICS para todas as plataformas que for usar:

* RDW:
```
CORE\Source\Sockets\Ics
```

* ICS:
```
ICS\Source
ICS\Source\Extras
```
 3. Compilar somente: **RESTDWSocketICS.bpl**
 4. Vai pedir pra adicionar 2 dependências do ICS, só clicar em OK e aguardar terminar de compilar.
 4. Compilar e Instalar: **RESTDWSocketICSDesign.bpl**

### 3.3) (Opcional) CGI
 1. Adicionar libPath do CGI para todas as plataformas que for usar:
```
CORE\Source\ShellTools
```
 2. Compilar Somente: **RESTDWShellServices.bpl**
 3. Compilar e Instalar: **RESTDWShellServicesDesign.bpl**

### 3.4) (Opcional) Driver DBWare. Somente o que for utilizar 
 1. Adicionar o LibPath dos DBWares para todas as plataformas que for usar:
```
CORE\Source\Database_Drivers
```
 2. Instalar o driver de acordo com o componente que for utilizar para DBWare:
  * FireDAC: Compilar e Instalar: **RESTDWDriverFireDAC.bpl**
  * Zeos: Compilar e Instalar: **RESTDWDriverZEOS.bpl**
  * UniDAC: Compilar e Instalar: **RESTDWDriverUNIDAC.bpl**

### 3.5) (Opcional) Wizards
 1. Adicionar LibPath dos Wizards para todas as plataformas que for usar:
```
CORE\Source\Wizards
CORE\Source\Wizards\templates
```
 2. Compilar e Instalar: **RESTDWWizards.bpl**

## 4) Confirmação
10. Após instalar, as seguintes mensagens irão aparecer na tela, confirmando que tá tudo certo:
<br>![Imagem2](https://user-images.githubusercontent.com/26689802/161484105-ac19d971-595f-4607-8da9-7cedfeb4dd16.png)
![Imagem3](https://user-images.githubusercontent.com/26689802/161484112-4dddcb75-b815-4a5c-9204-f83a6b101adb.png)

11. Agora basta fechar tudo, não precisa salvar, reinicie a IDE e você está pronto para utilizar o RDW nas suas aplicações!
12. Se achou algum erro, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos).