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

```mermaid
classDiagram
    class JobSource {
        <<abstract>>
        +name
        +fetch(terms)
        +fetch_term(term)
        +_parse(raw)
    }
    class GupySource
    class LinkedInSource
    class VagasComSource
    class ProgramathorSource
    class TramposSource
    class SerpApiSource
    class TheirStackSource
    JobSource <|-- GupySource
    JobSource <|-- LinkedInSource
    JobSource <|-- VagasComSource
    JobSource <|-- ProgramathorSource
    JobSource <|-- TramposSource
    JobSource <|-- SerpApiSource
    JobSource <|-- TheirStackSource

    class PoliteSession {
        +get()
        +get_json()
        +delay
        +retry
    }
    JobSource --> PoliteSession : usa

    class Job {
        +source
        +external_id
        +title
        +description
        +skills
        +area
        +workplace_type
    }
    JobSource --> Job : produz

    class AreaClassifier {
        +is_tech(title, desc)
        +classify(title, desc)
    }
    class SkillExtractor {
        +extract(texts)
    }
    class GeoClassifier {
        +classify(location, workplace)
    }
    class Vaga {
        +source
        +external_id
        +tecnologias
    }
    class Tecnologia {
        +nome
        +grupo
    }
    Vaga --> Tecnologia : "N para N"

    class ScriptImport {
        +importar(csv)
    }
    class ScriptExportSeed {
        +exportar()
    }
    class ScriptPages {
        +export_all_pages_data()
    }
    ScriptImport --> AreaClassifier : usa
    ScriptImport --> GeoClassifier : usa
    ScriptImport --> Vaga : grava
    ScriptPages --> Vaga : lê
```
