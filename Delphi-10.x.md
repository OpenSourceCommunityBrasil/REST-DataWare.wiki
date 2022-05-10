# Passos para a Atualização dos componentes do REST DataWare no Delphi 10.x:

1. Abra sua IDE, abra o projeto de instalação dos componentes localizado na pasta: **CORE\Packages\Delphi\D24\RestEasyObjectsCV.groupproj**
2. Botão direito sobre os pacotes instalados > Uninstall
3. Confira se os paths estão configurados corretamentes para a última versão:
```
CORE\Source
CORE\Source\Connectors\FireDAC
CORE\Source\Connectors\RDWDriver
CORE\Source\DCP
CORE\Source\DCP\Hashes
CORE\Source\DCP\Ciphers
CORE\Source\DmDados
CORE\Source\libs
CORE\Source\libs\JSON
CORE\Source\libs\Synopse
CORE\Source\libs\Synopse\static
CORE\Source\MemDataSet
```
4. Reinicie a IDE
5. Vá na pasta onde você baixou o RDW, se você usou um aplicativo de controle de versão basta fazer um SVN Update, senão baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. Copie o link e cole no tortoise, esses links já vão direcionar para a versão estável do código do componente:

Link Sourceforge:
```
https://svn.code.sf.net/p/rest-dataware-componentes/dataware/trunk
```
Link GitHub:
```
https://github.com/mobius1qwe/REST-DataWare.git/trunk
```
6. Abra sua IDE, abra o projeto de instalação dos componentes localizado na pasta: **CORE\Packages\Delphi\D24\RestEasyObjectsCV.groupproj**
7. Botão direito sobre o grupo e escolha a opção Clean ALL
8. Agora basta reinstalar na ordem:
   1. RestDatawareCORE.bpl
   2. RESTDWDriverFD.bpl
   * (Opcional) RESTDWDriverRDW.bpl
   * (Opcional, somente se utilizar ZeosLib) RESTDWDriverZEOS.bpl
   * (Opcional, somente se utilizar UniDAC) RESTDWDriverUNIDAC.bpl
9. Após instalar, as seguintes mensagens irão aparecer na tela, confirmando que tá tudo certo:
<br>![Imagem2](https://user-images.githubusercontent.com/26689802/161475895-fc3cf81e-e890-4137-90cc-63bc03c3d93b.png)
![Imagem3](https://user-images.githubusercontent.com/26689802/161475943-0629f701-abb3-48a1-9bfe-c8f73367f1b8.png)
10. Agora basta fechar tudo, não precisa salvar, reinicie a IDE e você está pronto para utilizar a nova versão do RDW nas suas aplicações!
11. Se achou algum erro, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/mobius1qwe/REST-DataWare/wiki/Problemas-Resolvidos).