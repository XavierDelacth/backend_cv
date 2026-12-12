# Backend CV

API em Python desenvolvida para servir como backend do portfólio de Henrique Delacth. Atualmente expõe endpoints básicos de disponibilidade e é preparada para expansão com novas informações profissionais, projetos e serviços.

## Funcionalidades

- API HTTP com FastAPI.
- Endpoint raiz com confirmação de execução.
- Endpoint de verificação de saúde.
- Documentação interativa gerada pelo FastAPI.
- Configuração de CORS para acesso por aplicações web.
- Suporte a execução com Uvicorn ou Gunicorn.
- Carregamento opcional de variáveis do arquivo `.env`.

## Como funciona

A aplicação cria uma instância FastAPI em `app/main.py`, registra o roteador de saúde em `/api` e disponibiliza a documentação automática.

```text
Cliente HTTP
    -> FastAPI
    -> Rotas da aplicação
    -> Resposta JSON
```

No estado atual, o projeto não possui banco de dados nem integrações externas obrigatórias.

## Tecnologias

- Python 3
- FastAPI 0.115.0
- Uvicorn 0.30.0
- Gunicorn 23.0.0
- python-dotenv 1.0.1

## Estrutura do projeto

```text
backend_cv/
├── app/
│   ├── __init__.py
│   ├── main.py           # Criação e configuração da aplicação
│   └── routes/
│       ├── __init__.py
│       └── health.py     # Endpoint de verificação de saúde
└── requirements.txt      # Dependências do projeto
```

## Requisitos

- Python 3.9 ou superior
- pip
- Ambiente virtual recomendado

## Executar localmente

1. Clone o repositório:

```bash
git clone https://github.com/XavierDelacth/backend_cv.git
cd backend_cv
```

2. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Inicie o servidor:

```bash
uvicorn app.main:app --reload
```

Por padrão, a API ficará disponível em:

```text
http://127.0.0.1:8000
```

Para executar com Gunicorn:

```bash
gunicorn app.main:app -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

## Endpoints

| Método | Endpoint | Resposta |
|---|---|---|
| `GET` | `/` | Confirmação de que a API está ativa |
| `GET` | `/api/healthz` | Estado de saúde da aplicação |
| `GET` | `/docs` | Documentação Swagger UI |
| `GET` | `/redoc` | Documentação ReDoc |

## Exemplos

Verificar se a API está ativa:

```bash
curl http://127.0.0.1:8000/
```

Resposta esperada:

```json
{
  "message": "CV API is running"
}
```

Verificar o estado da aplicação:

```bash
curl http://127.0.0.1:8000/api/healthz
```

Resposta esperada:

```json
{
  "status": "ok"
}
```

## Variáveis de ambiente

O projeto carrega o arquivo `.env`, caso exista, mas nenhuma variável é obrigatória no estado atual.

Exemplo opcional de `.env`:

```env
ENVIRONMENT=development
```

Não confirme arquivos `.env` contendo informações sensíveis no repositório.

## CORS

A configuração atual permite origens, métodos e cabeçalhos de qualquer origem:

```python
allow_origins=["*"]
allow_methods=["*"]
allow_headers=["*"]
```

Para produção, recomenda-se restringir `allow_origins` aos domínios reais do portfólio.

## Testes

O repositório ainda não possui uma suite de testes automatizados. Uma opção para adicionar testes é utilizar `pytest` e `httpx`:

```bash
pip install pytest httpx
pytest
```
