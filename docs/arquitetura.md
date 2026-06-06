# Arquitetura e decisões de design

Este documento detalha como as três peças do pipeline se encaixam e por que algumas
decisões foram tomadas.

## Visão geral

O sistema trata a documentação de dados como um **artefato versionável** que precisa de três
garantias: ser **criado** sem trabalho manual, **não se perder** ao longo do tempo, e estar
**sincronizado com o código** (dbt). Cada notebook cuida de uma dessas garantias.

A fonte de verdade é a tabela de controle `gold.__doc_controle.__doc_comentarios`. Tudo gira
em torno dela: a IA escreve nela, o monitoramento a reconcilia, e o sync a lê para alimentar
os YMLs do dbt.

## Notebook 01 — Geração com IA

- Usa o `information_schema` e a inspeção do `spark.table(...).schema` para descobrir colunas
  e seus tipos, e para detectar quais já têm comentário (que são puladas).
- O prompt pede uma descrição **técnica, curta (≤15 palavras) e em português**, no papel de
  um Engenheiro de Dados. Manter a descrição curta é proposital: comentário de coluna é
  metadado, não documentação longa.
- A geração roda em paralelo com `ThreadPoolExecutor` (10 chamadas simultâneas por padrão),
  com **retry + backoff exponencial** para absorver throttling/latência da IA.
- Cada resultado é (a) aplicado na tabela real via `ALTER TABLE ... COMMENT` e (b) salvo na
  tabela de controle via `MERGE` (idempotente).

**Por que `MERGE` e não `INSERT`?** Para que reexecuções atualizem o registro existente em
vez de duplicar, mantendo o histórico coerente.

## Notebook 02 — Monitoramento de drift

O notebook tira duas "fotografias" e as compara em memória (dicionários para busca O(1)):

- **Foto 1:** estado atual do catálogo (`information_schema.columns`).
- **Foto 2:** o que está salvo em `__doc_comentarios`.

A comparação classifica cada diferença em cinco categorias:

| Categoria | Significado | Ação |
|-----------|-------------|------|
| Comentário sumiu | tinha descrição salva, mas a tabela perdeu o metadado (ex.: `OVERWRITE`) | registra no log |
| Comentário alterado | descrição mudou no catálogo | atualiza a tabela de controle |
| Coluna dropada | coluna salva não existe mais, mas a tabela sim | remove da controle |
| Tabela dropada | a tabela inteira sumiu | remove da controle |
| Coluna nova | existe no catálogo mas não na controle | registra como pendente |

Tudo é gravado em `__doc_monitoramento_log` para auditoria. As ações de reconciliação são
isoladas em blocos `try/except` por item, então uma falha pontual não derruba a execução.

## Notebook 03 — Sync para o dbt

Esta é a peça mais elaborada porque o repositório dbt do mundo real é bagunçado: models com
YML próprio, models embutidos em `schema.yml` multi-model, duplicatas, models `ephemeral` em
`intermediate/`, e `column` (singular) onde deveria ser `columns`.

A estratégia:

1. **Indexação completa** do repo via Azure DevOps REST API (`recursionLevel=Full`),
   construindo índices de YMLs, SQLs e duplicatas.
2. **Resolução de caminho** com fallback: primeiro tenta colocar o YML ao lado do `.sql`;
   se não houver, usa o mapeamento `schema -> pasta` extraído do `dbt_project.yml`.
3. **Merge não-destrutivo** com `ruamel.yaml` (preserva formatação, aspas e comentários).
   Apenas o campo `description` é tocado.
4. **Commit em batches** (50 arquivos por commit, limite seguro da API) numa branch nova com
   timestamp, seguido de **abertura de PR automático**. Se nenhum commit der certo, a branch
   criada é deletada para não poluir o repo.

**Por que PR em vez de commit direto na main?** Para manter o humano no loop: a documentação
gerada/sincronizada passa por revisão antes de virar parte oficial do código.

## Considerações de segurança

- O PAT do Azure DevOps é lido via **Databricks Secrets**, nunca hardcoded.
- O `.gitignore` bloqueia `.env`, tokens e PATs.
- As queries de escrita escapam aspas simples; ver "Limitações conhecidas" no README para o
  plano de migração para queries parametrizadas.
