# Desenvolvimento

## Testes

```bash
python3 -m pip install -e '.[dev]'
python3 -m pytest -q
ruff check src tests
git diff --check
```

Os testes usam fakes para processos MySQL e nao conectam em bancos reais.

## Entrega

Trabalhe em uma branch de tarefa, valide o diff e mantenha os ambientes
alinhados por SHA. Nao versionar credenciais, configuracoes operacionais,
artefatos SQL ou logs.
