# Operacao e cron

Execute o check explicitamente com o arquivo JSON local:

```bash
python backup.py config/replication.json
```

Exemplo de cron no mesmo padrao dos demais backups:

```cron
5 3 * * * cd /opt/backups-community && /usr/bin/python3 backup.py config/replication.json >> /var/log/replication.log 2>&1
```

Em servidores UTC, `03:05 UTC` corresponde a `00:05` em Sao Paulo. Agende a
replicacao antes dos demais backups. O arquivo `config/replication.json` e
local, ignorado pelo Git, e deve conter os parametros e credenciais operacionais.

## Diagnostico

```bash
mysql -e 'SHOW REPLICA STATUS\\G'
```

Confirme `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`,
`Seconds_Behind_Source` dentro do limite e campos de erro vazios.
