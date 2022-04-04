# Abaixo alguns problemas comuns que normalmente detectamos com o uso do RDW:

## **HTTP/1.1 401 Unauthorized.**
Este erro geralmente representa autenticação incorreta entre cliente/servidor. Confira o método de autenticação deles que algum está incorreto.

## **Invalid Server Context**
Se você estiver migrando uma aplicação que utilizava uma versão antiga do RDW para uma versão atual, é porque no seu RESTServicePooler existe algum valor escrito no campo ServerContext, basta limpar essa propriedade que o erro some. Essa propriedade foi adicionada nas versões mais atuais pois faz parte do WebPascal.


## **Erro em TSynxxxxx ou uDWAssets ou alguma unit dependente do Synopse**
Esse erro é comum quando se possui outros componentes baseados em Synopse instalados anteriormente na máquina que utilizam uma versão mais antiga dele. Necessário remover esses componentes, instalar o RDW seguindo o guia e então instalar novamente esses componentes que utilizavam o Synopse. Assim você garante que não vai ter problemas com o Synopse.