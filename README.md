# Sistema Científico de Treinamento e Monitoramento em Malha Fechada (`v1.1.0`)

Repositório da base científica permanente, auditoria sistêmica, schema JSON (`v1.1.0`), 2 skills reutilizáveis e contratos leves para integração com aplicativo **local-first (Android/iOS)** conectado via API do Gemini (39 fontes primárias PubMed/PMC, 2017–2026).

> **Privacidade:** Arquivos contendo planos personalizados (`plano_ativo.json`) e logs reais do usuário são mantidos apenas localmente (listados no `.gitignore`).

## Estrutura do Repositório

- [`CONTEXTO_CIENTIFICO_TREINAMENTO.md`](./CONTEXTO_CIENTIFICO_TREINAMENTO.md) — Base científica permanente (`v1.1.0`): periodização/ciclos, volume/RIR/descanso, aquecimento específico, biomecânica e adaptações articulares, cardio concorrente/interferência, nutrição/fibras/hidratação/creatina e Matriz de Decisão `SE → ENTÃO` em malha fechada.
- [`CRITICA_SISTEMA.md`](./CRITICA_SISTEMA.md) — Auditoria crítica em contexto frio (`N5`) do sistema de controle N=1 e da matriz periódica.
- [`SOURCES.json`](./SOURCES.json) — Catálogo rastreável de 39 estudos primários (PubMed/PMC).
- [`schemas/plano_ativo.schema.json`](./schemas/plano_ativo.schema.json) — Schema oficial `v1.1.0` (compatível com Structured Outputs do Gemini e validador local): `intervalo_revisao_dias` configurável, disponibilidade explícita por dia/duração, catálogo fechado de exercícios, `hidratacao_meta_ml`, `fibras_g`, suplementação restrita à Creatina Monohidratada, peso opcional, `override_temporario` e `estado_controle`.
- [`skills/planejamento_inicial/SKILL.md`](./skills/planejamento_inicial/SKILL.md) — **Skill 1 (`v1.1.0`):** recebe a anamnese e o catálogo fechado de exercícios (máx. 50) e gera o `plano_ativo.json` (`versao: 1`) + resumo executivo das metas.
- [`skills/revisao_20_dias/SKILL.md`](./skills/revisao_20_dias/SKILL.md) — **Skill 2 (`v1.1.0`):** audita agregados determinísticos pré-calculados e logs reais do período (`intervalo_revisao_dias`, padrão 20 dias), emite Relatório Técnico, incrementa `plano_ativo.json` (`versao + 1`) e entrega resumo destacando o que mudou.
- [`prompts/estimativa_macros_flash.md`](./prompts/estimativa_macros_flash.md) — Contrato leve (Gemini Flash) para estimativa estruturada de macros e fibras por foto/texto.
- [`prompts/assistente_intraciclo_flash.md`](./prompts/assistente_intraciclo_flash.md) — Contrato leve (Gemini Flash, **somente leitura**) para avisos discretos de aderência e execução intra-ciclo.
