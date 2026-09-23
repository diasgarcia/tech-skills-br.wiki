O sistema tem quatro camadas. Cada camada usa a anterior.

```mermaid
flowchart LR
    A["1. Ingestão<br>scraper/sources/"] --> B["2. Processamento<br>dedupe, gate, áreas, skills"]
    B --> C["3. Persistência<br>SQLite (asset na release latest)"]
    C --> D["4. Consumo<br>JSON estáticos, relatórios, Kaggle"]
```

## 1. Ingestão

Cada portal tem um coletor. Todos os coletores herdam de `JobSource`.

```python
class JobSource(ABC):
    def fetch(self, terms: list[str]) -> list[Job]: ...
    @abstractmethod
    def fetch_term(self, term: str) -> list[Job]: ...
```

`PoliteSession` faz as requisições. Ela tem delay e retry com backoff exponencial em erros transitórios (429, 500, 502, 503) e headers realistas para evitar falsos bloqueios.

| Coletor | Integração | Paginação | Particularidades |
| --- | --- | --- | --- |
| `gupy` | API REST | offset | Lote limitado a 100 itens. |
| `linkedin` | HTML | start por página | Usa `geoId=106057199` (Brasil), limita a busca às últimas 24 horas com `f_TPR=r86400` e ordena pelas vagas mais recentes. O teto de 100 páginas por termo é apenas uma proteção. |
| `vagas` | HTML | ?pagina=N | Usa slugs de termos em URLs amigáveis. |
| `trampos` | API REST | ?page=N | Varre a listagem completa sem termo (~270 vagas) e o portão corta — a busca textual `tr=` é literal demais. |
| `solides` | API REST | page numérica | Descrição completa já na listagem. `seniorities=junior` filtra nível; estágio/estagiário/trainee/aprendiz entram via busca `title=` (o portal casa por palavra: "estagio" não cobre "estagiario"). |
| `geekhunter` | HTML (SSR) | ?page=N em /pt/vagas | Listagem única sem filtro de nível — o corte é nosso. Card traz snippet; descrição completa no detalhe. |
| `infojobs` | HTML (SSR) | ?Page=N | Limita a busca aos últimos 3 dias com `Antiguedad=2`. Júnior entra pela busca textual `Palabra=`; estágio, trainee e aprendiz entram pelos filtros nativos de contrato. O portal pode responder 200 com o corpo vazio quando aplica um bloqueio suave. A listagem traz um resumo de 153 caracteres. O detalhe traz a descrição completa. |
| `abler` | HTML (SSR) + sitemap | offset por página | A API é fechada (403); a descoberta usa `sitemap.xml` (com `lastmod`) e cada vaga traz o objeto completo no `__NUXT__` — descrição integral, sem enriquecimento. Checkpoint em `abler_partial.csv` para retomar rodada interrompida. Diário: últimas 24h do sitemap; completa: `--abler-days` grande. |
| `recrutei` | HTML (SSR) + sitemap | ?page=N em /vagas | Detalhe traz JSON-LD `JobPosting` completo (descrição, `datePosted`, empresa, local) — sem enriquecimento. Diário: `sitemap-vagas-1.xml` nas últimas 24h; completa: `--recrutei-full` (a listagem expõe todas as ativas; id numérico ou UUID). Checkpoint em `recrutei_partial.csv`. |

## 2. Processamento

1. `seniority.py` descarta vagas fora do nível de entrada.
2. `dedupe.py` une a mesma vaga anunciada em portais diferentes.
3. `classifier.py` descarta vagas fora de tecnologia (portão).
4. `pipeline.py` enriquece as descrições das vagas do LinkedIn (a menos que a coleta rode com `--no-enrich`).
5. `classifier.py` escolhe a área técnica.
6. `skills.py` extrai as tecnologias do texto.
7. `models.py` (`infer_workplace`) e `geo.py` definem modalidade, polo e região.

## 3. Persistência

- `data/vagas.db` — banco SQLite local (o projeto é SQLite-only).
- O banco viaja como asset da release `latest` no GitHub. Cada rodada baixa o asset no início e sobe o novo no fim.
- O git não guarda dados. O git guarda só código, regras e documentação.
- `import_csv.py` faz o UPSERT pela identidade `(source, external_id)` e restaura o `db_id` persistido no seed — usado em importações manuais de CSVs antigos; no fluxo diário os ids persistem porque o próprio banco viaja como asset.

## 4. Consumo

- `export_pages_data.py` gera os JSON em `api/web/`.
- `report_db.py` gera relatório e gráficos.
- `export_kaggle.py` exporta a base em Parquet para o dataset `rafaeldiasgarcia/tech-skills-br`.
- O GitHub Pages publica o artefato montado a partir de `.github/web/` e `api/web/`.
