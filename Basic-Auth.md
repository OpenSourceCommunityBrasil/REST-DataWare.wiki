[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Recursos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Tabela-de-Recursos) \> Autenticação Basic

A autenticação básica `TRESTDWAuthBasic` utiliza usuário e senha para fazer acesso aos eventos do servidor. O cliente, se não for um cliente próprio do projeto, precisa informar no header da requisição de acordo com o formato abaixo ([RFC 7617](https://www.rfc-editor.org/rfc/rfc7617)):

```
Authorization: Basic usuario:senha

Authorization: Basic ZGVtbzpwQDU1dzByZA==
```
⚠ Lembrando que o conjunto `usuario:senha` incluindo os 2 pontos precisa vir em base64

No RESTDataWare, o valor padrão do componente tanto pra usuário quanto pra senha é `testserver` esse valor padrão pode ser modificado diretamente no componente de autenticação ou ao adicionar o componente ou classe via código através das propriedades UserName e Password.