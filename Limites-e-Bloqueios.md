# Limites e bloqueios

Os portais podem limitar consultas, mudar o formato das respostas ou ficar indisponíveis. Um intervalo que funcionou antes não garante acesso hoje.

## Configuração atual

Os intervalos padrão ficam em `DELAYS_PADRAO`, em `scraper/config.py`. Eles valem por fonte. As fontes rodam em paralelo, com sessões separadas.

| Fonte | Intervalo entre chamadas | Recorte diário |
| --- | --- | --- |
| LinkedIn | 1,0 s | Últimas 24 horas; teto de 100 páginas por termo. |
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

O LinkedIn omite `analista de integracoes junior`, conforme `linkedin.termos_excluidos` em `coletores.yml`. A busca no singular continua ativa, e as outras fontes mantêm a variante plural. O corte reduz consultas, mas não garante ausência de bloqueios.

## Tentativas e interrupções

GET tem tentativas limitadas para erros de conexão e HTTP 429, 500, 502, 503 e 504. Há espera entre tentativas. POST não é repetido automaticamente.

Dois HTTP 429 seguidos interrompem as chamadas da sessão daquela fonte.
Se o `Retry-After` pedir mais de 30 segundos de espera, a sessão para já
no primeiro 429. Uma espera menor é respeitada na nova tentativa.
Os anúncios recebidos são preservados. O log informa os termos restantes
que ficaram sem consulta, e as outras fontes continuam. A próxima rodada
inicia uma sessão nova.

No enriquecimento, um bloqueio pode interromper o lote daquela fonte. Os motivos aparecem no diagnóstico. Vagas não resolvidas podem ser revistas em outra rodada, conforme os critérios de seleção.

Uma resposta 200 pode conter uma página vazia, um bloqueio ou uma estrutura diferente da esperada. Isso não deve ser interpretado automaticamente como ausência de vagas. Falhas de contrato precisam ser registradas.

## Observações históricas

Uma medição local em 05/09/2026 testou intervalos e volumes limitados. Ela não mediu o teto dos portais e não representa uma autorização ou garantia de acesso.

- No LinkedIn, 0,5 s não acelerou a coleta naquela medição. A fonte também já teve respostas lentas. A janela de 24 horas foi adotada em 23/09 para reduzir consultas antigas.
- No InfoJobs, houve bloqueio suave mesmo com resposta HTTP 200. O recorte nativo de três dias reduz páginas desnecessárias.
- No Vagas.com, foram observadas restrições após cerca de 16 a 20 consultas de detalhe no mesmo IP. A duração e o volume variam; não são limites oficiais.
- Mudanças de endpoint já causaram erros no Sólides. Diminuir o intervalo não corrige uma mudança de API.
- A Jobbol foi integrada depois dessa medição. Seu intervalo é configuração atual, não resultado daquele teste.

## Como investigar

Confira o resumo da fonte, códigos HTTP, motivos de pendência e `output/collection_metrics.json`. Compare o perfil de coleta: uma janela ou um filtro novo pode mudar o volume sem representar falha.

A rodada parcial pode preservar os dados coletados e ainda terminar com erro para sinalizar a fonte que falhou. Os detalhes da publicação e da recuperação estão em [Automação e Deploy](Automacao-e-Deploy).

Não trate um teste sem bloqueio como prova de que uma coleta maior será aceita.
