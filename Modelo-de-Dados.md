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

O diagrama mostra apenas as classes principais.

```mermaid
classDiagram
    class JobSource {
        <<abstract>>
        +fetch_term(term)
    }
    class GupySource
    class LinkedInSource
    class ProgramathorSource
    JobSource <|-- GupySource
    JobSource <|-- LinkedInSource
    JobSource <|-- ProgramathorSource

    class PoliteSession {
        +delay
        +retry
    }
    JobSource --> PoliteSession

    class Job {
        +title
        +description
        +skills
        +area
    }
    JobSource --> Job

    class AreaClassifier {
        +classify(title, desc)
    }
    class SkillExtractor {
        +extract(texts)
    }
    class Vaga {
        +tecnologias
    }
    class Tecnologia {
        +nome
    }
    Vaga --> Tecnologia
```

