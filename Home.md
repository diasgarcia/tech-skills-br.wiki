# Tech Skills Brasil

O projeto coleta anúncios de vagas de entrada em tecnologia no Brasil. Ele identifica as habilidades citadas no título e na descrição. Os resultados representam a amostra coletada, não todo o mercado.

A coleta usa dez fontes: LinkedIn, Gupy, Sólides, InfoJobs, Vagas.com, GeekHunter, Abler, Recrutei, trampos.co e Jobbol.

## Consultar os resultados

- [Site e API JSON](https://diasgarcia.github.io/tech-skills-br/) — rankings, filtros e detalhes dos anúncios.
- [Dataset no Kaggle](https://www.kaggle.com/datasets/rafaeldiasgarcia/tech-skills-br) — uma linha por vaga em Parquet (15 colunas derivadas, sem `description`).
- [Dataset no Hugging Face](https://huggingface.co/datasets/diasgarcia/tech-skills-br) — espelho atual em Parquet (sem `description`) e versões fixas para citação.
- [Notebook no Kaggle](https://www.kaggle.com/code/rafaeldiasgarcia/tech-skills-brasil-analise-diaria) — análises e gráficos.
- [Relatório consolidado](https://github.com/diasgarcia/tech-skills-br/blob/main/docs/relatorios/relatorio_banco_consolidado.md) — resumo da base.
- [Release `v2026.10.27`](https://github.com/diasgarcia/tech-skills-br/releases/tag/v2026.10.27) — snapshot derivado (10.099 vagas em Parquet, sem `description`) usado na validação empírica.
- **Corpus bruto completo (`vagas.db`):** mantido em repositório privado sob acesso controlado; pode ser solicitado para fins de pesquisa e auditoria acadêmica mediante assinatura de termo de confidencialidade e uso de dados (NDA) pelo e-mail `272207@unifio.edu.br`.

O site é estático. Não há servidor de aplicação. Os arquivos JSON são publicados no GitHub Pages.

## Diagrama de contexto

O diagrama mostra o sistema e os atores externos.

```mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
    P["Operador<br>executa o pipeline local"] --> S
    C["cron-job.org<br>dispara 3x ao dia<br>todos os dias"] --> A

    subgraph G["GitHub"]
        A["GitHub Actions<br>workflow de coleta"]
        R["Release latest (privada)<br>vagas.db<br>corpus bruto controlado"]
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

A release `latest` (em repositório privado de snapshots) guarda o estado operacional e o corpus bruto. O Git público guarda código, regras e documentação. Os datasets públicos no Kaggle, no Hugging Face e na release `v2026.10.27` distribuem apenas dados derivados (sem `description`). O relatório e os gráficos do README são atualizados na terceira rodada ou em uma coleta manual. A API e o site recebem os dados em cada rodada publicada. O notebook automático roda na terceira rodada, quando o dataset está confirmado.

## Ler a documentação

- [Manual de Uso](Manual-de-Uso) — ambiente, comandos, SQL e consulta dos dados.
- [Arquitetura](Arquitetura) — responsabilidades e fontes.
- [Pipeline de Dados](Pipeline-de-Dados) — coleta, consolidação e manutenção.
- [Modelo de Dados](Modelo-de-Dados) — tabelas, estados e formatos de exportação.
- [Classificação](Classificacao) — relevância, áreas, habilidades, modalidade e deduplicação.
- [Site e Indicadores](Site-e-Indicadores) — filtros, detalhes dos anúncios e bases dos percentuais.
- [Automação e Deploy](Automacao-e-Deploy) — horários, publicação e recuperação.
- [Escopo e Limitações](Escopo-e-Limitacoes) — interpretação dos indicadores e ameaças à validade.
- [Limites e Bloqueios](Limites-e-Bloqueios) — intervalos de consulta e falhas das fontes.
- [Agradecimentos](Agradecimentos) — origem do projeto.

A exibição de um anúncio permite conferir a origem dos dados. O projeto não recomenda vagas, não recebe candidaturas e não participa de contratações.
