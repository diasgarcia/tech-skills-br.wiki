# Validação quantitativa

A avaliação compara as respostas das regras com uma referência anotada por humanos. Ela usa os títulos e as descrições salvos. Não depende de consultar novamente os portais.

**Estado atual:** o protocolo está definido. A anotação humana e a publicação das métricas estão pendentes. O projeto ainda não possui uma taxa de acerto demonstrada por este procedimento. Os testes unitários verificam o código, mas não substituem a avaliação científica.

## Partições e ajustes das regras

O piloto prevê 300 anúncios divididos em cerca de 60% para desenvolvimento, 20% para validação e 20% para teste. O tamanho é inicial; não garante precisão para classes raras.

O desenvolvimento permite examinar erros e ajustar keywords, aliases, exclusões e pesos. A validação permite comparar versões. Seu uso repetido influencia decisões e impede tratá-la como avaliação final independente.

O teste fica reservado até o encerramento dos ajustes. Depois de abrir seus resultados, os casos passam a ser conhecidos. Se um erro do teste motivar nova regra, outra amostra independente será necessária para avaliar essa regra.

O sorteio usa uma semente fixa. Anúncios com a mesma URL, descrição normalizada igual de pelo menos 100 caracteres, ou título igual com empresa compatível são agrupados. Um representante é sorteado por grupo. Casos previamente revisados ficam no desenvolvimento. Essa proteção reduz o compartilhamento de cópias entre partições, mas não identifica toda republicação ou paráfrase.

O histórico já foi usado em revisões. A lista de casos conhecidos é incompleta; os revisores devem apontar outros casos usados em ajustes. Por isso, o teste histórico permanece provisório até essa revisão. Reservar anúncios futuros antes de examinar seus erros oferece uma separação mais forte.

## Referência humana

O revisor lê o texto congelado sem consultar as respostas do algoritmo. Ele registra relevância técnica, área principal, senioridade explícita no título e skills citadas. A referência deve distinguir campo pendente de revisão concluída sem skills.

Os nomes de skills existentes usam a grafia canônica da taxonomia congelada. Habilidades fora desse vocabulário são registradas à parte e contam como omissões quando o extrator não as encontra. O revisor não deve inferir uma tecnologia apenas porque outra costuma usá-la. Menções na apresentação da empresa ou nos benefícios não demonstram um requisito do cargo.

Dois revisores independentes e a resolução das divergências são recomendados. Esta primeira etapa aceita uma referência humana final; a concordância entre avaliadores ainda não foi medida. Anotações de IA não constituem uma avaliação humana independente.

## Métricas

| Componente | Métricas previstas |
|---|---|
| Relevância técnica | Acurácia, precisão, recall e F1 por classe, F1 macro e matriz de confusão na amostra retida |
| Área principal | Mesmas métricas, nos anúncios considerados técnicos pelo revisor |
| Senioridade no título | Mesmas métricas para os níveis de entrada e ausência de nível de entrada explícito |
| Skills | Precisão, recall e F1 por skill e micro; F1 macro; igualdade entre listas por anúncio |

Cada skill conta uma vez por anúncio. Skills humanas ausentes da previsão são omissões; skills previstas sem referência humana são falsos positivos. F1 macro dá o mesmo peso às classes presentes na referência ou na previsão. F1 micro reúne as contagens antes do cálculo. A matriz de confusão coloca a referência nas linhas e a previsão nas colunas.

Divisão por zero em precisão, recall e F1 recebe zero. Se todas as listas de skills estiverem vazias, não há F1 macro de skills a estimar. O resultado deve informar essa condição.

## Limites e reprodução

A amostra inicial vem dos anúncios retidos no banco. Ela não inclui todos os descartados. Portanto, não mede o recall da coleta nem quantas vagas técnicas foram excluídas por engano. A avaliação de senioridade mede o título; ela não valida o rótulo nativo do portal nem o filtro completo.

O pacote de avaliação deve preservar textos, partições, vocabulário, data, semente, composição por fonte, commit e hashes das regras. As anotações e os resultados também devem ser preservados. O cálculo usa as regras da versão avaliada sobre os mesmos textos congelados.

O resultado precisa informar o número de casos por classe, as fontes, a partição e a versão das regras. A amostra é agrupada e não probabilística em relação ao mercado brasileiro. Suas métricas não demonstram representatividade nacional.

Os parâmetros atuais `title_boost = 3` e `min_score = 3` são escolhas do método. A comparação com outros valores deve ocorrer no desenvolvimento e na validação, antes da abertura do teste.

Veja também [Escopo e Limitações](Escopo-e-Limitacoes#ameaças-à-validade).

## Referências

- [Separação dos conjuntos de desenvolvimento e teste](https://scikit-learn.org/stable/modules/cross_validation.html).
- [Vazamento de informação](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage).
- [Métricas de classificação](https://scikit-learn.org/stable/modules/model_evaluation.html#classification-metrics).
