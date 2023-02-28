[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Instalação](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst) \> [RDW v1.4.3](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Delphi-1.4.3) \> Outras Versões
# Passos para a Instalação dos componentes do REST DataWare no Delphi 10.x:

1. Baixe os arquivos do REST DataWare em uma pasta qualquer do seu sistema através dos repositórios abaixo. **Copie o link e cole no [TortoiseSVN](https://tortoisesvn.net/downloads.html)**, esses links já vão direcionar para a versão estável do código do componente:

Link GitHub:
```
https://github.com/OpenSourceCommunityBrasil/REST-DataWare.git/tags/v1.4.3-2905
```
⚠ Se você não usa controle de versão baixe o [arquivo zipado](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/archive/refs/tags/v1.4.3-2905.zip)

2. Abra sua IDE, vá no menu Tools > Options.
3. Na próxima tela, navegue até Language > Delphi > Library
4. Nesse próximo passo, você precisa repeti-lo para todas as plataformas em que for utilizar os componentes RDW, mas é bem simples. Vamos fazer um exemplo com a plataforma Windows 32-bit:
<br>![Imagem1](https://user-images.githubusercontent.com/26689802/161483825-2ab39aed-d928-4ad8-b89e-6fa704d6df97.png)

5. Clique no local indicado pela seta e navegue através do ícone da pasta amarela até os seguintes diretórios dentro da pasta onde você baixou os arquivos do REST DataWare e adicione ao projeto pelo botão Add:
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
6. Feito isso, clique em OK, repita esse passo 5 para todas as plataformas que você for utilizar os componentes REST DataWare, depois clique em Save.
7. Reinicie a IDE.
8. Abra o projeto de instalação dos componentes localizado na pasta: **CORE\Packages\Delphi\D24\RestEasyObjectsCV.groupproj**
9. Ao abrir o projeto, instale na ordem:
   1. **RestDatawareCORE.bpl**
   2. **RESTDWDriverFD.bpl**
   - (Opcional) RESTDWDriverRDW.bpl
   - (Opcional, somente se utilizar ZeosLib) RESTDWDriverZEOS.bpl
   - (Opcional, somente se utilizar UniDAC) RESTDWDriverUNIDAC.bpl

10. Após instalar, as seguintes mensagens irão aparecer na tela, confirmando que tá tudo certo:
<br>![Imagem2](https://user-images.githubusercontent.com/26689802/161484105-ac19d971-595f-4607-8da9-7cedfeb4dd16.png)
![Imagem3](https://user-images.githubusercontent.com/26689802/161484112-4dddcb75-b815-4a5c-9204-f83a6b101adb.png)

11. Agora basta fechar tudo, não precisa salvar, reinicie a IDE e você está pronto para utilizar o RDW nas suas aplicações!
12. Se achou algum erro, provavelmente já foi resolvido e você encontra a solução [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Problemas-Resolvidos).
13. <li>Agora que já instalou basta seguir alguns exemplos [aqui](https://github.com/OpenSourceCommunityBrasil/RDWDemos).