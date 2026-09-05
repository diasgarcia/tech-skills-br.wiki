## Agendamento

O cron-job.org chama a API de dispatch do GitHub três vezes ao dia, todos os dias (incluindo fins de semana): 09:16, 14:16 e 19:16 (horário de Brasília).

Cada job do cron-job.org envia `inputs` no corpo do dispatch (`origem: cron` e `rodada: 1/2/3`), o que torna o rótulo do commit infalível — o horário do runner atrasa na fila e não serve como fonte da verdade. O botão manual usa `origem: manual`. Dispatches antigos sem inputs caem no fallback do relógio.

O workflow não usa crons nativos do GitHub. O agendador do GitHub atrasava e derrubava as runs.

## Commit de dados

Os commits de dados (`daily_scraper.yml` e `enrich_manual.yml`) carregam no corpo um resumo gerado por `scripts/resumo_commit.py`: coleta (brutas/elegíveis), importação (novas/atualizadas), base (total por fonte), enriquecidas e pendentes por fonte. O assunto continua com a rodada e a data (`- 1/2/3` ou `- manual N`).

## Workflow

`daily_scraper.yml` executa:

```mermaid
flowchart TD
    A["Coleta de todas as fontes<br>--no-enrich, paginação natural de cada uma"] --> B["Importa seed + rodada"]
    B --> C["Enriquecimento<br>outras fontes, depois LinkedIn"]
    C --> D["Reclassifica áreas"]
    D --> E["Exporta seed, JSON e relatórios"]
    E --> F["Commit e push na main"]
    F --> G["Deploy interno no Pages"]
```

Os gráficos e o relatório consolidado são gerados e commitados só na rodada das 09:16 (`report_db --no-charts` nas demais): o snapshot visual é diário, não três vezes ao dia.

## Deploy

- O `deploy_pages.yml` atende alterações normais realizadas na main. Nas coletas automatizadas, como o push do bot utiliza `GITHUB_TOKEN` e não dispara um novo workflow, o `daily_scraper.yml` também realiza diretamente o deploy do Pages.
- O artefato do Pages é montado pelo workflow: `.github/web/index.html` vira a raiz do site e os JSON de `api/web/` vão para `api/`.

## Conflito de dados

Se dois pushes concorrem na main, o bot faz rebase.

- O commit do bot tem os dados mais novos. Eles vêm do banco da própria run.
- Em conflito, o bot refaz o commit por cima da main atual, com os dados do bot.
