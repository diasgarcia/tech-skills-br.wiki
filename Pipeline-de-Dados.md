# Pipeline de dados

## Coleta local

`main.py` consulta os portais e grava as saídas em `output/`. Ele não importa a rodada no SQLite nem publica a base.

```mermaid
flowchart TD
    A["Portais selecionados"] --> B["Normaliza os registros"]
    B --> C["Filtra senioridade"]
    C --> D["Deduplica a rodada"]
    D --> E["Filtra relevância tecnológica"]
    E --> F["Enriquece LinkedIn, se habilitado"]
    F --> G["Classifica área e extrai habilidades"]
    G --> H["Define modalidade, polo e região"]
    H --> I["Valida qualidade e grava CSVs,<br>relatório e métricas"]
```

Os coletores que precisam do detalhe para formar a vaga continuam fazendo essas chamadas com `--no-enrich`. Essa opção desativa apenas o enriquecimento do LinkedIn durante a coleta.

Abler e Recrutei usam checkpoints para preservar progresso. O checkpoint só é confirmado quando seus registros completos foram recebidos pelo pipeline. Um arquivo inválido não deve ser apagado para esconder a falha.

## Consolidação local

A base de trabalho vem da release, não de `git pull`. Preserve alterações locais antes de baixar um snapshot.

```mermaid
sequenceDiagram
    actor O as Operador
    participant R as Release latest
    participant C as main.py
    participant F as Portais
    participant I as import_csv.py
    participant B as SQLite local
    participant E as Enriquecimento
    O->>R: baixa e valida o snapshot
    R-->>B: banco existente
    O->>C: inicia coleta
    C->>F: consulta as fontes selecionadas
    F-->>C: anúncios públicos
    C-->>O: CSVs e métricas em output
    O->>I: importa o CSV da rodada
    I->>B: insere ou atualiza por fonte e ID
    O->>E: revisa descrições pendentes
    E->>B: salva campos e habilidades
    O->>B: reclassifica áreas pendentes
```

A importação aplica o recorte de data e o filtro de relevância. A deduplicação entre fontes pertence à rodada de coleta; importar o CSV não equivale a uma varredura global de duplicatas do histórico.

## Proteções de atualização

- A identidade persistente é `(source, external_id)`. Uma atualização não troca o ID interno.
- Texto vazio ou truncado não deve substituir uma descrição válida maior já salva.
- As habilidades são extraídas do título e da descrição que ficaram salvos, não de um resumo descartado.
- Campos e vínculos do enriquecimento são atualizados na mesma transação por vaga. Uma falha desfaz essa atualização.
- O campo oficial de modalidade tem prioridade sobre inferências. O banco registra essa origem em `workplace_declared`.
- `enrich_encerrada` indica tentativa resolvida. Não indica que a vaga deixou de aceitar candidaturas.
- Falhas temporárias ficam pendentes para nova tentativa. Motivos e contadores aparecem no diagnóstico.
- Regras de qualidade podem impedir a publicação ou identificar uma rodada parcial. Elas não medem a precisão da classificação.

## Publicação automática

```mermaid
sequenceDiagram
    participant C as cron-job.org
    participant A as Actions
    participant F as Portais
    participant R as Release latest
    participant K as Kaggle
    participant H as Hugging Face
    participant P as Pages
    C->>A: dispatch com origem e rodada
    A->>F: coleta com controle de qualidade
    F-->>A: CSVs e métricas
    A->>R: baixa snapshot e valida histórico
    A->>A: importa, enriquece e reclassifica
    A->>R: publica DB, CSV e manifesto
    opt Os dados mudaram
        A->>A: exporta o Parquet uma vez
        A->>K: publica uma versão
        A->>H: atualiza o Parquet na main
    end
    opt Rodada 3 ou coleta manual
        A->>A: relatório, commit e gráficos
    end
    opt Cron, rodada 3 e Kaggle confirmado
        A->>K: envia e executa notebook
    end
    A->>P: publica artefato se o snapshot ainda é atual
```

Cada entrega tem sua confirmação. Uma falha posterior não desfaz uma release já publicada. Consulte [Automação e Deploy](Automacao-e-Deploy) antes de repetir uma rodada ou recuperar arquivos.

## Manutenção após mudar regras

Uma mudança no YAML não altera, sozinha, todo o histórico. Use o comando adequado à regra alterada:

| Regra alterada | Manutenção local |
| --- | --- |
| Habilidades, aliases ou contextos | `reextract_all_skills.py`; primeiro avalie com `--dry-run`. |
| Áreas técnicas | `reclassify_areas.py --todas`. |
| Modalidade do LinkedIn | `reclassify_workplaces.py`. |
| Exclusão de vagas não-tech ou identidade | Audite os registros antes de remover ou unir. Não recrie a base como atalho. |

Esses comandos não fazem nova coleta de listagem. Faça backup e confira as diferenças antes de publicar. A reextração global sincroniza os vínculos em uma única transação; ela não apaga tudo e grava parcialmente.

Os comandos estão no [Manual de Uso](Manual-de-Uso).
