## Agendamento

O cron-job.org chama a API de dispatch do GitHub três vezes ao dia: 09:16, 14:16 e 19:16 (horário de Brasília).

O workflow não usa crons nativos do GitHub. O agendador do GitHub atrasava e derrubava as runs.

## Workflow

`daily_scraper.yml` executa:

```mermaid
flowchart TD
    A["Coleta gratuita<br>--no-enrich"] --> B["Importa seed + rodada"]
    B --> C["Enriquecimento<br>outras fontes, depois LinkedIn"]
    C --> D["Reclassifica áreas"]
    D --> E["Exporta seed, JSON e relatórios"]
    E --> F["Commit e push na main"]
    F --> G["Deploy interno no Pages"]
```

## Deploy

- `deploy_pages.yml` publica o artefato quando arquivos de `api/web/` ou `.github/web/` mudam na main.
- O push do bot usa `GITHUB_TOKEN`. Esse token não dispara workflows. Por isso o deploy roda dentro do próprio `daily_scraper.yml`.
- O artefato do Pages é montado pelo workflow: `.github/web/index.html` vira a raiz do site e os JSON de `api/web/` vão para `api/`.

## Conflito de dados

Se dois pushes concorrem na main, o bot faz rebase.

- O commit do bot tem os dados mais novos. Eles vêm do banco da própria run.
- Em conflito, o bot refaz o commit por cima da main atual, com os dados do bot.
