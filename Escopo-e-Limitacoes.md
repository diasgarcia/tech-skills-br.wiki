## Escopo e Limitações

### Escopo

O projeto identifica habilidades citadas em anúncios de estágio, trainee, aprendiz, júnior e funções equivalentes de tecnologia no Brasil.

Os links permitem conferir a origem dos dados. O projeto não intermedeia candidaturas ou contratações.

A descrição obtida é salva sem truncamento no corpus bruto interno. O enriquecimento busca o conteúdo completo quando a fonte está acessível.

### Governança e acesso aos dados

- **Dados derivados públicos:** o painel web, a API JSON estática, a release pública `v2026.10.27` e os datasets em Parquet no Kaggle e no Hugging Face contêm apenas dados derivados (15 colunas estruturadas com metadados e habilidades extraídas), sem redistribuir o texto integral das descrições (`description`).
- **Corpus bruto sob acesso controlado:** o banco SQLite completo (`vagas.db`, incluindo `description`) é mantido em repositório privado para fins de auditoria e pesquisa. Pesquisadores interessados em reprodutibilidade ou re-extração podem solicitar acesso acadêmico mediante assinatura de termo de confidencialidade e uso de dados (NDA) pelo e-mail `272207@unifio.edu.br`.

### Limitações atuais

- **Vocabulário:** termos ou variações não previstos podem ficar fora da extração. Ausência de habilidade registrada não prova ausência de requisito.
- **Rótulos indisponíveis:** campos como a modalidade podem faltar na página pública. No LinkedIn, os rótulos oficiais são complementados periodicamente por um script local com login em conta da plataforma; quando ausentes mesmo na página autenticada, o sistema mantém a inferência disponível (`workplace_declared = 0`) ou `Não informado`.

### Ameaças à validade

Os resultados descrevem os anúncios coletados, não todo o mercado nem contratações. A cobertura depende das fontes, dos filtros e do acesso. A deduplicação reduz repetições, mas cópias não reconhecidas podem permanecer.
