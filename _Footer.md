Estou usando Lazarus 2.2.2 (rev lazarus_2_2_2) FPC 3.2.2 i386-win32-win32/win64


Zeos:
Instale o ZeosDB através do OPM (Online Package Manager).
Feito isso, abra o projeto do conector Zeos dentro de: CORE\Packages\Lazarus\Drivers\zeos\restdwdriverzeos.lpk
Abra, clique em compile, aguarde o término e então em use > install. Vai pedir pra reiniciar o Lazarus, confirme e aguarde.

Após a reabertura do Lazarus:


**Erro registro pacote**
**Package: "RESTDWDriverZEOS 2.0"**
**arquivo lpk: "E:\Sistemas_10\_RestDataWare\REST-DataWare-master\CORE\Packages\Lazarus\Drivers\zeos\restdwdriverzeos.lpk"**
**Nome de unidade: "uRESTDWDriverZEOSReg"**
**Nome do Aquivo: "E:\Sistemas_10\_RestDataWare\REST-DataWare-master\CORE\Source\Database_Drivers\uRESTDWDriverZEOSReg.pas"**

**Classe de componente "TRESTDWDriverZeos" já definida**

**[Ignorar] [Ignorar tudo] [Abortar]**




Se eu tentar carregar o RestClient

**Read error**

**[Content]**
**Fluxo=TForm2: Raiz=:TForm2**
**Classe Componente: TRESTDWClientSQL**
**Error reading RESTDWClientSQL1.ActionCursor: Unknown property: "ActionCursor"**
**Posição fluxo: 57232**

**[Continuar carregando] [Cancelar carregamento deste recurso] [Parar todo o carregamento]**

