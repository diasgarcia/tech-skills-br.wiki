A classificação usa regras declaradas em YAML em `scraper/rules/`. Edite as regras, não o código — o mesmo vale para a coleta: os termos de busca e os filtros nativos por portal vivem em `coletores.yml`.

## Portão de relevância

O portão descarta vagas fora de tecnologia. A busca dos portais devolve muito ruído (Analista Contábil, Analista Fiscal).

```mermaid
flowchart TD
    T["Título"] --> X{Excluído?}
    X -- sim --> N["Descarta"]
    X -- não --> G{Sinal forte?}
    G -- sim --> V["Vaga tech"]
    G -- não --> D["Descrição"]
    D --> B{Sinal forte?}
    B -- sim --> V
    B -- não --> N
```

O título aceita sinais amplos. A descrição aceita só sinais estritos. A descrição curta do Vagas.com é cheia de palavras genéricas.

## Pontuação por área

Cada área tem palavras-chave com peso.

- Keyword no título vale `title_boost` (3x) mais que na descrição.
- A área com maior pontuação vence.
- Em empate, vence a área com evidência mais específica.
- Abaixo de `min_score` (3,0), a vaga cai em `Outros/TI Geral`.

Duas regras recentes refinam a disputa:

- **Precedência do título específico:** entre as áreas sinalizadas pelo título, a que casou keyword de **peso alto no título** vence as genéricas — "Estágio em Desenvolvimento de Software - Android" vai para `Mobile`, não para `Engenharia de Software` só porque a descrição repete o boilerplate de "engenharia de software". O mesmo vale para `Suporte Técnico`: "Analista de Suporte N1" vai para `Service Desk / Help Desk`, "Técnico Suporte VOLANTE" para `Field Service / Hardware`, e título com "infraestrutura" vai para `Infraestrutura / Redes`.
- **Suporte disfarçado:** "Analista de Sistemas" cuja descrição é só atendimento/chamados vira `Suporte Técnico`; título de sustentação ("Analista de Sustentação de Sistemas") também. Título de dev ("Desenvolvedor de Software") **nunca** vira suporte (guarda de stack).

O portão também exclui falsos positivos de título como "Programador de Corte a laser" (CNC), "Estágio para Área de Processos e Qualidade" e vagas de campo/vendas/call center ("Instalador", "Promotor de Vendas", "Atendente de SAC", "Cobrança/Retenção"...). Suporte de TI continua entrando.

As 17 áreas do vocabulário:

`Data`, `Inteligência Artificial`, `Frontend`, `Backend`, `Mobile`, `DevOps`, `QA`, `Fullstack`, `Engenharia de Software`, `Design / UI / UX`, `Sistemas / ERP`, `Service Desk / Help Desk`, `Field Service / Hardware`, `Suporte Técnico`, `Infraestrutura / Redes`, `Segurança`, `Hardware / Eletrônica` (mais o fallback `Outros/TI Geral`).

## Extração de skills

O `skills.yml` declara tecnologias e habilidades técnicas com aliases, organizadas em grupos. A quantidade muda conforme a versão da taxonomia:

```yaml
linguagens:
  Python: [python, python3]
  "C#": ["c#", csharp, c sharp]
  Go: [golang, go lang, ~Go]
```

- O casamento é por palavra inteira. "go" não casa dentro de "Goiânia".
- `C#` e `C++` preservam os símbolos.
- Alias com maiúscula casa com caixa exata e também sem diferenciar caixa (ex.: `pfSense`). O prefixo `~` restringe para só caixa exata.
- As seções de benefícios são ignoradas (`secoes_descarte.yml`).

As regras descrevem o método; elas não demonstram, por si só, sua taxa de acerto. O projeto ainda precisa definir como e quando fará a validação manual. Essa decisão está registrada na [issue #12](https://github.com/diasgarcia/tech-skills-br/issues/12). Os valores configurados de `title_boost` e `min_score` são ambos 3. Eles ainda não possuem uma avaliação empírica que demonstre que são os melhores valores.

## Deduplicação

A mesma vaga aparece em portais diferentes.

- O fingerprint une título normalizado e empresa padronizada.
- Nomes de empresa com sufixos e palavras genéricas são descartados.
- Vaga sem empresa identificável não é cruzada entre portais.
- Em duplicata, vence a ocorrência com descrição mais longa.

## Modalidade e região

- **Modalidade (`infer_workplace` em `models.py`):** usa primeiro o rótulo explícito do portal. Depois, usa o título, a descrição e a localização. Um termo operacional, como "suporte remoto", não define a modalidade da vaga. Uma localização que contém somente "Brasil", "Brazil" ou "Nacional" vira "Não informado". Uma cidade ou um estado indica trabalho presencial quando não existe outra informação.
- **Estratificação geográfica (`geo.py`):** mapeia 62 polos e agrupamentos geográficos definidos pelo projeto, distribuídos nas 5 macrorregiões, conforme `locations.yml`.
