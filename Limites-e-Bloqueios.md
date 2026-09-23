## Limites e Bloqueios

Medição inicial feita em 05/09/2026. A política incremental foi revista em 23/09/2026. Uma sonda local testou cada fonte. O objetivo foi achar valores seguros para a coleta diária. Os valores abaixo são o piso seguro. O teto exato não foi medido. Nada bloqueou até onde testamos, exceto onde indicado.

| Fonte | Coleta | Enriquecimento |
|---|---|---|
| LinkedIn | 1.0s por request. A 0.5s a API segura as respostas. A coleta usa uma janela móvel de 24 horas. O teto de ~1.000 vagas por termo continua como proteção. | 60 requests seguidos sem bloqueio. |
| InfoJobs | 2.0s. A coleta usa a janela nativa dos últimos 3 dias. 1.0s também funcionou em 75 requests. | 2.0s. Nunca estressado. |
| Vagas.com | 2.0s. A listagem funciona bem. | O detalhe permite ~16-20 requests por IP por dia. Depois o IP fica banido por ~24h. Espaçar os requests não ajuda. É limite de volume, não de ritmo. |
| Solides | 2.0s. A API é lenta e espaça as chamadas sozinha. | Não precisa. A descrição já vem na listagem. |
| Gupy | 1.0s. 0.5s também funcionou. | Não precisa. Só as truncadas legadas. |
| Trampos | 1.0s. | Sem pendentes. |
| GeekHunter | 1.0s. 0.5s também funcionou. | Detalhe nunca estressado. |
| Abler | 1.0s. 0.5s também funcionou. | Não precisa. A descrição já vem na listagem. |
| Recrutei | 1.0s. 0.5s também funcionou. | Não precisa. A descrição já vem na listagem. |

### Pontos importantes

- LinkedIn: 1.0s é o ponto doce. Menos que isso não acelera. Sem o filtro de 24 horas, a fonte pode fazer mais de 4.500 requests e ultrapassar o limite da automação.
- Vagas.com: o único ban real do projeto. O ban dura ~24h e não aumenta com novas tentativas.
- InfoJobs: o filtro `Antiguedad=2` cobre os últimos 3 dias e reduz a paginação. O bloqueio suave já foi visto. Não se repetiu na medição. 2.0s na produção é seguro.
- Solides: os erros 500 de setembro eram um endpoint renomeado. Já corrigido.
- Os coletores param no primeiro bloqueio. A fila continua na próxima rodada.
