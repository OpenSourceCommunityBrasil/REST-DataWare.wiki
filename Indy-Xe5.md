[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Indy](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-do-Indy) \> Indy XE5

# Passos para Instalação do Indy no Delphi XE5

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

## 2) Remover a versão anterior do Indy
Abra o Delphi XE5 e na opção Component > Install Packages procure pelo Indy como mostra na imagem e, em seguida, clique em Remove em cada um deles: 
<br>![image](https://user-images.githubusercontent.com/26689802/201775401-9625946d-2f7c-45c0-a8de-1121e9a3f833.png)

## 3) Instalar a nova versão do Indy:
<br>3.1. Abra o Delphi XE5 e agora vamos instalar o Indy10. Todos os arquivos estão no pacote localizado em `CORE\Extras\indy10\trunk\Lib\Indy190.groupproj`, que você descompactou. **É de extrema importância Seguir a ordem dos passos**.

<br>3.3. ⚠ Mude o Target Platforms para Win32 se caso pra você aparecer IndyXXXX190.so!
<br>3.4. Após abrir instale na ordem:

<br>3.4.1 Compilar somente: **IndySystem190.bpl**
<br>3.4.2 Compilar somente: **IndyCore190.bpl**
<br>3.4.3 Compilar somente: **IndyProtocols190.bpl**
<br>3.4.4 Compilar e Instalar: **dclIndyCore190.bpl**
<br>3.4.5 Compilar e Instalar: **dclIndyProtocols.bpl**

## 4) Definindo LibraryPath do Indy
Agora precisamos adicionar ao **LibraryPath** (Tools > Environment Options > Library) o caminho das pastas que serão usadas no processo:
```
CORE\Extras\indy10\trunk\Lib\System
CORE\Extras\indy10\trunk\Lib\Core
CORE\Extras\indy10\trunk\Lib\Protocols
```

## 5) Agora só [continuar](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst) o processo de instalação