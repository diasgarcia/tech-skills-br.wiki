# Classificação

A classificação usa o título, a descrição e os campos fornecidos pelo portal. As regras ficam em `scraper/rules/`. Regras linguísticas que exigem contexto também ficam no código.

## Senioridade e relevância

O recorte padrão inclui júnior, estágio, trainee e aprendiz, conforme `seniority.yml`. O modo `--strict` descarta títulos mistos, como Júnior/Pleno. Não há preenchimento automático de senioridade ausente como Júnior.

O filtro de relevância usa `tech_gate`, em `areas.yml`. Primeiro verifica exclusões do título e combinações de título e descrição. Depois procura sinais de tecnologia. O título aceita sinais mais amplos; a descrição exige evidências mais específicas.

Foram adicionadas exclusões para casos observados de qualidade industrial, funções comerciais e redes de água. São correções registradas, não uma lista de falhas atuais. Uma vaga com uma habilidade, como Excel, não é necessariamente uma vaga de TI.

Suporte administrativo/comercial não é suporte de TI. Já um título como Suporte Administrativo pode descrever help desk, infraestrutura e gestão de acessos. Por isso, os títulos ambíguos exigem contexto da descrição para o descarte. Termos como N1, desenvolvimento e sistemas também podem indicar funções de inspeção, produção ou gestão industrial, não software.

Nos estágios de Administração e Engenharia, rotinas administrativas com EPIs e plotagens, suporte a lubrificantes e desenho de chicotes são contextos de descarte. Citar TI ou um curso de Eletrônica não muda a função descrita. As exclusões exigem título e contexto, sem bloquear atividades de redes, software ou firmware apenas pelo curso.

## Área técnica

Cada área tem palavras-chave com pesos. Na configuração atual, uma ocorrência no título vale três vezes o peso da ocorrência na descrição. O piso de classificação é 3.

Um título com evidência acima do piso restringe a disputa às áreas sinalizadas por ele. Entre essas áreas, uma evidência específica forte tem prioridade sobre categorias genéricas. Sem pontuação suficiente, a vaga recebe `Outros/TI Geral`.

Exemplos das regras:

- Android no título pode indicar Mobile, mesmo com menções genéricas a engenharia de software.
- Suporte N1 pode indicar Service Desk / Help Desk.
- Suporte com infraestrutura no título pode indicar Infraestrutura / Redes.
- Um título genérico de sistemas com atividades de atendimento pode indicar Suporte Técnico. Evidência de desenvolvimento específico protege contra essa mudança.
- Sustentação de sistemas ou aplicações no título indica Suporte Técnico, mesmo sem descrição. Essa expressão só no corpo não cria o mesmo sinal; uma área específica de desenvolvimento no título continua com prioridade.
- Desenvolvimento de embarcados e tecnologia embarcada indicam Hardware / Eletrônica. As regras incluem variantes de singular e plural.

As áreas configuradas são Data, Inteligência Artificial, Frontend, Backend, Mobile, DevOps, QA, Fullstack, Engenharia de Software, Design / UI / UX, Sistemas / ERP, Service Desk / Help Desk, Field Service / Hardware, Suporte Técnico, Infraestrutura / Redes, Segurança e Hardware / Eletrônica, além do fallback Outros/TI Geral.

## Habilidades

`skills.yml` declara nomes canônicos, grupos e aliases. O extrator consulta **título e descrição**. Uma vaga pode ter várias habilidades, mas cada habilidade gera apenas um vínculo com aquela vaga.

```yaml
linguagens:
  Python: [python, python3]
  "C#": ["c#", csharp, c sharp]
  Go: [golang, go lang, ~Go]
```

O extrator aplica estas regras:

- Normaliza caixa e acentos, mas preserva `#` e `+` para distinguir C#, C++ e C.
- Usa limites de palavras. Um alias não deve casar dentro de outra palavra.
- Aliases com `~` exigem caixa exata. Os demais podem casar sem distinguir caixa.
- Aceita padrões de frase no vocabulário. A maioria usa o texto normalizado. Alguns preservam a pontuação para distinguir uma sigla isolada de parte de um nome ou valor, como JS em Node.js e R em R$.
- Ignora URLs e e-mails como evidência de habilidade.
- Usa `secoes_descarte.yml` para ignorar blocos de benefícios e termos. Um novo título de requisitos, atividades ou diferenciais retoma a leitura, inclusive depois de Informações adicionais.
- Confere os títulos de seção no texto original. Palavras como atividades no meio de uma frase sobre benefícios não retomam a extração.
- Reinsere separadores em rótulos conhecidos que o HTML deixou colados ao texto, como em `remotoNoções de ITIL`.
- Exclui os nomes de cursos nas declarações de formação acadêmica. Uma menção técnica independente no título, nos requisitos ou nas atividades continua válida.
- Usa `contextos_descarte.yml` para excluir contextos específicos, inclusive restrições de sufixo de aliases.

As restrições evitam, por exemplo, atribuir Node.js apenas porque o texto cita Node-RED. O ajuste não deve impedir Node.js quando ambos aparecem de forma independente.

Uma menção a API REST ou RESTful gera apenas a habilidade API REST. APIs exige uma menção genérica independente no anúncio. Web API, por si só, conta como APIs.

Os aliases de suporte reconhecem atividades descritas diretamente, como triagem de chamados, primeiro nível de atendimento, criação de contas e manutenção de notebooks. A extração distingue uma tecnologia de um termo mais amplo. SQL Server exige uma menção independente a SQL para gerar os dois vínculos. O mesmo vale para Windows Server e Windows. O vínculo com VMware exige uma menção a VMware ou a seus produtos, como ESXi, vSphere e vCenter.

Na Jobbol, a seção técnica Observações é preservada antes dos benefícios. Isso evita perder requisitos adicionais no corte de seções.

O texto obtido é salvo sem truncamento. O enriquecimento busca a descrição completa quando a listagem fornece apenas um resumo, mas falhas de acesso podem impedir essa recuperação. Uma vaga sem vínculo também pode usar termos fora do vocabulário ou não informar requisitos identificáveis. Esse resultado não prova que a vaga não exige habilidades.

## Deduplicação

A deduplicação da rodada usa identidades fortes primeiro:

1. Fonte e identificador externo.
2. URL exata.
3. Identificador da vaga reconhecido no link.

O fallback por texto só cruza **fontes diferentes**. Ele exige título igual após normalização, empresa compatível, mesma cidade e datas de publicação separadas por até sete dias. UFs conhecidas não podem divergir. Local genérico ou data ausente impede esse fallback.

A comparação de empresa remove termos genéricos e sufixos jurídicos. Marcas de duas letras, como MV, FI e EY, continuam válidas. Nomes sem identidade suficiente não são cruzados.

Entre duplicatas, fica o registro com a descrição mais longa. IDs diferentes da mesma fonte não são unidos apenas por título e empresa. Descrição igual não é um requisito do fallback atual.

A identidade do banco continua sendo `(source, external_id)`. Cópias recebidas em rodadas diferentes podem permanecer.

## Modalidade

O campo oficial do portal tem prioridade. `workplace_declared` distingue modalidade declarada de modalidade inferida. Correções por vaga conferidas no portal ficam em `workplace_overrides.yml`.

### LinkedIn

Na coleta automática (HTML público, sem login), o rótulo oficial de modalidade frequentemente não aparece. Quando disponível, ele é salvo com `workplace_declared = 1`; na ausência dele, o sistema usa o título, uma modalidade explícita no local e declarações do texto (`workplace_declared = 0`). Na falta de evidência, salva `Não informado`. Uma cidade, sozinha, não torna a vaga presencial no LinkedIn.

Atividades como “suporte remoto e presencial aos colaboradores” não definem o regime do trabalhador. Benefícios de home office e contextos técnicos, como nuvem híbrida, também não devem definir a modalidade.

Para recuperar os rótulos oficiais que só aparecem na página autenticada, as modalidades do LinkedIn são revisadas periodicamente por um **script executado localmente** (fora do repositório), que exige **login em uma conta do LinkedIn**:

- **Seleção:** busca vagas do LinkedIn ainda sem rótulo oficial (`workplace_declared = 0`), priorizando `Não informado` e depois revisando as inferidas por texto.
- **Rótulo encontrado:** grava o valor oficial (`Presencial`, `Híbrido` ou `Remoto`) em `workplace_type` e marca `workplace_declared = 1`, sobrescrevendo qualquer inferência anterior divergente.
- **Sem rótulo oficial:** não altera o banco principal — a vaga mantém a inferência por texto (ou `Não informado`) com `workplace_declared = 0` — e fica registrada em um controle local para ser pulada nas próximas execuções.
- **Publicação:** o banco atualizado é publicado na release para refletir no painel e nos datasets.

### Outras fontes

Usam o campo explícito, depois evidências no título e na descrição. O fallback geral também usa a localização. Uma cidade ou um estado pode resultar em Presencial quando não há outra evidência. Brasil, Brazil ou Nacional, sem outra informação, resulta em Não informado.

Esse fallback é uma inferência, não uma confirmação do portal. Por isso, distribuições de modalidade devem ser interpretadas com os limites da fonte.

## Localidade, polo e região

`normalize_location` usa `Cidade, UF` quando o estado está informado, inclusive por extenso. Mantém `e Região` nos avisos sobre cidades próximas. Sem UF, preserva a cidade e o país informado, sem inferir estado pelo nome. Variações de local remoto usam `Remoto` e de abrangência nacional usam `Brasil`.

Quando o aviso aceita candidaturas de qualquer cidade do Brasil, mantém apenas o local de trabalho informado. Aceitar candidaturas nacionais não significa trabalho remoto.

`geo.py` usa `locations.yml` para atribuir polos e macrorregiões. Polo é um agrupamento do projeto; não comprova o local de uma contratação.

## Validação

Testes unitários verificam regras e casos conhecidos. A medição da extração usa 370 anúncios da release `v2026.10.27`. O micro-F1 e os dados por vaga estão na [validação da extração](https://github.com/diasgarcia/tech-skills-br/blob/main/docs/validacao/validacao.md).

A revisão manual encontrou 11 anúncios com erro, ou **2,97% da amostra**. Sete citavam habilidades ausentes do catálogo e quatro estavam fora do escopo de TI. Cada anúncio com erro foi contado uma vez. O método e as fichas estão na [revisão manual](https://github.com/diasgarcia/tech-skills-br/blob/main/docs/validacao/revisao-manual.md).

Consulte também [Escopo e Limitações](Escopo-e-Limitacoes).
