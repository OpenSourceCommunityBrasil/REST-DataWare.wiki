[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Lazarus](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Lazarus) \> 2.1

# ⚠Atenção!!⚠ Esses passos são para uma instalação limpa do componente!
 caso já possua uma versão instalada precisa seguir [esses passos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/LazarusUpd) para atualização antes de continuar aqui.

# 1) Passos para a Instalação dos componentes do REST DataWare no Lazarus:
<details>
<summary> Windows</summary>
Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. <b>Copie o link e cole no <a href="https://tortoisesvn.net/downloads.html">TortoiseSVN</a></b>, esses links já vão direcionar para a versão estável do código do componente:
</details><details>
<summary> Linux</summary>
Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. <b>Copie o link e cole no <a href="http://wiki.rabbitvcs.org/wiki/download">RabbitCVS</a></b>, esses links já vão direcionar para a versão estável do código do componente:
</details>

Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/branches/2.1
```
Link Sourceforge:
```
indisponível no momento
```
⚠ Se você não usa controle de versão, pode baixar os arquivos através dos links abaixo:
* [Última versão estável](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/releases/latest)
* [Repositório](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/archive/refs/heads/master.zip)

## 1) Instalar o pacote Principal:
Instale o pacote principal localizado em **CORE\Packages\Lazarus\RESTDataWareComponents.lpk**
- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

## 2) Instalar o motor de dados:
1. Instale o Indy através do **Online Package Manager** (OPM).
1. Instale o conector indy localizado em **CORE\Packages\Lazarus\Connectors\Indy\RESTDWIndySockets.lpk**
   - Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

## 3) (Opcional) Instalar o pacote CGI:
Instale o pacote localizado na pasta **CORE\Packages\Lazarus\ShellTools\RESTDWShellServices.lpk**

## 4) (Opcional) Instalar os Drivers DBWare (escolha o que for usar):
### 4.1) Lazarus/SQLDB:
Instale o driver localizado em **CORE\Packages\Lazarus\Drivers\lazdriver\RESTDWLazarusDriver.lpk**
- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

### 4.2) UniDAC:
 1. Instale o pacote UniDAC
 1. Instale o driver localizado em **CORE\Packages\Lazarus\Drivers\unidac\RESTDWUnidacDriver.lpk**
    - Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

### 4.3) Zeos:
1. Instale o ZeosDB através do OPM (Online Package Manager).
2. Feito isso, abra o projeto do conector Zeos dentro de: **CORE\Packages\Lazarus\Drivers\zeos\RESTDWZeosDriver.lpk**
   - Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

Após esses passos o RDW estará pronto pra ser utilizado no Lazarus. Caso encontre algum erro ou algum outro problema, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos).
