[Home](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki) \> [Atualização](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Atualiza%C3%A7%C3%A3o) \> [Delphi](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/Delphi) \> 2.0 -> 2.+
# Atualizar da versão 2.0+ pra uma mais nova do RDW:

## 1) Desinstalar todos os componentes
⚠ Antes de atualizar os fontes ⚠
Abra o groupproj do projeto e desinstale todos os componentes

## 2) Atualize os library paths:

### Versão 2.0 -> 2.0.2:
* libPath de CGI anterior
```
CORE\Source\ShellTools\Delphi
```

* libPath de CGI atual
```
CORE\Source\ShellTools
```

### Versão <= 2.0.6 -> 2.0.7
* libPath anterior:
```
CORE\Source\libs
CORE\Source\libs\JSON
```
* libPath atual:
```
CORE\Source\utils
CORE\Source\utils\JSON
```

### Versão <= 2.0.8 -> 2.1
* Acrescentar
```
CORE\Source\Sockets\Ics
CORE\Source\Database_Drivers\FireDACPhysLink
```

⚠ Se a sua versão não aparecer aqui, é bem provável que seu libpath já esteja correto.

## 3) Siga os passos de instalação descritos [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst)