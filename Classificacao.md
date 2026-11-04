# Classificação

A classificação usa o título, a descrição e os campos fornecidos pelo portal. As regras ficam em `scraper/rules/`. Regras linguísticas que exigem contexto também ficam no código.

## Senioridade e relevância

O recorte padrão inclui júnior, estágio, trainee e aprendiz, conforme `seniority.yml`. O título com nível declarado prevalece sobre o filtro da fonte. Sem nível declarado, o sistema usa o campo da fonte e depois sinais como N1 e nível I. Um nível explícito acima do recorte prevalece sobre esses sinais. O modo `--strict` descarta títulos mistos, como Júnior/Pleno.

O filtro de relevância usa `tech_gate`, em `areas.yml`. Primeiro verifica exclusões do título e combinações de título e descrição. Depois procura sinais de tecnologia. O título aceita sinais mais amplos; a descrição exige evidências mais específicas.

Foram adicionadas exclusões para casos observados de qualidade industrial, funções comerciais e redes de água. São correções registradas, não uma lista de falhas atuais. Uma vaga com uma habilidade, como Excel, não é necessariamente uma vaga de TI.

Suporte administrativo/comercial não é suporte de TI. Já um título como Suporte Administrativo pode descrever help desk, infraestrutura e gestão de acessos. Por isso, os títulos ambíguos exigem contexto da descrição para o descarte. Termos como N1, desenvolvimento e sistemas também podem indicar funções de inspeção, produção ou gestão industrial, não software.

Nos estágios de Administração e Engenharia, rotinas administrativas com EPIs e plotagens, suporte a lubrificantes e desenho de chicotes são contextos de descarte. Citar TI ou um curso de Eletrônica não muda a função descrita. As exclusões exigem título e contexto, sem bloquear atividades de redes, software ou firmware apenas pelo curso.

## Área técnica

Cada área tem palavras-chave com pesos. Na configuração atual, uma ocorrência no título vale três vezes o peso da ocorrência na descrição. O piso de classificação é 3.

Um título com evidência acima do piso restringe a disputa às áreas sinalizadas por ele. Entre essas áreas, uma evidência específica forte tem prioridade sobre categorias genéricas. Sem pontuação suficiente, a vaga recebe `Outros/TI Geral`.

Algumas combinações de título e descrição dão prioridade às atividades. Um estágio com Backend no título pode receber QA quando a descrição indica foco em qualidade de software, execução de testes automatizados e criação de cenários funcionais. O fluxo verifica essas exceções após o enriquecimento.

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
- Ignora URLs e e-mails como evidência de habilidade.
- Usa `secoes_descarte.yml` para separar conteúdo técnico de seções finais de benefícios e termos.
- Usa `contextos_descarte.yml` para excluir contextos específicos, inclusive restrições de sufixo de aliases.

As restrições evitam, por exemplo, atribuir Node.js apenas porque o texto cita Node-RED. O ajuste não deve impedir Node.js quando ambos aparecem de forma independente.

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

Quando o rótulo oficial está disponível e foi reconhecido, ele é preservado. O HTML público sem login nem sempre contém o mesmo bloco mostrado na página autenticada.

Sem rótulo, o sistema usa o título, uma modalidade explícita no local e declarações do texto. Reconhece padrões de regime remoto, presencial, híbrido e escalas mistas. Na falta de evidência, salva `Não informado`. Uma cidade, sozinha, não torna a vaga presencial no LinkedIn.

Atividades como “suporte remoto e presencial aos colaboradores” não definem o regime do trabalhador. Benefícios de home office e contextos técnicos, como nuvem híbrida, também não devem definir a modalidade.

### Outras fontes

Usam o campo explícito, depois evidências no título e na descrição. O fallback geral também usa a localização. Uma cidade ou um estado pode resultar em Presencial quando não há outra evidência. Brasil, Brazil ou Nacional, sem outra informação, resulta em Não informado.

Esse fallback é uma inferência, não uma confirmação do portal. Por isso, distribuições de modalidade devem ser interpretadas com os limites da fonte.

## Localidade, polo e região

`normalize_location` usa `Cidade, UF` quando o estado está informado, inclusive por extenso. Mantém `e Região` nos avisos sobre cidades próximas. Sem UF, preserva a cidade e o país informado, sem inferir estado pelo nome. Variações de local remoto usam `Remoto` e de abrangência nacional usam `Brasil`.

Quando o aviso aceita candidaturas de qualquer cidade do Brasil, mantém apenas o local de trabalho informado. Aceitar candidaturas nacionais não significa trabalho remoto.

`geo.py` usa `locations.yml` para atribuir polos e macrorregiões. Polo é um agrupamento do projeto; não comprova o local de uma contratação.

## Validação

Testes unitários verificam regras e casos conhecidos. Eles não medem a taxa de acerto em uma amostra independente de anúncios reais.

A revisão manual de casos conhecidos ajudou a corrigir regras. Falta avaliar uma amostra independente para medir a precisão dos filtros, da classificação e da extração.

Consulte também [Escopo e Limitações](Escopo-e-Limitacoes).
