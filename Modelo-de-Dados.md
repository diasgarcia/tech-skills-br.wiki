# Modelo de Dados

## Diagrama Entidade-Relacionamento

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
        date published_date
        string url
        string description
        string regiao
        string polo
        int enrich_encerrada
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
    TECNOLOGIAS ||--o{ VAGA_TECNOLOGIA : "é citada em"
```

Regras:

- `(source, external_id)` é UNIQUE. É a identidade real da vaga.
- `vaga_tecnologia` é N:N. Ela liga vagas a tecnologias.
- `enrich_encerrada = 1` marca vaga com anúncio encerrado. Ela não é buscada de novo.

## Diagrama de Classes

O diagrama completo é grande. Por isso ele está dividido em três partes.

### Parte 1: Coletores e modelo de vaga

```mermaid
classDiagram
    class JobSource {
        <<abstract>>
        +name
        +label
        +fetch(terms)
        +fetch_term(term)
    }
    class GupySource {
        +name = "gupy"
        +label = "Gupy"
        +fetch_term(term)
        +_parse(raw, term)
    }
    class LinkedInSource {
        +name = "linkedin"
        +label = "LinkedIn Jobs"
        +fetch_term(term)
        +_parse_page(html, term)
        +_parse_card(card, term)
        +_fetch_description(id)
        +_modalidade(location)
    }
    class VagasComSource {
        +name = "vagas"
        +label = "Vagas.com.br"
        +fetch_term(term)
        +_parse_page(html, term)
        +_workplace(location)
    }
    class ProgramathorSource {
        +name = "programathor"
        +label = "ProgramaThor"
        +fetch(terms)
        +fetch_term(term)
        +_parse_page(html, term)
        +_get_page_html(url, params)
        +_senioridade(campos)
    }
    class TramposSource {
        +name = "trampos"
        +label = "Trampos.co"
        +fetch_term(term)
        +_parse(raw, term)
        +_modalidade(raw)
        +_descricao(raw)
    }
    class SerpApiSource {
        +name = "serpapi"
        +label = "SerpApi (Google Jobs)"
        +fetch_term(term)
        +_parse(raw, term)
    }
    class TheirStackSource {
        +name = "theirstack"
        +label = "TheirStack API"
        +fetch_term(term)
        +_parse(raw, term)
    }
    JobSource <|-- GupySource
    JobSource <|-- LinkedInSource
    JobSource <|-- VagasComSource
    JobSource <|-- ProgramathorSource
    JobSource <|-- TramposSource
    JobSource <|-- SerpApiSource
    JobSource <|-- TheirStackSource

    class PoliteSession {
        +get(url)
        +get_json(url)
        +last_status_code
        +delay_seconds
    }
    JobSource --> PoliteSession

    class Job {
        +source
        +external_id
        +title
        +company
        +description
        +workplace_type
        +published_date
        +skills
        +area
        +regiao
        +polo
    }
    JobSource --> Job : produz
```

### Parte 2: Classificadores e deduplicação

```mermaid
classDiagram
    class AreaClassifier {
        +title_boost
        +min_score
        +areas
        +is_tech(title, description)
        +classify(title, description)
        +score_all(title, description)
    }
    class SkillExtractor {
        +skills
        +case_sensitive
        +groups
        +secoes_descarte
        +extract(texts)
        +from_file(path)
    }
    class GeoClassifier {
        +polo_patterns
        +ufs_map
        +classify(location, workplace_type)
    }
    class Deduplicador {
        <<modulo>>
        deduplicate(jobs)
        _identidade_empresa(nome)
        _mesma_empresa(a, b)
    }
```

### Parte 3: Banco e scripts

`Vaga` e `Tecnologia` são modelos ORM do SQLAlchemy: no código elas têm só as colunas (atributos) e o `__repr__`. `vaga_tecnologia` não é uma classe, é uma tabela associativa.

```mermaid
classDiagram
    class Vaga {
        +id
        +source
        +external_id
        +title
        +company
        +area
        +enrich_encerrada
        +published_date
        +created_at
        +updated_at
        +tecnologias
        +__repr__()
    }
    class Tecnologia {
        +id
        +nome
        +grupo
        +vagas
        +__repr__()
    }
    class vaga_tecnologia {
        <<tabela>>
        +vaga_id
        +tecnologia_id
    }
    Vaga --> vaga_tecnologia
    vaga_tecnologia --> Tecnologia

    class ScriptImport {
        <<modulo>>
        CAMPOS_TEXTO
        MIN_DATA_CORTE
        importar(csv_path)
        csv_mais_recente(dir)
        main()
    }
    class ScriptExportSeed {
        <<modulo>>
        COLUNAS_EXPORTACAO
        exportar_seed(db_path)
        main()
    }
    class ScriptPages {
        <<modulo>>
        PAGES_API_DIR
        export_all_pages_data()
        main()
    }
    class ScriptReport {
        <<modulo>>
        generate_db_report(db_path)
        main()
    }
    ScriptImport --> Vaga : grava
    ScriptExportSeed --> Vaga : lê
    ScriptPages --> Vaga : lê
    ScriptReport --> Vaga : lê
```

