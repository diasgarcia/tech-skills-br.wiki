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
    M->>F: busca pelos termos do projeto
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
%%{init: {"theme": "dark"}}%%
flowchart TB
    subgraph R1 [ ]
        direction LR
        A1["1. Portais<br>coletam a vaga"] --> A2["2. Vaga bruta<br>título, empresa, local e data"]
        A2 --> A3{"3. Modalidade?"}
    end
    subgraph R2 [ ]
        direction LR
        A4{"4. Senioridade?"} --> A5{"5. Área tech?"}
        A5 --> A6["6. Área"]
    end
    subgraph R3 [ ]
        direction LR
        A7["7. Skills"] --> A8["8. Dedupe"]
        A8 --> A9["9. Import"] --> A10["10. Base"]
    end

    A3 --> A4
    A6 --> A7
    A4 -- "pleno/sênior" --> X1["Descarta"]
    A5 -- "não-tech" --> X2["Descarta"]

    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
    style R3 fill:none,stroke:none
    style X1 fill:#8b0000,stroke:#8c959f,color:#fff
    style X2 fill:#8b0000,stroke:#8c959f,color:#fff
    style A1 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A2 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A3 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A4 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A5 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A6 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A7 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A8 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A9 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A10 fill:#d0d7de,stroke:#8c959f,color:#24292f
```

## Jornada de uma vaga

O diagrama mostra o que acontece com cada vaga, do portal até a base.

```mermaid
%%{init: {"theme": "dark"}}%%
flowchart TB
    subgraph R1 [ ]
        direction LR
        A1["1. Portais<br>coletam a vaga"] --> A2["2. Vaga bruta<br>título, empresa, local e data"]
        A2 --> A3{"3. Modalidade?"}
    end
    subgraph R2 [ ]
        direction LR
        A4{"4. Senioridade?"} --> A5{"5. Área tech?"}
        A5 --> A6["6. Área"]
    end
    subgraph R3 [ ]
        direction LR
        A7["7. Skills"] --> A8["8. Dedupe"]
        A8 --> A9["9. Import"] --> A10["10. Base"]
    end

    A3 --> A4
    A6 --> A7
    A4 -- "pleno/sênior" --> X1["Descarta"]
    A5 -- "não-tech" --> X2["Descarta"]

    style R1 fill:none,stroke:none
    style R2 fill:none,stroke:none
    style R3 fill:none,stroke:none
    style X1 fill:#8b0000,stroke:#8c959f,color:#fff
    style X2 fill:#8b0000,stroke:#8c959f,color:#fff
    style A1 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A2 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A3 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A4 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A5 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A6 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A7 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A8 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A9 fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A10 fill:#d0d7de,stroke:#8c959f,color:#24292f
```

Etapas:

- **Modalidade**: vem do card quando o portal informa. Senão, uma heurística usa título, local e descrição.
- **Senioridade**: filtro de nível de entrada. Vaga pleno/sênior é descartada.
- **Área**: portão de relevância primeiro (vaga não-tech sai). Depois o classificador decide a área; título específico vence o genérico, e a descrição decide quando o título é genérico.
- **Skills**: extração sobre título + descrição com o vocabulário de mais de 200 tecnologias.
- **Dedupe**: mesma URL, mesmo título + empresa, ou mesma empresa escrita diferente viram uma vaga só.
- **Import**: vagas anteriores a 2026 saem; o UPSERT preserva a descrição enriquecida e o id do banco.

## Regras do fluxo

- O enriquecimento marca a vaga como resolvida (`enrich_encerrada = 1`) quando a descrição foi salva com sucesso ou quando a fonte responde 404 (anúncio encerrado). 429 não marca: a vaga fica pendente para a próxima rodada.
- A descrição salva nunca é apagada por uma linha sem descrição — e snippet novo (card do portal, < 500 chars) também não regride uma descrição já enriquecida.
- A área boa nunca é rebaixada por uma linha sem descrição.
- O enriquecimento para o lote de uma fonte no primeiro 429 (ban/rate limit daquele domínio) e passa para a próxima; as fontes têm limites independentes.
- O id do banco sobrevive entre runs pela coluna `db_id` do seed: o import restaura o id na criação da vaga e a atualização nunca troca.
- O push do bot não dispara workflows. Por isso o deploy roda dentro do mesmo workflow.
