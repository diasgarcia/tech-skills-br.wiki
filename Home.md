# Mapeamento de Skills em Tecnologia no Brasil

Projeto de dados de projeto de dados (projeto).

O projeto coleta vagas de tecnologia no Brasil. Ele extrai as habilidades técnicas pedidas. Ele compara a demanda das empresas com os documentos de referência do fontes públicas (referências) e da comunidade técnica.

## Resultado público

O dashboard e a API JSON estão em:

<https://diasgarcia.github.io/tech-skills-br/>

## Diagrama de contexto

O diagrama mostra o sistema e os atores externos.

```mermaid
%%{init: {"theme": "dark"}}%%
flowchart LR
    P["Operador<br>opera o pipeline local"] --> S
    C["cron-job.org<br>dispara 3x ao dia"] --> A

    subgraph G["GitHub"]
        A["GitHub Actions<br>workflow de coleta"]
        W["GitHub Pages<br>dashboard + JSON"]
    end

    S["Scraper local<br>main.py + scripts"] --> J["Portais de vagas<br>Gupy, LinkedIn, Vagas.com,<br>ProgramaThor, Trampos,<br>SerpApi, TheirStack"]
    A --> J
    A --> W
    W --> U["Consumidores da API<br>Postman, Python, Power BI"]
    S --> G

    style P fill:#1f6feb,stroke:#1f6feb,color:#fff
    style S fill:#1f6feb,stroke:#1f6feb,color:#fff
    style C fill:#8250df,stroke:#8250df,color:#fff
    style A fill:#116329,stroke:#116329,color:#fff
    style W fill:#116329,stroke:#116329,color:#fff
    style J fill:#9a6700,stroke:#9a6700,color:#fff
    style U fill:#57606a,stroke:#57606a,color:#fff
```

## Páginas

- [Manual de Uso](Manual-de-Uso) — comandos e referência de execução
- [Arquitetura](Arquitetura) — camadas do sistema
- [Pipeline de Dados](Pipeline-de-Dados) — diagramas de sequência
- [Modelo de Dados](Modelo-de-Dados) — DER e diagrama de classes
- [Classificação](Classificacao) — portão de relevância, áreas e skills
- [Automação e Deploy](Automacao-e-Deploy) — cron, workflow e GitHub Pages
- [Agradecimentos](Agradecimentos) — créditos
