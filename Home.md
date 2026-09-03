# Backups Community

O `backups-community` e um CLI de operacao para backups MySQL, restauracao em
um ou varios destinos, validacao segura, retencao e monitoramento de
replicacao.

## Modelo mental

- Um arquivo JSON representa uma rotina.
- `source` e a origem lida pelo backup.
- `destination` ou `destinations` recebem o mesmo dump.
- `type: replication` transforma a rotina em um monitor de replicacao MySQL.
- `schedule` informa quando a rotina deve rodar.
- O cron do servidor e unico e chama o CLI a cada minuto.

## Navegacao

- [Configuracao](Configuration): formato dos JSONs e multiplos destinos.
- [Replicacao MySQL](Replication): health check, reparo e reseed.
- [Operacao e cron](Operations): agenda central, execucao e diagnostico.
- [Desenvolvimento](Development): testes e entrega.

## Regras

O servidor executa sempre a versao do branch `master`. `dev` e `master` devem
ser alinhados quando uma entrega for promovida. Credenciais, dumps, logs e
configuracoes operacionais locais nunca entram no Git.
