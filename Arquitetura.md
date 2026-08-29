# Arquitetura

O sistema tem quatro camadas. Cada camada usa a anterior.

```mermaid
flowchart LR
    A["1. Ingestão<br>scraper/sources/"] --> B["2. Processamento<br>dedupe, gate, áreas, skills"]
    B --> C["3. Persistência<br>SQLite + seed/vagas.csv"]
    C --> D["4. Consumo<br>JSON estáticos, relatórios, gráficos"]
```

## 1. Ingestão

Cada portal tem um coletor. Todos os coletores herdam de `JobSource`.

```python
class JobSource(ABC):
    @abstractmethod
    def fetch_term(self, term: str) -> list[Job]: ...
```

`PoliteSession` faz as requisições. Ela tem delay e retry com backoff.

| Coletor | Integração | Paginação |
| --- | --- | --- |
| `gupy` | API REST | offset |
| `linkedin` | HTML | start por página |
| `vagas` | HTML | ?pagina=N |
| `programathor` | HTML | ?page=N |
| `trampos` | API REST | ?page=N |
| `serpapi` | API REST | next_page_token |
| `theirstack` | API REST | page numérica |

## 2. Processamento

1. `seniority.py` descarta vagas fora do nível de entrada.
2. `dedupe.py` une a mesma vaga anunciada em portais diferentes.
3. `classifier.py` descarta vagas fora de tecnologia (portão).
4. `pipeline.py` enriquece as descrições das vagas do LinkedIn (a menos que a coleta rode com `--no-enrich`).
5. `classifier.py` escolhe a área técnica.
6. `skills.py` extrai as tecnologias do texto.
7. `models.py` (`infer_workplace`) e `geo.py` definem modalidade, polo e região.

## 3. Persistência

- `data/vagas.db` — banco SQLite local.
- `seed/vagas.csv` — snapshot versionado no GitHub.

`import_csv.py` faz o UPSERT pela identidade `(source, external_id)`.

## 4. Consumo

- `export_pages_data.py` gera os JSON em `site/api/`.
- `report_db.py` gera relatório e gráficos.
- O GitHub Pages publica `site/`.
