# Uso de IA

Registre o que foi pedido, o que foi aceito ou rejeitado e sua justificativa tecnica. Se nao usou IA, declare isso aqui.

## Registros

| Data e ferramenta | Pedido | Aceito ou rejeitado | Justificativa tecnica e verificacao |
|---|---|---|---|
| 15/12/2026, Claude Code (Claude Opus 5.5) | Completar o incremento guiado: lancar `FalhaCalibracao` em `adquirir` (C++ e Python) | Aceito: `if (!calibrada) throw FalhaCalibracao(...)` depois da verificacao de indisponibilidade | A ordem preserva a prioridade da indisponibilidade. `make test ETAPA=A` passou a parar no item EXTENSAO, como o guia preve |
| 15/12/2026, Claude Code (Claude Opus 5.5) | Completar a extensao: capturar `FalhaCalibracao` em `executarCiclo` / `executar_ciclo` | Aceito: bloco especifico antes do de `FalhaLeitura`, devolvendo `{false, 0, "calibracao"}` | `FalhaCalibracao` deriva de `FalhaLeitura`; na ordem inversa a causa viraria `indisponivel`. `make test ETAPA=A` com `OK` em C++ e Python e `make run` com `sessoes: 0` em todas as linhas |
| 15/12/2026, Claude Code (Claude Opus 5.5) | Redigir `docs/decisoes.md` seguindo `adquirir` → `lerServico` → `executarCiclo` | Aceito, conferido contra o codigo | As respostas citam as linhas do codigo e a saida real de `make run` |
