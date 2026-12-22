# Modelo de dados

O SQLite tem três tabelas principais e uma tabela de histórico operacional. A release operacional privada guarda o banco completo (corpus bruto sob acesso controlado). As exportações públicas (API JSON e Parquet no Kaggle/Hugging Face) incluem apenas dados derivados, sem a coluna `description` e sem campos internos.

## Tabelas principais

```mermaid
erDiagram
    VAGAS {
        int id PK
        string source
        string external_id
        string title
        string company
        string area
        string seniority
        string location
        string workplace_type
        boolean workplace_declared
        date published_date
        string url
        string description
        string regiao
        string polo
        boolean enrich_encerrada
        string enrichment_status
        string enrichment_reason
        datetime enrichment_attempted_at
        string advertisement_status
        float area_score
        string area_matches
        string search_term
        datetime created_at
        datetime updated_at
    }
    TECNOLOGIAS {
        int id PK
        string nome
        string grupo
    }
    VAGA_TECNOLOGIA {
        int vaga_id PK, FK
        int tecnologia_id PK, FK
    }
    VAGAS ||--o{ VAGA_TECNOLOGIA : "tem"
    TECNOLOGIAS ||--o{ VAGA_TECNOLOGIA : "aparece em"
```

Os tipos no diagrama expressam o significado dos campos. O SQLite armazena datas como texto ISO (`AAAA-MM-DD`) e booleanos como 0 ou 1. O acesso ao banco usa `sqlite3` puro da biblioteca padrão, com o esquema único definido em `storage/schema.sql`.

### Identidades e vínculos

- `vagas.id` é o identificador inteiro interno.
- `(source, external_id)` é único e identifica o anúncio na fonte.
- `external_id` é texto. Algumas fontes usam números; outras usam UUIDs ou códigos. Ele não deve ser convertido globalmente para inteiro.
- `tecnologias.nome` é único e guarda o nome canônico.
- `vaga_tecnologia` relaciona vagas e habilidades. Sua chave composta impede repetir a mesma habilidade na mesma vaga.
- As chaves estrangeiras são habilitadas nas conexões do projeto.

O banco viaja entre rodadas como asset da release. Os IDs não são recriados a cada execução. O CSV de compatibilidade também inclui `db_id`, mas não substitui o backup completo do SQLite.

## Modalidade declarada

`workplace_type` guarda Presencial, Remoto, Híbrido ou Não informado. `workplace_declared` registra se há um campo oficial reconhecido (na coleta ou na revisão local autenticada do LinkedIn) ou uma correção conferida no portal.

Uma modalidade inferida do texto não equivale ao rótulo oficial (`workplace_declared = 0`). No LinkedIn, essa distinção permite preservar o campo declarado ao reavaliar o histórico e manter a inferência como fallback quando a página autenticada não informa rótulo.

## Enriquecimento e disponibilidade

`enrich_encerrada` é um campo legado. Verdadeiro significa que a tentativa foi resolvida por sucesso ou indisponibilidade do anúncio. **Não significa que a vaga deixou de aceitar candidaturas.**

| Campo interno | Significado |
| --- | --- |
| `enrichment_status` | Situação da tentativa: pending, legacy_resolved, succeeded, unavailable ou failed. |
| `enrichment_reason` | Motivo registrado na tentativa. |
| `enrichment_attempted_at` | Data e hora da tentativa registrada. |
| `advertisement_status` | Disponibilidade da página de detalhe: unknown, available ou unavailable. |

Registros antigos resolvidos podem receber `legacy_resolved`. A migração não inventa motivo ou data de tentativa.

Falha temporária não altera a última disponibilidade conhecida. A página disponível pode mostrar um anúncio que já não aceita candidaturas. Os estados internos não comprovam essa condição.

A seleção de pendências também usa o campo legado e critérios por fonte. Ela não corresponde apenas a filtrar `enrichment_status = 'pending'`.

## Histórico de coleta

`coleta_execucoes` mantém uma linha por execução registrada. Ela guarda `run_key`, `coletada_em`, `status`, `escopo_completo`, contagens de vagas brutas, elegíveis e requisições, além dos resumos de fontes e alertas em JSON.

O histórico permite comparar volumes e informar o frescor. Uma correção manual na base não deve ser registrada como coleta completa. Uma rodada parcial não renova o frescor global de uma coleta completa.

`created_at` e `updated_at` pertencem à vaga. Não substituem o histórico de execuções. O resumo diário conta entradas por `created_at`, com conversão para o dia de Brasília.

## Migrações

`storage/migrations.py` controla a versão interna com `PRAGMA user_version`. Importação e manutenção aplicam as migrações necessárias. Um esquema desconhecido deve ser recusado, não recriado silenciosamente.

Faça backup e valide a primeira migração em uma cópia. Não use `--recriar` para atualizar o esquema da base de trabalho.

## Formatos publicados

### Release operacional (`latest`, acesso controlado)

Mantida no repositório privado configurado em `SNAPSHOT_REPO`, a release reúne:

- `vagas.db`: banco completo (corpus bruto com `description`, estados internos e histórico).
- `vagas.csv`: exportação de compatibilidade.
- `snapshot.json`: identificador, origem e hashes dos arquivos.

Os arquivos vêm da mesma cópia consistente. Um CSV não recupera todos os estados operacionais do banco. O acesso acadêmico ao corpus bruto completo pode ser solicitado mediante assinatura de termo de confidencialidade e uso de dados (NDA) pelo e-mail `272207@unifio.edu.br`.

### Parquet no Kaggle e no Hugging Face

O Kaggle e o Hugging Face recebem o mesmo arquivo derivado `vagas.parquet`, com uma linha por anúncio e **15 colunas** (sem o texto bruto `description`). A branch principal do Hugging Face oferece a base atual. A tag `v2026.10.27` (também disponível na [release pública `v2026.10.27`](https://github.com/diasgarcia/tech-skills-br/releases/tag/v2026.10.27)) preserva a versão derivada de 10.099 vagas para citação. [Base atual](https://huggingface.co/datasets/diasgarcia/tech-skills-br) · [Versão de 27/10/2026](https://huggingface.co/datasets/diasgarcia/tech-skills-br/tree/v2026.10.27)

| Colunas | Tipo no Parquet |
| --- | --- |
| source, area, seniority, workplace_type, regiao | Texto com codificação de categorias. |
| external_id, title, company, skills, location, polo, url, search_term | Texto. |
| published_date | Data (`date32`). |
| enrich_encerrada | Booleano. |

`skills` é texto, com nomes separados por `; `. Não é uma lista aninhada. Sem vínculos, o valor pode ser nulo. Para contar habilidades individualmente, o notebook separa os nomes e expande os registros apenas durante a análise.

Categorias preservam os rótulos e comprimem valores repetidos. Não são um ENUM rígido. O texto bruto `description`, os campos internos, o ID do SQLite e as tabelas normalizadas não são publicados nesse Parquet.

### API JSON estática

A API publica resumo, áreas, tecnologias e vagas. `vagas.json` contém a base completa. `vagas-recentes.json` usa os mesmos campos e inclui as publicações do dia da geração em Brasília e dos 29 dias anteriores. Nos dois arquivos, `tecnologias` é uma lista de nomes. A data de publicação usa `DD/MM/AAAA` ou nulo. O recorte recente contém apenas anúncios com data dentro da janela.

O JSON de vagas inclui metadados e link de origem. Não inclui a descrição completa nem os estados internos do enriquecimento.

## Classes e responsabilidades

```mermaid
classDiagram
    class JobSource {
        <<abstract>>
        fetch(terms)
        fetch_term(term)
    }
    class Job {
        source
        external_id
        title
        description
        workplace_declared
        skills
        source_key
        to_row()
    }
    class PoliteSession {
        get(url)
        get_json(url)
        post(url)
        close()
    }
    JobSource --> PoliteSession : consulta
    JobSource --> Job : produz
```

Os dez coletores implementam `JobSource` e produzem objetos `Job`. A persistência no SQLite usa SQL direto via `storage/database.py` e `storage/schema.sql`, sem camada ORM.

Consulte [Arquitetura](Arquitetura) para as responsabilidades dos classificadores, scripts e workflows.

