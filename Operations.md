# Operacao e cron

## Cron central

O servidor possui uma unica entrada ativa. Ela roda a cada minuto e o programa
decide quais JSONs estao no horario de executar:

```cron
* * * * * cd /backups && /usr/bin/python3 backup.py >> /backups/logs/central-cron.log 2>&1
```

Nao crie uma linha de cron por ambiente. O horario pertence ao JSON:

```json
"schedule": {
  "time": "00:05",
  "timezone": "America/Sao_Paulo"
}
```

Exemplo dos horarios do servidor:

| Arquivo | Horario | Funcao |
| --- | --- | --- |
| `config/staging.json` | `04:00 UTC` | backup e restauracao do staging |
| `config/dev.json` | `05:00 UTC` | backup e restauracao do dev |
| `config/replication.json` | `00:05 America/Sao_Paulo` | health check da replica |

O cron central descobre todos os arquivos `config/*.json`. Configuracoes sem
`schedule` continuam executaveis quando chamadas diretamente, mas as rotinas
do servidor devem sempre declarar seu horario.

## Execucao manual

Para executar uma configuracao especifica, informe o caminho do JSON:

```bash
cd /backups
/usr/bin/python3 backup.py config/replication.json
```

Para executar todas as configuracoes sem esperar o cron:

```bash
cd /backups
/usr/bin/python3 backup.py
```

## Logs e manutencao

Cada JSON define seu proprio arquivo de log. Backups bem-sucedidos executam a
retencao e a rotacao configuradas no mesmo ciclo. O log do cron registra erros
de carregamento ou execucao.

## Checklist de operacao

1. Confirme que o checkout do servidor esta no branch `master`.
2. Confirme que `config/*.json` existe, esta valido e tem permissao `0600`.
3. Confirme que o JSON aponta para os hosts e bancos corretos.
4. Verifique os logs depois do horario configurado.
5. Para replicacao, confirme o estado no MySQL:

```sql
SHOW REPLICA STATUS\G
```

Nunca habilite `reseed` sem backup recuperavel e revisao dos parametros. Essa
acao recria a base da replica.
