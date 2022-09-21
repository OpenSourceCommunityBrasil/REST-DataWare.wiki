[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Atualização](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Atualiza%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Delphi) \> v1.4.3 -> 2.0
# Atualização da versão 1.4.x para a versão 2.0 no Delphi

Primeiro passo precisamos desinstalar o pacote 1.4 completamente. Para isso basta abrir o `RestEasyObjectsCV.groupproj` e com o botão direito sobre o `RestDatawareCORE.bpl` clicar em uninstall:
<br>![image](https://user-images.githubusercontent.com/26689802/182666540-19140cb2-f3bf-47bc-bb42-65a4d2921f5f.png)

Feito isso, precisamos eliminar os paths antigos do Delphi antes de realizar a instalação do novo pacote. Para isso vá em **Tools > Options > Language > Delphi > Library**
<br>![image](https://user-images.githubusercontent.com/26689802/182666791-e63926da-143f-4d8c-a6d3-b7efabb29a06.png)

e remova todos os pacotes anteriores:
<br>![image](https://user-images.githubusercontent.com/26689802/182666934-676b5ced-53b9-4269-b352-4c6570729776.png)

Pronto, você removeu a versão 1.4.x do delphi, reinicie a IDE e então siga os passos de instalação descritos [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-no-Delphi)