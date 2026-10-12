# Tech Skills Brasil

O projeto coleta anúncios de vagas de entrada em tecnologia no Brasil. Ele identifica as habilidades citadas no título e na descrição. Os resultados representam a amostra coletada, não todo o mercado.

A coleta usa dez fontes: LinkedIn, Gupy, Sólides, InfoJobs, Vagas.com, GeekHunter, Abler, Recrutei, trampos.co e Jobbol.

## Consultar os resultados

- [Site e API JSON](https://diasgarcia.github.io/tech-skills-br/) — rankings, filtros e detalhes dos anúncios.
- [Dataset no Kaggle](https://www.kaggle.com/datasets/rafaeldiasgarcia/tech-skills-br) — uma linha por vaga, em Parquet.
- [Notebook no Kaggle](https://www.kaggle.com/code/rafaeldiasgarcia/tech-skills-brasil-analise-diaria) — análises e gráficos.
- [Relatório consolidado](https://github.com/diasgarcia/tech-skills-br/blob/main/docs/relatorios/relatorio_banco_consolidado.md) — resumo da base.
- [Release latest](https://github.com/diasgarcia/tech-skills-br/releases/tag/latest) — banco SQLite e arquivos do mesmo snapshot.

O site é estático. Não há servidor de aplicação. Os arquivos JSON são publicados no GitHub Pages.

## Fluxo do projeto

```mermaid
flowchart LR
    C["cron-job.org<br>3 disparos por dia"] --> A["GitHub Actions"]
    P["Dez portais"] --> A
    A --> R["Release latest<br>SQLite + CSV + manifesto"]
    R --> A
    A --> W["GitHub Pages<br>site, JSON e SVG"]
    A --> K["Kaggle<br>Parquet e notebook"]
```

A release guarda o estado operacional. O Git guarda código, regras e documentação. O relatório e os gráficos do README são atualizados na terceira rodada ou em uma coleta manual. A API e o site recebem os dados em cada rodada publicada. O notebook automático roda na terceira rodada, quando o dataset está confirmado.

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
