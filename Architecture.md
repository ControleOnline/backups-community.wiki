# Arquitetura

## Visão geral

O `backups-community` é um CLI local, sem HTTP. A unidade operacional é um arquivo JSON em `config/`. O processo raiz (`backup.py` → `backups.cli.main`) descobre um ou mais JSONs, aplica o filtro de agenda (`schedule`) e despacha para o serviço adequado.

```mermaid
flowchart TD
  A[backup.py] --> B[cli.main]
  B --> C[discover_configs]
  C --> D{is_due schedule?}
  D -->|não| E[skip]
  D -->|sim| F{tipo}
  F -->|backup| G[BackupService]
  F -->|replication| H[ReplicationService]
  G --> I[Provider registry]
  I --> J[MySQLProvider / workflow]
  J --> K[artifact + hooks]
  K --> L[run_maintenance]
  H --> M[MySQLReplicationProvider]
```

## Camadas

| Camada | Módulos | Responsabilidade |
| --- | --- | --- |
| Entrada | `backup.py`, `backups.cli` | Parse de argumentos, descoberta de configs, orquestração por arquivo |
| Modelos / config | `backups.models`, `backups.config` | Validação e normalização do JSON (source, destinations, hooks, maintenance) |
| Descoberta / agenda | `backups.discovery`, `backups.schedule` | `config/*.json` e filtro `time` + `timezone` |
| Serviços | `backups.service` | `BackupService` e `ReplicationService` (injeção de provider e clock) |
| Providers | `backups.providers.*` | Contrato `BackupProvider`; implementação MySQL e workflow de restore |
| Processo seguro | `backups.process`, `backups.artifacts` | Execução sem shell, arquivos de opção MySQL `0600`, escrita atômica de artefatos |
| Hooks | `backups.hooks`, `backups.command_config`, `backups.templates` | Comandos pré/pós em array de args; variáveis `{source.database}`, `{artifact}`, etc. |
| Manutenção | `backups.maintenance_service` | Retenção de backups e rotação de logs ao fim de cada rodada bem-sucedida |

## Contrato do provider

`BackupProvider` (`providers/base.py`) define:

- `backup(source, settings, timestamp) -> Path` — gera o artefato (ex.: `.sql.gz`);
- `restore(destination, artifact)` — aplica o artefato no destino;
- `run(config, timestamp, command_runner) -> Path` — orquestra dump + destinos + hooks.

O registry (`providers/registry.py`) mapeia `backup.provider` → fábrica. Hoje só `mysql` está registrado; novos providers (PostgreSQL, arquivos) entram sem alterar o entrypoint raiz.

## Workflow MySQL

`MySQLProvider` + `mysql_workflow` implementam:

1. Dump do `source` com `mysqldump` via lista de argumentos (sem shell).
2. Compressão gzip opcional e nome timestampado (`prefix_YYYYMMDDHHMMSS.sql.gz`).
3. Para cada item em `destination` / `destinations`:
   - `direct`: restore no banco final;
   - `validated_swap`: restore em candidata (`candidate_database_pattern`), `post_restore`, validação (`required_tables`, comparação opcional de objetos), promote e cleanup.
4. Hooks `pre_backup` / `pre_restore` / `post_restore` / `post_backup` em pontos fixos.
5. Manutenção (retenção + rotação) só após sucesso da rodada.

## Regras de negócio (código)

- Credenciais e configs operacionais ficam só em JSON local ignorado pelo Git.
- Um único dump por execução alimenta todos os destinos.
- Comandos de hook são arrays de argumentos; diretório e ambiente são por comando.
- Retenção apaga apenas arquivos regulares que batem no padrão do prefixo; não segue diretórios.
- Manutenção roda no mesmo ciclo do backup bem-sucedido (não exige cron separado).
- Opções MySQL sensíveis vão para arquivo temporário mode `0600`.

## O que este módulo não faz

- Não expõe API HTTP nem interface web.
- Não gerencia segredos centralizados (cada host tem seus JSONs).
- Não substitui ferramentas de HA; a trilha `type: replication` é health/repair auxiliar.
- Não versiona dumps, logs ou `config/*.json` reais.

## Relação com o ecossistema

Infra de operação do ControleOnline. Não participa de `APP_TYPE` (MANAGER/CRM/POS/…). Consumidores típicos: servidores que hospedam `api-community` e bases MySQL de staging/dev a partir de produção, via JSON + cron central.
