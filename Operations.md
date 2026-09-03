# Operacao e cron

Execute o check explicitamente com as variaveis de ambiente carregadas:

```bash
set -a
. /etc/backups/replication.env
set +a
python backup.py config/replication.json
```

Exemplo de cron com lock:

```cron
5 3 * * * /usr/bin/flock -n /run/lock/backups-replication.lock /bin/bash -c 'set -a; . /etc/backups/replication.env; set +a; cd /opt/backups-community; /usr/bin/python3 backup.py config/replication.json' >> /var/log/replication-cron.log 2>&1
```

Em servidores UTC, `03:05 UTC` corresponde a `00:05` em Sao Paulo. Agende a
replicacao antes dos demais backups e use `flock` para impedir duas execucoes
simultaneas.

## Diagnostico

```bash
mysql -e 'SHOW REPLICA STATUS\\G'
```

Confirme `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`,
`Seconds_Behind_Source` dentro do limite e campos de erro vazios.
