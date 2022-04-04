# Passos para a Atualização dos componentes do REST DataWare no Delphi 10.x:

1. Abra sua IDE, abra o projeto de instalação dos componentes localizado na pasta: CORE\Packages\Delphi\D24\RestEasyObjectsCV.groupproj
<br>Botão direito sobre os pacotes instalados > Uninstall
<br>Confira se os paths estão configurados corretamentes para a última versão:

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

    Reinicie a IDE
    Vá na pasta onde você baixou o RDW, se você usou um aplicativo de controle de versão basta fazer um SVN Update, senão baixe novamente os arquivos do RDW (Link SVN ou Link Git) sobrescrevendo todos os existentes na pasta.
    Abra sua IDE, abra o projeto de instalação dos componentes localizado na pasta: **CORE\Packages\Delphi\D24\RestEasyObjectsCV.groupproj**
    Botão direito sobre o grupo e escolha a opção Clean ALL
    Agora basta reinstalar na ordem:
        RestDatawareCORE.bpl
        RESTDWDriverFD.bpl

        (Opcional) RESTDWDriverRDW.bpl
        (Opcional, somente se utilizar ZeosLib) RESTDWDriverZEOS.bpl
        (Opcional, somente se utilizar UniDAC) RESTDWDriverUNIDAC.bpl
