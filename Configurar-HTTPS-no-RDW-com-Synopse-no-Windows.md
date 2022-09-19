[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Configurar HTTPS no RDW](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Configurar-HTTPS-no-RDW) \> 1.4.3 Synopse Windows
# Configurar HTTPS no RDW com Synopse no Windows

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

## 3) Agora que você possui um certificado .p12 exportável, precisamos instalar ele e obter a fingerprint
3.1 instala o .p12 na máquina, não no usuário local. (duplo clique pra abrir o instalador)

![image](https://user-images.githubusercontent.com/26689802/179061137-de051ce8-fc1c-41ae-9036-9e900914dd40.png)

3.2 Marque o certificado como exportável para conseguir mudar de computador caso necessário:

![image](https://user-images.githubusercontent.com/26689802/179061305-90c72a9a-05fd-4f80-bf6e-36f918c0d891.png)

3.3 Abra o certlm.msc para verificar o identificador do seu certificado (Impressão Digital);

![image](https://user-images.githubusercontent.com/26689802/179061562-87a9a4a3-ef47-49f4-a289-6bdd7d1d56a0.png)

3.4 Na parte de certificados pessoal ele irá aparecer, duplo clique nele para abrir a tela de detalhes do certificado

![image](https://user-images.githubusercontent.com/26689802/179062266-64d81c7f-ba07-4a22-a8d5-c9eeeeb98e8f.png)

## 4) Agora que temos o fingerprint do certificado, iremos vincular esse certificado à porta do RDW e ao GUID dele:

4.1 Abra o CMD como administrador e digite o código abaixo substituindo o `IDENTIFICADOR_DO_CERTIFICADO`pelo fingerprint obtido no passo anterior e a `PORTA` pela porta que seu servidor RDW responde
```bash
netsh http add sslcert ipport=0.0.0.0:PORTA certhash=IDENTIFICADOR_DO_CERTIFICADO appid={00313373-0000-0000-0000-AAAAAAAAAAAA}
```
4.2 Na sua aplicação RDW, no ServiceSynPooler, faça `UseSSL := true;`

4.3 Agora basta executar seu servidor synopse em modo administrador que você já está trafegando em https.

# Atualizar o certificado após instalar:
O certificado gerado é válido por 90 dias e precisará ser renovado, pra isso basta seguir os passos:

1) Gere os arquivos .pem novos:
rode o cmd em modo administrador e execute o comando:
```bash
certbot renew
```
⚠ siga as instruções do CMD informando o domínio (DNS) do seu certificado. Repita os passos 2 e 3 acima para converter o certificado .pem gerado em .p12 com senha e instalar esse novo certificado na máquina local

2) Elimine o certificado anterior pra adicionar o novo.
para isso precisará rodar o comando abaixo substituindo a `PORTA` pela porta utilizada pelo seu servidor
```bash
netsh http delete sslcert ipport=0.0.0.0:PORTA
```
3) Basta repetir o passo 4 acima para vincular o novo certificado ao seu servidor RDW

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