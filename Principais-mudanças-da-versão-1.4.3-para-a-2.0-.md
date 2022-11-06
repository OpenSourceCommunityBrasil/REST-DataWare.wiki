[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Home) > Principais mudanças da versão 1.4.3 para 2.0+
# Principais mudanças da versão 1.4.3 para 2.0+
* **Service pooler, Database, ClientREST, ClientEvents?**<br>
  Esses agora são dependentes do socket escolhido pra instalação no passo [[3.2]](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o-no-Delphi#32-motor-de-dados-obrigat%C3%B3rio-escolha-o-que-for-usar) daqui da wiki. A nomenclatura deles mudou pois agora é de acordo com o socket.

* **Padronização de nomes de classes:**<br>
  Todas as classes do RESTDataWare agora começam por `RESTDW` seja no nome das units `uRESTDWxxxxx`, seja no nome das classes internas `TRESTDWxxxxx`

* **JsonMode?**<br>
  a Propriedade `JSONMode` juntamente de várias outras propriedades que antes existiam na 1.4.3 mudaram na 2.0, algumas mudaram de nome, outras foram removidas, outras mudaram de componente, outras diferentes foram incluídas. Em particular a propriedade `JSONMode` agora se chama `DataMode` e o antigo `jmPureJSON` virou `dmRAW`

* **Redução de acoplamento e otimização de código**<br>
  O pacote agora na versão 2.0 possui pouco mais que 40MB, bem menos que a versão anterior que tinha 190MB, possui muito mais [recursos](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Tabela-de-Recursos), está em torno de 35% mais rápida no tráfego de dados e com o código mais limpo, facilitando o entendimento e contribuição da comunidade.

* **Instalação facilitada**<br>
  O pacote possui menos caminhos de path necessários para ser instalado e paths bem definidos para cada módulo do pacote, reduzindo o volume de dependências dos projetos e linhas compiladas de código. Sem contar que existe um tutorial bem detalhado [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Instala%C3%A7%C3%A3o)