# Limites e bloqueios

Os portais podem limitar consultas, mudar o formato das respostas ou ficar indisponíveis. Um intervalo que funcionou antes não garante acesso hoje.

## Configuração atual

Os intervalos padrão ficam em `DELAYS_PADRAO`, em `scraper/config.py`. Eles valem por fonte. As fontes rodam em paralelo, com sessões separadas.

| Fonte | Intervalo entre chamadas | Recorte diário |
| --- | --- | --- |
| LinkedIn | 2,0 s | Janela dinâmica de 8h, 12h ou 24h (`--state-db`, ampliando para 48h/72h após erro ou dias sem coleta saudável); 13 grupos `OR` (29 consultas); parada antecipada por IDs conhecidos; teto de 100 páginas por termo. |
| InfoJobs | 2,0 s | Últimos três dias. |
| Vagas.com | 2,0 s | Busca por termos. |
| Sólides | 2,0 s | Filtros nativos de área e nível. |
| Gupy | 1,0 s | Busca por termos. |
| trampos.co | 1,0 s | Listagem geral. |
| GeekHunter | 1,0 s | Listagem de vagas. |
| Abler | 1,0 s | Sitemap das últimas 24 horas. |
| Recrutei | 1,0 s | Sitemap das últimas 24 horas. |
| Jobbol | 1,5 s | Últimos três dias, com corte local antes do detalhe. |

`--source-delay FONTE SEGUNDOS` altera uma fonte. `--delay` é o fallback para fontes fora da matriz; não altera todos os intervalos da tabela.

O filtro de data reduz a paginação, mas não garante duração fixa. Um termo pode ter muitas páginas. Tentativas, tempo de resposta e enriquecimento também afetam o tempo total.

O LinkedIn omite `analista de integracoes junior`, conforme `linkedin.termos_excluidos` em `coletores.yml`, e combina sinônimos e nichos em 13 grupos booleanos `OR` (`linkedin.grupos_or`), reduzindo de 48 para 29 consultas sem alterar a lista global das outras fontes. Com `--state-db`, rodadas seguintes a uma coleta saudável usam janela de 8h ou 12h e voltam automaticamente para 24h após qualquer falha ou anomalia. O corte reduz consultas, mas não garante ausência de bloqueios.

## Tentativas e interrupções

GET tem tentativas limitadas para erros de conexão e HTTP 429, 500, 502, 503 e 504. Há espera entre tentativas. POST não é repetido automaticamente.

Nas demais fontes, ao receber `HTTP 429` na coleta, apenas a fonte afetada faz até duas pausas de cooldown de 5 minutos por sessão e tenta novamente. Na terceira ocorrência (ou quando `Retry-After` excede o teto de 5 minutos), a sessão daquela fonte é encerrada sem esperar mais. No LinkedIn, o endpoint `jobs-guest` apresenta `HTTP 429` intermitentes por página/requisição enquanto outras consultas seguem respondendo `200`; por isso a sessão usa backoff curto e só interrompe após 5 requisições consecutivas em `429` (ou imediatamente se `Retry-After` exceder o limite), preservando as vagas já coletadas de cada termo e seguindo para o próximo. Bloqueios definitivos (`401` e `403`) não são repetidos. Os anúncios recebidos são preservados, os termos não consultados ficam registrados em `unfetched_terms` para retomada prioritária na próxima rodada, e as outras fontes continuam normalmente.

No enriquecimento, o LinkedIn roda em um runner/IP separado da coleta no `daily_scraper.yml`, com lote limitado (`--limit 40 --delay 2.0`), fila priorizada (vagas nunca tentadas primeiro, seguidas por rotação das tentativas anteriores) e a mesma tolerância de até 5 `HTTP 429` consecutivos antes de interromper o lote. Nas demais fontes, o bloqueio interrompe o lote daquela fonte na primeira ocorrência. Os motivos aparecem no resumo da execução e no diagnóstico. Vagas não resolvidas podem ser revistas em outra rodada, conforme os critérios de seleção.

Uma resposta 200 pode conter uma página vazia, um bloqueio ou uma estrutura diferente da esperada. Isso não deve ser interpretado automaticamente como ausência de vagas. Falhas de contrato precisam ser registradas.

## Observações históricas

Uma medição local em 05/09/2026 testou intervalos e volumes limitados. Ela não mediu o teto dos portais e não representa uma autorização ou garantia de acesso.

- No LinkedIn, 0,5 s não acelerou a coleta naquela medição. A fonte também já teve respostas lentas. A janela de 24 horas foi adotada em 23/09 para reduzir consultas antigas. Em 05/12/2026, após `HTTP 429` intermitentes no `jobs-guest`, o intervalo foi ajustado para 2,0 s com tolerância de até 5 requisições consecutivas em `429` na coleta e no enriquecimento.
- No InfoJobs, houve bloqueio suave mesmo com resposta HTTP 200. O recorte nativo de três dias reduz páginas desnecessárias.
- No Vagas.com, foram observadas restrições após cerca de 16 a 20 consultas de detalhe no mesmo IP. A duração e o volume variam; não são limites oficiais.
- Mudanças de endpoint já causaram erros no Sólides. Diminuir o intervalo não corrige uma mudança de API.
- A Jobbol foi integrada depois dessa medição. Seu intervalo é configuração atual, não resultado daquele teste.

## Como investigar

Confira o resumo da fonte, códigos HTTP, motivos de pendência e `output/collection_metrics.json`. Compare o perfil de coleta: uma janela ou um filtro novo pode mudar o volume sem representar falha.

A rodada parcial pode preservar os dados coletados e ainda terminar com erro para sinalizar a fonte que falhou. Os detalhes da publicação e da recuperação estão em [Automação e Deploy](Automacao-e-Deploy).

Não trate um teste sem bloqueio como prova de que uma coleta maior será aceita.
