# Replicacao MySQL

Uma configuracao de replicacao monitora a replicacao nativa do MySQL entre uma
origem e uma replica. Ela nao copia tabelas por conta propria durante o check:
consulta o estado dos threads, o atraso e os erros; se habilitada, executa as
acoes de reparo configuradas.

## Quando usar

Use `"type": "replication"` quando o objetivo for acompanhar uma replica
MySQL. O arquivo tambem pode definir um backup para ser usado durante um
`reseed`.

O `source` e usado para capturar o dump e obter a origem do binlog. O bloco
`source_status` pode separar as credenciais usadas para consultar o status e o
binlog. `replica` e a conexao ao servidor que aplica a replicacao.

## Exemplo completo

```json
{
  "type": "replication",
  "schedule": {
    "time": "00:05",
    "timezone": "America/Sao_Paulo"
  },
  "replication": {
    "provider": "mysql",
    "source": {
      "host": "db-primary",
      "port": 3306,
      "database": "app",
      "username": "backup",
      "password": "change-me"
    },
    "source_status": {
      "host": "db-primary",
      "port": 3306,
      "database": "mysql",
      "username": "replication_admin",
      "password": "change-me"
    },
    "replica": {
      "host": "db-replica",
      "port": 3306,
      "database": "mysql",
      "username": "replication_admin",
      "password": "change-me"
    },
    "database": "app",
    "health": {
      "max_seconds_behind": 300,
      "retries": 2,
      "retry_delay_seconds": 10
    },
    "repair": {
      "enabled": true,
      "actions": ["start", "restart"]
    },
    "backup": {
      "directory": "../backups",
      "prefix": "app_replication",
      "compress": true
    }
  },
  "logging": {
    "file": "../logs/replication.log",
    "level": "INFO"
  }
}
```

## Health check

O check considera a replicacao saudavel quando os threads de IO e SQL estao
ativos, o atraso nao excede `max_seconds_behind` e nao existem erros recentes.
`retries` e `retry_delay_seconds` evitam classificar uma falha transitoria como
um incidente imediato.

Para diagnosticar diretamente no MySQL:

```sql
SHOW REPLICA STATUS\G
```

Confira `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`,
`Seconds_Behind_Source` dentro do limite, `Last_IO_Error` vazio e
`Last_SQL_Error` vazio.

## Acoes de reparo

- `start`: inicia os threads da replica;
- `stop`: para os threads;
- `restart`: executa `stop` e `start`;
- `reseed`: faz uma resincronizacao completa usando um dump novo, recria a base
  configurada e reposiciona a replica no binlog capturado.

As acoes sao executadas na ordem do array. `enabled` precisa ser `true` para
que sejam aplicadas quando o check falhar. Uma configuracao segura pode deixar
`enabled` como `false` e usar o check apenas para alertar.

`reseed` e destrutivo para a base da replica. Antes de habilita-lo, confirme
host, banco, credenciais, permissao de recriacao e existencia de um backup
recuperavel. Nao use `reseed` como primeira resposta a um atraso pequeno.

## Execucao

O cron central chama `backup.py` a cada minuto. O programa le todos os JSONs e
executa este arquivo somente no horario definido em `schedule`.
