# Site e indicadores

O [site](https://diasgarcia.github.io/tech-skills-br/) mantém o mesmo conjunto de dados da exportação JSON publicada. Ele é estático e não consulta os portais a cada busca.

## Abas

| Aba | Conteúdo |
| --- | --- |
| Visão Geral | Total de anúncios, empresas registradas, skill com maior presença e distribuições por área, região e modalidade. |
| Ranking de Habilidades | Habilidades do vocabulário, contagens, grupos e percentuais. |
| Explorador por Área | Habilidades registradas na área selecionada. |
| Explorador de Vagas | Anúncios publicados nos últimos 30 dias, busca e filtro de modalidade. |
| Endpoints da API JSON | Links para os cinco arquivos públicos. |
| Sobre | Descrição direta do projeto e de seus limites. |

O ranking pode incluir habilidades com zero ocorrências. Estar no vocabulário não significa ter sido encontrada na base.

## Buscar anúncios

A busca do explorador considera título, empresa, área, tecnologias, modalidade, fonte, localidade, região e polo. Ela ignora caixa e acentos.

Termos são combinados com AND. Por exemplo, `qa ourinhos playwright` exige os três termos em algum dos campos pesquisados, desconsideradas as palavras de ligação. Prefixos de palavras permitem procurar uma empresa com parte do nome.

O explorador carrega `api/vagas-recentes.json` na primeira abertura da aba. A janela inclui o dia da geração em Brasília e os 29 dias anteriores, pela **data de publicação** do anúncio. A base completa está em `api/vagas.json` e no Kaggle.

### Localidade e modalidade

Quando o estado está informado, a localidade usa `Cidade, UF`. Estados por extenso e separadores diferentes recebem esse formato. A indicação `e Região` é preservada. O país redundante sai somente quando a UF é conhecida. Sem UF, mantemos a cidade e o país informado, sem inferir estado pelo nome ou pelo polo.

Variações de local remoto, como `100% Home Office`, usam `Remoto`. Abrangência nacional usa `Brasil`. A lista não repete Remoto como local e modalidade. A padronização do texto não muda a regra de classificação da modalidade.

## Ver detalhes de uma vaga

No computador, passar o mouse sobre o título abre um painel temporário. Ele fica ao lado ou acima/abaixo do título, sem cobrir o nome selecionado. Não tem botão X. Fecha quando o ponteiro sai do título e do painel.

Clicar no título, usar o teclado ou tocar no celular abre o mesmo conteúdo como modal. Nesse modo há botão X. Escape ou clique no fundo também fecha.

O painel mostra título, empresa, senioridade, modalidade, área, localidade, região, polo, publicação, fonte e habilidades. Usa os dados já carregados; não faz uma nova consulta ao portal.

A descrição completa e a disponibilidade devem ser conferidas na fonte. O painel não tem recurso de salvar anúncio ou de candidatura.

A seta de link direto permanece na última coluna, à direita de Local / Mod., tanto no computador quanto no celular. Ela abre a origem sem passar pelo painel.

## Leitura dos percentuais

| Indicador | Denominador |
| --- | --- |
| Distribuições por área, região e modalidade | Total de anúncios na base. |
| Ranking geral de habilidades | Anúncios com ao menos uma habilidade identificada. |
| Habilidades por área | Anúncios da área com ao menos uma habilidade identificada. |
| Célula do mapa de calor do README | Todos os anúncios da área, inclusive os sem habilidades. |

Uma vaga pode citar várias habilidades. Por isso os percentuais de habilidades não precisam somar 100%.

A API de tecnologias fornece percentuais tanto sobre a base total quanto sobre vagas com habilidades. O ranking do site usa a segunda base.

O total de empresas é uma contagem de nomes registrados. Pode incluir intermediários, nomes confidenciais e variações que a normalização não resolveu. Não é uma confirmação de empregadores únicos.

## Skill com maior presença

O quadrinho usa a média da presença percentual da habilidade nas áreas da base.
Primeiro, divide os anúncios com aquela habilidade pelo total de anúncios de
cada área, inclusive os sem habilidades. Depois, calcula a média dos percentuais.
Todas as áreas têm o mesmo peso. Áreas sem menção entram com zero.

O texto “Presença média por área: X,X%” informa a média, com uma casa decimal.
Não é o percentual da base inteira. A quantidade de áreas com ao menos uma
menção fica na explicação ao passar o ponteiro e no notebook. Essa contagem não
é o critério principal do ranking, pois várias habilidades podem aparecer em
todas as áreas. Empates na média usam a quantidade de áreas com menção, depois
o nome. O indicador não significa presença em todas as vagas nem mede toda a
demanda do mercado.

O notebook no Kaggle apresenta esse ranking em uma seção própria e mantém o
ranking por total de citações. Os rankings podem ter líderes diferentes.

O terceiro gráfico do README usa a mesma média. Ele seleciona as vinte
habilidades mais citadas, depois ordena esse conjunto pela presença média.
As colunas usam o eixo percentual à esquerda. A linha usa a quantidade de
vagas à direita. As escalas são independentes e se ajustam aos maiores valores.

O notebook do Kaggle inclui os três gráficos do README e mantém as tabelas e
os gráficos anteriores. Os gráficos são calculados com o dataset vinculado
à execução, não com imagens prontas do site.

## Atualização e frescor

Os metadados separam `gerado_em`, a geração dos arquivos, de `ultima_coleta`, a última coleta completa válida registrada.

Gerar JSON a partir de uma base antiga não torna a coleta recente. Uma rodada parcial pode atualizar os dados sem renovar o frescor global. Ausência de histórico também deve ser distinguida de coleta atrasada.

Os gráficos do README e o relatório têm calendário próprio. Consulte [Automação e Deploy](Automacao-e-Deploy).

## Interface e segurança

O site mantém o estilo escuro e a navegação adaptada ao celular. As tabelas longas têm rolagem interna. O rodapé mantém links para GitHub, Kaggle e Hugging Face.

Os textos dos anúncios são inseridos como texto, não como HTML executável. Os links externos aceitam HTTP ou HTTPS e usam proteção para abertura em nova aba. Dados ausentes recebem uma indicação explícita, sem inventar informações.

## Medição de acessos

O Google Analytics só carrega após o visitante aceitar a medição. Recusar não limita o uso do site. O botão Privacidade no rodapé permite mudar a escolha, salva neste navegador por até 180 dias.

Os eventos próprios registram a aba selecionada (`select_tab`) e cliques nos links de vagas, GitHub, Kaggle e Hugging Face (`click_resource`). Eles não enviam o texto das buscas nem dados dos anúncios. Recursos de publicidade ficam desativados. Os cookies desta integração usam prefixo e caminho próprios para não misturar o site com o portfólio.

Ao revogar a autorização, a integração bloqueia novos eventos, remove seus cookies e recarrega a página. A medição fica desativada em localhost e fora do endereço publicado do projeto.

As visualizações da página e os eventos podem ser conferidos no relatório Em tempo real do Google Analytics após a publicação e o aceite. Trocar de aba registra um evento próprio, não uma nova página. O build inclui `analytics.js` em todas as publicações do Pages, sem mudanças no banco ou na coleta.
