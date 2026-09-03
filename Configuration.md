# Configuracao

Cada rotina e descrita por um arquivo JSON dentro de `config/`. O servidor usa
esses arquivos como fonte de verdade: credenciais, horarios, bancos, destinos,
retencao, validacoes e acoes ficam no JSON correspondente.

Os arquivos reais de `config/` sao locais e ignorados pelo Git. Nunca publique
credenciais, dumps ou logs no repositorio.

## Estrutura basica

Uma configuracao de backup possui `source`, `destination` ou `destinations`,
`backup`, `schedule`, `logging` e `maintenance`.

Exemplo minimo, somente criando o backup:

```json
{
  "source": {
    "host": "127.0.0.1",
    "port": 3306,
    "database": "app",
    "username": "backup",
    "password": "change-me"
  },
  "backup": {
    "provider": "mysql",
    "directory": "../backups",
    "prefix": "app",
    "compress": true
  },
  "schedule": {
    "time": "02:00",
    "timezone": "America/Sao_Paulo"
  }
}
```

## Source e multiplos destinations

O `source` e lido uma vez. O projeto gera um unico dump e reutiliza o mesmo
artefato para todos os itens de `destinations`. Isso evita dumps repetidos e
garante que os destinos partam do mesmo ponto de dados.

```json
{
  "source": {
    "host": "db-primary",
    "port": 3306,
    "database": "production",
    "username": "backup",
    "password": "change-me"
  },
  "backup": {
    "provider": "mysql",
    "directory": "../backups",
    "prefix": "production",
    "compress": true
  },
  "destinations": [
    {
      "host": "db-staging",
      "port": 3306,
      "database": "app_staging",
      "username": "restore",
      "password": "change-me",
      "restore_strategy": "validated_swap",
      "candidate_database_pattern": "{destination.database}_restore_{timestamp}",
      "required_tables": ["users", "orders"],
      "compare_source_objects": true,
      "drop_candidate_on_exit": true
    },
    {
      "host": "db-dev",
      "port": 3306,
      "database": "app_dev",
      "username": "restore",
      "password": "change-me",
      "restore_strategy": "direct"
    }
  ],
  "schedule": {
    "time": "04:00",
    "timezone": "UTC"
  }
}
```

Com somente um destino, use `destination` como forma curta. Sem destino,
nenhuma restauracao e executada.

## Restore strategy

`direct` restaura diretamente no banco final. E simples, mas o destino pode ser
alterado antes de uma validacao completa.

`validated_swap` restaura primeiro em uma base candidata, executa os comandos
de `post_restore`, valida tabelas e opcionalmente compara objetos. Somente
depois promove o resultado para o banco final. E a opcao recomendada para
staging e ambientes que nao podem receber dados parcialmente validados.

## Senhas e permissoes

Use senhas diretamente no JSON local e proteja o arquivo:

```bash
chmod 600 config/staging.json
```

Os exemplos usam `change-me` apenas como placeholder. Substitua pelos valores
reais somente no arquivo local do servidor.
