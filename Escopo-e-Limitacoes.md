## Escopo e Limitações

O tech-skills-br apoia umo projeto de dados sobre as habilidades técnicas citadas em anúncios de vagas de entrada em tecnologia no Brasil. Os resultados descrevem os anúncios encontrados e as menções identificadas nos textos disponíveis.

### Escopo

- O estudo concentra-se em vagas de entrada, especialmente **estágio, trainee, aprendiz, júnior e denominações equivalentes**. Os demais níveis ficam fora do recorte.
- O objetivo principal é **identificar, agregar e analisar habilidades técnicas citadas nos anúncios coletados**. O projeto não funciona como portal de empregos.
- A disponibilização de títulos, empresas, localidades e links de vagas no dashboard é consequência do processo de coleta e da necessidade de rastreabilidade dos dados. **O projeto não se propõe a divulgar, recomendar ou intermediar vagas de emprego.**
- O projeto não pretende produzir um censo completo de todas as vagas de tecnologia existentes no Brasil. Os resultados representam as vagas encontradas pelas fontes, termos de busca e critérios definidos na metodologia.
- O projeto prioriza vagas relacionadas à área de tecnologia e exclui anúncios identificados como fora desse escopo.

### Limitações

- A cobertura depende da disponibilidade e do funcionamento das fontes utilizadas para coleta.
- Diferentes plataformas possuem níveis distintos de detalhamento e podem apresentar informações ausentes ou estruturadas de formas diferentes.
- Uma mesma oportunidade pode aparecer em mais de uma fonte; mecanismos de deduplicação são utilizados para reduzir esse efeito, mas não garantem identificação perfeita em todos os casos.
- A classificação de áreas, senioridade, localização e habilidades é realizada automaticamente a partir de regras definidas pelo projeto e está sujeita a erros de classificação.
- A extração de skills identifica tecnologias e competências contempladas pelo vocabulário e pelas regras adotadas; portanto, termos não previstos podem não ser reconhecidos.
- Os resultados refletem o período em que as coletas foram realizadas e não devem ser interpretados como uma representação permanente do mercado de trabalho.
- A exibição das vagas coletadas é um efeito secundário da necessidade de rastreabilidade dos dados, e não uma finalidade do projeto.

### Ameaças à validade

#### O que os indicadores representam

Uma menção no anúncio não mede a necessidade real da habilidade no trabalho, a proficiência exigida ou uma contratação. Um anúncio também pode oferecer mais de uma posição. A unidade observada é o registro de anúncio após os filtros e a deduplicação; ele não equivale necessariamente a uma oportunidade única.

O vocabulário inclui linguagens, ferramentas, métodos, certificações e práticas técnicas. Ele não cobre todas as competências profissionais. Um termo ausente da taxonomia pode não aparecer no ranking. A ausência de uma skill registrada não prova ausência de requisito técnico.

Nos rankings de skills do painel e do notebook, a frequência usa apenas anúncios com ao menos uma habilidade identificada como base. No explorador por área, a base se restringe à área selecionada. Uma vaga pode citar várias habilidades; os percentuais não precisam somar 100%. Outros gráficos podem usar o total de anúncios, conforme a legenda.

A análise dos dados exige relacionar competências e conhecimentos transferíveis. A ausência do nome de uma ferramenta nas referências públicas, por si só, não demonstra falta de preparo dos estudantes.

#### Erros no processamento e uso de casos conhecidos

Os filtros, a classificação e a extração usam regras. Os testes unitários verificam comportamentos esperados, mas não medem a taxa de acerto em anúncios reais. Ainda não há métricas publicadas com uma amostra de referência anotada por humanos. A forma e o momento dessa avaliação ainda serão definidos.

Parte das regras foi ajustada após a análise de erros na base. Esses casos são úteis para corrigir o sistema, mas não fornecem uma avaliação independente das mesmas regras. Como parte do histórico já foi examinada, uma avaliação com vagas antigas pode conter casos conhecidos. Uma amostra futura pode reduzir esse risco, mas adiar toda a validação também pode deixar problemas sem medição durante a coleta. Essa decisão permanece aberta na [issue #12](https://github.com/diasgarcia/tech-skills-br/issues/12).

A deduplicação pode unir anúncios distintos da mesma empresa e manter cópias não reconhecidas. O cruzamento entre portais ocorre na rodada de coleta; a chave persistente do banco é o par fonte e identificador externo. Cópias que chegam em rodadas diferentes podem permanecer. A avaliação da classificação não resolve esse limite.

Descrições incompletas, anúncios encerrados e falhas no enriquecimento reduzem o texto disponível. Esse problema pode ocorrer mais em uma fonte, período ou tipo de vaga. As frequências refletem essa disponibilidade desigual.

#### Cobertura e generalização

As fontes, os termos de busca e os filtros formam uma amostra de conveniência. Ela não representa um censo nem uma amostra probabilística do mercado brasileiro. Empresas que publicam em vários portais e fontes com maior volume podem ter mais peso nos resultados.

Coletar três vezes por dia aumenta as oportunidades de observação. A chave da fonte evita inserir novamente o mesmo identificador em cada rodada. Ainda assim, anúncios de curta duração podem não ser observados. Indisponibilidade de portais, limites de consulta e mudanças no calendário também afetam a cobertura.

A localização informada pode indicar o escritório, o local de atuação ou a abrangência do anúncio. Esses significados nem sempre são separados pela fonte. A região atribuída não demonstra, por si só, onde ocorreu uma contratação.

#### Conclusões e rastreabilidade

Ranks e percentuais podem mudar com novas fontes, correções, descrições enriquecidas e versões da taxonomia. Resultados de períodos diferentes precisam identificar a base e as regras utilizadas. O Git preserva o código e o Kaggle mantém versões do dataset, mas a interpretação exige associar os dados à versão das regras.

Classes raras e descrições ausentes podem tornar resultados instáveis. Uma futura validação precisa decidir como representar fontes, áreas, períodos, anúncios aceitos e anúncios descartados. Intervalos estatísticos, se calculados, não eliminam os vieses da amostra de conveniência.
