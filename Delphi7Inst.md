[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst) \> Delphi 7

# ⚠ Atenção ⚠
 Esses passos são para uma instalação limpa do componente, se você possui uma versão anterior, siga os passos de [Atualização](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Delphi) antes!

# Passos para a Instalação dos componentes do REST DataWare no Delphi 7:

## 1) Baixe o código-fonte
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

## 4) Definir os libpaths de instalação
1. Pastas do RDW para conseguir instalar o componente:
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
## 5) Instalação dos pacotes:
### 5.1) Núcleo do componente Obrigatório
 1. Abra os pacotes localizados na pasta `CORE\Packages\Delphi`
 2. Compilar somente: **RESTDWCore.dpk**
 3. Compilar e Instalar: **RESTDWCoreDesign.dpk**

### 5.2) Motor de dados Obrigatório (Escolha o que for usar)
### Indy
 1. Adicionar o Libpath do motor Indy para todas as plataformas que for usar:
```
CORE\Source\Sockets\Indy
```
 2. Abra os pacotes localizados na pasta `CORE\Packages\Delphi\Connectors\Indy`
 3. Compilar somente: **RESTDWSocketIndy.dpk**
 4. Vai pedir pra adicionar 3 pacotes do Indy, basta clicar OK que irá continuar.
 5. Compilar e Instalar: **RESTDWSocketIndyDesign.dpk**

### (2.1) ICS
 1. Baixar e instalar o pacote seguindo as instruções aqui: http://wiki.overbyte.eu/wiki/index.php/ICS_Download
 2. Adicionar os libpaths abaixo para todas as plataformas que for usar:
* RDW:
```
CORE\Source\Sockets\Ics
```

* ICS:
```
ICS\Source
ICS\Source\Extras
```
 3. Abra os pacotes localizados na pasta `CORE\Packages\Delphi\Connectors\Ics`
 4. Compilar somente: **RESTDWSocketICS.dpk**
 5. Compilar e Instalar: **RESTDWSocketICSDesign.dpk**

### 5.3) (Opcional) CGI
 1. Adicionar libPath do CGI para todas as plataformas que for usar:
```
CORE\Source\ShellTools
```
 2. Abra os pacotes localizados na pasta `CORE\Packages\Delphi\ShellTools`
 3. Compilar Somente: **RESTDWShellServices.dpk**
 4. Compilar e Instalar: **RESTDWShellServicesDesign.dpk**

### 5.4) (Opcional) Driver DBWare. Somente o que for utilizar 
 1. Adicionar o LibPath dos DBWares para todas as plataformas que for usar:
```
CORE\Source\Database_Drivers
```
 2. Abra os pacotes localizados na pasta `CORE\Packages\Delphi\Drivers`
 3. Instalar o driver de acordo com o componente que for utilizar para DBWare:
  * Zeos: Compilar e Instalar: **RESTDWDriverZEOS.dpk**
  * UniDAC: Compilar e Instalar: **RESTDWDriverUNIDAC.dpk**

### 5.5) (Opcional) Wizards
 1. Adicionar LibPath dos Wizards para todas as plataformas que for usar:
```
CORE\Source\Wizards
CORE\Source\Wizards\templates
```
 2. Abra os pacotes localizados na pasta `CORE\Packages\Delphi\Wizards`
 3. Compilar e Instalar: **RESTDWWizards.dpk**

## 6) Erros de instalação
10. Se achou algum erro, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/mobius1qwe/REST-DataWare/wiki/Problemas-Resolvidos).
