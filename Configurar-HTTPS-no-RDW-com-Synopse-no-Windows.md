[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Configurar HTTPS no RDW](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Configurar-HTTPS-no-RDW) \> 1.4.3 Synopse Windows
# Configurar HTTPS no RDW com Synopse no Windows

## 1) Primeiro passo é gerar o certificado ou usar um certificado existente, nesse tutorial mostramos como fazer usando o Let's Encrypt gratuito:
[Como gerar um Certificado Let's Encrypt no Windows](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Como-gerar-um-Certificado-Let's-Encrypt-no-Windows)

## 2) Agora que você possui um certificado .p12 exportável, precisamos instalar ele e obter a fingerprint
2.1 instala o .p12 na máquina, não no usuário local. (duplo clique pra abrir o instalador)

![image](https://user-images.githubusercontent.com/26689802/179061137-de051ce8-fc1c-41ae-9036-9e900914dd40.png)

2.2 Marque o certificado como exportável para conseguir mudar de computador caso necessário:

![image](https://user-images.githubusercontent.com/26689802/179061305-90c72a9a-05fd-4f80-bf6e-36f918c0d891.png)

2.3 Abra o certlm.msc para verificar o identificador do seu certificado (Impressão Digital);

![image](https://user-images.githubusercontent.com/26689802/179061562-87a9a4a3-ef47-49f4-a289-6bdd7d1d56a0.png)

2.4 Na parte de certificados pessoal ele irá aparecer, duplo clique nele para abrir a tela de detalhes do certificado

![image](https://user-images.githubusercontent.com/26689802/179062266-64d81c7f-ba07-4a22-a8d5-c9eeeeb98e8f.png)

## 3) Agora que temos o fingerprint do certificado, iremos vincular esse certificado à porta do RDW e ao GUID dele:

3.1 Abra o CMD como administrador e digite o código abaixo substituindo o `IDENTIFICADOR_DO_CERTIFICADO`pelo fingerprint obtido no passo anterior e a `PORTA` pela porta que seu servidor RDW responde
```bash
netsh http add sslcert ipport=0.0.0.0:PORTA certhash=IDENTIFICADOR_DO_CERTIFICADO appid={00313373-0000-0000-0000-AAAAAAAAAAAA}
```
3.2 Na sua aplicação RDW, no ServiceSynPooler, faça `UseSSL := true;`

3.3 Agora basta executar seu servidor synopse em modo administrador que você já está trafegando em https.

# Atualizar o certificado após instalar:

1) Se usa certbot, siga [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Como-gerar-um-Certificado-Let's-Encrypt-no-Windows#atualizar-o-certificado-ap%C3%B3s-instalar)

2) Elimine o certificado anterior pra adicionar o novo.
para isso precisará rodar o comando abaixo substituindo a `PORTA` pela porta utilizada pelo seu servidor
```bash
netsh http delete sslcert ipport=0.0.0.0:PORTA
```
3) Basta repetir o passo 3 acima para vincular o novo certificado ao seu servidor RDW