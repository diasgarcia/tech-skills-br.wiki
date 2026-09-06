## Agendamento

O cron-job.org chama a API de dispatch do GitHub três vezes ao dia, todos os dias (incluindo fins de semana): 09:16, 14:16 e 19:16 (horário de Brasília).

Cada job do cron-job.org envia `inputs` no corpo do dispatch (`origem: cron` e `rodada: 1/2/3`), o que torna o rótulo do commit infalível — o horário do runner atrasa na fila e não serve como fonte da verdade. O botão manual usa `origem: manual`. Dispatches antigos sem inputs caem no fallback do relógio.

O workflow não usa crons nativos do GitHub. O agendador do GitHub atrasava e derrubava as runs.

## Estado operacional

A base vive fora do git. O arquivo `data/vagas.db` fica como asset da release `latest` no GitHub.

Cada rodada baixa o asset no início. Ela sobe o novo banco no fim. O asset é sempre o estado mais novo.

O git não guarda dados. O git guarda só código, regras e documentação.

## Commit de dados

O bot commita só o relatório consolidado em texto (`.md`), na rodada das 09:16 e em rodadas manuais. Os gráficos e os JSON não entram no git.

O corpo do commit traz um resumo gerado por `scripts/resumo_commit.py`: coleta (brutas/elegíveis), importação (novas/atualizadas), base (total por fonte), enriquecidas e pendentes por fonte.

## Workflow

`daily_scraper.yml` executa:

```mermaid
flowchart TD
    A["Coleta paralela das fontes<br>--no-enrich, delays por fonte"] --> B["Baixa vagas.db do release latest"]
    B --> C["Importa os CSVs da rodada"]
    C --> D["Enriquecimento<br>outras fontes, depois LinkedIn"]
    D --> E["Reclassifica áreas"]
    E --> F["Sobe o vagas.db novo no release"]
    F --> G["Relatório e JSON"]
    G --> H["Kaggle: nova versão<br>se algo mudou"]
    G --> I["Commit do relatório .md<br>rodada das 09:16 e manuais"]
    G --> J["Deploy interno no Pages"]
```

O input `fontes` permite rodar só parte das fontes (vazio = todas). Útil em testes e auditorias.

## Kaggle

O dataset `rafaeldiasgarcia/tech-skills-br` recebe uma versão por rodada. A nota registra a data, a rodada e a quantidade de vagas.

O workflow pula a versão quando nada mudou. A base é exportada em Parquet.

## Deploy

- O `deploy_pages.yml` baixa o banco do release e gera os JSON na hora. Ele serve deploys manuais.
- Nas coletas automatizadas, o push do bot usa `GITHUB_TOKEN` e não dispara um novo workflow. O `daily_scraper.yml` faz o deploy do Pages direto.
- O artefato do Pages é montado pelo workflow: `.github/web/index.html` vira a raiz do site e os JSON de `api/web/` vão para `api/`.

## Conflito de dados

Se dois pushes concorrem na main, o bot faz rebase.

- O commit do bot tem os dados mais novos. Eles vêm do banco da própria run.
- Em conflito, o bot refaz o commit por cima da main atual, com os dados do bot.
