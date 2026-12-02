# GoMech AI Service: contexto para o Claude Code

Serviço de IA do GoMech: FastAPI, sem banco de dados e sem estado, acessado **somente** pelo AI Gateway do backend (ADR-019). Faz parte do workspace `gomech` (repositório raiz). O contrato com o backend está em `docs/contratos/gateway-de-ia.md` da raiz, e a especificação em `docs/AI_SERVICE_SPECIFICATION.md`.

## Comandos

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt   # requirements-dev.txt sozinho não traz as dependências de runtime
ruff check app tests
pytest                                                   # a CI roda ruff + pytest
ENVIRONMENT=local uvicorn app.main:app --reload --port 8000   # /health, /docs
```

Configuração em `app/core/config.py` (ver `.env.example`). `DEFAULT_PROVIDER=mock` não tem custo e dá respostas determinísticas.

## Estrutura

```text
app/
├── api/router.py               # rotas /api/v1/ai/* e /health, /metrics
├── application/services.py     # orquestração por capacidade
├── domain/                     # schemas (pydantic), guardrails, exceções
├── core/                       # config, segurança (segredo de serviço), observabilidade
└── infrastructure/
    ├── isolation_guard.py      # garante que o serviço não acessa banco
    └── providers/              # base.py, factory.py, mock_provider.py, gemini_provider.py, openai_provider.py
```

## Regras

- **Sem banco, sem estado.** Tudo que o modelo precisa vem no request do backend.
- **A IA propõe, não decide.** Respostas que sugerem ação viram propostas que o backend guarda e um humano confirma.
- **Segredo de serviço** em `X-GoMech-Service-Auth`. O segredo público de desenvolvimento só vale com `ENVIRONMENT` local, development, dev ou test.
- **Nova capacidade ou mudança de schema:**
  1. Schema em `domain/schemas.py`.
  2. Método em `providers/base.py` e implementação no mock e no Gemini.
  3. Rota em `router.py` e serviço em `services.py`.
  4. Testes.
  5. Atualizar `docs/contratos/gateway-de-ia.md` na raiz e o adaptador do backend no mesmo ciclo.
- **Guardrails** (`domain/guardrails.py`) valem para toda capacidade: não remova checagens para "fazer funcionar".

## Estado real das capacidades (dez/2026)

No `gemini_provider.py`, só `chat` chama o modelo. Todas as outras (`diagnose`, `generate_quote`, `draft_message`, `summarize_work_order`, `recommend_maintenance`, `recommend_parts`, `generate_insights`, `assist_mechanic`, `search_video`, `extract_document`) delegam ao `fallback` mock. O `openai_provider.py` é um esqueleto.

Prioridade para virar modelo real (DP-005, roadmap semana 3): `generate_quote` e `draft_message`; depois `summarize_work_order`; depois `generate_insights` para o resumo diário do dono. Cada uma entra com teste e com custo por chamada registrado.

Estado da última verificação (02/12/2026): `ruff` limpo, 42 testes passando, `/health` respondendo.

## Git

Branch por tarefa (`feature/`, `fix/`, `chore/`, `docs/`), PR para `master`, Conventional Commits (`feat(ai): ...`). Depois do merge, atualize o ponteiro do submódulo na raiz.
