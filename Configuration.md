# Configuracao

O CLI aceita arquivos JSON. Os caminhos relativos sao resolvidos a partir do
diretorio do arquivo de configuracao.

## Backup

Use `examples/mysql.json` como base. Todos os parametros operacionais, incluindo
as credenciais, ficam no arquivo JSON local da configuracao.

```bash
cp examples/mysql.json config/production.json
chmod 600 config/production.json
python backup.py config/production.json
```

O bloco `destination` restaura o dump no destino. O bloco `destinations` permite
restaurar o mesmo artefato em varios destinos. `validated_swap` valida uma base
candidata antes de promover os dados.

## Seguranca

- Nunca versionar `config/*.json`, dumps ou logs.
- Usar os arquivos JSON locais com permissao `0600` em servidores.
- O provider usa arquivos temporarios de opcoes MySQL para nao expor senhas na
  lista de processos.
