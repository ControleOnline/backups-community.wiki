# Operacao e cron

Execute o check explicitamente com o arquivo JSON local:

```bash
python backup.py config/replication.json
```

Defina o horario no JSON e mantenha uma unica entrada no cron. O processo
confere o horario configurado antes de iniciar a verificacao:

```json
"schedule": {
  "time": "00:05",
  "timezone": "America/Sao_Paulo"
}
```

Exemplo de cron:

```cron
* * * * * cd /opt/backups-community && /usr/bin/python3 backup.py config/replication.json >> /var/log/replication.log 2>&1
```

O arquivo `config/replication.json` e local, ignorado pelo Git, e deve conter
os parametros e credenciais operacionais.

## Diagnostico

```bash
mysql -e 'SHOW REPLICA STATUS\\G'
```

Confirme `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`,
`Seconds_Behind_Source` dentro do limite e campos de erro vazios.
