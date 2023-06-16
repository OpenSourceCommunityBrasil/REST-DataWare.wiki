[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst) \> 2.1

# ⚠ Atenção ⚠
 Esses passos são para uma instalação limpa do componente, se você possui uma versão anterior, siga os passos de [Atualização](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Delphi) antes!
# Passos para a Instalação dos componentes do REST DataWare no Delphi (todas as versões):

## 1) Baixar o código fonte:
1. Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. **Copie o link e cole no [TortoiseSVN](https://tortoisesvn.net/downloads.html)**, esses links já vão direcionar para a versão estável do código do componente:

Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/branches/2.1
```
⚠ Se você não usa controle de versão, pode baixar os arquivos abaixo:
* Última versão estável
* [Arquivos Compactados Zip](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/archive/refs/heads/2.1.zip)

## 2) Configurar os paths de instalação:

<details>
  <summary><h3>2.1) Delphi 7</h3></summary>
<ol>
<li> Abra sua IDE, vá no menu Tools > Environment Options > Library.
<br> <img src="https://user-images.githubusercontent.com/26689802/208332264-6ca76b44-0a47-4eff-aa7f-f47cc42a83cf.png" /></li>
</ol></details>
<details>
  <summary><h3>2.2) Demais Delphis</h3></summary>
<ol>
<li> Abra sua IDE, vá no menu Tools > Options.</li>
<li> Na próxima tela, navegue até Language > Delphi > Library </li>
<li> Nesse próximo passo, você precisa repeti-lo para todas as plataformas em que for utilizar os componentes RDW, mas é bem simples. Vamos fazer um exemplo com a plataforma Windows 32-bit:
<br><img src="https://user-images.githubusercontent.com/26689802/161483825-2ab39aed-d928-4ad8-b89e-6fa704d6df97.png" /></li>
<li> Clique no local indicado pela seta e navegue através do ícone da pasta amarela até os seguintes diretórios dentro da pasta onde você baixou os arquivos do REST DataWare e adicione ao projeto pelo botão Add: </li>
</ol></details>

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
1. Feito isso, clique em OK, repita esse passo 2.2 para todas as plataformas que você for utilizar os componentes REST DataWare, depois clique em Save.
1. Reinicie a IDE.

## 3) Instalação dos pacotes: ⚠ SIGA TODOS OS PASSOS OBRIGATÓRIOS!
 Abra o projeto de instalação dos componentes localizado na pasta: `\CORE\Packages\RESTDataWareComponents.groupproj`
<br>![image](https://user-images.githubusercontent.com/26689802/211378652-191bea35-f0a9-46a8-b406-686db2b64330.png)<br>
 Ao abrir o grupo do projeto, instale na ordem abaixo:

### 3.1) Núcleo do componente Obrigatório
 1. Compilar somente: **RESTDWCore.bpl** (1)
 2. Compilar e Instalar: **RESTDWCoreDesign.bpl** (5)

<h2>3.2) Motor de dados Obrigatório (Escolha o que for usar)</h2>

<details>
  <summary><h3>3.2.1) Indy</h3></summary>
  <ol>
    <li>Confira <a href="https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-do-Indy">aqui</a> se você precisa atualizar o Indy e como fazê-lo: </li>
    <li>Adicionar o Libpath do motor Indy para todas as plataformas que for usar: </li>
<pre>
CORE\Source\Sockets\Indy
</pre>
    <li>Compilar somente: <b>RESTDWSocketIndy.bpl</b> (3)</li>
    <li>Vai pedir pra incluir 3 arquivos do Indy, só clicar OK e continuar a instalação. </li>
    <li>Compilar e Instalar: <b>RESTDWSocketIndyDesign.bpl</b> (7)</li>
</ol>
</details>

<details>
  <summary><h3>3.2.2) ICS</h3></summary>
<h2>⚠!! ATENÇÃO !!⚠ ICS funciona somente para as versões do Delphi acima da 2010!</h2>
  <ol>
    <li>Baixar e instalar o pacote seguindo as instruções aqui: <a href="http://wiki.overbyte.eu/wiki/index.php/ICS_Download">Download ICS</a></li>
    <li>Adicionar os libpaths do ICS para todas as plataformas que for usar:</li>
* RDW:
<pre>
CORE\Source\Sockets\Ics
</pre>
* ICS:
<pre>
ICS\Source
ICS\Source\Extras
</pre>
 <li>Compilar somente: <b>RESTDWSocketICS.bpl</b> (4)</li>
 <li>Vai pedir pra adicionar 2 dependências do ICS, só clicar em OK e aguardar terminar de compilar.</li>
 <li>Compilar e Instalar: <b>RESTDWSocketICSDesign.bpl</b> (8)</li>
</ol>
</details>

<h2>3.3) Recursos Opcionais</h2>
<details>
  <summary><h3>3.3.1) CGI</h3></summary>
  <ol>
  <li>Adicionar libPath do CGI para todas as plataformas que for usar:
<pre>
CORE\Source\ShellTools
</pre>
 <li>Compilar Somente: <b>RESTDWShellServices.bpl</b> (2)</li>
 <li>Compilar e Instalar: <b>RESTDWShellServicesDesign.bpl</b> (6)</li>
</ol></details>

<details>
<summary><h3>3.3.2) Driver DBWare</h3></summary>
<h5>Adicionar o LibPath dos DBWares para todas as plataformas que for usar:</h5>
<pre>
CORE\Source\Database_Drivers
</pre>

<h3>Instalar o driver de acordo com o componente que for utilizar:</h3>
<details>
<summary>3.3.2.1) AnyDAC (Delphi < XE2):</summary>
  <ol>
    <li> instalar os componentes AnyDAC seguindo as instruções do fabricante</li>
    <li>Compilar e Instalar: <b>RESTDWAnyDACDriver.bpl</b> ()</li>
  </ol>
</details><details>
<summary>3.3.2.2) ApolloDB:</summary>
  <ol>
    <li>Instalar os componentes ApolloDB seguindo as instruções do fabricante</li>
    <li>Compilar e Instalar: <b>RESTDWApolloDBDriver.bpl</b> ()</li>
  </ol>
</details><details>
<summary>3.3.2.3) FireDAC (Delphi > XE):</summary>
  <ol>
    <li>Adicionar o libpath do PhysLink:</li>
<pre>
CORE\Source\Database_Drivers\FireDACPhysLink
</pre>
    <li>Compilar e Instalar: <b>RESTDWFireDACDriver.bpl</b> (9)</li>
  </ol>
</details><details>
<summary>3.3.2.4) IBDAC:</summary>
  <ol>
	<li>Instalar o pacote IBDAC da Devart antes e definir os libpaths corretamente</li>
    <li>Compilar e Instalar: <b>RESTDWIBDACDriver.bpl</b> ()</li>
  </ol>
</details><details>
<summary>3.3.2.5) Interbase:</summary>
  <ol>
    <li>Compilar e Instalar: <b>RESTDWInterbaseDriver.bpl</b> ()</li>
  </ol>
</details><details>
<summary>3.3.2.6) MyDAC:</summary>
  <ol>
    <li>Instalar o pacote MyDAC da Devart antes e definir os libpaths corretamente</li>
    <li>Compilar e Instalar: <b>RESTDWMyDACDriver.bpl</b> (10)</li>
  </ol>
</details><details>
<summary>3.3.2.7) UniDAC:</summary>
  <ol>
    <li>Instalar o pacote UniDAC da Devart antes e definir os libpaths corretamente</li>  
    <li>Compilar e Instalar: <b>RESTDWUniDACDriver.bpl</b> (11)</li>
  </ol>
</details><details>
<summary>3.3.2.8) Zeos:</summary>
  <ol>
    <li>Adicionar o libpath do PhysLink:</li>
<pre>
CORE\Source\Database_Drivers\ZeosPhysLink
</pre>
    <li>Compilar e Instalar: <b>RESTDWZEOSDriver.bpl</b> (12)</li>
  </ol>
</details>
</details>

<details>
<summary><h3>3.3.3) Wizards</h3></summary>
<ol>
  <li>Adicionar LibPath dos Wizards para todas as plataformas que for usar:</li>
<pre>
CORE\Source\Wizards
CORE\Source\Wizards\templates
</pre>
  <li>Compilar e Instalar: <b>RESTDWWizards.bpl</b> (13)</li>
</ol></details>
<h2>4) Confirmação</h2>
<ol><li>Após instalar o mínimo necessário pra usar, vai ficar uma imagem parecida com isso aqui:</li>
<img src="https://user-images.githubusercontent.com/26689802/198422220-092c4eff-05dd-40e0-a387-c06786b0b445.png"/>
<li>Agora basta fechar tudo, não precisa salvar, reinicie a IDE e você está pronto para utilizar o RDW nas suas aplicações!</li>
<li>Se achou algum erro, provavelmente já foi resolvido e você encontra a solução <a href="https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos">aqui</a></li>
<li>Agora que já instalou basta seguir alguns exemplos <a href="https://github.com/OpenSourceCommunityBrasil/RDWDemos">aqui</a>.</li>