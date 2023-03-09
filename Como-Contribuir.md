[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> Como Contribuir
# Informações sobre Contribuição com o REST DataWare - Manual de normas técnicas:

<details>
<summary><h2>Contribuição com código</h2></summary>
<ol>
 <li> Toda alteração de código precisa ser enviada através de Pull Request(PR). Caso o PR contenha mais de um commit, cada commit deverá ter comentário explicando o que foi alterado. O PR final deverá conter somente um resumo das alterações </li>
 <li> Todas as mensagens, units, métodos, funções, enumerados, classes e nomes, exceto comentários, devem ser padronizados obrigatoriamente em inglês. </li>
 <li> As mensagens para o usuário final deverão ser em inglês e devidamente encapsuladas em constantes que ficarão na <code>uRESTDWConsts</code> </li>
 <li> O código precisa ser em Object Pascal o mais simples possível que atenda tanto Delphis velhos como o 7 quanto Delphis mais novos e Lazarus </li>
 <li> O código precisa ser testado em Delphi e Lazarus antes de enviar o PR com o ajuste. </li>
 <li> Caso o PR corrija alguma tarefa (issue) basta informar no comentário do commit o número da issue com a palavra-chave Fixed, por exemplo: <code>Fixed #1</code> </li>
 <li> Não existe PR para alterações na Wiki, os PRs são apenas para alterações no código-fonte da suíte de componentes. </li>
 <li> O PR só pode ser feito com a última versão dos fontes, se for feito baseado em versão antiga será desconsiderado. </li>
 <li> Precisa se atentar à versão que o PR está atendendo, se for uma alteração para correção de um erro da versão corrente, deverá ser feito no branch <code>master</code>, caso seja uma implementação nova que necessite de um novo versionamento, deverá ser feito no branch <code>dev</code>. </li>
 <li> Atente-se para a identação do código: procure manter o padrão atual de identação do código sempre. </li>
 <li> Qualquer nova unit precisa seguir o padrão <code>uRESTDW</code> + nome da unit, por exemplo, a unit teste ficaria <code>uRESTDWTest</code>, seguindo o padrão do item 2 </li>
</details>
<details>
<summary><h2>Versionamento</h2></summary>
 O versionamento da suíte de componentes segue o versionamento semântico <code>Major.Minor.Release-Commit</code> com as seguintes regras:
<ol>
 <li> A versão do trunk <code>master</code> sempre será 1 valor release acima do último lançamento de versão. </li>
 <li> Ajustes no código que podem ser atualizados sem precisar mudar nenhum sistema já existente, só alteram valor do <code>Commit</code>. </li>
 <li> Ajustes no código que precisam mudar algo no código de sistemas já existentes, sem precisar grandes mudanças, devem incrementar o valor da versão <code>Minor</code>em 1 e não podem ser diretamente inclusos no trunk <code>master</code>, precisam ser inclusos no branch <code>dev</code>. </li>
 <li> Ajustes no código que mudam completamente a estrutura do componente ou que fazem mudanças drásticas de código, precisam ser inclusos em um branch novo com versão <code>Major</code> incrementada em 1. </li>
 <li> O valor do Commit sempre reseta a cada lançamento de versão, por exemplo: versão 2.1.0-150 foi lançada => nova versão 2.1.1-1. </li>
 <li> O valor do Commit representa o total de commits feitos no código em relação à versão lançada anteriormente, essa informação é facilmente vista na página da última versão lançada. </li>
</ol>
</details>