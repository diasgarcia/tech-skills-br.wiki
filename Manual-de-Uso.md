# Manual de uso

Execute os comandos na raiz do repositório. Comandos de coleta e enriquecimento consultam sites reais. Exportação local não publica arquivos.

## Preparar o ambiente

Use Python 3.12 ou mais recente. Os testes da interface também usam Node.js.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev,export,publish]"
```

Para apenas coletar, basta `python -m pip install -e .`. Os grupos opcionais são `dev` para testes e lint, `export` para Parquet e `publish` para Kaggle. A publicação da release usa o GitHub CLI (`gh`) autenticado. Também há um ambiente pronto em `.devcontainer/` (Python 3.12, Node.js 22, `gh`, `sqlite3`, `jq` e `git-lfs`) para abrir o projeto via **Reopen in Container**.

## Atualizar código e baixar o banco

`git pull` atualiza o código, não o banco. Feche o DBeaver e faça backup das alterações locais antes de baixar: o download substitui o arquivo de destino.

```powershell
git pull --ff-only origin main
python scripts/release_snapshot.py download --allow-legacy
```

O download consulta o repositório privado de snapshots configurado em `SNAPSHOT_REPO` (via `gh` autenticado ou `SNAPSHOT_REPO_TOKEN`), valida o snapshot e registra sua origem em `data/snapshot-base.json`. `--allow-legacy` aceita releases antigas sem manifesto; não desativa a validação quando há manifesto. Para usuários externos, o dataset derivado (15 colunas em Parquet, sem `description`) fica público no Kaggle e no Hugging Face; o corpus bruto completo (`vagas.db`) pode ser solicitado para fins acadêmicos mediante assinatura de termo de confidencialidade e uso de dados (NDA) pelo e-mail `272207@unifio.edu.br`.

Os comandos de banco aceitam `--db`. Sem essa opção, a resolução usa `DATABASE_URL`, depois `VAGAS_DB` e, por fim, `data/vagas.db`. Leitores e comandos de manutenção exigem um banco existente.

## Fazer uma coleta

A rodada padrão consulta dez fontes. O comando abaixo pode demorar:

```powershell
python main.py --no-enrich
```

Para uma coleta curta, com saída separada:

```powershell
python main.py --sources gupy --terms "desenvolvedor junior" --max-pages 1 --page-size 20 --no-enrich --output output/test-gupy
```

O comando faz chamadas reais. Ele não importa vagas no SQLite nem publica dados. Limitar páginas não garante tempo máximo.

### Opções de main.py

| Opção | Padrão | Função |
| --- | --- | --- |
| `--sources` | Todas as dez fontes | Seleciona gupy, vagas, trampos, linkedin, solides, geekhunter, infojobs, abler, recrutei ou jobbol. |
| `--terms` | Termos de coletores.yml | Substitui os termos de busca. Algumas fontes usam listagens ou filtros próprios. |
| `--start-page` | 1 | Define a página inicial nas fontes que usam essa paginação. |
| `--max-pages` | 15 | Define o teto de páginas; também vale o limite interno da fonte. |
| `--page-size` | 100 | Define o lote quando suportado. Gupy limita a 100; Jobbol, a 50. |
| `--abler-days` | 1 | Amplia a janela de lastmod no sitemap da Abler. |
| `--recrutei-full` | Desativado | Usa a listagem de anúncios ativos da Recrutei. |
| `--jobbol-days` | 3 | Define a janela de publicação da Jobbol, em dias. |
| `--sequencial` | Desativado | Consulta as fontes uma após a outra. |
| `--source-delay FONTE SEGUNDOS` | Matriz por fonte | Substitui o intervalo de uma fonte. Pode ser repetido. |
| `--delay` | 1,0 | Intervalo de fallback para fontes fora da matriz. |
| `--output` | output | Define a pasta de saída. |
| `--strict` | Desativado | Descarta títulos mistos, como Júnior/Pleno. |
| `--all-levels` | Desativado | Desativa o filtro local de senioridade; filtros nativos ainda podem limitar a fonte. |
| `--keep-non-tech` | Desativado | Mantém resultados que o filtro de relevância descartaria. |
| `--no-enrich` | Desativado | Não busca detalhes do LinkedIn durante a coleta. |
| `--quality-gate` | Desativado | Ativa as proteções de qualidade usadas na automação. |
| `--state-db` | Nenhum | Banco SQLite existente (somente leitura) para janela dinâmica, IDs conhecidos e retomada de termos do LinkedIn. |
| `--verbose` ou `-v` | Desativado | Habilita logs detalhados. |

`--no-enrich` não bloqueia toda a rede nem os detalhes necessários dos outros coletores. Os comandos atuais não usam `--no-charts`.

O LinkedIn usa janela dinâmica de 8h, 12h ou 24h quando recebe `--state-db` (ampliando para 48h ou até 72h após um ou mais dias sem coleta saudável; sem `--state-db`, usa 24h). O InfoJobs usa últimos três dias. Essas janelas não são alteradas por `--max-pages`.

### Jobbol

```powershell
python main.py --sources jobbol --terms "desenvolvedor junior" --max-pages 1 --page-size 5 --jobbol-days 30 --no-enrich --output output/test-jobbol
```

A descrição completa entra na coleta. Para ampliar a janela inicial, use `--jobbol-days 365`. Isso só consulta anúncios ativos disponíveis; não recupera anúncios encerrados.

Na rodada padrão, as quatro buscas nativas vêm de `coletores.yml`. O filtro de anunciantes intermediários vale para todas as fontes. Ele exclui republicações apenas quando a fonte própria também está selecionada e mantém os anúncios coletados na própria fonte. Consulte [Arquitetura](Arquitetura).

## Consolidar a rodada

O importador sem `--csv` lê o arquivo de vagas mais recente em `output/`. Para evitar importar um teste por engano, prefira informar o arquivo exato.

```powershell
python scripts/import_csv.py --csv output/vagas_AAAAMMDD_HHMMSS.csv
python scripts/enrich_outras_fontes.py --summary-json data/enrich-outras.json
python scripts/enrich_descriptions.py --summary-json data/enrich-linkedin.json
python scripts/reclassify_areas.py
```

Substitua o nome do CSV pelo arquivo real. A importação insere ou atualiza por fonte e identificador externo. Ela aplica o recorte de data e o filtro de relevância. Não é uma deduplicação global de todo o banco.

`--referencia AAAA-MM-DD` define a data de referência para datas relativas. `--db` seleciona outra base.

**Não use --recriar na base de trabalho.** A opção apaga e recria as tabelas. Um CSV não contém todo o histórico e os estados internos necessários para restaurar a base atual.

A importação não regenera os JSON automaticamente. Use o exportador explícito abaixo.

## Enriquecer descrições

LinkedIn:

```powershell
python scripts/enrich_descriptions.py --limit 10 --summary-json data/enrich-linkedin.json
```

Outras fontes:

```powershell
python scripts/enrich_outras_fontes.py --fonte infojobs --limit 10 --summary-json data/enrich-infojobs.json
```

`enrich_outras_fontes.py` aceita vagas, trampos, gupy, geekhunter e infojobs. A janela padrão é de 30 dias e pode ser alterada com `--janela`. `--forcar` revisa casos já resolvidos conforme a fonte; não é uma revisão irrestrita de todos os registros.

`enrich_descriptions.py` aceita `--limit`, `--db` e `--summary-json`. Ele não tem a opção `--janela`.

Os diagnósticos mostram tentadas, enriquecidas, indisponíveis, removidas, pendentes, falhas e motivos. Uma descrição curta não prova falha se esse é o texto completo do portal.

`enrich_encerrada` indica tentativa resolvida, não encerramento de candidaturas. Consulte [Modelo de Dados](Modelo-de-Dados).

## Reaplicar regras sem coleta

Faça backup e confira as mudanças antes de publicar.

Para habilidades, primeiro simule:

```powershell
python scripts/reextract_all_skills.py --db data/vagas.db --dry-run
```

Depois, se a diferença for adequada:

```powershell
python scripts/reextract_all_skills.py --db data/vagas.db
```

O script sincroniza os vínculos de todas as vagas com o título e a descrição salvos. Usa uma transação única. Não faz chamadas aos portais e não roda globalmente em cada coleta diária.

Para áreas e modalidade do LinkedIn:

```powershell
python scripts/reclassify_areas.py --db data/vagas.db --todas
python scripts/reclassify_workplaces.py --db data/vagas.db
```

Esses dois comandos gravam alterações; não são simulações. Sem `--todas`, a reclassificação de áreas trata só pendências com descrição.

## Gerar saídas locais

```powershell
python scripts/export_seed.py
python scripts/report_db.py
python scripts/export_pages_data.py
python scripts/build_pages.py
python scripts/export_readme_charts.py --output-dir _site/assets
python scripts/export_kaggle.py --export-only
```

| Comando | Saída |
| --- | --- |
| export_seed.py | seed/vagas.csv, exportação de compatibilidade ignorada pelo Git. |
| report_db.py | Markdown em output e docs/relatorios/relatorio_banco_consolidado.md. |
| export_pages_data.py | resumo.json, areas.json, tecnologias.json, vagas.json e vagas-recentes.json em site/api. |
| build_pages.py | Site estático em _site. |
| export_readme_charts.py | Três SVG no diretório informado. |
| export_kaggle.py --export-only | Um vagas.parquet local, sem upload. |

`report_db.py --no-export` exibe o resumo sem gravar Markdown. `--dia AAAA-MM-DD` seleciona o dia do resumo de entradas. Ele não gera os gráficos antigos nem exporta JSON.

## Publicar sem nova coleta

Antes de publicar, confirme que não há outro escritor da mesma release. A trava dos Actions não bloqueia o computador local.

```powershell
python scripts/release_snapshot.py publish --allow-legacy
python scripts/export_kaggle.py
```

A publicação da release usa a origem registrada no download. Ela prepara SQLite e CSV da mesma cópia e confere os hashes. Não substitua esse fluxo por upload com `--clobber`.

O Kaggle precisa de `KAGGLE_API_TOKEN` e das dependências de exportação e publicação. Não coloque credenciais no Git ou na wiki. Falha no Kaggle não desfaz a release.

Para atualizar o site ou repetir só a réplica, use os workflows descritos em [Automação e Deploy](Automacao-e-Deploy). Não é necessário coletar novamente apenas para gerar JSON ou gráficos.

## Validar sem chamadas reais

```powershell
python -m ruff check .
python -m pytest -n auto -q
python -m pytest --cov --cov-report=term-missing --cov-report=html
```

A cobertura fica em `htmlcov/index.html`. Os testes usam respostas simuladas e bancos temporários. Eles verificam o comportamento do código, não a precisão da classificação no mercado nem a disponibilidade dos portais.

## API JSON estática

Base: `https://diasgarcia.github.io/tech-skills-br/`.

| Arquivo | Conteúdo |
| --- | --- |
| api/resumo.json | Indicadores, metadados e distribuições. |
| api/areas.json | Ranking de áreas. |
| api/tecnologias.json | Rankings e habilidades por área. |
| api/vagas.json | Base completa de anúncios com metadados, habilidades e links. |
| api/vagas-recentes.json | Anúncios publicados no dia da geração e nos 29 dias anteriores, com os mesmos campos de vagas.json. |

`GET /api/vagas-recentes.json` retorna uma lista de anúncios da publicação mais recente para a mais antiga. O recorte usa a data de publicação e considera o dia da geração em Brasília. Anúncios sem data ou com data futura ficam fora desse arquivo.

São arquivos servidos por HTTP. Não há API REST com operações de escrita, autenticação, paginação no servidor ou atualização em tempo real.

```powershell
Invoke-RestMethod https://diasgarcia.github.io/tech-skills-br/api/vagas-recentes.json
```

```python
import requests

resposta = requests.get(
    "https://diasgarcia.github.io/tech-skills-br/api/resumo.json",
    timeout=30,
)
resposta.raise_for_status()
dados = resposta.json()
print(dados["metadados"]["total_vagas"])
```

## Consultar no DBeaver

Crie uma conexão SQLite e selecione `data/vagas.db`. Feche a conexão antes de substituir o arquivo por outro snapshot.

### Habilidades mais citadas

O percentual abaixo usa vagas com ao menos uma habilidade, como o ranking de habilidades do site. Uma vaga pode ter várias habilidades; a soma pode superar 100%.

```sql
WITH base AS (
    SELECT COUNT(DISTINCT vaga_id) AS total
    FROM vaga_tecnologia
)
SELECT
    t.nome AS habilidade,
    t.grupo,
    COUNT(vt.vaga_id) AS vagas,
    COALESCE(
        ROUND(COUNT(vt.vaga_id) * 100.0 / NULLIF(base.total, 0), 1),
        0
    ) AS percentual
FROM tecnologias t
JOIN vaga_tecnologia vt ON vt.tecnologia_id = t.id
CROSS JOIN base
GROUP BY t.id, t.nome, t.grupo, base.total
ORDER BY vagas DESC, t.nome
LIMIT 20;
```

### Buscar por empresa, título, URL ou ID

Use `NULL` nos filtros que não quiser aplicar. Filtros preenchidos são combinados com AND. `id` é o ID interno; `external_id` é o identificador do portal e pode ser acompanhado da fonte.

```sql
WITH busca(empresa, titulo, url, id, external_id, source) AS (
    SELECT NULL, NULL, NULL, NULL, '4473171135', 'linkedin'
)
SELECT
    v.id,
    v.external_id,
    v.source,
    v.title,
    v.company,
    v.area,
    v.seniority,
    v.location,
    v.workplace_type,
    v.workplace_declared,
    v.published_date,
    v.url,
    COALESCE(GROUP_CONCAT(t.nome, ', '), '(nenhuma habilidade)') AS habilidades,
    v.description,
    v.enrich_encerrada
FROM vagas v
CROSS JOIN busca b
LEFT JOIN vaga_tecnologia vt ON vt.vaga_id = v.id
LEFT JOIN tecnologias t ON t.id = vt.tecnologia_id
WHERE (b.empresa IS NULL OR v.company LIKE '%' || b.empresa || '%' COLLATE NOCASE)
  AND (b.titulo IS NULL OR v.title LIKE '%' || b.titulo || '%' COLLATE NOCASE)
  AND (b.url IS NULL OR v.url LIKE '%' || b.url || '%')
  AND (b.id IS NULL OR v.id = b.id)
  AND (b.external_id IS NULL OR v.external_id = b.external_id)
  AND (b.source IS NULL OR v.source = b.source)
GROUP BY v.id;
```

Troque o exemplo por um ID existente. O NOCASE padrão do SQLite não elimina diferenças de acento.

### Vagas com descrição e sem habilidades

```sql
SELECT
    v.id,
    v.external_id,
    v.source,
    v.title,
    v.description,
    v.url,
    '' AS habilidades
FROM vagas v
WHERE LENGTH(TRIM(COALESCE(v.description, ''))) > 0
  AND NOT EXISTS (
      SELECT 1
      FROM vaga_tecnologia vt
      WHERE vt.vaga_id = v.id
  )
ORDER BY v.source, v.published_date DESC;
```

### Distribuição por região e modalidade

```sql
SELECT regiao, workplace_type AS modalidade, COUNT(*) AS vagas
FROM vagas
GROUP BY regiao, workplace_type
ORDER BY regiao, vagas DESC;
```

## Conferir o notebook

O dataset tem uma linha por vaga. O notebook separa as habilidades para calcular frequências sem alterar o arquivo publicado. Ele também trata categorias e valores ausentes.

O código fica em `notebooks/kaggle/`. Essa pasta permite corrigir e reenviar a análise. Ela não recebe um commit por execução. O dataset atualizar não basta para executar o notebook: o workflow precisa reenviá-lo ou a execução precisa ser iniciada no Kaggle.

