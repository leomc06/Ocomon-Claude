# ocomon-claude

Perguntas em linguagem natural sobre os tickets do OcoMon. Python + API do Claude: o modelo escolhe as
ferramentas (tool use), lê os resultados e redige a resposta. É uma reescrita do zero do projeto
`mcp-teste-llm2-tickets` (Node), que não é alterado por este.

Somente leitura: nenhuma ferramenta cria, altera ou fecha tickets.

## Rodando

```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
cp .env.example .env        # troque cada "troque" (ver Configuração abaixo)
.venv/bin/python -m app.main            # http://127.0.0.1:3100
.venv/bin/python -m app.cli "Me fale sobre o ticket 4830"   # sem servidor, pelo terminal
```

## Configuração (`.env`)

No `.env.example` todas as variáveis vêm com `troque`. No seu `.env`, substitua cada uma pelo valor real
ou apague a linha para usar o padrão. Não deixe `troque` em nenhuma: nos campos numéricos o servidor
recusa o valor, e nos demais ele seria usado como se fosse real.

| Variável | Padrão | Para quê |
|---|---|---|
| `TICKETS_API_BASE_URL` | preencher | Endereço da API HTTP de tickets. |
| `TICKETS_API_TOKEN`, `TICKETS_API_LOGIN`, `TICKETS_API_APP` | preencher | Acesso à API de tickets. |
| `TICKETS_API_TIMEOUT_MS` | `10000` | Tempo de cada chamada à API de tickets. |
| `TICKETS_API_METADATA_CACHE_TTL_MS` | `300000` | Cache dos catálogos. |
| `TICKETS_API_FAN_OUT_CONCURRENCY` | `5` | Páginas buscadas em paralelo. |
| `ANTHROPIC_API_KEY` | preencher | Obrigatória; o servidor não sobe sem ela. |
| `ANTHROPIC_MODEL` | `claude-haiku-5-5` | Modelo usado. |
| `ANTHROPIC_TIMEOUT_MS` | `60000` | Tempo de cada chamada ao Claude. |
| `ANTHROPIC_EFFORT` | vazio | Opcional (`low`…`max`); fora do `.env.example`, vazio usa o padrão do modelo. |
| `AGENT_HOST` | `127.0.0.1` | Onde o servidor escuta. |
| `AGENT_PORT` | `3100` | Porta do servidor. |
| `AGENT_REQUEST_TIMEOUT_MS` | `300000` | Tempo máximo de uma consulta. |
| `AGENT_MAX_CONCURRENT_REQUESTS` | `1` | Consultas simultâneas. |
| `AGENT_RATE_LIMIT_WINDOW_MS` | `60000` | Janela do limite por IP. |
| `AGENT_RATE_LIMIT_MAX_REQUESTS` | `30` | Consultas por IP dentro da janela. |

## Como funciona

```
pergunta ──► POST /api/ia/consultar-os ──► Agent (app/agent.py)
                                            └─ loop: Claude ─► tool_use ─► app/tools/* ─► API de tickets
                                                     ▲              │ tool_result
                                                     └──────────────┘  (até responder em texto)
```

- `app/tickets_api.py` — cliente da API (retry, páginas em paralelo, cache de catálogos e de consultas).
- `app/catalog.py` — resolução de nomes (exato, parcial ancorado, variação de gênero; ambíguo lista candidatos) e regras de negócio (aberto = sem fechamento e não cancelado).
- `app/tools/` — as ferramentas: `listar_catalogo`, `buscar_usuarios_por_nome`, `buscar_ticket_por_numero`,
  `listar_tickets`, `listar_tickets_vencidos`, `buscar_tickets_por_texto`, `resumo_tickets`,
  `resumo_operacional_tickets`, `analisar_carga_operador`, `analisar_atividade_cliente`.
  Cada uma declara os argumentos com pydantic; o schema enviado ao Claude sai do mesmo modelo.
- `app/prompts.py` — instruções em português (somente leitura, dados só das ferramentas, datas relativas).
- `app/presentation.py` — visão pedida na pergunta (tabela/barras/proporção) e chips de refinamento.
- `app/main.py` — FastAPI, limites, auditoria (uma linha JSON por requisição), cabeçalhos de segurança.
- `web/` — chat sem build: Markdown próprio (sem `innerHTML`), visões Texto/Tabela/Barras/Pizza/Proporção,
  CSV, PDF (impressão da resposta) e chips.

Decisões: o texto de um ticket é tratado como dado (nunca instrução); a conversa guarda só pergunta + resposta
(e, num rodapé interno, os filtros usados) para perguntas de acompanhamento; os gráficos usam a paleta validada
da skill `dataviz` (pizza com até 6 fatias, o resto em "Outros"; "proporção" é a barra segmentada).

## Testes

```bash
.venv/bin/pytest -q                                              # Python, tudo mockado
node --test tests/js/markdown.test.mjs tests/js/tables.test.mjs  # frontend (funções puras)
.venv/bin/python scripts/integration.py [N|all]                  # real: gasta tokens; sem argumento roda só o caso 1
```
