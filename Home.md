# Backups Community

O `backups-community` é um CLI de operação para backups MySQL, restauração em
um ou vários destinos, validação segura, retenção e monitoramento de
replicação.

## 💬 Comunidade de developers

Entre no grupo **Controle Online - Developers** no WhatsApp (comunidade Controle Online) para tirar dúvidas, trocar ideias e contribuir: **[entrar no grupo](https://chat.whatsapp.com/EjMN2VQ8jnf2J02FYtzitq)**

## Modelo mental

- Um arquivo JSON representa uma rotina.
- `source` é a origem lida pelo backup.
- `destination` ou `destinations` recebem o mesmo dump.
- `type: replication` transforma a rotina em um monitor de replicação MySQL.
- `schedule` informa quando a rotina deve rodar.
- O cron do servidor é único e chama o CLI a cada minuto.

## Navegação

### Arquitetura e contratos

- [Arquitetura](Architecture): camadas, registry de providers, workflow e regras de negócio.

### Operação

- [Configuração](Configuration): formato dos JSONs e múltiplos destinos.
- [Replicação MySQL](Replication): health check, reparo e reseed.
- [Operação e cron](Operations): agenda central, execução e diagnóstico.

### Desenvolvimento

- [Desenvolvimento](Development): testes e entrega.

## Regras

O servidor executa sempre a versão do branch `master`. Credenciais, dumps, logs e
configurações operacionais locais nunca entram no Git.
