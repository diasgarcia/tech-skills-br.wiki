# Automação e deploy

## Disparos

O cron-job.org dispara a coleta às 09:16, 14:16 e 19:16, no horário de Brasília, todos os dias. O workflow não usa o agendador nativo do GitHub.

O dispatch informa `origem=cron` e `rodada=1`, `2` ou `3`. Só essa combinação identifica uma rodada automática. `origem=manual`, rodada vazia ou rodada inválida usa o fluxo manual. Não há classificação pelo horário de início do runner.

O input `fontes` aceita nomes separados por espaço. Vazio significa todas as fontes padrão.

## O que atualiza em cada rodada

| Saída | Rodadas 1 e 2 | Rodada 3 | Coleta manual |
| --- | --- | --- | --- |
| Release com banco, CSV e manifesto | Sim, após validação | Sim, após validação | Sim, após validação |
| Dataset no Kaggle | Se os dados mudaram | Se os dados mudaram | Se os dados mudaram |
| Dataset no Hugging Face | Se os dados mudaram | Se os dados mudaram | Se os dados mudaram |
| JSON e dados do site | Sim | Sim | Sim |
| Relatório Markdown e gráficos do README | Não | Sim | Sim |
| Notebook automático no Kaggle | Não | Se o dataset estiver confirmado | Não |

O notebook também pode ser publicado pelo workflow manual **Publicar Notebook de Analise no Kaggle**. A coleta manual atualiza relatório e gráficos, mas não dispara esse notebook.

## Coleta e consolidação

`daily_scraper.yml` separa a coleta (`collect`) da consolidação (`scrape-and-update`) em runners e IPs distintos, organizados em steps atômicos e composite actions reutilizáveis (`.github/actions/`):

```mermaid
flowchart TD
    A["Job collect (runner 1)<br>Coleta paralela com --no-enrich e --state-db"] --> AR["Artefato da rodada<br>CSVs criptografados + collection_metrics.json"]
    AR --> B["Job scrape-and-update (runner 2)<br>Descriptografa CSVs, baixa snapshot privado e valida qualidade"]
    B --> C["Importa CSVs (--summary-json)"]
    C --> D["Enriquece pendentes (LinkedIn --limit 40 --delay 2.0)<br>e reclassifica áreas"]
    D --> E["Registra frescor e publica release latest (privada)"]
    E --> F["Exporta JSON e Parquet derivado (sem description)<br>no Kaggle e no Hugging Face"]
    F --> G["Relatório e SVG<br>rodada 3 ou manual"]
    F --> N["Notebook<br>somente cron, rodada 3<br>e dataset confirmado"]
    G --> H["Commit do relatório (commit-data)"]
    H --> I["Monta artefato do Pages (build-pages-site)"]
    I --> J["Job deploy-pages<br>Confere snapshot e publica site"]
```

Ao final dos jobs `collect`, `scrape-and-update` e `enrich_manual.yml`, `scripts/workflow_summary.py` grava um resumo estruturado em Markdown no `$GITHUB_STEP_SUMMARY` com o funil da coleta, resultado por fonte, tabela de enriquecimento, status das entregas e alertas.

A reextração global de habilidades não faz parte da rotina diária. Importação e enriquecimento atualizam as habilidades das vagas processadas. Uma alteração na taxonomia pode exigir uma manutenção global explícita.

## Relatório e mensagem de commit

O bot versiona o relatório em `docs/relatorios/`. Banco, CSV, JSON, Parquet e SVG gerados não entram no Git.

O corpo do commit e o Markdown destacam as vagas novas do dia. A contagem usa `created_at`, com o dia no horário de Brasília, e inclui os registros que ainda estão na base. Atualizar uma vaga antiga não conta como nova.

As contagens da última rodada aparecem separadas: vagas brutas, elegíveis, novas, atualizadas e resultados do enriquecimento. A data de publicação do anúncio não é a data de entrada no banco.

## Gráficos do README

Os SVG ficam no Pages, em `assets/`. Eles não se acumulam no histórico do Git.

- **Vagas e habilidades em 30 dias:** agrupa pela data de publicação do anúncio. As barras contam anúncios. A linha conta habilidades distintas registradas nas vagas de cada dia. Não é uma contagem de chamadas ou de vínculos inseridos naquele dia.
- **Mapa de calor:** mostra as dez áreas com mais anúncios e as quinze habilidades mais citadas na base. A ordem muda com os dados. Cada célula divide os anúncios da área com a habilidade pelo total de anúncios daquela área. Zero aparece como `0,0%`.
- **Habilidades: volume e presença:** seleciona as vinte habilidades mais citadas e ordena pela presença média em todas as áreas. As colunas mostram essa média; a linha mostra vagas com a habilidade. Vagas sem habilidades entram na base e áreas sem menção entram com zero. Os limites e as divisões dos eixos mudam com os valores.

Esses gráficos são recalculados com a base atual. Enriquecer uma descrição pode mudar um dia antigo do gráfico. Rodadas 1 e 2 preservam os SVG já publicados.

Para regenerar os gráficos sem coletar, execute **Deploy GitHub Pages** com `atualizar_graficos=true`. Um deploy comum preserva os gráficos.

## Site estático

`deploy_pages.yml` publica alterações de frontend e também permite dispatch manual. Ele baixa a release, exporta os JSON e monta `_site/`.

`site/index.html`, CSS e JavaScript vão para a raiz. Os JSON gerados localmente em `site/api/` vão para `api/` no artefato `_site/`. O Pages serve esses arquivos; não executa Python.

O push do bot usa `GITHUB_TOKEN` e não dispara outro workflow de push. Por isso a coleta diária faz sua própria publicação no Pages.

## Concorrência

O job de coleta usa o grupo `vagas-collect`, separado da trava do banco. Os jobs que trabalham sobre o snapshot usam o grupo `vagas-snapshot-latest`. O deploy do Pages usa `vagas-pages-deploy`, separado. Assim, nem a varredura dos portais nem um deploy demorado mantêm o banco bloqueado.

Antes do deploy, o workflow compara o snapshot do artefato com a release atual. Se a base mudou, ele ignora o artefato antigo.

O grupo do snapshot não cancela uma execução em andamento. Os três workflows que publicam o site compartilham o grupo do Pages. Nesse grupo, um novo deploy cancela o deploy anterior, sem cancelar a coleta, o enriquecimento ou a atualização do banco. O nome Deploy GitHub Pages e o ambiente github-pages permanecem os mesmos.

A fila de jobs pendentes do GitHub não é uma fila durável e pode substituir um pendente. Também não bloqueia comandos locais. Não publique a base local enquanto uma rodada estiver trabalhando sobre a mesma release.

## Falhas e recuperação

O snapshot reúne `vagas.db`, `vagas.csv` e `snapshot.json`, com hashes da mesma cópia consistente. O download valida esses arquivos. A publicação confere a origem remota para evitar sobrescrever uma base que mudou.

Uma fonte com erro pode permitir a publicação parcial das fontes saudáveis. O histórico anterior é preservado. A rodada não renova o frescor global de uma coleta completa. Após as entregas, um job final marca falha se houve erro de fonte ou anomalia alta de volume. Isso não desfaz os dados já publicados.

Fonte zerada sem erro registrado e queda anormal de volume seguem o mesmo fluxo parcial. O resumo mostra a fonte e os valores observados. As publicações são tentadas antes do erro final. Esses alertas mantêm a severidade alta, mas a rodada não é registrada como coleta completa.

A queda compara a fonte com sua última rodada anterior de mesmo perfil e sem erro de consulta. Menos de 10% do volume anterior gera alerta alto; 10% ou mais não gera alerta de queda. Resultados de fontes sem erro podem ser usados mesmo se a rodada anterior foi parcial. Abler e Recrutei ficam fora desse comparativo.

Coleta totalmente vazia, modalidade inválida e outros alertas altos continuam impedindo a publicação antes da importação. Consulte o resumo do Actions e `collection_metrics.json`; o estado vermelho, sozinho, não diz quais entregas concluíram.

A release é publicada antes das réplicas. Kaggle e Hugging Face recebem o mesmo Parquet e verificam o SHA-256. Uma falha em um destino gera aviso. Use **Publicar Snapshot no Kaggle e Hugging Face** para repetir a entrega sem nova coleta.

O Hugging Face mantém um único commit na branch `main`. A pipeline valida o snapshot atual no repositório privado (`SNAPSHOT_REPO`) e usa `--force-with-lease` nessa branch. As tags preservam versões fixas. A tag `v2026.10.27` tem 10.099 vagas e usa o `vagas.parquet` derivado (15 colunas, sem `description`) da release pública `v2026.10.27`.

Artefatos de recuperação em falha guardam apenas diagnósticos JSON (`data/*.json` e `output/collection_metrics.json`) por sete dias, evitando expor o corpus bruto em artefatos públicos. Localmente, mantenha `data/snapshots/<hash>/` quando houver falha de publicação.

O upload de vários assets não é atômico. Se ele for interrompido, pare os escritores e confira os hashes antes de restaurar o mesmo snapshot. Não publique uma cópia antiga sobre uma release mais nova.

## Outros workflows e actions

- **CI (`ci.yml`):** lint (`ruff`) e testes paralelos (`pytest -n auto`) com Python 3.12; Node.js 22 para os testes da interface.
- **Enriquecimento Manual de Vagas (`enrich_manual.yml`):** aceita `limite_linkedin` e `delay_linkedin` opcionais, revisa pendências, publica a release e o Pages. Não coleta novas listagens nem publica o dataset no Kaggle.
- **Publicar Snapshot no Kaggle e Hugging Face (`publish_datasets.yml`):** baixa a release validada e repete a publicação nos destinos selecionados. A opção `hugging-face-v2026.10.27` envia o snapshot histórico validado.
- **Publicar Notebook de Analise no Kaggle (`publish_kaggle_notebook.yml`):** envia o código e verifica o resultado da execução no Kaggle.
- **Composite actions (`.github/actions/`):** `setup-python-env`, `build-pages-site`, `check-pages-snapshot`, `commit-data` e `run-kaggle-notebook` concentram etapas compartilhadas entre os workflows.
