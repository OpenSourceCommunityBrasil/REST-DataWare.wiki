# objetivo
Com o parâmetro Params que existe em eventos Reply de ServerEvents ou ServerContexts, é possível pegar algumas informações extras sobre a requisição vinda do client:

* RemoteIP: IP do client, útil para log por exemplo
* URI: continuação da url acessada
* Document:
* AuthUsername: redundante talvez, mas na mão se também precisar fazer log

# uso
```objectpascal
wURI := Params.ItemsString['URI'].asString;
```
