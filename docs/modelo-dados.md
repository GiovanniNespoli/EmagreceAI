# Modelo de dados (v4)

Diagrama: [diagramas/banco-v4.png](diagramas/banco-v4.png) (fonte editável: `banco-v4.drawio`, abre no draw.io).

Convenções: nomes em português, snake_case. `id` bigint (catálogo `nutriente` usa smallint). Tabelas mutáveis têm `criado_em` e `atualizado_em` (timestamptz). PK = chave primária, FK = estrangeira, UQ = único.

## Domínio: Alimentos

### `nutriente` (catálogo, seed)
| coluna | tipo | nota |
|---|---|---|
| id | smallint PK | |
| codigo | text UQ | ex.: `proteina_g` |
| nome | text | ex.: Proteína |
| unidade | enum `kcal\|g\|mg\|mcg` | |
| obrigatorio | boolean | true para kcal + macros |
| componente_tbca | text NULL | nome do componente na TBCA |
| campo_off | text NULL | ex.: `proteins_100g` |
| fator_off | numeric | conversão (OFF vem em g; g→mg = 1000) |
| ordem | smallint | |

Seed (32 linhas):
- **Obrigatórios:** energia_kcal, proteina_g, carboidrato_g (disponível), lipidios_g
- **Opcionais:** fibra_g, acucar_adicao_g, gord_saturada_g, gord_monoinsat_g, gord_poliinsat_g, gord_trans_g, colesterol_mg
- **Minerais:** sodio, potassio, calcio, magnesio, fosforo, ferro, zinco, cobre, manganes (mg), selenio (mcg)
- **Vitaminas:** vit_a_rae, vit_d, folato_dfe, vit_b12 (mcg); vit_e, vit_c, tiamina_b1, riboflavina_b2, niacina_b3, vit_b6 (mg)

### `alimento`
| coluna | tipo | nota |
|---|---|---|
| id | bigint PK | |
| origem | enum `tbca\|off\|manual` | |
| codigo_origem | text NULL UQ | TBCA: `C0113T`; OFF: EAN |
| nome | text | |
| grupo | text NULL | classe TBCA |
| marca | text NULL | OFF |

### `alimento_nutriente` (valores por 100 g)
PK (`alimento_id`, `nutriente_id`), `valor` numeric NOT NULL.
**Sem linha = sem informação** (nunca gravar 0 por falta de dado).

### `registro_alimento`
`id`, `alimento_id` FK, `data` date, `refeicao` enum NULL (café, almoço…), `gramas` numeric NOT NULL.

### `registro_alimento_nutriente` (snapshot)
PK (`registro_alimento_id`, `nutriente_id`), `valor` numeric NOT NULL = valor **da porção** no momento do registro.

### `padrao_refeicao` / `padrao_refeicao_item`
- `padrao_refeicao`: `id`, `nome` UQ (ex.: Café da manhã), `refeicao` enum NULL.
- `padrao_refeicao_item`: `id`, `padrao_refeicao_id` FK, `alimento_id` FK, `gramas` NOT NULL, `ordem`.

## Domínio: Exercícios

### `exercicio`
| coluna | tipo | nota |
|---|---|---|
| id | bigint PK | |
| origem | enum `compendium\|manual` | |
| codigo_compendium | char(5) NULL UQ | ex.: `01003` |
| categoria | text | Major Heading, em pt-BR |
| nome | text | pt-BR |
| descricao_original | text NULL | Activity Description (en) |
| met | numeric(4,1) NOT NULL | |

### `registro_exercicio`
| coluna | tipo | nota |
|---|---|---|
| id | bigint PK | |
| exercicio_id | FK | |
| data | date | |
| fonte_kcal | enum `met\|smartwatch` | |
| duracao_min | numeric NULL | |
| met_usado | numeric(4,1) NULL | |
| kcal_bruta | numeric NOT NULL | MET × kg × h |
| kcal_liquida | numeric NOT NULL | (MET − 1) × kg × h; usada no saldo |
| series, repeticoes | int NULL | informativo |
| carga_kg | numeric NULL | informativo |
| observacao | text NULL | |

### `padrao_treino` / `padrao_treino_item`
- `padrao_treino`: `id`, `nome` UQ (ex.: Treino A).
- `padrao_treino_item`: `id`, `padrao_treino_id` FK, `exercicio_id` FK, `ordem`, `duracao_min`, `series`, `repeticoes`, `carga_kg` (todos NULL).

## Domínio: Perfil

### `perfil`
`id`, `nome`, `sexo` enum `masculino|feminino`, `data_nascimento` date, `nivel_atividade` enum `sedentario|leve|moderado|alto|muito_alto`, `percentual_credito` numeric NOT NULL DEFAULT 70.

### `meta` (1:N com perfil)
`id`, `perfil_id` FK, `descricao` (ex.: perder 20 kg em 2027), `peso_inicial_kg`, `peso_alvo_kg`, `data_inicio`, `data_alvo`, `ativa` boolean, `kcal_diaria` numeric NOT NULL.

Índice único parcial (SQL manual na migration do Prisma):
```sql
CREATE UNIQUE INDEX meta_uma_ativa_por_perfil ON meta (perfil_id) WHERE ativa;
```

### `meta_nutriente` (alvo diário)
PK (`meta_id`, `nutriente_id`), `valor_alvo` numeric NOT NULL.

### `historico_corporal`
`id`, `perfil_id` FK, `data` date, `peso_kg` NOT NULL, `altura_cm` NULL, `criado_em`.

## Regras que o banco/serviço garantem

- Sem meta ativa → todo lançamento (alimento ou exercício) é rejeitado.
- Criar meta nova → a atual vira `ativa = false` na mesma transação.
- Registros **não** guardam FK para padrões (`padrao_*`).
- O peso usado no cálculo MET vem do último `historico_corporal`.
