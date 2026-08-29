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

`PoliteSession` faz as requisições. Ela tem delay e retry com backoff exponencial em erros transitórios (429, 500, 502, 503) e headers realistas para evitar falsos bloqueios.

| Coletor | Integração | Paginação | Particularidades |
| --- | --- | --- | --- |
| `gupy` | API REST | offset | Lote limitado a 100 itens. |
| `linkedin` | HTML | start por página | Usa `geoId=106057199` (Brasil) para evitar vagas globais. |
| `vagas` | HTML | ?pagina=N | Usa slugs de termos em URLs amigáveis. |
| `programathor` | HTML | ?page=N | Campos do card identificados por ícone FontAwesome. A busca textual não funciona: usa filtros nativos de nível de entrada. |
| `trampos` | API REST | ?page=N | Varre a listagem completa sem termo (~270 vagas) e o portão corta — a busca textual `tr=` é literal demais. |
| `solides` | API REST | page numérica | Descrição completa já na listagem. `seniorities=junior` filtra nível; estágio/estagiário/trainee/aprendiz entram via busca `title=` (o portal casa por palavra: "estagio" não cobre "estagiario"). |
| `geekhunter` | HTML (SSR) | ?page=N em /pt/vagas | Listagem única sem filtro de nível — o corte é nosso. Card traz snippet; descrição completa no detalhe. |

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

- `export_pages_data.py` gera os JSON em `api/web/`.
- `report_db.py` gera relatório e gráficos.
- O GitHub Pages publica o artefato montado a partir de `.github/web/` e `api/web/`.
