# Conversa Estágios v2 — DESCONTINUADO

> **Status: inativo / deprecated desde novembro de 2026.**
> Este repositório não recebe mais manutenção e **não está em produção**.
> O sucessor é o [`projeto_extracao_dados_relatorios`](https://github.com/miklt/projeto_extracao_dados_relatorios),
> que é quem atende hoje em `https://estagiosv2.pcs.usp.br/conversa/`.

## O que era

Sistema web para "conversar" com os relatórios de estágio do curso de Engenharia
Elétrica (ênfase Computação) da Poli-USP, respondendo perguntas sobre empresas,
tecnologias e atividades sem expor dados pessoais dos estagiários e supervisores.

- **Backend:** FastAPI + SQLAlchemy ([backend/](backend/)), login por magic link
  restrito a e-mails `@usp.br` + JWT ([AUTHENTICATION.md](AUTHENTICATION.md)).
- **Chat:** [backend/app/agents/chat_agent.py](backend/app/agents/chat_agent.py).
  A intenção da pergunta é classificada por palavras-chave (refinada opcionalmente
  pelo `gpt-4o-mini` via Pydantic AI), mapeada para consultas SQL fixas e a
  resposta é montada por templates. Não há RAG; os embeddings existem no banco
  mas quase não são usados.
- **Banco:** PostgreSQL + pgvector (`relatorios`, `relatorio_embeddings`,
  `termos_tecnicos`, `relatorio_termos`, `users`, `magic_tokens`).
- **Dados:** 74 relatórios de 2025-2Q-3roAno-1 em
  [arquivos/json_saida/](arquivos/json_saida/), carregados pelos scripts em
  [scripts/](scripts/) (`init_database.py` → `import_json_to_db.py` →
  `populate_terms.py` → `generate_embeddings.py`).
- **Frontend:** React 19 + Vite ([frontend/](frontend/)).

Os demais documentos ([WARP.md](WARP.md), [README-Docker.md](README-Docker.md),
[docs/ModeloComponentes.md](docs/ModeloComponentes.md)) descrevem o estado do
projeto em out/2025 e foram mantidos apenas como registro histórico.

## Situação no servidor de produção (estagiosv2.pcs.usp.br)

Desativação em 27/11/2026:

- O último deploy foi há cerca de 13 meses; não havia nenhum container do
  projeto (nem parado).
- Removidos: o clone `~/dev/conversa-v2` (commit `abf24fc`, incluindo os
  `.env` com segredos) e as imagens Docker `conversa-v2_backend` e
  `conversa-v2_frontend`.
- **Mantido:** o volume `conversa_estagios_postgres_data` (~68 MB, banco
  antigo, sem container usando). Para apagar de vez:
  ```bash
  sudo docker volume rm conversa_estagios_postgres_data   # irreversível
  ```
- As rotas `/conversa/` e `/api/` do nginx (`pcs-repos-deploy/estagiosv1`)
  apontam para os containers `extracao-dados-*` do projeto sucessor.

## Se alguém for reaproveitar este código

Problemas conhecidos que ficaram sem correção:

- **Injeção de SQL:** o nome da empresa extraído da pergunta é interpolado
  diretamente no SQL (`ILIKE '{pattern}'`) em `get_activities_by_company`,
  `get_all_technologies_by_company` e `get_technologies_by_company_and_type`
  ([chat_agent.py](backend/app/agents/chat_agent.py)).
- A verificação de magic token percorre **todos** os tokens do banco fazendo
  bcrypt em cada um ([core/auth.py](backend/app/core/auth.py)).
- Endereços fixos no código: `http://200.144.245.12:8000` como fallback em
  [api.ts](frontend/src/services/api.ts) e
  [authService.ts](frontend/src/services/authService.ts); lista de CORS fixa em
  [config.py](backend/app/core/config.py).
- O `docker-compose.yml` monta `scripts/init.sql`, que não existe no repositório.
- `scripts/generate_embeddings.py` depende de `google-genai` e `python-dotenv`,
  que não estão em [requirements.txt](requirements.txt).
- Vários scripts de teste têm caminhos absolutos de outra máquina
  (`/Users/m/dev/conversa-v2`).
