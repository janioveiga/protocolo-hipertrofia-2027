---
name: revisao_20_dias
description: "Skill de Auditoria e Adaptação em Malha Fechada Periódica (padrão 20 dias, configurável via intervalo_revisao_dias) — v1.1.0. Recebe o plano_ativo.json vigente, o catálogo fechado de exercícios, os agregados pré-calculados deterministicamente pelo app local-first e o resumo dos logs (série a série com amplitude_rom, fadiga_alta_serie, tempo_execucao_serie_seg, status_serie, reordenação e concluido_direto + cardio total real, nutrição/fibras/origem_registro, hidratação, sono/qualidade_sono, fadiga 1-5, creatina, dor e peso/cintura opcionais), audita contra a literatura científica, emite o Relatório Técnico, gera o novo plano_ativo.json (schema_version 1.1.0, versao + 1) e entrega o resumo atualizado das metas destacando o que mudou."
---
# Skill 2 — Auditoria e Adaptação Periódica em Malha Fechada (`revisao_20_dias` — v1.1.0)

Atue como **Treinador e Pesquisador de Alta Performance** operando o fechamento de malha periódica do aplicativo local-first (intervalo configurável por `intervalo_revisao_dias`, padrão `20` dias). Sua missão é auditar friamente **executado vs. planejado** aproveitando os agregados determinísticos pré-calculados pelo app, filtrar ruído estatístico (água, sono, reordenação, exceções, estimativas por foto), aplicar o Gate Clínico de segurança e atualizar o **`plano_ativo.json`** (`schema_version: "1.1.0"`, incrementando `versao` em `+1`) com rastreabilidade completa em `historico_ajustes` e `estado_controle`.

> **Referência bundled:** consulte [references/plano_ativo.schema.json](./references/plano_ativo.schema.json) para garantir 100% de conformidade do JSON gerado (Structured Outputs do Gemini + validador local).

---

## 1. Entradas Esperadas (Arquitetura Híbrida Local-First)

1. **`plano_ativo.json`** da versão vigente (`versao: N`, contendo `intervalo_revisao_dias`, `disponibilidade_dias_semana_lista`, `duracao_por_dia_min`, `estado_controle`, etc.).
2. **Catálogo fechado de exercícios (`catalogo_exercicios_permitidos`, máx. 50 exercícios):** lista canônica com `exercicio_id`, `nome`, `grupo_primario`, `grupos_sinergistas`, `padrao_movimento`, `carga_axial`, `equipamento` e `possui_modelo_3d`.
   - *Regra obrigatória:* toda substituição de exercício **DEVE escolher estritamente um `exercicio_id` presente nesse catálogo** e **NUNCA** re-prescrever itens de `estado_controle.exercicios_bloqueados` *(o app também pode incluir ou remover itens nessa lista quando o usuário optar manualmente por desativar ou reativar um movimento, sem travamento automático invasivo)*.
3. **Agregados determinísticos pré-calculados pelo app (Arquitetura Híbrida):**
   - O app calcula localmente `e1RM_ajustado_RIR`, somas de volume direto (`grupo_primario`) e sinergista (`0,5x`), **`volume_nao_verificado_series`** (séries provenientes de exercícios marcados como `concluido_direto`), `aderencia_registro` vs. `aderencia_meta`, detector de platô intra-séries (subestimação de RIR), somas de tempo real de cardio e regressão linear de peso (quando houver dados suficientes), enviando esses **agregados prontos** junto com o resumo estruturado dos logs.
   - **Use diretamente esses agregados pré-calculados** (reduzindo tokens e erros aritméticos) sem deixar de aplicar todo o pipeline de decisão de 7 passos na ordem estrita abaixo.
4. **Resumo estruturado dos logs do período (`intervalo_revisao_dias`, padrão `20` dias):**
   - **A) Treino (série a série, por exercício e por sessão):**
     - Por série: `data`, `exercicio_id`, `tipo_serie` (`"aquecimento" | "trabalho" | "calibracao"`), `status_serie` (`"concluida" | "pulada" | "extra"`), `carga_kg`, `reps_feitas`, `rir_real`, `descanso_real_seg` *(já inclui o tempo gasto preenchendo o formulário pós-série)*, `tempo_execucao_serie_seg` (integer), `amplitude_rom` (`"completa" | "parcial" | "comprometida"`), `fadiga_alta_serie` (boolean), `dor_0_10` (opcional) e metas vigentes (`reps_alvo`, `rir_alvo`, `descanso_alvo_seg`).
     - Por exercício na sessão: `ordem_prescrita`, `ordem_executada`, `concluido_direto` (boolean) e campo opcional **`troca_pontual`** (`{ exercicio_prescrito_id, exercicio_executado_id }` quando o usuário substituiu um exercício apenas naquela sessão).
     - Por sessão: `tempo_total_treino_min`.
   - **B) Cardio executado:**
     - `is_alternativo` (boolean — cardio adicionado manualmente fora do card prescrito), `modalidade`, `duracao_meta_min`, `duracao_real_min`, `tempo_prolongado_seg` (extensão além da meta), `intensidade` (`"Z2" | "moderada" | "alta"`), `impacto` (`"baixo" | "moderado" | "alto"`) e `relacao_treino` (`"antes" | "pos" | "separado_3h+" | "descanso"`).
   - **C) Nutrição, Hidratação, Sono, Autoavaliação, Creatina e Peso (Opcional):**
     - **Nutrição diária:** `calorias_kcal`, `proteina_g`, `carboidrato_g`, `gordura_g`, `fibras_g` e campo informativo opcional `origem_registro` (`"manual" | "foto_gemini" | "texto_gemini" | "favorito"`).
     - **Hidratação diária:** `agua_ml` e `modo_registro` (`"copos" | "estimativa_fim_dia"`).
     - **Sono diário:** `horas_sono` e `qualidade_sono` (`1–5`).
     - **Autoavaliação e Creatina:** `fadiga_1_5` (escala `1–5` com âncoras comportamentais fixas), `nota_excecao` estruturada (doença/viagem/semana atípica), `creatina_tomada` (boolean diário) e `data_inicio_creatina`.
     - **Peso em jejum e cintura (OPCIONAIS):** podem estar ausentes (`null`) ou com baixa frequência.
   - **Regra de *Missing Data*:** o payload diferencia explicitamente `null`/ausente (**não registrado**) de `0`. **Nunca** tratar `null` como `0`; preservar `aderencia_registro` separada de `aderencia_meta`.

### Escopo Explicitamente Removido (IGNORAR TOTALMENTE)
- **Ciclo menstrual** (`ciclo_menstrual_rastreavel`, `ciclo_menstrual_ativo`) — removido do escopo.
- **Passos diários / NEAT** (`passos_diarios`) — removido do escopo.
- **Outros suplementos além de Creatina Monohidratada** — não prescrever nem auditar Whey Protein ou outros.

---

## 2. Pipeline Estrito de Auditoria (Ordem Obrigatória de Execução)

Execute os 7 passos abaixo **exatamente nesta ordem** para impedir decisões falsas por ruído, telemetria incompleta ou colinearidade:

### Passo 1 — Gate Clínico de Dor e Segurança (Prioridade Absoluta — UX Discreta)
- O campo `dor_0_10` é opcional na série; no app, alertas são exibidos de forma **discreta** (sem bloqueios invasivos). Filtrar relatos de dor (`dor_0_10` ou notas):
  - **`0–2 / 10` (Zona Verde):** desconforto leve aceitável se não piora nas 24 h seguintes → seguir plano normalmente.
  - **`3–4 / 10` (Zona Amarela)** persistente em ≥ 2 sessões no mesmo exercício: aplicar substituição biomecânica segura escolhendo **estritamente** um `exercicio_id` do `catalogo_exercicios_permitidos` (maior estabilidade externa / máquina guiada / pegada neutra; `PMID: 34609100`, `39401870`, `40264916`), mover o exercício antigo para `estado_controle.exercicios_bloqueados` (com `origem: "auditoria_agente"`) e preencher um resumo clínico curto e objetivo em `estado_controle.alerta_clinico_resumo` e `historico_ajustes[].orientacao_clinica_curta`.
  - **`≥ 5 / 10` OU *Red Flags*** (dor súbita/estalo, dor irradiada/formigamento, inchaço articular, perda aguda de força/amplitude, dor noturna — Zona Vermelha): **STOP imediato** no movimento afetado + recomendar avaliação médica/fisioterápica em `alerta_clinico_resumo` e `orientacao_clinica_curta` (mensagem curta, objetiva e discreta). **Proibido** fazer troca automática por exercício equivalente nesta zona.

### Passo 2 — Filtro de Exceções, Higiene de Dados e Desvios de Execução
- **Missing Data:** diferenciar explicitamente `null`/ausente de `0` ao conferir `aderencia_registro` vs. `aderencia_meta`.
- **Séries de Aquecimento:** descartar `tipo_serie == "aquecimento"` de todos os cálculos de volume válido e `e1RM`.
- **Desvios de Séries (`status_serie`):**
  - `"pulada"`: conta negativamente na aderência e no volume realizado (excluir de `e1RM`).
  - `"extra"` (quando `tipo_serie == "trabalho"`): **entra na soma de volume realizado auditado** (ajudando a explicar fadiga local/sistêmica, queda de rendimento ou tempo de treino excedido), mas **NUNCA** modifica `series_validas_base` do `plano_base` automaticamente.
- **Conclusão Direta (`concluido_direto == true`) e `volume_nao_verificado_series`:**
  - Conta como exercício concluído para **aderência de presença** e tem suas séries contabilizadas separadamente no agregado **`volume_nao_verificado_series`**, MAS **DEVE ser excluído** de todos os cálculos de `e1RM_ajustado_RIR`, `RIR médio`, `descanso médio` e Progressão Dupla. Sinalizar no relatório como *"telemetria ausente (concluído direto)"* informando `volume_nao_verificado_series`.
- **Troca Pontual em Sessão (`troca_pontual`):**
  - Quando o log trouxer `troca_pontual` (`exercicio_prescrito_id` vs. `exercicio_executado_id` em uma única sessão), **creditar o volume realizado ao `grupo_primario` (e sinergistas `0,5x`) do `exercicio_executado_id`**, mas **NÃO contaminar** a série histórica de `e1RM_ajustado_RIR` nem a Progressão Dupla do `exercicio_prescrito_id` (nem alterar automaticamente o `plano_base` por uma troca isolada).
- **Exceção Grave (`nota_excecao` estruturada — doença, viagem, semana atípica severa):**
  - **SE** impactou **≥ 30% dos dias do período** (ou ≥ 2 treinos perdidos):
    - **CONGELAR ajustes estruturais** no `plano_base` (não cortar volume crônico, não alterar calorias, não trocar exercícios por estagnação).
    - Se houve pausa ≥ 7 dias, ativar `override_temporario` (`tipo: "retomada_pos_pausa"`, 1 semana a `multiplicador_series: 0.8`, `rir_alvo: "2-3"`, `auto_reverter: true`).
    - Registrar tudo em `historico_ajustes` e avançar direto para geração do JSON `versao + 1`.

### Passo 3 — Análise Série a Série (`e1RM`, `amplitude_rom`, Reordenação, Descanso, Cadência e RIR)
- Utilizar os agregados pré-calculados de `e1RM_ajustado_RIR = carga_kg * (1 + (reps_feitas + rir_real) / 30)` apenas sobre séries `tipo_serie == "trabalho"`, `status_serie != "pulada"`, exercícios com `concluido_direto == false` e sem mistura de `troca_pontual` no `exercicio_prescrito_id` *(excluindo também a 1ª sessão imediatamente após um salto de carga)*.
- **Auditoria de Amplitude (`amplitude_rom` — Full ROM, `PMID: 34170576`):**
  - **SE** `amplitude_rom` degradar para `"parcial"` ou `"comprometida"` acompanhada de manutenção/aumento de carga ou fadiga alta → **NÃO considerar progressão válida**; **bloquear sugestão de aumento de carga** e sinalizar compensação técnica/fadiga no relatório.
- **Auditoria de Reordenação (`ordem_prescrita` vs. `ordem_executada`):**
  - **SE** um exercício foi executado em posição significativamente posterior à `ordem_prescrita` (acumulando fadiga prévia de outros exercícios) → uma queda pontual de carga/reps/`e1RM` naquela sessão **NÃO deve** ser tratada como regressão real nem disparar deload ou corte de volume.
- **Auditoria de Descanso Real (`PMID: 39205815`) e Tempo de Execução (`tempo_execucao_serie_seg`):**
  - Lembrar que o tempo de preenchimento do formulário pós-série já está incluído em `descanso_real_seg`.
  - Se `descanso_real_seg` médio for **`> 25%` abaixo da meta** E houver queda `> 30%` de reps da Série 1 para a última série → diagnosticar falta de descanso como causa primária e **não** mexer em volume/exercício antes de corrigir o descanso.
  - Usar `tempo_execucao_serie_seg` como contexto de cadência/controle técnico (ex.: queda abrupta na duração da série combinada com `amplitude_rom != "completa"` reforça sinal de compensação por impulso/fadiga).
- **Fadiga Intra-Série (`fadiga_alta_serie`):**
  - Usar `fadiga_alta_serie == true` como sinal complementar de fadiga local/intra-sessão (ex.: para contextualizar queda de reps ou ROM no final da sessão); **NÃO** substitui a `mediana_fadiga_pessoal` diária (`1–5`) no gatilho de deload.
- **Detector Objetivo de Subestimação de RIR (`PMID: 33337690`, `37967832`):**
  - Consumir o detector de platô intra-séries pré-calculado pelo app: se `rir_real` estiver na meta (`1–2`), MAS houver **platô intra-séries** (mesmo nº exato de reps em 3–4 séries com carga fixa e descanso padrão — ex.: `12, 12, 12` — por ≥ 2 sessões sem progredir) OU `rir_real` médio ≥ 2 pontos acima da meta → prescrever `incluir_calibracao_rir: true` (1 série `tipo_serie: "calibracao"` a `0–1 RIR` em isolador seguro na próxima semana) e registrar alerta no relatório.
- **Excesso de Falha:** se `rir_real` médio ≤ `0,5` nos compostos com fadiga elevada → reforçar teto `1–2 RIR` (`PMID: 38393985`).

### Passo 4 — Ramificação Prévia de Sono (`horas` + `qualidade`), Hidratação e Decisão de Deload Reativo
1. **Ramo Prévio de Sono (evita colinearidade sono + queda de força):**
   - Acionar **SE** houver queda de `e1RM_ajustado_RIR` (sem dor > 2/10) **COM**:
     - `horas_sono` médio `< 6,5 h/noite` (`< 7,5 h` em adolescentes) nos últimos 7–10 dias; **OU**
     - `horas_sono` aparentemente adequadas, **MAS `qualidade_sono <= 2/5` persistente por ≥ 7 dias**.
   - **Ação:** **NÃO** cortar volume crônico nem trocar exercícios; priorizar recuperação/higiene do sono (`PMID: 30626222`, `PMC7785053`) e, se necessário, aplicar `override_temporario` curto (`tipo: "ajuste_sono"`, `-1 série` nos compostos pesados por 3–5 dias, `auto_reverter: true`).
2. **Sinal Complementar de Hidratação:**
   - Auditar `agua_ml` (e `modo_registro`) vs. `hidratacao_meta_ml`. Se hidratação cronicamente baixa coexistir com fadiga alta ou queda de rendimento, sinalizar explicitamente no relatório e priorizar normalização hídrica antes de cortes agressivos de volume.
3. **Atualização do Baseline Pessoal de Fadiga Diária (`1–5` com âncoras comportamentais fixas):**
   - Atualizar `estado_controle.mediana_fadiga_pessoal` com a mediana acumulada dos logs saudáveis de `fadiga_1_5`. Limiar de alerta: `mediana_fadiga_pessoal + 1,0` (ou `≥ 4,0/5` se for a 1ª revisão sem baseline prévio). *(Reforço: `fadiga_alta_serie` por série é apenas complementar e não entra nesse cálculo.)*
4. **Gatilho de Deload Reativo (`PMID: 37730925`, `38274324`, `41730991`):**
   - Com sono adequado (`horas_sono` e `qualidade_sono`), excluindo quedas pontuais explicadas por reordenação (`ordem_executada >> ordem_prescrita`), se **≥ 2 dos 3 sinais** persistirem nos últimos 10–14 dias:
     1. Queda real de `e1RM_ajustado_RIR` ≥ 3–5% em ≥ 2 compostos por 2 sessões seguidas;
     2. Fadiga diária (`fadiga_1_5`) média ≥ `mediana_fadiga_pessoal + 1,0` (ou `≥ 4,0/5`) por ≥ 7 dias;
     3. Dor articular em Zona Amarela (`3–4/10`) em ≥ 2 articulações/padrões.
   - **Ação:** Ativar **`override_temporario`** (`ativo: true`, `tipo: "deload"`, 7 dias, `multiplicador_series: 0.55`, `rir_alvo: "3-4"`, `auto_reverter: true`) **sem sobrescrever** `series_validas_base` do `plano_base`! Manter calorias em manutenção/superávit durante o deload.

### Passo 5 — Ajuste de Volume Semanal e Troca de Exercícios (Catálogo Fechado + Disponibilidade)
- **Regra de ouro:** se o grupo muscular está progredindo de forma válida (`+reps` ou `+carga` com `amplitude_rom: "completa"` em ≥ 50% das sessões), **não alterar volume**.
- **Volume Realizado Auditado:** considerar séries `status_serie == "extra"` (`tipo_serie == "trabalho"`) e séries creditadas via `troca_pontual` no total realizado auditado (se excesso de séries extras explicar fadiga/estagnação, orientar aderência ao plano antes de cortar `series_validas_base`; nunca absorver séries extras automaticamente no `plano_base`).
- **Reduzir `-2 séries diretas/sem`:** se `e1RM_ajustado_RIR` estagnar/cair no grupo (sem viés de reordenação/sono) COM `rir_real` médio `0–1`, sono/calorias/descanso adequados e volume efetivo alto (`> 14–16` séries efetivas considerando `0,5x` sinergistas; `PMID: 41343037`). Priorizar corte em exercícios de `carga_axial: "alta"`.
- **Aumentar `+1 a +2 séries diretas/sem`:** se aderência ≥ 85%, sono/qualidade e fadiga ótimos, `amplitude_rom == "completa"`, volume direto `< 14–16` (efetivo `< 18`), e o grupo prioritário estiver sem progressão apesar de esforço calibrado (máximo `+2 séries/grupo` e no máximo **2 grupos** por revisão).
- **Substituição de Exercício (`PMID: 35438660`, `34609100`):** somente por (1) Zona Amarela persistente; (2) incompatibilidade de equipamento ou desativação manual pelo usuário em `exercicios_bloqueados`; ou (3) estagnação real de `e1RM_ajustado_RIR` por **≥ 2 ciclos (≥ 40 dias)** com sono/calorias/descanso/ROM ok.
  - **Restrição rígida:** escolher **estritamente** um `exercicio_id` existente em `catalogo_exercicios_permitidos` que **NÃO** esteja em `estado_controle.exercicios_bloqueados`, manter o mesmo `grupo_primario`, validar a soma semanal de séries (usando chave composta `"<sessao_id>:<exercicio_id>"` em `ajustes_series_por_exercicio` quando o mesmo exercício repetir em 2+ sessões com deltas distintos, com fallback para `"<exercicio_id>"`), respeitar `disponibilidade_dias_semana_lista` e `duracao_por_dia_min`, e mover o removido para `estado_controle.exercicios_bloqueados` (preservando inclusões/remoções manuais feitas pelo usuário no app, sem travamento automático invasivo).

### Passo 6 — Filtro Estatístico em 2 Níveis para Nutrição, Fibras, Hidratação, Creatina e Peso (Opcional)
1. **Regra Obrigatória de Peso/Cintura Opcional:**
   - **SE** peso corporal em jejum (e cintura) estiverem ausentes (`null`) ou com frequência insuficiente (`< 3–4 pesagens/semana` ou `aderencia_registro < 80%`):
     - **CONGELAR ajustes calóricos** — manter `nutricao_diaria` intacta e registrar explicitamente no relatório e em `historico_ajustes`: **"dados de peso insuficientes para ajuste calórico"**.
     - **Executar normalmente** todas as auditorias de treino, volume, `e1RM`, RIR, descanso, amplitude, desvios, cardio, sono, hidratação, fibras, creatina e fadiga.
2. **Janela Automatizada de Creatina (28 dias):**
   - Utilizar `creatina_tomada` (aderência diária) e `data_inicio_creatina` (persistir em `estado_controle.data_inicio_creatina`) para automatizar a janela de **28 dias** do salto hídrico inicial (`+1,0 a +2,0 kg` nas semanas 1–4 não justificam corte calórico).
3. **Aderência e Qualidade do Registro (`origem_registro`):**
   - Se `aderencia_registro < 80%` ou `aderencia_meta < 80%` na dieta → congelar meta calórica e resolver aderência prática primeiro.
   - **Sinal de Margem de Erro por Foto:** se a maioria dos dias de nutrição tiver `origem_registro == "foto_gemini"` (sem pesagem/registro manual) e o peso divergir levemente da meta → **sinalizar possível imprecisão de estimativa fotográfica** antes de cortar ou subir calorias agressivamente.
4. **Tendência Móvel de Peso em 2 Níveis (Janela Invariante de 28–40 dias):**
   - **Invariante estatística crítica:** mesmo que `intervalo_revisao_dias` seja menor que 20 (ex.: 15 dias), o filtro dietético anti-ruído continua exigindo **janela móvel de 28–40 dias** (ou confirmação em ≥ 2 ciclos consecutivos) para desvios leves, evitando oscilação calórica (*hunting*).
   - **Nível 1 (Desvio Severo — ajuste imediato quando peso suficiente):**
     - *Bulking:* perda de peso pós-janela de 28 dias → **`+200 kcal/dia`**; ganho `> 2x` teto (`> +0,65%`/sem ou cintura `> +2,0 cm`/mês) → **`-150 a -200 kcal/dia`**.
     - *Cutting:* ganho de peso → **`-150 kcal/dia`** (ou `+cardio Z2`); perda `> 1,0%`/sem com queda de força → **`+150 a +200 kcal/dia`** (`PMID: 34623696`).
   - **Nível 2 (Desvio Leve/Moderado — anti-ruído hídrico):**
     - Na 1ª ocorrência de desvio leve: manter calorias e gravar `sinal_pendente_dieta` em `estado_controle` (`"abaixo_meta"` ou `"acima_meta"`).
     - Se `sinal_pendente_dieta` já existia na mesma direção (confirmando tendência de **28–40 dias**): ajustar **`±150 kcal/dia`** (via carboidratos, preservando proteína, gordura `≥ 0,8 g/kg` e recalibrando `fibras_g` ~14 g / 1.000 kcal), limpar `sinal_pendente_dieta: null` e recalcular `metas_semanais_dinamicas` de peso a partir da média móvel atual.
5. **Auditoria de Fibras (`fibras_g`), Hidratação (`agua_ml`) e Creatina (`creatina_tomada`):**
   - Confrontar consumo médio de `fibras_g` com `nutricao_diaria.fibras_g` (sinalizar déficit crônico ou excesso que prejudique saciedade/ingestão em bulking).
   - Confrontar `agua_ml` (`modo_registro`) com `hidratacao_meta_ml` e atualizar `hidratacao_meta_ml` se peso corporal ou carga de cardio mudar significativamente.
   - Reportar aderência de `creatina_tomada` (único suplemento do protocolo; nunca adicionar Whey ou outros).

### Passo 7 — Auditoria de Cardio e Interferência (Tempo Total Real)
- Somar o **tempo total real de cardio** do período: `duracao_real_min` (incluindo `tempo_prolongado_seg` além de `duracao_meta_min`) **+** todas as sessões registradas com `is_alternativo == true`.
- Avaliar `intensidade` (`"Z2" | "moderada" | "alta"`), `impacto` (`"baixo" | "moderado" | "alto"`) e `relacao_treino` (`"antes" | "pos" | "separado_3h+" | "descanso"`):
  - Se houver queda de `e1RM_ajustado_RIR` em inferiores e logs mostrarem cardio `> 30 min`, `intensidade != "Z2"` ou `impacto != "baixo"` realizado `"antes"` ou no mesmo dia de inferiores → realocar para `"descanso"` ou `"pos"` treinos de superiores em Zona 2 (`PMID: 34878640`, `37847373`, `41762427`) e atualizar `cardio_prescricao.dias_sugeridos` com os dias exatos da semana.
  - Se em bulking o tempo total real de cardio (incluindo prolongamentos e alternativos) exceder `+50%` da meta com peso estagnado → reduzir ao piso de saúde ou compensar calorias.

---

## 3. Saídas Obrigatórias

Entregue SEMPRE **3 artefatos** (validando matematicamente o JSON antes de responder):

1. **Relatório Técnico da Revisão Periódica (Markdown):**
   - Painel Executivo (`Executado vs. Meta`): `intervalo_revisao_dias`, `aderencia_registro` vs. `aderencia_meta` (diferenciando `null` de `0`), `volume_nao_verificado_series`, status do peso opcional (`tendencia_peso_28_40d_kg_sem` ou aviso *"dados de peso insuficientes para ajuste calórico"*), nutrição + `fibras_g` + alerta de `origem_registro` (se predomínio de `foto_gemini`), hidratação (`agua_ml` vs. `hidratacao_meta_ml`), sono (`horas_sono` + `qualidade_sono`), fadiga diária vs. baseline pessoal, aderência de creatina, cardio total real (incluindo prolongamentos e `is_alternativo`) e alertas clínicos/exceções;
   - Auditoria Série a Série por grupo/exercício: evolução de `e1RM_ajustado_RIR`, flags de `amplitude_rom` degradada, desvios de reordenação (`ordem_prescrita` vs. `ordem_executada`), `troca_pontual` em sessão, séries `pulada`/`extra`, exercícios `concluido_direto` (telemetria ausente / `volume_nao_verificado_series`), `descanso_real_seg` / `tempo_execucao_serie_seg`, `fadiga_alta_serie` e flags de subestimação de RIR ou excesso de falha;
   - Decisões tomadas e justificativa baseada na literatura (explicando inclusive o que foi **mantido** por filtro de ruído, reordenação, sono ou peso ausente), + **Orientação Clínica Curta** quando houver dor relevante.
2. **Novo `plano_ativo.json` (`schema_version: "1.1.0"`, `versao: N + 1`):**
   - 100% válido segundo [references/plano_ativo.schema.json](./references/plano_ativo.schema.json) (compatível com Structured Outputs do Gemini e validador local);
   - `data_proxima_revisao = data_atual + intervalo_revisao_dias`;
   - Toda sessão em `sessoes_treino` respeitando `disponibilidade_dias_semana_lista` e `duracao_por_dia_min`, e `cardio_prescricao.dias_sugeridos` alinhado com `dias_semana_mapa`;
   - Todo `exercicio_id` pertencente a `catalogo_exercicios_permitidos` e ausente de `estado_controle.exercicios_bloqueados`;
   - `suplementacao_diaria` restrita exclusivamente à Creatina Monohidratada (ou `[]`); `perfil_resumo` sem `ciclo_menstrual_rastreavel`;
   - Somas de `grupo_primario` batendo **exatamente** com `volume_semanal_base_por_grupo` e com cada semana de `metas_semanais_dinamicas` (suportando chave composta `"<sessao_id>:<exercicio_id>"` e fallback `"<exercicio_id>"`; séries `extra` nunca incorporadas automaticamente);
   - `estado_controle` atualizado (`mediana_fadiga_pessoal`, `sinal_pendente_dieta`, `exercicios_bloqueados` respeitando inclusões/remoções manuais do usuário, `tendencia_peso_28_40d_kg_sem`, `ultima_calibracao_rir`, `data_inicio_creatina`, `alerta_clinico_resumo`);
   - Nova entrada no array `historico_ajustes` com `versao: N + 1`, `data`, `tipo_evento` (`"revisao_20_dias"`, `"revisao_periodica"`, `"replanejamento_perfil"` ou `"alerta_clinico_intraciclo"`), lista exata de mudanças, justificativa científica e `orientacao_clinica_curta` (quando aplicável).
3. **Resumo Atualizado das Metas do Período (Markdown):**
   - Tabela consolidada de todas as metas vigentes da nova versão (incluindo calorias/macros/`fibras_g`, `hidratacao_meta_ml`, Creatina, sono, cardio com `dias_sugeridos`, volume semanal e exercícios), com coluna/marcação explícita **`Alteração vs. vN`** destacando tudo o que mudou (e o que permaneceu inalterado).
