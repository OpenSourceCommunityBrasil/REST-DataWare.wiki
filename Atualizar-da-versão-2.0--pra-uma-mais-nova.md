# Atualizar da versão 2.0+ pra uma mais nova do RDW:

## 1) Desinstalar todos os componentes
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
⚠ Se a sua versão não aparecer aqui, é bem provável que seu libpath já esteja correto.

## 3) Siga os passos de instalação descritos [aqui](https://github.com/OpenSourceCommunityBrasil/REST-DataWare/wiki/DelphiInst)