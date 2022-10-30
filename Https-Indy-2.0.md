[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Configurar HTTPS no RDW](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Configurar-HTTPS-no-RDW) \> 2.0+ Indy Windows
# Configurar HTTPS no RDW com Indy Windows

## 1) Primeiro passo é gerar o certificado ou usar um certificado existente, nesse tutorial mostramos como fazer usando o Let's Encrypt gratuito:
1.1 Instalar o certbot na máquina de destino:
[https://dl.eff.org/certbot-beta-installer-win32.exe](https://dl.eff.org/certbot-beta-installer-win32.exe)

1.2 gerar os arquivos .pem:
roda o cmd em modo administrador e executa o comando:
```bash
certbot certonly --standalone
```
⚠siga as instruções da tela para gerar seu certificado na máquina, é necessário que a porta 80 esteja livre para que o método standalone funcione, se caso ela não tiver livre, ao final desse documento tem instruções de como identificar o processo pra liberar a porta.
Quando for solicitado o domínio, você irá informar um DNS da sua rede que irá receber o certificado, caso você não possua um DNS, pode obter gratuitamente um com o [no-ip](https://www.noip.com/pt-BR)

## 2) Com o certificado gerado, agora precisamos converter ele no formato .p12 pra ser um certificado exportável para conseguir instalar na máquina local do sistema:
para esse passo iremos utilizar o OpenSSL:

2.1 instalar o OpenSSL:
[https://slproweb.com/products/Win32OpenSSL.html](https://slproweb.com/products/Win32OpenSSL.html)

2.2 executar o comando para converter os arquivos .pem para .p12 com chave e senha dentro do cmd:
```bash
openssl pkcs12 -export -in cert.pem -inkey privkey.pem -out server.p12
```
2.3 irá solicitar a senha no terminal mas ela não irá aparecer, garanta que digitou corretamente a senha.

⚠ Importante notar que os arquivos cert.pem e privkey.pem você encontra na pasta onde instalou o certbot em `certbot/archive/<seudominio>/`

2.4 Instale o certificado gerado na máquina local, marcando a chave como exportável

## 3) Exportar o certificado para extrair os arquivos necessários

3.1 Vá no certlm e procure seu certificado, botão direito nele > Todas as tarefas > exportar...

3.2 Marque a opção de exportar a chave privada

3.3 Marque as opções sempre que disponíveis:
- [x] Inclua todos os certificados no caminho da certificação, se possível
- [x] Exporte todas as propriedades estendidas
- [x] Habilitar a privacidade do certificado

3.4 Na tela de Senha, configure uma senha que pode ser igual ou diferente da utilizada para gerar seu certificado

⚠ Essa senha será utilizada para que o indy seja capaz de conversar com o arquivo exportado

3.5 Por último defina um local pra salvar seu arquivo .pfx exportado.

## 4) Converter seu certificado no formato que o Indy entenda:

4.1 Abra o terminal do CMD ou PowerShell e converta esse seu certificado .pfx em um .crt através do seguinte comando:
```bash
openssl pkcs12 -in certificado.pfx -nocerts -out cert.key -nodes
```
insira a senha definida por último quando solicitado.

4.2 Agora entre com o comando abaixo para exportar a chave privada, inserindo a senha definida no passo 3.3 quando solicitado:
```bash
openssl pkcs12 -in certificado.pfx -nokeys -out cert.crt
```

## 5) Configurar o ambiente e as DLLs:

5.1 Com os arquivos exportados, você precisa configurar no seu IdServicePooler as seguintes propriedades:
```Delphi
  SSLCertFile := 'caminho completo do arquivo cert.crt do passo 4.2';
  SSLPrivateKeyFile := 'caminho completo do arquivo cert.key do passo 4.1';
  SSLPrivateKeyPassword := 'senha gerada no passo 3.3';
  SSLMethod := sslvTLSv1_2;
  SSLVersions := [sslvTLSv1_2];
```

5.2 Com as DLLs disponíveis em **CORE\Extras** extraia os arquivos `ssleay32.dll` e `libeay32.dll` de acordo com os bits para a pasta do executável do servidor:
```
32 bits
arquivo: openssl-1.0.2u-win32.zip

64 bits
arquivo: openssl-1.0.2u-win64.zip
```

# Problemas:

1. não foi possível instalar o certbot
confirme que a porta 80 não está em uso, se estiver em uso por algum servidor web da máquina, veja se é possível parar o serviço temporariamente para instalar o certbot. Ou então utilize o comando certbot certonly --webroot para casos em que não é possível parar o servidor web.
[https://certbot.eff.org/lets-encrypt/windows-other](https://certbot.eff.org/lets-encrypt/windows-other)

1.1 detectar porta em uso:
```bash
netstat -abon | findstr "80"
```

1.2 identificar o processo usando:

```bash
tasklist /fi "pid eq ID_COMANDO_ANTERIOR"
```

2. "Could not load SSL Library"
Jogue as .dlls para as pastas do windows de acordo com os bits:
```
32 bits
arquivo: openssl-1.0.2u-win32.zip
extrair para: C:\Windows\System32

64 bits
arquivo: openssl-1.0.2u-win64.zip
extrair para: C:\Windows\SYSWOW64
```