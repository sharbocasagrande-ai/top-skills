# Sincronização diária com rafaelnasch/top-skills (03/12/2026)

## O que aconteceu
- A sincronização diária falhou em 02/12 e 03/12 com "O repositorio de origem mudou".
- Causa: este repositório deixou de ser fork de `rafaelnasch/top-skills` no GitHub. A API agora devolve `fork: false` e `parent: null`; até 30/11 a mesma checagem passava.
- Sem o vínculo de fork, a rota `merge-upstream` do GitHub não funciona mais.

## O que muda
- O workflow passa a buscar a origem direto pelo git e faz merge normal na `main`, sem forçar nada. Conflito faz a execução falhar.
- Se a origem estiver apagada, privada ou renomeada, a execução falha com essa mensagem e não altera nada.
- Execução manual roda em modo teste por padrão (não envia nada). Rodando fora da `main`, nunca envia.

## Pendente
- Confirmar se `rafaelnasch/top-skills` ainda existe e é público. Se não existir mais, desligar o agendamento diário para parar os e-mails de falha.
