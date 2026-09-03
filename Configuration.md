# Configuracao

O CLI aceita arquivos JSON. Os caminhos relativos sao resolvidos a partir do
diretorio do arquivo de configuracao.

## Backup

Use `examples/mysql.json` como base. O campo `password_env` e preferivel a
`password`, porque a senha fica fora do arquivo versionado.

```bash
export BACKUP_SOURCE_PASSWORD='...'
export BACKUP_DESTINATION_PASSWORD='...'
python backup.py config/production.json
```

O bloco `destination` restaura o dump no destino. O bloco `destinations` permite
restaurar o mesmo artefato em varios destinos. `validated_swap` valida uma base
candidata antes de promover os dados.

## Seguranca

- Nunca versionar `.env`, `config/*.json`, dumps ou logs.
- Usar arquivos de ambiente com permissao `0600` em servidores.
- O provider usa arquivos temporarios de opcoes MySQL para nao expor senhas na
  lista de processos.
