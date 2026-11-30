# FinControl

Controle financeiro pessoal em Python. Registre receitas e despesas, filtre lançamentos por período e acompanhe no painel quanto entrou, quanto saiu e quais categorias concentraram os gastos.

O painel usa Chart.js para mostrar a evolução mensal. A lista de transações permite pesquisar por descrição, tipo ou categoria e exportar os dados em CSV.

## Como executar

Com Python e Git instalados, abra um terminal e execute:

```sh
git clone https://github.com/pedroaugustods7-cmyk/fincontrol-python.git
cd fincontrol-python
python -m venv .venv
```

Ative o ambiente virtual com `.\\.venv\\Scripts\\Activate.ps1` no PowerShell ou `source .venv/bin/activate` no Linux e macOS. Em seguida:

```sh
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8001
```

Com o servidor em execução, abra `frontend/index.html` no navegador. O JavaScript consulta a API local na porta 8001, e as transações ficam armazenadas em SQLite. Os endpoints podem ser explorados na [documentação interativa](http://127.0.0.1:8001/docs).

## API

| Operação | Método e rota |
| --- | --- |
| Listar ou registrar transações | `GET /transacoes` · `POST /transacoes` |
| Editar ou excluir um lançamento | `PUT /transacoes/{transacao_id}` · `DELETE /transacoes/{transacao_id}` |
| Consultar o saldo | `GET /saldo` |

## Tecnologias

Python, FastAPI, Pydantic e SQLite no backend. HTML, CSS e JavaScript na interface, com Chart.js para os gráficos.
