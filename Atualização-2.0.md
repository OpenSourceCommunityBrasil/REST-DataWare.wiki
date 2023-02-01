[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Atualização](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Atualiza%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Delphi) \> 2.0 -> 2.+

# Escolha abaixo a versão anterior que você possui:

<details>
<summary><h3>Versão 1.4.3</h3></summary>
<h1>Atualização da versão 1.4.x para a versão 2.0 no Delphi</h1>

1) Primeiro passo precisamos desinstalar o pacote 1.4 completamente. Para isso basta abrir o `RestEasyObjectsCV.groupproj` e com o botão direito sobre o `RestDatawareCORE.bpl` clicar em uninstall:
<br>![image](https://user-images.githubusercontent.com/26689802/182666540-19140cb2-f3bf-47bc-bb42-65a4d2921f5f.png)

2) Feito isso, precisamos eliminar os paths antigos do Delphi antes de realizar a instalação do novo pacote. Para isso vá em **Tools > Options > Language > Delphi > Library**
<br>![image](https://user-images.githubusercontent.com/26689802/182666791-e63926da-143f-4d8c-a6d3-b7efabb29a06.png)

2.1) e remova todos os pacotes anteriores:
<br>![image](https://user-images.githubusercontent.com/26689802/182666934-676b5ced-53b9-4269-b352-4c6570729776.png)

3) Pronto, você removeu a versão 1.4.x do delphi, reinicie a IDE e então siga os passos de instalação descritos [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-no-Delphi)
</details>

<details>
<summary><h3>Versão 2.0</h3></summary>
<h1>Atualizar da versão 2.0+ pra uma mais nova da 2.0 no Delphi</h1>

## 1) Atualize os fontes

## 2) Atualize os library paths:

### Versão 2.0 -> 2.0.2:
* libPath de CGI anterior
```
CORE\Source\ShellTools\Delphi
```

* libPath de CGI atual
```
CORE\Source\ShellTools
```

### Versão <= 2.0.6 -> 2.0.7+
* libPath anterior:
```
CORE\Source\libs
CORE\Source\libs\JSON
```
* libPath atual:
```
CORE\Source\utils
CORE\Source\utils\JSON
```

3) Abra o `.groupproj` do pacote e reinstale os pacotes que você já instalou, se tem dúvidas só seguir [esse link](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-no-Delphi)
</details>