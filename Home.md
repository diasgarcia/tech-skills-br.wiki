# Mapeamento de Skills em Tecnologia no Brasil

Projeto de dados de projeto de dados (projeto).

O projeto coleta anúncios de vagas de entrada em tecnologia no Brasil e identifica as habilidades técnicas citadas nos textos. Os resultados descrevem a amostra observada. Eles apoiam a comparação com as referências públicas e os referências técnicas.

## Resultado público

O dashboard e a API JSON estão em:

<https://diasgarcia.github.io/tech-skills-br/>

A base diaria tambem fica no Kaggle:

<https://www.kaggle.com/datasets/rafaeldiasgarcia/tech-skills-br>

## Diagrama de contexto

O diagrama mostra o sistema e os atores externos.

```mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
    P["Operador<br>opera o pipeline local"] --> S
    C["cron-job.org<br>dispara 3x ao dia<br>todos os dias"] --> A

    subgraph G["GitHub"]
        A["GitHub Actions<br>workflow de coleta"]
        R["Release latest<br>vagas.db<br>estado operacional"]
        W["GitHub Pages<br>dashboard + JSON"]
    end

    S["Scraper local<br>main.py + scripts"] --> J["Portais de vagas"]
    A --> J
    A --> R
    R --> A
    A --> W
    A --> K["Kaggle<br>dataset tech-skills-br<br>snapshots em Parquet"]
    W --> U["Consumidores da API<br>Postman, Python, Power BI"]
    K --> Q["Consumidores do dataset<br>Notebooks, Data Explorer"]
    S --> G

    style P fill:#d0d7de,stroke:#8c959f,color:#24292f
    style S fill:#d0d7de,stroke:#8c959f,color:#24292f
    style C fill:#d0d7de,stroke:#8c959f,color:#24292f
    style A fill:#d0d7de,stroke:#8c959f,color:#24292f
    style R fill:#d0d7de,stroke:#8c959f,color:#24292f
    style W fill:#d0d7de,stroke:#8c959f,color:#24292f
    style J fill:#d0d7de,stroke:#8c959f,color:#24292f
    style K fill:#d0d7de,stroke:#8c959f,color:#24292f
    style U fill:#d0d7de,stroke:#8c959f,color:#24292f
    style Q fill:#d0d7de,stroke:#8c959f,color:#24292f
```

## Páginas

- [Manual de Uso](Manual-de-Uso) — comandos e referência de execução
- [Arquitetura](Arquitetura) — camadas do sistema
- [Pipeline de Dados](Pipeline-de-Dados) — diagramas de sequência
- [Modelo de Dados](Modelo-de-Dados) — DER e diagrama de classes
- [Classificação](Classificacao) — portão de relevância, áreas e skills
- [Validação quantitativa](Validacao-Quantitativa) — referência humana, métricas e separação dos casos
- [Automação e Deploy](Automacao-e-Deploy) — cron, workflow e GitHub Pages
- [Escopo e Limitações](Escopo-e-Limitacoes) — recorte dos dados e ameaças à validade
- [Agradecimentos](Agradecimentos) — créditos
