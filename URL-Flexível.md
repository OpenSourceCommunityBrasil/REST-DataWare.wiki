[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Recursos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Tabela-de-Recursos) \> URL Flexível

# URL Flexível

Na versão 2.0+ a URL é personalizável e pode ser extensa até o limite do header http. Basicamente funciona da seguinte forma:
```
protocolo://domínio:porta/rota/BASEURL/event_name
```
onde:
* protocolo = http ou https
* domínio = IP ou DNS do servidor
* porta = numérico de 0 até 65535, é a porta do servidor
* rota = caso você tenha adicionado DataModule com AddRoute
* BASEURL = valor da propriedade BaseURL do ServerEvents ou ServerContext
* event_name = nome do evento do ServerEvents ou ServerContext

Tanto ServerEvens quanto ServerContext possuem essa funcionalidade