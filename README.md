# Sistema Científico de Treinamento e Monitoramento em Malha Fechada

Repositório da base científica permanente, auditoria sistêmica, schema JSON de aplicativo e 2 skills reutilizáveis para prescrição inicial e adaptação periódica a cada 20 dias baseada em evidências (39 fontes primárias PubMed/PMC, 2017–2026).

> **Privacidade:** Arquivos contendo planos personalizados (`plano_ativo.json`) e logs reais do usuário são mantidos apenas localmente (listados no `.gitignore`).

## Estrutura do Contexto Científico e Skills

- [`CONTEXTO_CIENTIFICO_TREINAMENTO.md`](./CONTEXTO_CIENTIFICO_TREINAMENTO.md) — Base científica permanente (periodização/ciclos, volume/RIR/descanso, aquecimento específico, biomecânica e adaptações articulares, cardio concorrente/interferência, nutrição/curva de peso e Matriz de Decisão `SE → ENTÃO` revisada).
- [`CRITICA_SISTEMA.md`](./CRITICA_SISTEMA.md) — Auditoria crítica em contexto frio (`N5`) do sistema de controle N=1 e da matriz de 20 dias.
- [`SOURCES.json`](./SOURCES.json) — Catálogo rastreável de 39 estudos primários (PubMed/PMC).
- [`schemas/plano_ativo.schema.json`](./schemas/plano_ativo.schema.json) — Schema oficial v1.0.0 para integração direta com aplicativo de monitoramento (parâmetros fixos, metas diárias/por série, metas semanais dinâmicas, `override_temporario` e `estado_controle`).
- [`skills/planejamento_inicial/SKILL.md`](./skills/planejamento_inicial/SKILL.md) — **Skill 1:** recebe a anamnese completa e gera o `plano_ativo.json` (`versao: 1`) + resumo executivo das metas.
- [`skills/revisao_20_dias/SKILL.md`](./skills/revisao_20_dias/SKILL.md) — **Skill 2:** audita logs reais de 20 dias (executado vs. meta), emite Relatório Técnico, incrementa `plano_ativo.json` (`versao + 1`) e entrega resumo destacando o que mudou.
