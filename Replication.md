# Replicacao MySQL

Use `"type": "replication"` para transformar uma configuracao em uma rotina
de health check de replicacao nativa do MySQL.

## Acoes

- `start`: inicia os threads da replica.
- `stop`: para os threads.
- `restart`: executa stop/start.
- `reseed`: cria dump novo, recria a base da replica, restaura e reposiciona no
  binlog capturado antes do dump.

`source` e usado para o dump. `source_status` e usado para ler o binlog e
configurar a origem da replica; ele e opcional quando as credenciais sao iguais.

`reseed` e destrutivo para a base configurada da replica e deve ser habilitado
somente com backup e parametros revisados. Uma falha ou health check invalido
retorna status diferente de zero para o cron alertar.
