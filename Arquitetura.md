# Arquitetura

O sistema separa coleta, processamento, persistência e publicação. Funções aplicam regras e transformam dados. Classes mantêm o estado de clientes HTTP, conexões e execuções.

```mermaid
flowchart LR
    A["Coleta<br>scraper/sources"] --> B["Processamento<br>scraper"]
    B --> C["Persistência<br>storage + SQLite"]
    C --> D["Publicação<br>scripts + workflows"]
    D --> E["Pages, Kaggle e Hugging Face"]
```

A pasta `storage/` contém o acesso ao banco SQLite (sem ORM). Ela não implementa um servidor HTTP. A [API pública](Manual-de-Uso) é um conjunto de arquivos estáticos.

## Coleta

Cada fonte implementa o contrato de `JobSource`. Os coletores produzem objetos `Job` e contadores de execução. A rodada usa uma sessão HTTP por fonte e, por padrão, consulta as fontes em paralelo.

`PoliteSession` aplica intervalo entre requisições, timeout e tentativas limitadas. GET pode repetir erros de conexão e respostas 429, 500, 502, 503 e 504. POST não tem repetição automática. Nas demais fontes, em `HTTP 429`, apenas a fonte afetada faz até duas pausas de cooldown de 5 minutos e tenta novamente; na terceira ocorrência (ou quando `Retry-After` excede o teto de 5 minutos), a sessão daquela fonte é encerrada sem esperar mais. No LinkedIn (delay padrão de `2,0 s`), a sessão usa backoff curto para tolerar `429` intermitentes por página e só interrompe após 5 requisições consecutivas em `429` (ou se `Retry-After` exceder o limite), seguindo o mesmo teto no enriquecimento. Bloqueios `401` e `403` não são repetidos. As demais fontes continuam normalmente.

| Fonte | Listagem e detalhe | Recorte da coleta |
| --- | --- | --- |
| Gupy | API e páginas públicas; enriquecimento quando o texto está incompleto. | Termos do projeto e limites de paginação. |
| LinkedIn | Listagem HTML pública e detalhe público. | Brasil, janela dinâmica de 8h, 12h ou 24h (`--state-db`, ampliando para 48h ou até 72h se um ou mais dias ficarem sem coleta saudável), 13 grupos booleanos `OR` (29 consultas), parada antecipada por IDs conhecidos e retomada de `unfetched_terms`; teto de 100 páginas por termo. |
| Vagas.com | Listagem e detalhe HTML. | Termos convertidos em URLs de busca. |
| trampos.co | API de listagem; detalhe quando necessário. | Listagem geral; os filtros locais selecionam o recorte. |
| Sólides | API com descrição na listagem. | Área de tecnologia, filtro de júnior e buscas separadas para os demais níveis de entrada. |
| GeekHunter | HTML da listagem e do detalhe. | Listagem de vagas; filtros locais de nível e relevância. |
| InfoJobs | HTML da listagem e do detalhe. | Últimos três dias (`Antiguedad=2`); buscas textuais e filtros nativos de estágio, trainee e aprendiz. |
| Abler | Sitemap e dados da página pública. | Últimas 24 horas por `lastmod`; janela ajustável com `--abler-days`. |
| Recrutei | Sitemap e JSON-LD do detalhe. | Sitemap das últimas 24 horas; listagem de ativas com `--recrutei-full`. |
| Jobbol | Listagem JSON e detalhe público em JSON-LD ou HTML. | Últimos três dias, filtrados localmente; janela ajustável com `--jobbol-days`. |

As janelas móveis não garantem cobertura completa. O tamanho da página, o teto de paginação e as respostas do portal também limitam a coleta.

### Jobbol

A listagem usa `candidatos.jobbol.com.br/assets/php/buscar-vagas-redis.php`. O coletor consulta o link informado pela listagem. A consulta aceita detalhes em `candidatos.jobbol.com.br` e `www.jobbol.com.br`. Se a listagem não trouxer um link, o coletor usa `candidatos.jobbol.com.br/vaga/{jobkey}`.

O `jobkey` da listagem permanece como identificador salvo. Para links com o novo formato, o coletor confere HTTPS, domínio, ID e título. Se a página redireciona a partir do `jobkey`, o coletor também confere a origem do redirecionamento. Uma divergência gera um diagnóstico com o ID e a URL recebidos. Buscas da mesma rodada compartilham o resultado do detalhe, inclusive quando há falha.

Respostas `HTTP 410` pontuais no detalhe indicam anúncio já encerrado antes de sair do cache da listagem e são ignoradas sem erro, mantendo o cache da rodada. Se nenhum detalhe válido for obtido com ocorrência de `410`, ou se a taxa atingir pelo menos 5 casos e 20% dos detalhes consultados, o coletor registra erro. O mesmo critério vale para registros malformados pontuais na listagem (sem `jobkey` numérico ou `CARGO` válido): casos isolados são ignorados com aviso e diagnóstico no log, registrando erro quando nenhum registro válido vem ou quando a taxa atinge pelo menos 5 casos e 20% da listagem. Respostas `HTTP 404` continuam gerando erro.

Na rodada padrão, as buscas de TI, estágio, trainee e aprendiz vêm de `coletores.yml`. Termos personalizados usam a busca por cargo. A listagem pede ordem decrescente de data. Anúncios promovidos podem aparecer fora dessa ordem. Por isso, uma vaga antiga não encerra a paginação.

O corte de três dias ocorre antes de buscar o detalhe. A descrição inclui os requisitos técnicos da seção Observações. A empresa informada pode ser um intermediário.

### Anunciantes intermediários

`anunciantes_intermediarios`, em `coletores.yml`, associa nomes de anunciantes às fontes próprias. A lista vale para todas as fontes. A comparação usa o nome inteiro e ignora caixa e acentos. Ela não bloqueia trechos de nomes, menções ou links na descrição.

O fluxo comum aplica o filtro antes do enriquecimento e da exportação. Anúncios coletados na própria fonte são mantidos. Uma republicação só é excluída quando a fonte própria também está selecionada. Por exemplo, uma vaga da Abler na Jobbol é excluída numa rodada com as duas fontes. Uma coleta apenas de Jobbol mantém esse anúncio. Os logs e o relatório informam os descartes. A regra não apaga registros históricos e não garante a mesma cobertura nos dois portais.

## Responsabilidades do código

| Componente | Responsabilidade |
| --- | --- |
| `main.py`, `config.py` e `rules/` | Opções de execução, configuração e vocabulários. |
| `sources/` e `http_client.py` | Consulta, parsers de página de detalhe e transporte HTTP. |
| `pipeline.py`, `progress.py` e `linkedin_state.py` | Coordenação da coleta, progresso e planejamento incremental do LinkedIn. |
| `dedupe.py`, `classifier.py`, `seniority.py`, `workplace.py`, `text.py`, `skills.py` e `geo.py` | Identidade, filtros, modalidade e classificação. |
| `checkpoints.py` | Preservação das coletas incrementais que usam checkpoint. |
| `quality.py` e `collection_health.py` | Alertas, funil de métricas, histórico e frescor da coleta. |
| `storage/database.py`, `schema.sql` e `migrations.py` | Conexões `sqlite3` puras, esquema único e migrações. |
| Scripts de importação e enriquecimento | Consolidação de vagas e atualização dos vínculos de habilidades. |
| `storage/snapshots.py` e `scripts/release_snapshot.py` | Preparação, validação e publicação de snapshots. |
| Exportadores, `build_pages.py` e `workflow_summary.py` | CSV, Markdown, JSON, SVG, Parquet, artefato do site e resumos de execução no Actions. |
| `site/` | HTML, CSS e JavaScript do site estático. |

## Persistência e consumo

O banco local padrão é `data/vagas.db`. A release operacional `latest` (mantida no repositório privado configurado em `SNAPSHOT_REPO`) transporta o banco bruto entre rodadas. Não há recriação diária pelo CSV.

O importador usa a identidade `(source, external_id)`. Ele preserva o ID interno e descrições válidas quando o novo texto está vazio ou truncado. Os vínculos de habilidades usam o título e a descrição que ficaram salvos.

O Pages recebe os JSON e os arquivos do site Angular. O Kaggle e o Hugging Face recebem um único `vagas.parquet` derivado (15 colunas, sem `description`). O corpus bruto completo (`vagas.db`) é mantido sob acesso controlado para fins acadêmicos mediante solicitação e assinatura de NDA (`272207@unifio.edu.br`). O notebook versionado em `notebooks/kaggle/` permite reenviar e executar a análise; seu código não é editado a cada coleta.

Consulte a [organização do código](https://github.com/diasgarcia/tech-skills-br/blob/main/docs/arquitetura.md) para os contratos de persistência, publicação e testes.
