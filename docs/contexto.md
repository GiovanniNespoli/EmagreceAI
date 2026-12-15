# Contexto do projeto

## Ideia

EmagreceAI é um servidor **MCP** para apoiar o emagrecimento. Uma IA (na v1, o Claude Code) se conecta a ele e, conversando com o usuário, registra o que ele comeu e os treinos que fez. O servidor guarda tudo e responde quanto foi consumido e gasto no dia (kcal, macros e micros) contra a meta ativa.

- **v1 single-user** (Giovanni). Sem multiusuário, sem OAuth.
- **Doenças ficam fora da v1.**

## Princípio: simples, mas escalável

**A IA faz o trabalho pesado; o app fica enxuto.**

A IA:
- converte medidas caseiras em gramas ("1 colher de sopa de arroz" → 25 g) e padroniza ml/g;
- resolve sinônimos e escolhe a variante certa do alimento ou exercício;
- estima a duração de um treino a partir de séries, repetições e descanso;
- formata kcal do smartwatch;
- calcula metas (Mifflin-St Jeor × fator de atividade − déficit, DRIs) **quando o usuário pedir** e envia os valores prontos.

O app:
- valida a entrada, calcula proporções (valores por 100 g × gramas), aplica regras e grava;
- não faz conversão de unidades, busca fuzzy nem cálculo de metas.

## Alimentos

- Tabela universal `alimento`, semeada com a **TBCA 7.3** (USP). Cada alimento tem `origem`: `tbca`, `off` ou `manual`.
- Fluxo de busca:
  1. procura na tabela local;
  2. se não achar, busca no **Open Food Facts Brasil** (API) e salva o resultado na tabela (`origem = off`);
  3. se falhar, o MCP devolve erro e a IA envia os dados nutricionais manualmente (`origem = manual`).
- **Obrigatórios em toda fonte:** kcal, proteína, carboidrato e gordura. Faltou algum → é como "não encontrado" (vai para o próximo passo do fluxo).
- **Opcionais:** fibra, açúcar de adição e micronutrientes. Micro ausente **nunca dispara o fallback**.
- Micro ausente = **sem informação** (nenhuma linha / null), **nunca 0**. A resposta do MCP traz um aviso listando os micros ausentes, e o usuário pode completá-los depois (tool de update).
- Registrar um alimento grava um **snapshot** dos nutrientes da porção, para o histórico não mudar se o alimento for corrigido depois.

### Refeições padrão
- Um padrão (ex.: "Café da manhã") tem itens (alimento + gramas). O total é calculado, não armazenado.
- Usar um padrão **copia** os itens como registros individuais, que podem ser ajustados naquele uso. Os registros não guardam vínculo com o padrão.

## Exercícios

- Tabela universal `exercicio`, semeada com o **Compendium of Physical Activities 2024** (MET por atividade). `origem`: `compendium` ou `manual`.
- A IA escolhe o exercício e manda **a duração** (ou a estimativa) **ou a kcal do smartwatch**.
- Cálculo por MET, com o peso do último registro de `historico_corporal`:
  - `kcal_bruta = MET × peso_kg × horas`
  - `kcal_liquida = (MET − 1) × peso_kg × horas`
- O **saldo usa a líquida**; a bruta é informativa (comparar com smartwatch).
- **Crédito do exercício:** só `percentual_credito` (padrão 70%) da kcal líquida volta para o saldo do dia. Configurável no perfil.

### Treinos padrão
Mesmo modelo das refeições padrão: itens copiados para registros, sem vínculo.

## Perfil e metas

- `perfil`: dados do usuário (sexo, nascimento, nível de atividade, % de crédito).
- `meta`: objetivo amplo de longo prazo (ex.: "perder 20 kg até o fim de 2027"), com peso inicial/alvo, datas e o **alvo diário** (`kcal_diaria` + alvos de macros/micros em `meta_nutriente`).
- A meta é **definida manualmente** (a IA pode calcular e sugerir os valores).
- **Sem meta ativa, nenhum lançamento é aceito** (alimento ou exercício): o MCP retorna erro.
- **Criar uma meta nova inativa a atual.** Só existe uma meta ativa por perfil (índice único parcial).
- `historico_corporal`: registros de peso e altura ao longo do tempo.

## Saldo do dia (referência)

```
consumido = Σ kcal dos registros de alimento do dia
credito   = Σ kcal_liquida dos exercícios do dia × percentual_credito / 100
restante  = meta.kcal_diaria − consumido + credito
```
O mesmo vale por nutriente: total do dia vs `meta_nutriente.valor_alvo`.

## Tópicos ainda não discutidos

- Lista final de tools MCP (nomes, entradas e respostas).
- Estrutura de pastas do projeto.

Discuta esses tópicos com o Giovanni antes de implementar.
