# Tecnologia

Stack decidida para a v1.

| Camada | Escolha | Observação |
|---|---|---|
| Linguagem | TypeScript (strict) | |
| Framework | NestJS 12 (ESM, pnpm) | um módulo por domínio: `alimentos`, `exercicios`, `perfil` |
| MCP | `@rekog/mcp-nest` sobre o SDK oficial (`@modelcontextprotocol/sdk`) | tools com decorator `@Tool` + schema Zod. **Em aberto:** o Nest 12 tem o pacote oficial `@nestjs/mcp`; avaliar antes de instalar |
| Validação | Zod | entrada das tools |
| ORM | Prisma | o índice único parcial de `meta` vai como SQL manual na migration |
| Banco | PostgreSQL | |
| Hospedagem | Railway | servidor + Postgres gerenciado |
| Transporte | Streamable HTTP (remoto), endpoint `/mcp` | |
| Autenticação | Bearer token fixo (v1) | OAuth 2.1 depois, para claude.ai e outras IAs |
| Fontes externas | Open Food Facts Brasil via `fetch` | TBCA e Compendium entram por seed |
| Testes | Vitest | |
| Lint/format | Biome (decidido) | **Em aberto:** o scaffold veio com oxlint + Prettier; decidir se mantém ou troca por Biome |
| CI | GitHub Actions | lint, typecheck, testes em todo PR |

## Cliente

A v1 conecta só com o **Claude Code**:

```bash
claude mcp add --transport http emagreceai <url>/mcp \
  --header "Authorization: Bearer <token>"
```

## Arquitetura (visão geral)

```
Claude Code ──HTTP (Bearer)──▶ /mcp (NestJS + mcp-nest)
                                  ├─ AlimentosModule  ──▶ OFF API (fallback)
                                  ├─ ExerciciosModule
                                  └─ PerfilModule
                                        │
                                     Prisma ──▶ PostgreSQL (Railway)
```

- Cada módulo: tools MCP (camada fina) → service (regras) → Prisma.
- O guard de autenticação valida o bearer token antes de qualquer tool.

## Dados de referência (seeds)

Scripts de seed, versionados, idempotentes:
- **TBCA 7.3** (USP): não tem API; importada por script para `alimento` + `alimento_nutriente` com `origem = tbca`. Licença CC BY-NC-ND, aceita para uso pessoal na v1.
- **Compendium of Physical Activities 2024**: importado para `exercicio` com `origem = compendium` (código, categoria e nome em pt-BR, descrição original em inglês, MET).
- **Catálogo `nutriente`**: 32 linhas fixas (ver [modelo-dados.md](modelo-dados.md)).

## Variáveis de ambiente (previstas)

- `DATABASE_URL`: conexão Postgres
- `MCP_AUTH_TOKEN`: token bearer da v1
- `PORT`

## Pontos em aberto

- `@rekog/mcp-nest` vs `@nestjs/mcp` (oficial do Nest 12).
- Biome vs oxlint + Prettier (que vieram no scaffold).
