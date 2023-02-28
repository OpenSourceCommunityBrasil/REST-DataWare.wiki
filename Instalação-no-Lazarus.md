[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Lazarus](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Lazarus) \> 2.0

# ⚠Atenção!!⚠ Esses passos são para uma instalação limpa do componente!
 caso já possua uma versão instalada precisa seguir [esses passos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/LazarusUpd) para atualização antes de continuar aqui.

# 1) Passos para a Instalação dos componentes do REST DataWare no Lazarus:
Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. **Copie o link e cole no [TortoiseSVN](https://tortoisesvn.net/downloads.html)**, esses links já vão direcionar para a versão estável do código do componente:

Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/trunk
```
Link Sourceforge:
```
https://svn.code.sf.net/p/rest-dataware-componentes/dataware/trunk
```
⚠ Se você não usa controle de versão, pode baixar os arquivos através dos links abaixo:
* [Última versão estável](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/releases/latest)
* [Repositório](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/archive/refs/heads/master.zip)

## 1) Instalar o pacote Principal:
Instale o pacote principal localizado em **CORE\Packages\Lazarus\restdatawarecomponents.lpk**
- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

## 2) Instalar o motor de dados:
1. Instale o Indy através do **Online Package Manager** (OPM).
1. Instale o conector indy localizado em **CORE\Packages\Lazarus\Connectors\Indy\RestDatawareIndySockets.lpk**
   - Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

## 3) (Opcional) Instalar o pacote CGI:
Instale o pacote localizado na pasta **CORE\Packages\Lazarus\ShellTools\restdatawareshellservices.lpk**

## 4) (Opcional) Instalar o Driver DBWare:
### 4.1) Zeos:
1. Instale o ZeosDB através do OPM (Online Package Manager).
2. Feito isso, abra o projeto do conector Zeos dentro de: **CORE\Packages\Lazarus\Drivers\zeos\restdwdriverzeos.lpk**
   - Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

### 4.2) SQLDB:
Instale o driver localizado em **CORE\Packages\Lazarus\Drivers\lazdriver\restdwlazdriver.lpk**
- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

### 4.3) UniDAC:
 1. Instale o pacote UniDAC
 1. Instale o driver localizado em **CORE\Packages\Lazarus\Drivers\unidac\restdwdriverunidac.lpk**
    - Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

Após esses passos o RDW estará pronto pra ser utilizado no Lazarus. Caso encontre algum erro ou algum outro problema, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos).

Agora que já instalou basta seguir alguns exemplos [aqui](https://github.com/OpenSourceCommunityBrasil/RDWDemos).