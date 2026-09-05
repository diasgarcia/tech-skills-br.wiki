Este documento descreve os comandos do projeto: coleta, importação no banco, relatórios e consumo dos dados.

## Trilha Padrão de Execução

Para uma rodada completa de coleta, execute os passos abaixo na ordem.

```mermaid
flowchart TD
    A["1. Coleta<br><code>python main.py</code><br>(Gupy, LinkedIn, Vagas.com, Trampos, Solides, GeekHunter, InfoJobs, Abler, Recrutei)"] --> B["2. Consolidação no SQLite<br><code>python scripts/import_csv.py</code>"]
    B --> C["3. Snapshot Seed<br><code>python scripts/export_seed.py</code>"]
    C --> D["4. Relatório Consolidado<br><code>python scripts/report_db.py</code>"]
```

### 1. Coleta (Portais Públicos)

Executa a busca nos 9 portais públicos (Gupy, LinkedIn, Vagas.com, Trampos.co, Solides, GeekHunter, InfoJobs, Abler e Recrutei):

```powershell
python main.py
```

### 2. Importação e Deduplicação no Banco de Dados

Lê os CSVs gerados em `output/`, resolve as datas de publicação, deduplica e insere ou atualiza as vagas no SQLite (`data/vagas.db`):

```powershell
python scripts/import_csv.py
```

### 3. Atualização do Snapshot Versionado

Exporta todas as vagas consolidadas do banco para `seed/vagas.csv`, que fica pronto para versionamento no GitHub:

```powershell
python scripts/export_seed.py
```

### 4. Relatório Estatístico Consolidado

Imprime o panorama geral no terminal, salva um relatório Markdown em `output/relatorio_banco_consolidado_AAAAMMDD_HHMMSS.md` e atualiza o snapshot `docs/relatorios/relatorio_banco_consolidado.md` com os gráficos PNG canônicos:

```powershell
python scripts/report_db.py
```

## Coleta Diária Automatizada

O cron-job.org dispara o workflow `daily_scraper.yml` três vezes ao dia, todos os dias (incluindo fins de semana), às 09:16, 14:16 e 19:16 (horário de Brasília). Cada execução:

1. Coleta as novas vagas de todas as fontes com `--no-enrich`, cada uma paginando até o seu limite natural.
2. Importa o histórico (`seed/vagas.csv`) e as novas vagas no SQLite do runner.
3. Enriquece as descrições pendentes (outras fontes primeiro, depois LinkedIn).
4. Reclassifica as áreas das vagas pendentes.
5. Exporta o snapshot e os JSON estáticos e publica o dashboard no Pages.

O dashboard e a API estática são atualizados a cada execução. Detalhes em [Automação e Deploy](Automacao-e-Deploy).

## Referência Detalhada de Comandos

### 1. `main.py` (Coleta e Mineração)

O `main.py` orquestra a coleta, o portão de relevância, o filtro de senioridade, a extração de tecnologias, a classificação por área e a exportação dos arquivos.

```text
Uso: python main.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--sources`** | Lista | `gupy vagas trampos linkedin solides geekhunter infojobs abler recrutei` | Portais a consultar. Opções: `gupy`, `vagas`, `trampos`, `linkedin`, `solides`, `geekhunter`, `infojobs`, `abler`, `recrutei`. |
| **`--terms`** | Lista | 40 termos nativos | Sobrescreve os termos de busca padrão (definidos em `scraper/config.py`). |
| **`--start-page`** | Int | `1` | Página inicial da busca por portal. Permite retomar coletas interrompidas. |
| **`--max-pages`** | Int | `15` | Teto de páginas navegadas por termo, por portal. Cada fonte tem seu próprio limite natural no código (`MAX_PAGES_PER_TERM`): vale o menor dos dois. |
| **`--page-size`** | Int | `100` | Vagas por página. A Gupy aceita no máximo 100. |
| **`--delay`** | Float | `1.5` | Segundos de espera entre requisições HTTP. |
| **`--output`** | Caminho | `./output` | Diretório dos arquivos CSV, relatórios e gráficos PNG. |
| **`--strict`** | Flag | `False` | Descarta títulos mistos como "Desenvolvedor Junior/Pleno". |
| **`--all-levels`** | Flag | `False` | Desativa o filtro de senioridade e coleta todos os níveis. |
| **`--keep-non-tech`** | Flag | `False` | Mantém vagas fora de tecnologia que o portão descartaria. |
| **`--no-charts`** | Flag | `False` | Não gera os gráficos PNG do Matplotlib. |
| **`--no-enrich`** | Flag | `False` | Não busca descrições do LinkedIn durante a coleta. |
| **`-v`, `--verbose`** | Flag | `False` | Habilita logs de depuração (nível `DEBUG`). |

#### Exemplos

```powershell
# Coleta de teste rápida, com 1 página e termos específicos:
python main.py --terms "engenheiro de dados junior" "analista de dados junior" --max-pages 1

# Coleta apenas na Gupy:
python main.py --sources gupy
```

### 2. `scripts/import_csv.py` (Carga Idempotente no Banco)

Espelha o CSV mais recente (ou um CSV específico) no banco de dados relacional.

Linhas que não passam no portão de relevância (`tech_gate` em `scraper/rules/areas.yml`) são ignoradas e contabilizadas como "Fora do escopo". Como o import é idempotente, reimportar o `seed/vagas.csv` com `--recriar` também remove do banco vagas antigas que deixaram de ser tech após um ajuste do portão. O id de cada vaga é restaurado a partir da coluna `db_id` do seed (ids estáveis entre runs).

```text
Uso: python scripts/import_csv.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--csv`** | Caminho | Último CSV em `output/` | CSV a importar. |
| **`--db`** | String | `data/vagas.db` | Caminho do banco SQLite. |
| **`--referencia`** | Data | Data do arquivo | Data âncora (`AAAA-MM-DD`) para resolver datas relativas ("Há 3 dias", "Ontem"). |
| **`--recriar`** | Flag | `False` | **Atenção:** apaga todas as tabelas e recria a base do zero antes de importar. |

#### Exemplos

```powershell
# Importa o CSV mais recente com data fixa de auditoria:
python scripts/import_csv.py --referencia 2026-08-12

# Importa um CSV específico:
python scripts/import_csv.py --csv output/vagas_20260812_100000.csv
```

### 3. `scripts/export_seed.py` (Snapshot Versionado)

Consolida o banco no arquivo `seed/vagas.csv`, o snapshot oficial para versionamento no GitHub.

```text
Uso: python scripts/export_seed.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--db`** | String | `data/vagas.db` | Caminho do banco SQLite. |
| **`--output`** | Caminho | `seed/vagas.csv` | CSV de destino. |

### 4. `scripts/report_db.py` (Relatório Estatístico Consolidado)

Analisa todas as vagas do banco e emite um relatório estatístico com percentuais, gráficos e tabelas. Ao final, também exporta os JSON estáticos do Pages.

```text
Uso: python scripts/report_db.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--db`** | String | `data/vagas.db` | Caminho do banco SQLite. |
| **`--no-export`** | Flag | `False` | Apenas exibe o resumo no terminal, sem salvar o arquivo `.md`. |
| **`--no-charts`** | Flag | `False` | Não gera os gráficos PNG. |

```powershell
python scripts/report_db.py
```

### 5. `scripts/export_pages_data.py` (JSON Estáticos do Pages)

Gera os arquivos JSON públicos que alimentam o site e servem como endpoints HTTP no GitHub Pages:

```powershell
python scripts/export_pages_data.py
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--output-dir`** | Caminho | `api/web` | Diretório de saída dos JSON. |

O `scripts/import_csv.py` e o `scripts/report_db.py` executam este comando automaticamente ao final.

### 6. `scripts/enrich_descriptions.py` (Descrições do LinkedIn)

Busca a descrição completa das vagas do LinkedIn que ainda estão pendentes (coletadas com `--no-enrich`). Vaga que responde 404 é marcada com `enrich_encerrada = 1` e não é tentada de novo.

```text
Uso: python scripts/enrich_descriptions.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--limit`** | Int | sem limite | Máximo de vagas a enriquecer na rodada. |
| **`--janela`** | Int | `30` | Só tenta vagas publicadas há no máximo N dias. |

### 7. `scripts/enrich_outras_fontes.py` (Descrições de outras fontes)

Busca a descrição completa das vagas pendentes de Vagas.com, Trampos, Gupy (descrições truncadas), GeekHunter e InfoJobs (snippet do card). Vaga que responde 404 é marcada com `enrich_encerrada = 1`.

```text
Uso: python scripts/enrich_outras_fontes.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--limit`** | Int | sem limite | Máximo de vagas a enriquecer na rodada. |
| **`--janela`** | Int | `30` | Só tenta vagas publicadas há no máximo N dias. |

### 8. `scripts/reclassify_areas.py` (Reclassificação de Áreas)

Reclassifica a área das vagas usando as regras atuais de `areas.yml`. O modo padrão reclassifica só as pendentes (área vazia, inválida ou `Outros/TI Geral`) que tenham descrição; `--todas` reclassifica todas as vagas com descrição.

```text
Uso: python scripts/reclassify_areas.py [OPÇÕES]
```

| Flag | Tipo | Padrão | Descrição |
| :--- | :--- | :--- | :--- |
| **`--todas`** | Flag | `False` | Reclassifica todas as vagas com descrição (padrão: só pendentes). |
| **`--db`** | Caminho | `data/vagas.db` | Caminho do SQLite. |

### 9. `scripts/reextract_all_skills.py` (Reextração de Skills)

Apaga todos os vínculos `vaga_tecnologia` e re-extrai as tecnologias de todas as vagas com o `skills.yml` atual. Útil depois de mudar a taxonomia:

```powershell
python scripts/reextract_all_skills.py
```

## Consumo da API JSON Estática (GitHub Pages)

Os dados consolidados são servidos gratuitamente, com CORS liberado, em `https://diasgarcia.github.io/tech-skills-br/`.

| Endpoint | Conteúdo |
| :--- | :--- |
| **`/api/resumo.json`** | KPIs, metadados e distribuições |
| **`/api/areas.json`** | Ranking das áreas técnicas |
| **`/api/tecnologias.json`** | Ranking de tecnologias e grupos |
| **`/api/vagas.json`** | Base completa de vagas estruturadas |

### Exemplos de Consumo

```powershell
# cURL:
curl -s https://diasgarcia.github.io/tech-skills-br/api/areas.json
```

```python
# Python (requests):
import requests

res = requests.get("https://diasgarcia.github.io/tech-skills-br/api/resumo.json")
dados = res.json()
print(f"Total de Vagas: {dados['metadados']['total_vagas']}")
```

## Como Explorar os Dados no DBeaver

1. Abra o DBeaver.
2. Clique em **Nova Conexão -> SQLite**.
3. No campo **Path**, selecione o arquivo `data/vagas.db` do projeto.
4. Clique em **Testar Conexão** e depois em **Concluir**.

### Consultas SQL Úteis

#### A. Top 20 Tecnologias Mais Demandadas

```sql
SELECT
    t.nome AS tecnologia,
    t.grupo,
    COUNT(vt.vaga_id) AS total_vagas,
    ROUND(COUNT(vt.vaga_id) * 100.0 / (SELECT COUNT(*) FROM vagas), 1) AS percentual_vagas
FROM tecnologias t
JOIN vaga_tecnologia vt ON t.id = vt.tecnologia_id
GROUP BY t.nome, t.grupo
ORDER BY total_vagas DESC
LIMIT 20;
```

#### B. Distribuição de Vagas por Macrorregião e Modalidade

```sql
SELECT
    regiao,
    workplace_type AS modalidade,
    COUNT(*) AS total_vagas
FROM vagas
GROUP BY regiao, workplace_type
ORDER BY regiao, total_vagas DESC;
```

#### C. Buscar Vaga por Empresa, Título ou Link

Troque os valores no topo pelos seus termos de busca. Use `NULL` nos campos que não quiser filtrar:

```sql
WITH busca(empresa, titulo, url) AS (
    -- Opcao 1: por empresa + titulo
    SELECT 'nava-technology-for-business-1', 'Analista de Suporte Técnico N1.5 Pleno', NULL
    -- Opcao 2: pelo link (deixe os outros NULL)
    -- SELECT NULL, NULL, 'analista-de-suporte-tecnico-n1-5-pleno-1'
)
SELECT
    v.id,
    v.title,
    v.company,
    v.area,
    v.seniority,
    v.location,
    v.workplace_type,
    v.published_date,
    v.url,
    COALESCE(GROUP_CONCAT(t.nome, ', '), '(nenhuma tecnologia)') AS tecnologias,
    v.description,
    v.enrich_encerrada
FROM vagas v
LEFT JOIN vaga_tecnologia vt ON vt.vaga_id = v.id
LEFT JOIN tecnologias t ON t.id = vt.tecnologia_id
JOIN busca b ON 1=1
WHERE (b.empresa IS NULL OR v.company COLLATE NOCASE LIKE '%' || b.empresa || '%')
  AND (b.titulo  IS NULL OR v.title   COLLATE NOCASE LIKE '%' || b.titulo  || '%')
  AND (b.url     IS NULL OR v.url LIKE '%' || b.url || '%')
GROUP BY v.id;
```

Se quiser buscar por um só campo, apague a linha do `WHERE` correspondente.

## Testes Automatizados

A suíte tem 369 testes e cobre classificadores, coletores, expressões regulares e banco de dados. Para executar:

```powershell
pytest
```

Para verificar a cobertura:

```powershell
pytest --cov=scraper --cov=api --cov-report=term-missing
```
