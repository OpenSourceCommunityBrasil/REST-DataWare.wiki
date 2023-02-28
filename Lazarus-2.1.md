[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Lazarus](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Lazarus) \> 2.1

# ⚠Atenção!!⚠ Esses passos são para uma instalação limpa do componente!
 caso já possua uma versão instalada precisa seguir [esses passos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/LazarusUpd) para atualização antes de continuar aqui.

# 1) Passos para a Instalação dos componentes do REST DataWare no Lazarus:
<details>
<summary> Windows</summary>
Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. <b>Copie o link e cole no <a href="https://tortoisesvn.net/downloads.html">TortoiseSVN</a></b>, esses links já vão direcionar para a versão 2.1 do código do componente:
</details><details>
<summary> Linux</summary>
Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. <b>Copie o link e cole no <a href="http://wiki.rabbitvcs.org/wiki/download">RabbitCVS</a></b>, esses links já vão direcionar para a versão 2.1 do código do componente:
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
* Última versão estável
* [Arquivos compactados Zip](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/archive/refs/heads/2.1.zip)

## 1) Instalar o pacote Principal:
Instale o pacote principal localizado em **CORE\Packages\Lazarus\RESTDataWareComponents.lpk**
- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

<h2>2) Instalar o motor de dados:</h2>
<details>
<summary>2.1) Indy</summary>
<ol><li>Instale o Indy através do <b>Online Package Manager</b> (OPM).</li>
<li>Instale o conector indy localizado em <b>CORE\Packages\Lazarus\Connectors\Indy\RESTDWIndySockets.lpk</b>
<br>- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.</li>
</details>

## 3) Recursos Opcionais:

<details>
<summary><h3>3.1) CGI:<h3></summary>
Instale o pacote localizado na pasta <b>CORE\Packages\Lazarus\ShellTools\RESTDWShellServices.lpk</b>
</details><details>
<summary><h3>3.2) Drivers DBWare (escolha o que for usar):</h3></summary>
 <details>
 <summary><h4>3.2.1) Lazarus/SQLDB:<h4></summary>
 <ol><li>Instale o driver localizado em <b>CORE\Packages\Lazarus\Drivers\lazdriver\RESTDWLazarusDriver.lpk</b>
 <br>- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.</li></ol>
 </details>
 <details>
 <summary><h4>3.2.2) UniDAC:</h4></summary>
 <ol><li>Instale o pacote UniDAC</li>
 <li>Instale o driver localizado em <b>CORE\Packages\Lazarus\Drivers\unidac\RESTDWUnidacDriver.lpk</b>
 <br>- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.</li></ol>
 </details> 
 <details>
 <summary><h4>3.2.3) Zeos:</h4></summary>
 <ol><li>Instale o ZeosDB através do OPM (Online Package Manager).</li>
 <li>Feito isso, abra o projeto do conector Zeos dentro de: <b>CORE\Packages\Lazarus\Drivers\zeos\RESTDWZeosDriver.lpk</b>
 <br>- Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.</li></ol>
 </details>
</details>

Após esses passos o RDW estará pronto pra ser utilizado no Lazarus. Caso encontre algum erro ou algum outro problema, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos).

Agora que já instalou basta seguir alguns exemplos [aqui](https://github.com/OpenSourceCommunityBrasil/RDWDemos).