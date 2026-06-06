# Documentação Automática de Colunas no Unity Catalog com IA

Pipeline que **gera, monitora e versiona** a documentação de colunas de tabelas no
**Databricks Unity Catalog** usando um modelo **Claude**. Em vez de documentar centenas
de colunas à mão, o sistema lê os metadados das tabelas, gera descrições técnicas com IA,
mantém um catálogo de documentação sempre fiel ao estado real do data warehouse e propaga
essas descrições de volta para o código (**dbt**) via Pull Request automático.

> Projeto desenvolvido originalmente em produção numa empresa de telecom e adaptado aqui
> como versão open-source. Todos os dados, nomes de tabelas e credenciais reais foram
> removidos e substituídos por exemplos fictícios.

---

## O problema

Num data warehouse de centenas de tabelas e milhares de colunas, a documentação quase nunca
acompanha a evolução do schema. O resultado é o de sempre: colunas sem descrição, glossário
desatualizado, ninguém sabe ao certo o que `flag_status_2` significa, e a documentação que
existe se perde quando uma tabela é recriada com `OVERWRITE`.

Documentar isso manualmente não escala. E mesmo quando alguém documenta, não há garantia de
que a descrição vai sobreviver ao próximo deploy.

## A solução

Três notebooks Databricks que, juntos, formam um ciclo fechado de documentação:

| # | Notebook | O que faz |
|---|----------|-----------|
| 01 | `geracao_descricoes_ia` | Varre o catálogo, encontra colunas sem comentário e gera descrições técnicas curtas com Claude. Aplica o comentário na tabela e registra numa tabela de controle. |
| 02 | `monitoramento_gold` | Compara o estado atual do catálogo com a documentação salva e detecta drift: comentários que sumiram, colunas/tabelas dropadas, colunas novas sem documentação. Reconcilia e gera log de auditoria. |
| 03 | `sync_yml_devops` | Propaga as descrições da tabela de controle para os arquivos `.yml` dos models dbt no Azure DevOps, fazendo merge não-destrutivo e abrindo um Pull Request automático. |

## Arquitetura

```mermaid
flowchart TD
    UC[(Unity Catalog<br/>camada Gold)]
    CTRL[(Tabela de controle<br/>__doc_comentarios)]
    IA[Claude via ai_query]
    LOG[(Log de auditoria<br/>__doc_monitoramento_log)]
    DBT[Repo dbt<br/>Azure DevOps]
    PR[Pull Request automático]

    UC -->|01: lê colunas sem comentário| IA
    IA -->|descrição gerada| UC
    IA -->|registra| CTRL

    UC -->|02: fotografia atual| MON{Compara estados}
    CTRL --> MON
    MON -->|reconcilia| CTRL
    MON -->|registra eventos| LOG

    CTRL -->|03: merge das descriptions| DBT
    DBT --> PR
```

**Fluxo em uma frase:** a IA documenta o catálogo (01), o monitoramento garante que a
documentação não se perca (02), e o sync leva tudo de volta para o código versionado (03).

## Stack

- **Python** (PySpark, `concurrent.futures` para paralelismo, `ruamel.yaml`, `requests`)
- **Databricks** — notebooks, Unity Catalog, Delta, Volumes, `ai_query`
- **Claude** servido via **Databricks Foundation Model APIs** (`ai_query`)
- **dbt** — modelagem da camada Gold (arquivos `.yml`)
- **Azure DevOps** — versionamento e abertura de PR via REST API

## Como rodar

### Pré-requisitos

- Workspace Databricks com **Unity Catalog** habilitado
- Acesso a um endpoint de modelo Claude via `ai_query` (Foundation Model APIs) — ajuste a
  variável `MODELO_IA` no notebook `01` para o endpoint disponível no seu workspace
- Para o notebook `03`: um repositório dbt no **Azure DevOps** e um **PAT** com permissão
  de leitura/escrita de código e criação de PR

### Configuração de segredos (notebook 03)

O PAT **nunca** deve ser hardcoded. Configure um scope de Databricks Secrets:

```bash
databricks secrets create-scope azure_devops
databricks secrets put-secret azure_devops pat
# cole o token quando solicitado
```

O notebook lê o segredo assim:

```python
PAT = dbutils.secrets.get(scope="azure_devops", key="pat")
```

Veja `.env.example` para a lista completa de variáveis a ajustar.

### Execução

1. Importe os arquivos de `notebooks/` no seu workspace Databricks. Cada notebook está
   disponível em dois formatos: `.py` (notebook-source Databricks, ótimo para diff no Git e
   import direto) e `.ipynb` (abre no Jupyter/VS Code e renderiza no GitHub). Use o que preferir.
2. Rode **`01_geracao_descricoes_ia`** para popular a documentação. Ajuste `CATALOGO` e,
   opcionalmente, `SCHEMA_ALVO` para limitar a um schema.
3. Agende **`02_monitoramento_gold`** (ex.: diariamente, via Databricks Workflows) para
   detectar e reconciliar drift.
4. Rode **`03_sync_yml_devops`** quando quiser propagar as descrições para o dbt e abrir o PR.

> Idempotência: o notebook 01 pula colunas que já têm comentário, então pode ser executado
> repetidamente sem retrabalho nem custo de IA desnecessário.

## Exemplo de output

**Geração (notebook 01):**

```
10:42:01 [INFO] Acessando schema: vendas | Encontradas 12 tabela(s)
10:42:03 [INFO]   ✅ [NOVO] vendas.fato_pedidos.valor_total: Valor monetário total do pedido, somando itens e frete.
10:42:03 [INFO]   ✅ [NOVO] vendas.fato_pedidos.data_pedido: Data em que o pedido foi registrado no sistema.
10:42:04 [INFO]   ✅ [NOVO] vendas.dim_cliente.id_cliente: Identificador único do cliente na dimensão.
...
============================================================
Processo concluído!
  - Novas descrições geradas:     1.284
  - Colunas já prontas (puladas): 3.901
  - Erros encontrados:            2
============================================================
```

**Monitoramento (notebook 02):**

```
📊 RESUMO DA EXECUÇÃO
   ⏰ 2025-01-15 03:00:12
============================================================
   📝 Comentários alterados:      4
   ⚠️  Comentários que sumiram:    11
   🗑️  Colunas dropadas:           2
   💀 Tabelas dropadas:            1
   ➕ Colunas novas (pendentes):   7
============================================================
```

**YML gerado/atualizado (notebook 03):**

```yaml
version: 2
models:
  - name: fato_pedidos
    description: Tabela fato com um registro por pedido realizado.
    columns:
      - name: valor_total
        data_type: decimal(18,2)
        description: Valor monetário total do pedido, somando itens e frete.
      - name: data_pedido
        data_type: date
        description: Data em que o pedido foi registrado no sistema.
```

## Estrutura do repositório

```
documentacao-automatica-unity-catalog/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── .env.example
├── notebooks/
│   ├── 01_geracao_descricoes_ia.py     # gera descrições com IA
│   ├── 02_monitoramento_gold.py        # detecta e reconcilia drift
│   └── 03_sync_yml_devops.py           # sync para o dbt + PR automático
└── docs/
    └── arquitetura.md                  # detalhamento da arquitetura e decisões
```

## Limitações conhecidas / próximos passos

Esta versão reflete o projeto como ele roda em produção. Pontos que valem evolução:

- **SQL via f-strings:** as queries de escrita usam interpolação de strings com escape de
  aspas simples. Funciona para o caso de uso (textos gerados/curados), mas o ideal é migrar
  para queries parametrizadas / DataFrame API para eliminar qualquer risco de injeção.
- **Dependência do `ai_query`:** a geração usa o Claude servido pelo Databricks. Dá para
  adaptar facilmente para o **Anthropic Python SDK** caso você queira chamar a API do Claude
  diretamente (controle fino de parâmetros, fallback de modelo, etc.).
- **Custo de IA:** não há cache semântico entre colunas parecidas — cada coluna nova gera
  uma chamada. A idempotência mitiga reprocessamento, mas há espaço para deduplicação.

## Licença

[MIT](LICENSE)
