# Arquitetura

O sistema separa coleta, processamento, persistência e publicação. Funções aplicam regras e transformam dados. Classes mantêm o estado de clientes HTTP, conexões e execuções.

```mermaid
flowchart LR
    A["Coleta<br>scraper/sources"] --> B["Processamento<br>scraper"]
    B --> C["Persistência<br>api + SQLite"]
    C --> D["Publicação<br>scripts + workflows"]
    D --> E["Pages e Kaggle"]
```

A pasta `api/` contém o acesso ao banco. Ela não implementa um servidor HTTP. A [API pública](Manual-de-Uso) é um conjunto de arquivos estáticos.

## Coleta

Cada fonte implementa o contrato de `JobSource`. Os coletores produzem objetos `Job` e contadores de execução. A rodada usa uma sessão HTTP por fonte e, por padrão, consulta as fontes em paralelo.

`PoliteSession` aplica intervalo entre requisições, timeout e tentativas limitadas. GET pode repetir erros de conexão e respostas 429, 500, 502, 503 e 504. POST não tem repetição automática. Essa política não garante acesso nem evita todos os bloqueios.

| Fonte | Listagem e detalhe | Recorte da coleta |
| --- | --- | --- |
| Gupy | API e páginas públicas; enriquecimento quando o texto está incompleto. | Termos do projeto e limites de paginação. |
| LinkedIn | Listagem HTML pública e detalhe público. | Brasil, últimas 24 horas, ordenação pelas mais recentes; teto de 100 páginas por termo. |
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

A listagem usa `candidatos.jobbol.com.br/assets/php/buscar-vagas-redis.php`. O detalhe usa `candidatos.jobbol.com.br/vaga/{jobkey}`. O coletor não precisa de login nem de navegador.

O `jobkey` da listagem permanece como identificador salvo. O coletor consulta o `link` informado pela API, conferindo HTTPS, domínio e compatibilidade com `id_vaga`. O parâmetro de cidade usa `id_cidade` quando o link atual ainda não tem query. O detalhe precisa confirmar o ID e o título da listagem. A URL salva acompanha o endereço consultado.

Quando o link está ausente no formato legado, o coletor consulta `/vaga/{jobkey}`. Uma migração para `/vaga/{novo_id}-{slug}` exige também o histórico de redirecionamento iniciado no endereço solicitado. Falhas HTTP registram a URL final e os redirecionamentos para apoiar o diagnóstico do caminho recebido.

Vagas próprias podem publicar apenas a navegação no JSON-LD. Quando o `JobPosting` está ausente, o coletor lê título, empresa, atividades, requisitos, observações e benefícios no HTML do anúncio. O ID da URL canônica passa pelas mesmas verificações de identidade, título e redirecionamento. As observações técnicas ficam antes dos benefícios para a extração de habilidades. Depois da leitura, o anúncio segue para os filtros normais de TI e nível.

Na rodada padrão, as buscas de TI, estágio, trainee e aprendiz vêm de `coletores.yml`. Termos personalizados usam a busca por cargo. A listagem pede ordem decrescente de data. Anúncios promovidos podem aparecer fora dessa ordem. Por isso, uma vaga antiga não encerra a paginação.

O corte de três dias ocorre antes de buscar o detalhe. A descrição inclui os requisitos técnicos da seção Observações. A empresa informada pode ser um intermediário.

### Anunciantes intermediários

`anunciantes_intermediarios`, em `coletores.yml`, associa nomes de anunciantes às fontes próprias. A lista vale para todas as fontes. A comparação usa o nome inteiro e ignora caixa e acentos. Ela não bloqueia trechos de nomes, menções ou links na descrição.

O fluxo comum aplica o filtro antes do enriquecimento e da exportação. Anúncios coletados na própria fonte são mantidos. Uma republicação só é excluída quando a fonte própria também está selecionada. Por exemplo, uma vaga da Abler na Jobbol é excluída numa rodada com as duas fontes. Uma coleta apenas de Jobbol mantém esse anúncio. Os logs e o relatório informam os descartes. A regra não apaga registros históricos e não garante a mesma cobertura nos dois portais.

## Responsabilidades do código

| Componente | Responsabilidade |
| --- | --- |
| `main.py`, `config.py` e `rules/` | Opções de execução, configuração e vocabulários. |
| `sources/` e `http_client.py` | Consulta e interpretação das fontes. |
| `pipeline.py` e `progress.py` | Coordenação da coleta e progresso. |
| `dedupe.py`, `classifier.py`, `seniority.py`, `skills.py` e `geo.py` | Identidade, filtros e classificação. |
| `checkpoints.py` | Preservação das coletas incrementais que usam checkpoint. |
| `quality.py` e `collection_health.py` | Alertas, histórico e frescor da coleta. |
| `api/database.py`, `models.py` e `migrations.py` | Conexões SQLite, modelos e migrações. |
| Scripts de importação e enriquecimento | Consolidação de vagas e atualização dos vínculos de habilidades. |
| `api/snapshots.py` e `scripts/release_snapshot.py` | Preparação, validação e publicação de snapshots. |
| Exportadores e `build_pages.py` | CSV, Markdown, JSON, SVG, Parquet e artefato do site. |
| `.github/web/` | HTML, CSS e JavaScript do site estático. |

## Persistência e consumo

O banco local padrão é `data/vagas.db`. A release `latest` transporta o banco entre rodadas. Não há recriação diária pelo CSV.

O importador usa a identidade `(source, external_id)`. Ele preserva o ID interno e descrições válidas quando o novo texto está vazio ou truncado. Os vínculos de habilidades usam o título e a descrição que ficaram salvos.

O Pages recebe os JSON e os arquivos do site. O Kaggle recebe um único `vagas.parquet`. O notebook versionado em `notebooks/kaggle/` permite reenviar e executar a análise; seu código não é editado a cada coleta.

O explorador carrega `api/vagas-recentes.json` somente ao abrir a aba e mantém os dados em memória até recarregar a página. A busca consulta todo o recorte; a tabela monta 50 linhas por vez e acrescenta lotes durante a rolagem. O botão “Mostrar mais vagas” também permite avançar pelo teclado. Uma falha de carregamento oferece nova tentativa na própria aba, sem bloquear os resumos e rankings.

O arquivo recente é gerado em cada montagem do site. Inclui anúncios publicados no dia da geração em Brasília ou nos 29 dias anteriores. Datas ausentes e futuras ficam fora do recorte. `api/vagas.json` preserva a base completa, com os mesmos campos e endereço.

Consulte a [organização do código](https://github.com/diasgarcia/tech-skills-br/blob/main/docs/arquitetura.md) para os contratos de persistência, publicação e testes.
