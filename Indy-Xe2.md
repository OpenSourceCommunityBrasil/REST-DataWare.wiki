[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Indy](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-do-Indy) \> Indy XE2

# Passos para Instalação do Indy no Delphi XE2

## 1) Baixe o código-fonte
1.1. Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. Copie o link e cole no TortoiseSVN, esses links já vão direcionar para a versão estável do código do componente:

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

1.2. Descompacte o arquivo **indy10.rar** localizado em **\CORE\Extras** dentro de onde você baixou seu RDW.

## 2) Remover o Indy:
2.1 Abra o Delphi XE2 e no menu **Component > Install Packages...** procure pelos pacotes do Indy abaixo e remova-os:
<br> ![image](https://user-images.githubusercontent.com/26689802/168657150-b89fe541-09be-41fd-b6ee-55cd110214d9.png)

2.2. Feche o Delphi e agora remova os arquivos físicos do Indy na pasta de instalação de sua IDE:
```
Studio\9.0\Bin\IndyCore160.bpl
Studio\9.0\Bin\IndyProtocols160.bpl
Studio\9.0\Bin\IndySystem160.bpl
Studio\9.0\Bin64\IndyCore160.bpl
Studio\9.0\Bin64\IndyProtocols160.bpl
Studio\9.0\Bin64\IndySystem160.bpl
Studio\9.0\source\Indy
Studio\9.0\source\Indy10
Studio\9.0\source\Indyimpl
```
2.3. Ainda dentro da pasta de instalação do Delphi, remova todos os arquivos **indy*** e **id*** das pastas
```
Lib\Win32\debug
Lib\Win32\release
Lib\Win64\debug
Lib\Win64\release
```

## 3) Definir Library Path:
3.1. Agora vamos configurar a library com os paths necessários para os próximos passos:
<br> ![image](https://user-images.githubusercontent.com/26689802/168660000-72df32f2-1787-4ddf-9b9a-c019aa09f873.png)

3.2. Adicione os seguintes caminhos:
```
Pastas do Indy que você descompactou em indy10\trunk:
\Lib\System
\Lib\Core
\Lib\Protocols
```

## 4) Instalar o Indy
4.1. Agora podemos instalar o Indy, se ao abrir a IDE do Delphi der um erro referente à tentativa de carregar as .BPLs do Indy, basta ignorar o erro que irá abrir a IDE normalmente. Abra o pacote **Indy160.groupproj** dentro de **trunk/lib** da sua pasta do indy

<br>4.2. Abra o Delphi XE2 e agora vamos instalar o Indy10. Todos os arquivos estão no pacote localizado em `CORE\Extras\indy10\trunk\Lib\Indy160.groupproj`, que você descompactou. **É de extrema importância Seguir a ordem dos passos**.

<br>4.3. Após abrir instale na ordem:

4.3.1 Compilar somente: **IndySystem160.bpl**
<br>4.3.2 Compilar somente: **IndyCore160.bpl**
<br>4.3.3 Compilar somente: **IndyProtocols160.bpl**
<br>4.3.4 Compilar e Instalar: **dclIndyCore160.bpl**
<br>4.3.5 Compilar e Instalar: **dclIndyProtocols160.bpl**

## 5) Agora só [continuar](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst) o processo de instalação