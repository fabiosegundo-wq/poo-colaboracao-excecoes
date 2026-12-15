# Decisoes da pratica A

Explique, com referencia a uma chamada do programa:

1. Na falta de calibracao, qual funcao lanca, qual apenas propaga e qual recupera a falha? Responda para C++ e Python.
2. Por que a captura de `FalhaCalibracao` vem antes da de `FalhaLeitura`? Quando a sessao e liberada em cada linguagem?
3. Como `FonteNivel` e `FonteConstante` podem ser consultadas pelo mesmo contrato? Dê um exemplo observado em `make run`.

## Respostas

Chamada de referencia, em `src/main.cpp` e `src/main.py`:
`executarCiclo(fonte, true, false, abertas)` / `executar_ciclo(fonte, True, False, sessao)`, que imprime
`Sem calibracao: sem leitura (calibracao) | sessoes: 0`.

### 1. Quem lanca, quem propaga e quem recupera

Caminho em C++ (`include/estacao.hpp`): `executarCiclo` → `lerServico` → `adquirir`.

- **Lanca:** `adquirir`. A fonte esta disponivel, mas `calibrada` e falso, entao ela executa
  `throw FalhaCalibracao("fonte sem calibracao")`. A verificacao de indisponibilidade vem antes,
  entao uma fonte indisponivel continua lancando `FalhaLeitura`, mesmo sem calibracao.
- **Propaga:** `lerServico`. Ela so repassa a chamada (`return adquirir(...)`), nao tem `try` e
  nao sabe o que fazer com a falha; a excecao atravessa a funcao sem ser tocada.
- **Recupera:** `executarCiclo`. E a fronteira que responde ao operador: o `catch (const FalhaCalibracao&)`
  transforma a falha em `ResultadoLeitura{false, 0, "calibracao"}`.

Caminho em Python (`src/estacao.py`): `executar_ciclo` → `ler_servico` → `adquirir`, com os mesmos
papeis. `adquirir` faz `raise FalhaCalibracao("fonte sem calibracao")`, `ler_servico` so devolve o
resultado de `adquirir` e `executar_ciclo` captura com `except FalhaCalibracao:` e devolve a tupla
`(False, 0, "calibracao")`.

### 2. Ordem das capturas e liberacao da sessao

`FalhaCalibracao` deriva de `FalhaLeitura`. Os blocos `catch`/`except` sao testados na ordem em
que aparecem, e o primeiro compativel vence. Se `FalhaLeitura` viesse primeiro, ela tambem
capturaria a `FalhaCalibracao` (porque uma calibracao e um tipo de falha de leitura) e o operador
receberia `indisponivel`, escondendo a causa real. Com a especifica primeiro, cada causa tem a sua
mensagem; em C++ o compilador ate avisa quando um `catch` da base esconde o da derivada.

A sessao e liberada **antes** de a captura acontecer, dentro de `adquirir`:

- **C++:** `Sessao sessao{abertas};` e um objeto local (RAII). Quando o `throw` sai de `adquirir`,
  o desempilhamento destroi os objetos locais e o destrutor `~Sessao()` decrementa `abertas`.
  So depois disso o controle chega ao `catch` de `executarCiclo`.
- **Python:** nao ha destrutor deterministico, entao `adquirir` usa `try ... finally`. O
  `sessao.fechar()` do `finally` roda quando a excecao sai do `try`, tambem antes de
  `executar_ciclo` capturar.

Por isso `make run` mostra `sessoes: 0` em todas as linhas, inclusive nas falhas.

O defeito inesperado da fonte (`FonteQuebrada` nos testes, que lanca `std::logic_error` /
`RuntimeError`) nao e `FalhaLeitura`; nenhum dos dois blocos o captura, ele continua propagando
para quem chamou e, mesmo assim, a sessao e liberada pelo destrutor ou pelo `finally`.

### 3. Duas fontes pelo mesmo contrato

`FonteNivel` e `FonteConstante` implementam a interface `IFonteLeitura` (C++: classe com
`valor()` e `unidade()` virtuais puras; Python: `ABC` com `@abstractmethod`). `adquirir` recebe
`const IFonteLeitura&` / qualquer objeto com esse contrato e so chama `fonte.valor()`; a chamada
alcanca a implementacao do objeto recebido. `FonteNivel` consulta o `SensorNivel` associado e
`FonteConstante` devolve 42.5 sem sensor.

Exemplo observado em `make run` (C++ e Python iguais):

```text
Fonte simulada: 42.5 % | sessoes: 0     <- FonteConstante
Leitura: 20 | sessoes: 0                <- FonteNivel, sensor atualizado para 20
```

O mesmo `executarCiclo` atende as duas fontes sem saber qual classe concreta recebeu.
