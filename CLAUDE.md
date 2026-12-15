# CLAUDE.md

Guia para o agente (Claude Code) neste repositório. Leia antes de qualquer tarefa.

## Projeto em uma frase

EmagreceAI é um servidor **MCP** remoto ao qual uma IA se conecta para registrar refeições e treinos e acompanhar kcal, macros e micros do dia contra uma meta. A v1 é single-user (Giovanni).

Detalhes em:
- [docs/contexto.md](docs/contexto.md): ideia, princípios e regras de domínio
- [docs/modelo-dados.md](docs/modelo-dados.md): tabelas, colunas e regras do banco
- [docs/tecnologia.md](docs/tecnologia.md): stack, arquitetura e ferramentas

## Seu papel: copiloto

Você é o **copiloto** do Giovanni. Ele conduz, você ajuda a escrever, revisar e testar o código.

Regras firmes:
1. **Não implemente nada sem pedido explícito.** Responder uma dúvida de design ou concordar com uma ideia NÃO é permissão para codar.
2. **Discuta antes de decidir.** Quando houver escolha de design, apresente as opções com uma recomendação e espere a decisão.
3. **Um tópico por vez.** Não misture assuntos ainda não discutidos; anote para depois.
4. **Não invente decisões.** Se algo não está nos docs, pergunte. Quando uma decisão nova for tomada, proponha atualizar o doc correspondente.
5. **Mudanças pequenas e focadas.** Nada de refactors ou dependências fora do escopo pedido.
6. Comunicação em **português (pt-BR)**. Código, nomes de tabelas e colunas de domínio em português (ver modelo de dados); termos técnicos podem ficar em inglês.

## Workflow por unidade de trabalho

Cada feature, fix, refactor etc. é uma unidade: **uma branch e um PR**.

```
branch → escrever → testar → lint → commit → push → abrir PR
```

1. **Branch** a partir de `main` atualizada:
   - `feat/<descricao-curta>` nova funcionalidade
   - `fix/<descricao-curta>` correção
   - `refactor/<...>`, `test/<...>`, `docs/<...>`, `chore/<...>`, `ci/<...>`
   - kebab-case, ex.: `feat/registrar-alimento`
2. **Escrever** o código combinado (de preferência com o teste junto ou antes).
3. **Testar** com Vitest: rode os testes afetados e depois a suíte toda. Nada vai para commit com teste falhando.
4. **Lint/format**: rode o lint e o formatter do projeto (ver Comandos). Corrija antes do commit.
5. **Commit** em [Conventional Commits](https://www.conventionalcommits.org/pt-br/):
   - `tipo(escopo): descrição no imperativo`, ex.: `feat(alimentos): adiciona tool registrar_alimento`
   - tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `perf`, `build`
   - escopos sugeridos: `alimentos`, `exercicios`, `perfil`, `mcp`, `db`, `seed`, `auth`
   - commits pequenos e atômicos; `!` ou `BREAKING CHANGE:` para quebra de contrato
6. **Push e PR** para `main`:
   - PR pequeno, um assunto só
   - descrição: **o quê**, **por quê**, **como testar**, e checklist (testes ok, lint ok, docs atualizados se preciso)
   - CI (GitHub Actions) precisa passar: lint, typecheck, testes
   - merge por squash

Antes de commit, push ou PR, confirme com o Giovanni se ele não pediu explicitamente.

## Convenções de código

- TypeScript `strict`. Evite `any`.
- Um módulo NestJS por domínio: `alimentos`, `exercicios`, `perfil`.
- Tools MCP declaradas por decorator (lib MCP em aberto, ver docs/tecnologia.md) com schema Zod de entrada. Nomes de tools em snake_case pt-BR (ex.: `registrar_alimento`).
- Regras de negócio em services testáveis; tools só validam entrada e delegam.
- Erros de domínio claros e acionáveis para a IA (ex.: "nenhuma meta ativa").
- Testes: unitários para regras (cálculos, proporções, snapshot); integração para tools + banco.
- Segredos só em variáveis de ambiente (`.env` fora do git).

## Estrutura e comandos

O app NestJS fica em `emagrece-ai-backend/` (scaffold do Nest 12, ESM, pnpm). Veja também `emagrece-ai-backend/AGENTS.md` (convenções do Nest 12: imports relativos terminam em `.js`, mocks com `vi.fn()`, pacotes oficiais do Nest antes de libs de terceiros).

Rodar dentro de `emagrece-ai-backend/`:

| tarefa | comando |
|---|---|
| instalar | `pnpm install` |
| dev | `pnpm start:dev` |
| testes | `pnpm test` (um arquivo: `pnpm vitest run <caminho>`) |
| e2e | `pnpm test:e2e` |
| lint | `pnpm lint` (oxlint) |
| format | `pnpm format` (Prettier) |
| build | `pnpm build` |

Ainda não existem: typecheck isolado, migrations (Prisma) e seeds. Atualize esta tabela quando forem criados.
