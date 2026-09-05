## Coleta manual

O pesquisador executa os comandos na máquina local.

```mermaid
sequenceDiagram
    actor P as Pesquisador
    participant M as main.py
    participant F as Portais
    participant I as import_csv.py
    participant B as data/vagas.db
    participant E as export_seed.py
    participant R as report_db.py
    participant G as GitHub (main)

    P->>M: python main.py
    M->>F: busca pelos termos do projeto (fontes sem busca textual usam filtros nativos ou sitemap)
    F-->>M: vagas (CSV em output/)
    P->>I: python scripts/import_csv.py
    I->>B: UPSERT das vagas e tecnologias
    P->>E: python scripts/export_seed.py
    E->>B: consulta
    B-->>E: vagas consolidadas
    E->>E: grava seed/vagas.csv
    P->>R: python scripts/report_db.py
    R->>B: consulta
    R->>R: relatório MD e gráficos PNG
    P->>G: commit e push (seed, docs, api/web)
    G-->>P: GitHub atualizado
```

## Coleta diária automatizada

O cron-job.org dispara o workflow três vezes ao dia, todos os dias (incluindo fins de semana): 09:16, 14:16 e 19:16 (horário de Brasília).

```mermaid
sequenceDiagram
    participant C as cron-job.org
    participant W as GitHub Actions (daily_scraper)
    participant F as Portais
    participant E as Scripts de enriquecimento
    participant G as GitHub (main)
    participant P as GitHub Pages

    C->>W: dispatch (3x ao dia, todos os dias)
    W->>F: coleta com --no-enrich
    F-->>W: CSVs da rodada
    W->>W: import_csv: seed + rodada
    W->>E: enrich_outras_fontes (Vagas, Trampos, Gupy, GeekHunter, InfoJobs)
    W->>E: enrich_descriptions (LinkedIn)
    W->>W: reclassify_areas
    W->>W: export_seed + report_db + export_pages_data
    W->>G: commit e push
    W->>P: upload-pages-artifact + deploy-pages
    P-->>W: dashboard atualizado
```

## Regras do fluxo

- O enriquecimento marca a vaga como resolvida (`enrich_encerrada = 1`) quando a descrição foi salva com sucesso ou quando a fonte responde 404 (anúncio encerrado). 429 não marca: a vaga fica pendente para a próxima rodada.
- A descrição salva nunca é apagada por uma linha sem descrição — e snippet novo (card do portal, < 500 chars) também não regride uma descrição já enriquecida.
- A área boa nunca é rebaixada por uma linha sem descrição.
- O enriquecimento para o lote de uma fonte no primeiro 429 (ban/rate limit daquele domínio) e passa para a próxima; as fontes têm limites independentes.
- O id do banco sobrevive entre runs pela coluna `db_id` do seed: o import restaura o id na criação da vaga e a atualização nunca troca.
- O push do bot não dispara workflows. Por isso o deploy roda dentro do mesmo workflow.
