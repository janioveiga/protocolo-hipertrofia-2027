# Base Científica Permanente — Treinamento de Alta Performance e Monitoramento em Malha Fechada (`v1.1.0`)

> **Propósito:** Documento de referência técnica permanente (isento de dados pessoais) para fundamentar planejamento inicial (`planejamento_inicial`) e auditoria/adaptação periódica (`revisao_20_dias`, intervalo configurável via `intervalo_revisao_dias`, padrão 20 dias) em um aplicativo local-first (Android/iOS) de monitoramento em malha fechada conectado via API do Gemini.
> **Base empírica:** 39 fontes primárias indexadas no PubMed/PMC (2017–2026) registradas em `SOURCES.json`.
> **Nota de conformidade PubMed:** Verificar termos em `https://pubmed.ncbi.nlm.nih.gov/disclaimer/` e licenças individuais dos artigos citados.

---

## 1. Periodização e Ciclos Anuais

### Posicionamento Baseado em Evidências
- **O que a ciência realmente mostra:** Com volume semanal equalizado, a periodização tradicional não produz hipertrofia significativamente maior do que o treinamento não periodizado, mas **melhora consistentemente os ganhos de força máxima** (especialmente modelos ondulatórios) (`[PRIMÁRIA]` Moesgaard et al., Jul 2022, `PMID: 35044672`).
- **Para que servem os ciclos em hipertrofia/força:** Gerenciar fadiga cumulativa (articular e neural), estruturar progressão sustentável de volume/carga, sincronizar treinamento com metas de composição corporal (superávit, manutenção, *mini-cut*/déficit) e manter adesão ao longo de 52 semanas.
- **Arquitetura de Macrociclo Anual (4 tipos de fase moduláveis):**
  1. **Adaptação / Resensibilização (4 semanas):** Volume inicial conservador (`8–10 séries/grupo/sem`), `2–3 RIR`, faixa moderada (`8–15 reps`), foco em técnica, amplitude completa e calibração calórica/de cargas.
  2. **Acumulação / Progressão Base (8–16 semanas por bloco):** Volume intermediário (`10–14 séries/grupo/sem`, progredindo `+1–2 séries` apenas nos grupamentos tolerantes), `1–2 RIR` (última série de isoladores seguros até `0–1 RIR`), faixas mistas (`6–10` compostos / `8–15` ou `12–18` isoladores), descansos completos (`2–3 min` compostos / `90–120 s` isoladores).
  3. **Intensificação / Especialização (6–12 semanas):** Manutenção do volume na maioria dos grupos (`8–12 séries`) enquanto **no máximo 2 grupos prioritários** sobem para `12–16 séries/sem` (ou redução leve de volume com foco em `5–8 reps` nos compostos principais para destravar força).
  4. **Deload (1 semana — Preferencialmente Reativo ou Condicional a cada 6–8 semanas):** Consenso Delphi internacional define deload como redução planejada de estresse para dissipar fadiga e elevar prontidão (`[PRIMÁRIA]` Bell et al., Set 2023, `PMID: 37730925`). **Contra-evidência crítica:** RCT de 9 semanas mostrou que inserir deload fixo prematuro em praticantes sem fadiga excessiva manteve a hipertrofia igual, mas **reduziu ganhos de força de membros inferiores** vs. treino contínuo (`[PRIMÁRIA]` Coleman et al., 2024, `PMID: 38274324`), enquanto RCT intra-sujeito em jovens destreinados confirmou que semanas de deload com redução de volume/frequência **não causam perda muscular** (`[PRIMÁRIA]` Scientific Reports, Fev 2026, `PMID: 41730991`).
  - **Veredito operacional:** Nunca impor deload cego quando performance, sono e articulações estão ótimos; usar **deload reativo guiado por gatilhos objetivos** (Seção 7) com janelas de checagem a cada 6–8 semanas.

---

## 2. Volume, Intensidade (RIR), Descanso e Progressão

### Volume Semanal e Frequência
- **Dose-resposta com retornos decrescentes:** Revisões e meta-regressões recentes confirmam relação positiva entre volume semanal (séries válidas) e hipertrofia, com ganhos marginais decrescentes em volumes muito altos (`[PRIMÁRIA]` Pelland et al., Fev 2026, `PMID: 41343037`; Schoenfeld et al., Jun 2017, `PMID: 27433992`; Revisão Sistemática Out 2026, `PMID: 43200263`).
- **Contabilidade fracional de sinergistas:** Em `PMID: 41343037`, exercícios multiarticulares contam `1,0` série para o motor primário e `~0,5` série efetiva para sinergistas (ex.: supino → tríceps/deltoide anterior; puxadas/remadas → bíceps/deltoide posterior). No aplicativo, **o JSON contabiliza explicitamente as séries DIRETAS** para validação exata das somas, documentando o estímulo indireto nas notas técnicas.
- **Faixas ótimas de séries diretas semanais por grupo muscular:**
  - *Iniciante / Adaptação:* `8–10` séries diretas/semana (grandes grupos) · `4–6` diretas (braços/panturrilhas/core).
  - *Intermediário / Construção Base:* `10–14` séries diretas/semana (grandes grupos) · `6–10` diretas (braços/deltoides/panturrilhas).
  - *Avançado / Especialização (máx. 2 grupos por ciclo):* `14–18` séries diretas/semana (acima de ~18–20 séries/sem, risco elevado de fadiga articular e queda de qualidade por série).
- **Frequência:** Com volume equalizado, frequência tem efeito independente pequeno na hipertrofia e consistente para força (`PMID: 41343037`). Distribuir cada grupo muscular em **2x/semana** otimiza qualidade mecânica por série e controla o limite útil de ~6–8 séries válidas por músculo em uma mesma sessão.

### Intensidade, Faixa de Repetições e RIR
- **Faixas de repetições:** Hipertrofia é equivalente entre ~6 e 30 repetições quando o esforço é equalizado; cargas maiores (`~60–85% 1RM`, `5–10 reps`) maximizam força máxima (`[PRIMÁRIA]` Carvalho et al., Abr 2022, `PMID: 35015560`).
  - *Padrão operacional:* **6–10 reps** para compostos pesados principais; **8–12 reps** para compostos secundários/máquinas; **10–15 (ou 12–18) reps** para isoladores e grupamentos com alavancas sensíveis (ex.: elevação lateral, crucifixo inverso).
- **Proximidade da falha (RIR):** Deixar **1–2 RIR** gera hipertrofia praticamente idêntica à falha concêntrica absoluta (0 RIR), com fadiga neuromuscular e perda de velocidade significativamente menores (`[PRIMÁRIA]` Robinson et al., Set 2024, `PMID: 38970765`; Refalo et al., Jan 2024, `PMID: 38393985`). Meta-análise de autorregulação reforça que perdas de velocidade >20–25% (próximo da falha) otimizam hipertrofia, enquanto ≤25% favorece força (`[PRIMÁRIA]` Sports Med Open, Jan 2022, `PMID: 35038063`).
- **Contra-evidência crítica sobre acurácia do RIR no aplicativo:** Em cargas moderadas-altas (`75–85% 1RM`), praticantes preveem 1–3 RIR com erro absoluto médio de apenas `~0,65 reps` (`[PRIMÁRIA]` Refalo et al., Mar 2024, `PMID: 37967832`). **Porém**, em cargas mais leves (`65–75% 1RM`, séries >12 reps), há tendência sistemática de **subestimar RIR em >1 repetição** (`[PRIMÁRIA]` Hughes et al., Dez 2020, `PMID: 33337690`), gerando subtreino oculto.
  - *Regra de calibração no sistema:* Em séries >12 reps de isoladores seguros (máquinas/cabos), levar a **última série da última semana do bloco** até `0–1 RIR` para recalibrar a percepção real de esforço do usuário.

### Tempo de Descanso Entre Séries
- Meta-análise Bayesiana (`[PRIMÁRIA]` Singer et al., 2024, `PMID: 39205815`) demonstra benefício de descansar **>60 s** vs. ≤60 s, com platô prático de hipertrofia a partir de **>90 s** (e ganhos adicionais de desempenho/volume-carga em compostos pesados com 2–3 min).
  - *Padrão operacional:* **150–180 s (2,5–3 min)** em compostos axiais/multiarticulares pesados (agachamento, RDL, supino, remada/puxada principal); **120 s (2 min)** em compostos secundários; **90 s** em isoladores, panturrilhas e core.

### Modelo de Progressão (Progressão Dupla / *Double Progression*)
1. Selecionar carga inicial que permita ficar próximo da base da faixa alvo respeitando o **RIR alvo** com técnica limpa e amplitude completa (**Full ROM**, `[PRIMÁRIA]` Pallares et al., Out 2021, `PMID: 34170576`; contra-evidência ao exagero de parciais alongadas: `[PRIMÁRIA]` Dez 2025, `PMID: 40570881`).
2. Manter a mesma carga nas sessões seguintes buscando adicionar repetições limpas até atingir o **topo da faixa em TODAS as séries válidas** dentro do RIR alvo e com `amplitude_rom: "completa"` (degradação para `"parcial"` ou `"comprometida"` bloqueia a progressão de carga).
3. Ao fechar o topo em todas as séries, aumentar a carga pelo **menor incremento prático** (+2–5%: +1–2 kg/lado em barra, 1 placa/microplaca em máquina). Se o salto mínimo de halteres (>10–15% em cargas baixas) derrubar as reps abaixo do piso da faixa, estender o topo em +2 reps antes de subir o peso.

---

## 3. Aquecimento Específico (Sem Fadiga Desnecessária)

### Posicionamento Baseado em Evidências
- Elevar a temperatura muscular melhora significativamente propriedades contráteis dependentes de taxa (**RFD e potência em `+3,7%/°C` voluntária**), sem depender de longas rotinas extenuantes (`[PRIMÁRIA]` Meta-análise JSHS, Dez 2025, `PMID: 39864808`).
- Aquecimentos neuromusculares + mobilidade dinâmica ativa sustentam desempenho e reduzem risco de lesões; alongamento estático prolongado pré-força não traz vantagem de força (`[PRIMÁRIA]` Revisão Sistemática Sports, Mai 2026, `PMID: 42188564`).
- **Contra-evidência ao aquecimento excessivo / PAPE pesado rotineiro:** RCT cruzado em agachamento múltiplas séries (`[PRIMÁRIA]` PeerJ, 2024, `PMID: 39006036`) mostrou que ativação pesada (90% 1RM) não elevou o volume-carga total (p=0,15) nem as repetições totais (p=0,17) frente a aquecimento específico submáximo convencional — produzindo leve vantagem apenas na 1ª série. Logo, séries de aquecimento devem **nunca** aproximar-se da falha (sempre ≥ 5 RIR).

### Protocolo Padrão de Aquecimento Específico (Parâmetro Fixo do Ciclo)
1. **Aquecimento Geral Curto (opcional, 3–5 min):** caminhada inclinada leve ou bike leve + 2–3 min de mobilidade articular dinâmica específica do dia (ombros/escápula em dias de superiores; quadril/tornozelo em dias de inferiores).
2. **Séries de Aproximação para o 1º Exercício Composto de cada Padrão de Movimento (baseado na `% da carga de trabalho` do dia):**
   - **Série 1:** `50%` da carga de trabalho × `8 reps` (descanso `60 s`, controle técnico)
   - **Série 2:** `70%` da carga de trabalho × `4–5 reps` (descanso `60–90 s`, velocidade concêntrica intencional)
   - **Série 3 (opcional para compostos pesados >60–70% 1RM):** `85–90%` da carga de trabalho × `1–2 reps` (descanso `90–120 s`, apenas sentir o peso — zero fadiga!)
3. **Exercícios Subsequentes para o Mesmo Grupo Muscular na Mesma Sessão:** `0` a `1` série de reconhecimento (`60–70%` × `4–6 reps`, descanso `60 s`) apenas para ajustar o padrão articular da nova máquina/exercício.

---

## 4. Questões de Movimento, Biomecânica e Seleção de Exercícios

### Posicionamento Baseado em Evidências
- **Equivalência hipertrófica Máquinas vs. Pesos Livres:** Meta-análise multinível (`[PRIMÁRIA]` Heidel et al., Ago 2022, `PMID: 34609100`) comprovou **hipertrofia idêntica (`ES = -0,01`)** e força geral neutra equivalente (`ES = 0,128`) entre máquinas e pesos livres. Portanto, adaptar um exercício para máquina guiada/estabilizada por desconforto articular **não sacrifica hipertrofia**.
- **Estabilidade de seleção vs. variação excessiva:** Variação anatômica sistemática ajuda a hipertrofia regional, mas trocar exercícios com alta frequência ou de forma aleatória **prejudica adaptações musculares e de força** (`[PRIMÁRIA]` Kassiano et al., Jun 2022, `PMID: 35438660`). Manter o mesmo exercício por pelo menos 6–12 semanas salvo dor articular ou incompatibilidade clara. No app `v1.1.0`, toda prescrição e substituição deve selecionar **estritamente** `exercicio_id` presentes no `catalogo_exercicios_permitidos` (máx. 50 exercícios canônicos), garantindo integridade do histórico de `e1RM` e mapeamento exato dos modelos 3D (`.glb`).
- **Mapeamento de lesões comuns em academia:** Revisão integrativa (39 estudos, `[PRIMÁRIA]` IJERPH, Out 2022, `PMID: 36232010`) aponta **ombros, coluna lombar, joelhos e cotovelos** como sítios mais vulneráveis, ligados a *overuse*, recuperação curta e má técnica sob carga pesada.

### Diretrizes de Adaptação Biomecânica por Região Sensível
*(Sem eliminar o estímulo alvo; ajustar estabilidade, perfil de resistência, plano de movimento e carga axial — sempre recomendando avaliação clínica se houver dor aguda, irradiada ou persistente)*:
- **Sensibilidade / Desconforto Lombar:**
  - *Evidência:* Fortalecimento progressivo da cadeia posterior (12–16 semanas) reduz dor lombar crônica (`SMD -0,61`) e incapacidade (`SMD -0,53`) sem aumentar eventos adversos (`[PRIMÁRIA]` Sports Med Open, Mar 2021, `PMID: 33683497`).
  - *Adaptação imediata:* Reduzir fadiga axial redundante — trocar remada curvada livre por **remada apoiada no peito**; agachamento barra livre por **Hack Machine, Belt Squat ou Leg Press 45°** (sem retroversão pélvica no fundo); manter fortalecimento controlado de cadeia posterior com volume dosado (RDL com halteres em amplitude controlada ou extensão de quadril em banco romano/mesa flexora).
- **Sensibilidade em Ombros (Manguito Rotador / Subacromial):**
  - *Evidência:* Exercícios de estabilização escapular, controle excêntrico e mobilidade melhoram dor (`SMD -0,31`) e função (`DASH SMD -0,60`) (`[PRIMÁRIA]` Front Bioeng Biotechnol, 2025, `PMID: 40264916`).
  - *Adaptação imediata:* Trocar barra reta fixa no supino/desenvolvimento por **halteres ou máquina convergente com pegada neutra** trabalhando no **plano escapular (cotovelos a ~30–45° do tronco)**; evitar desenvolvimento/puxada atrás da nuca e mergulho profundo excessivo; incluir 2–3 séries semanais de face pull / rotação externa leve no aquecimento.
- **Sensibilidade em Joelhos (Dor Patelofemoral / Tendinopatia):**
  - *Evidência:* Guia BJSM (65 RCTs, n=3.796, `[PRIMÁRIA]` Dez 2024, `PMID: 39401870`) define exercício direcionado a joelho ± quadril com gerenciamento de carga como primeira linha.
  - *Adaptação imediata:* Reduzir estresse de cisalhamento inicial — priorizar controle excêntrico (2–3 s na descida), posição dos pés mais alta no Leg Press ou agachamento com calcanhar elevado/caixa controlada dentro de amplitude livre de dor (dor ≤ 2/10 que não piora nas 24 h seguintes); na cadeira extensora, evitar sobrecarga abrupta em hiperextensão ou começar com isometrias/faixa de reps mais alta (`12–15 reps`).
- **Restrições de Mobilidade (ex.: dorsiflexão de tornozelo ou mobilidade torácica):**
  - Usar elevação de calcanhar (anilha ou sapatilha) no agachamento/Hack; preferir máquinas estáveis em vez de forçar compensação lombar ou valgo dinâmico.

---

## 5. Cardio e Efeito de Interferência (Treinamento Concorrente)

### Posicionamento Baseado em Evidências
- **Compatibilidade geral:** Umbrella Review de 17 meta-análises (144 estudos, `[PRIMÁRIA]` Sports Med, Jun 2026, `PMID: 41762427`) e meta-análise de 43 estudos (`[PRIMÁRIA]` Schumann et al., Mar 2022, `PMID: 34757594`) demonstram que treinamento concorrente melhora VO₂máx (`SMD 0,77`) **sem comprometer hipertrofia (`SMD -0,01`) nem força máxima global (`SMD -0,06`)**.
- **Onde existe interferência real (Contra-evidências obrigatórias):**
  1. **Força explosiva / potência:** Atenuada quando aeróbio e força ocorrem na mesma sessão (`p = 0,043`), mas não quando separados por **≥ 3 horas** (`PMID: 34757594`).
  2. **Força de membros inferiores em homens:** Meta-análise de 59 estudos (`[PRIMÁRIA]` Sports Med, Fev 2024, `PMID: 37847373`) identificou **pequena interferência na força de membros inferiores em homens (`SMD -0,43`)**, sem interferência em membros superiores (`p = 0,67`).
  3. **Ordem na mesma sessão (efeito agudo):** Fazer aeróbio **antes** da musculação reduz agudamente a força de pernas (`SMD 0,79`, pior se **>30 min** `SMD 1,02` ou intensidade moderada-alta; baixa intensidade não causou queda significativa `p = 0,157`) (`[PRIMÁRIA]` Sports Med, Jun 2022, `PMID: 34878640`). A Umbrella Review de 2026 (`PMID: 41762427`) também aponta tendência clara a favor de **Musculação → Cardio**.

### Diretrizes Práticas de Prescrição de Cardio
- **Modalidade preferencial:** Baixo impacto excêntrico — **caminhada inclinada (esteira), bicicleta ergométrica ou elíptico** (evitar excesso de corrida de rua de alto impacto perto de treinos pesados de pernas).
- **Intensidade:** **Zona 2** (60–70% FCmáx / teste da conversa — consegue falar frases curtas; PSE 3–4/10) como base para saúde cardiovascular, recuperação ativa e capacidade de trabalho sem competir com a recuperação muscular.
- **Volume/Frequência por objetivo:**
  - *Hipertrofia / Bulking (saúde e condicionamento sem sabotar superávit):* **2–3 sessões/semana de 20–30 min** em Zona 2 (~60–90 min/sem totais), contabilizando ~100–200 kcal extras por sessão no gasto diário.
  - *Manutenção / Recomposição:* **3–4 sessões/semana de 25–35 min** em Zona 2 (~90–140 min/sem).
  - *Déficit / Mini-Cut:* **3–5 sessões/semana de 30–40 min** em Zona 2 para ampliar gasto energético sem cortar comida em excesso.
- **Regra de Espaçamento e Auditoria de Tempo Real (`v1.1.0`):**
  1. **Ideal:** Em dias de descanso ou separado por **≥ 3–6 horas** do treino de força (e nunca nas 24 h antes de um treino pesado de pernas se for intenso).
  2. **Se feito na mesma ida à academia:** **SEMPRE após a musculação**, preferencialmente em dias de **superiores (Push/Pull/Upper)** e limitado a 20–30 min em Zona 2.
  3. **Tempo total real auditado:** a auditoria de interferência e gasto energético soma sempre o tempo real executado (`duracao_real_min` + `tempo_prolongado_seg` + sessões com `is_alternativo: true`).

---

## 6. Nutrição Esportiva, Macronutrientes, Fibras, Hidratação e Curva de Peso Semanal

### Posicionamento Baseado em Evidências
- **Superávit (Hipertrofia / Bulking):** Superávit moderado (~10–20% acima do TDEE, tipicamente `+250 a +400 kcal/dia`) maximiza o ganho muscular limitando gordura (`[PRIMÁRIA]` Slater et al., 2019, `PMID: 31482093`). Superávits grandes (+15% ou mirar ~0,45 kg/sem) aumentam primariamente gordura corporal sem ganho muscular proporcional (`[PRIMÁRIA]` Helms et al., Nov 2023, `PMID: 37914977`; Revisão Crítica, Jun 2022, `PMID: 35233712`).
- **Déficit (Cutting / Mini-Cut):** Meta-análise e meta-regressão (`[PRIMÁRIA]` Murphy & Koehler, Jan 2022, `PMID: 34623696`) comprovou que déficit calórico prejudica ganho de massa magra (`ES -0,57`) e que **déficits ≥ ~500 kcal/dia bloqueiam ganhos de massa magra**; logo, em fases de perda de gordura, manter déficit moderado (`-300 a -500 kcal/dia`, perda de `0,4–0,7%` do peso/semana) com proteína elevada (`2,0–2,2 g/kg`) e manutenção da carga nos treinos (reduzindo volume em ~15–25% apenas se a recuperação cair).
- **Macronutrientes, Fibras e Hidratação:**
  - **Proteína:** Platô de hipertrofia em `~1,62 g/kg/dia` (`[PRIMÁRIA]` Morton et al., Mar 2018, `PMID: 28698222`); margem operacional segura: **`1,6–2,0 g/kg/dia`** em superávit/manutenção e **`2,0–2,2 g/kg/dia`** em déficit. Total diário supera largamente o timing rígido (`[PRIMÁRIA]` Network Meta-Analysis, 116 RCTs, Jan 2024, `PMID: 38039960`).
  - **Gordura:** **`0,8–1,2 g/kg/dia`** (nunca abaixo de `0,6–0,8 g/kg/dia` para suporte hormonal e vitaminas lipossolúveis).
  - **Carboidrato:** O restante das calorias para sustentar glicogênio e rendimento no treino (`~3–7 g/kg/dia` conforme gasto e objetivo).
  - **Fibras (`fibras_g`):** **`~14 g / 1.000 kcal`** em faixa prática (tipicamente `25–40 g/dia`) para saúde digestiva, controle glicêmico e saciedade sem comprometer ingestão calórica em bulking.
  - **Hidratação (`hidratacao_meta_ml`):** base proporcional ao peso corporal (**`~35 mL/kg/dia`**) somada à reposição da rotina de treino/cardio (`+400 a +600 mL/dia`, piso prático `2.000 mL`). Hidratação cronicamente baixa coexistindo com fadiga alta ou queda de rendimento deve ser sinalizada na auditoria.
- **Suplementação Baseada em Evidência (Escopo `v1.1.0` — Exclusivamente Creatina):**
  - **Creatina Monohidratada:** `3–5 g/dia` contínuos (`3 g/dia` bastam até ~70 kg; sem fase de saturação obrigatória) promove ganho adicional consistente em hipertrofia regional (`[PRIMÁRIA]` Burke et al., Abr 2023, `PMID: 37432300`). *Nota de adaptação:* gera retenção intracelular aguda de **`+1,0 a +2,0 kg` nas semanas 1–4** — não confundir com ganho de gordura! No app `v1.1.0`, o registro diário `creatina_tomada` + `data_inicio_creatina` automatiza a janela de 28 dias desse salto hídrico.
  - *Restrição de escopo:* Whey Protein e quaisquer outros suplementos foram removidos do escopo do sistema (não prescrever nem auditar).
- **Sono e Recuperação (`horas_sono` + `qualidade_sono`):** Privação de sono reduz síntese proteica miofibrilar (~18% agudamente, `[PRIMÁRIA]` Lamon et al., 2021, `PMC7785053`) e derruba potência/velocidade no treino em 2 noites (`[PRIMÁRIA]` Chronobiol Int, Mar 2019, `PMID: 30626222`). Meta: **7,5–9 h/noite** (adolescentes: **8–9 h/noite**) com monitoramento conjunto de `qualidade_sono` (`1–5`).
- **Taxas de Peso Semanais Projetadas (OPCIONAL no app; pós-semana 4, usando média semanal de ≥3–4 pesagens em jejum):**
  - *Bulking Iniciante / Destreinado:* **`+0,25% a +0,40%` do peso corporal/semana** (~+0,15 a +0,25 kg/sem para 60 kg).
  - *Bulking Intermediário / Avançado:* **`+0,15% a +0,25%` do peso corporal/semana**.
  - *Manutenção / Recomposição:* **`±0,10%` do peso corporal/semana**.
  - *Cutting / Mini-Cut:* **`-0,40% a -0,75%` do peso corporal/semana**.
  - *Regra de peso opcional:* peso em jejum e cintura são opcionais na aba de Autoavaliação; se ausentes ou insuficientes (`< 3–4 pesagens/semana`), o agente congela ajustes calóricos sem interromper a auditoria de treino, sono, hidratação, cardio e fadiga.

---

## 7. Matriz de Decisão em Malha Fechada (Regras `SE → ENTÃO` — `v1.1.0`, Revisada Pós-Auditoria `CRITICA_SISTEMA.md`)

> **Princípios de Engenharia de Controle (`N=1` — Arquitetura Híbrida Local-First):**
> 1. **Janela estatística dietética independente do intervalo de revisão:** mesmo com `intervalo_revisao_dias` configurável pelo app/usuário (mínimo `7`, padrão `20` dias), o ruído hídrico (`±0,35 a 0,70 kg`) frequentemente supera o sinal de ganho de massa em intervalos curtos. Por isso, decisões nutricionais operam em **2 níveis**, exigindo **janela móvel de 28–40 dias** (ou confirmação em ≥ 2 ciclos) para desvios leves, evitando oscilação calórica (*hunting*).
> 2. **Separação estrutural e telemetria limpa:** o app separa estritamente `plano_base` de `override_temporario` (`auto_reverter: true`), classifica cada série por `tipo_serie` (`"aquecimento" | "trabalho" | "calibracao"`) e `status_serie` (`"concluida" | "pulada" | "extra"`), e diferencia explicitamente `null`/ausente (não registrado) de `0`.
> 3. **Pré-cálculo determinístico no app:** o app calcula localmente `e1RM_ajustado_RIR`, somas de volume direto/sinergista, aderências (`aderencia_registro` vs. `aderencia_meta`), detector de platô intra-séries (subestimação de RIR), tempo total real de cardio e regressão linear de peso (quando houver) e envia esses agregados prontos junto com o resumo dos logs.
> 4. **Escopo estrito `v1.1.0`:** todos os gatilhos usam exclusivamente variáveis efetivamente registradas no app — **ciclo menstrual, passos/NEAT e suplementos além de Creatina estão fora do escopo e devem ser ignorados totalmente**.

### 7.0 Gate Clínico de Dor e Segurança (Prioridade Máxima — UX Discreta)
Escala unificada de dor articular/muscular aguda (`0–10`, campo opcional na série; no app, exibida apenas como **avisos discretos**, sem pop-ups invasivos):
- **`0–2 / 10` (Zona Verde):** Desconforto leve aceitável se não piora nas 24 h seguintes → seguir plano normalmente.
- **`3–4 / 10` (Zona Amarela — Alerta Intra-Ciclo):** Se ocorrer em ≥ 2 sessões consecutivas no mesmo exercício → aplicar adaptação biomecânica escolhendo **estritamente** um `exercicio_id` do `catalogo_exercicios_permitidos` (reduzir carga axial, migrar para máquina guiada/pegada neutra ou ajustar amplitude confortável; `PMID: 34609100`, `39401870`, `40264916`), bloquear o exercício antigo em `exercicios_bloqueados` e emitir orientação clínica curta e objetiva.
- **`≥ 5 / 10` OU *Red Flags* (Zona Vermelha — STOP Clínico):** Dor súbita/estalo, dor irradiada/formigamento, inchaço articular, perda aguda de força/amplitude ou dor noturna → **PARAR o movimento afetado imediatamente e encaminhar para avaliação clínica/fisioterápica** por meio de resumo clínico curto e objetivo (`alerta_clinico_resumo` / `orientacao_clinica_curta`). **É proibido** fazer substituição automática por exercício equivalente em Zona Vermelha.

### 7.1 Tratamento de Exceções e Higiene de Dados (Rodar ANTES de Ajustes de Treino/Dieta)
- **Desvios de séries (`status_serie`):** séries `"puladas"` contam negativamente na aderência/volume realizado; séries `"extra"` (quando `tipo_serie == "trabalho"`) entram na soma de volume realizado auditado (explicando fadiga/sobrecarga), mas **nunca** alteram o `plano_base` automaticamente.
- **Conclusão direta (`concluido_direto == true`) e `volume_nao_verificado_series`:** conta como exercício concluído para aderência de presença e alimenta o agregado `volume_nao_verificado_series`, mas **deve ser excluído** de `e1RM_ajustado_RIR`, `RIR médio`, `descanso médio` e Progressão Dupla (sinalizar no relatório como telemetria ausente naquele exercício).
- **Troca pontual em sessão (`troca_pontual`):** quando o usuário substitui `exercicio_prescrito_id` por `exercicio_executado_id` em uma única sessão, creditar o volume realizado ao músculo do `exercicio_executado_id` sem contaminar o histórico de `e1RM_ajustado_RIR` do `exercicio_prescrito_id`.
- **Missing Data:** diferenciar explicitamente `null`/ausente de `0`, preservando `aderencia_registro` separada de `aderencia_meta`.
- **SE** houver `nota_excecao` estruturada relevante (doença/febre, viagem sem academia, semana atípica com <5 h de sono, imprevisto grave) impactando **≥ 30% dos dias do período** (ou ≥ 2 treinos perdidos):
  - **ENTÃO:** **CONGELAR ajustes estruturais** no `plano_base` (não cortar volume crônico, não trocar exercício por queda pontual, não alterar calorias por perda aguda de água/apetite). Registrar em `historico_ajustes`; se houve pausa ≥ 7 dias, ativar `override_temporario` de retomada (1 semana a `-20%` séries e `2–3 RIR`, `auto_reverter: true`).

### 7.2 Ramificação Prévia de Sono (`horas` + `qualidade`), Hidratação e Ativação de *Deload* (Reativo / Condicional)
1. **Ramo Prévio de Sono (Evitar Colinearidade):**
   - **SE** houver queda de performance (`e1RM_ajustado_RIR`) com ausência de dor articular (`≤ 2/10`) **E** (a) sono médio `< 6,5 h/noite` (`< 7,5 h/noite` em adolescentes) nos últimos 7–10 dias **OU** (b) `horas_sono` aparentemente adequadas, **mas `qualidade_sono <= 2/5` persistente por ≥ 7 dias**:
     - **ENTÃO:** **NÃO** cortar volume crônico nem trocar exercícios imediatamente — a causa provável é recuperação/sono inadequado (`PMID: 30626222`, `PMC7785053`). Priorizar correção de sono/higiene do sono e, opcionalmente, reduzir 1 série apenas nos compostos pesados por 3–5 dias via `override_temporario` (`tipo: "ajuste_sono"`, `auto_reverter: true`) até normalizar.
2. **Sinal Complementar de Hidratação:**
   - Auditar `agua_ml` (`modo_registro`) vs. `hidratacao_meta_ml`; se hidratação cronicamente baixa coexistir com fadiga alta ou queda de rendimento, sinalizar explicitamente no relatório antes de cortar volume crônico.
3. **Gatilho de Deload Reativo (Apenas com Sono Adequado e Excluindo Quedas por Reordenação):**
   - Usar `e1RM_ajustado_RIR = carga * (1 + (reps + rir_real) / 30)` pré-calculado **apenas** em séries `tipo_serie == "trabalho"`, `status_serie != "pulada"`, `concluido_direto == false`, **excluindo a 1ª sessão imediatamente após um salto de carga** e **excluindo quedas pontuais quando `ordem_executada` foi significativamente posterior à `ordem_prescrita`**.
   - Ancorar a fadiga diária `fadiga_1_5` (com âncoras comportamentais fixas) ao **baseline pessoal** salvo em `estado_controle` (`mediana_fadiga_pessoal + 1,0`; durante o 1º ciclo sem baseline, usar limiar provisório `≥ 4,0/5`). *Ressalva:* o flag por série `fadiga_alta_serie` é sinal complementar intra-sessão e **nunca** substitui `mediana_fadiga_pessoal`.
   - **SE** ocorrerem **≥ 2 dos 3 sinais** sustentados nos últimos 10–14 dias:
     1. Queda real de `e1RM_ajustado_RIR` ≥ 3–5% em **≥ 2 exercícios compostos** por 2 sessões consecutivas;
     2. **Fadiga diária (`fadiga_1_5`) média ≥ `mediana_pessoal + 1,0`** (ou `≥ 4,0/5` no 1º ciclo) por ≥ 7 dias;
     3. **Desconforto articular em Zona Amarela (`3–4/10`)** em ≥ 2 articulações/padrões simultâneos.
   - **ENTÃO:** Ativar **`override_temporario` tipo `"deload"`** por 1 semana (`auto_reverter: true`, mantendo `plano_base` intacto): reduzir séries válidas em **40–50%**, manter carga em **85–95%** com **3–4 RIR** (nunca ir à falha), manter calorias em manutenção/superávit (nunca déficit durante deload) e priorizar sono (`PMID: 37730925`, `38274324`, `41730991`).

### 7.3 Ajuste de Volume Semanal por Grupamento Muscular (Com Controle Fracional, Axial e Séries Extras)
- **Contabilidade dupla obrigatória:** Validar sempre a soma exata das séries **diretas** (`grupo_primario`), MAS monitorar o **volume efetivo estimado** (`diretas + 0,5 × sinergistas`, `PMID: 41343037`), o total semanal de séries de **`carga_axial: "alta"`** e o volume realizado auditado incluindo séries `"extra"` (`tipo_serie == "trabalho"`), sem nunca incorporar séries `"extra"` automaticamente ao `plano_base`.
- **SE** o grupo muscular estiver progredindo de forma válida (`+1 rep` ou `+carga` com RIR estável e `amplitude_rom == "completa"` em ≥ 50% das sessões):
  - **ENTÃO:** **NÃO MEXER no volume** (regra de ouro).
- **SE** (a) `e1RM_ajustado_RIR` estagnar ou cair em um grupo muscular (sem viés de reordenação/sono) **E** (b) `rir_real` estiver consistentemente em `0–1` (mais duro que a meta) **E** (c) sono/calorias/descanso estiverem adequados **E** (d) volume efetivo do grupo estiver alto (`> 14–16` séries efetivas/sem):
  - **ENTÃO:** **Reduzir `-2 séries diretas/semana`** nesse grupo (e priorizar corte em exercícios de maior `carga_axial` se fadiga sistêmica estiver elevada).
- **SE** (a) aderência ≥ 85%, sono/qualidade adequados e fadiga ≤ baseline pessoal **E** (b) `amplitude_rom == "completa"` **E** (c) o grupo está abaixo de `14–16 séries diretas/sem` (e volume efetivo < 18) **E** (d) o usuário cumpre facilmente o topo da faixa/RIR sem sinais de sobrecarga articular, **MAS** sem progressão de carga/reps em um grupo prioritário (sinal `estagnacao_volume_baixo` confirmado em `estado_controle`):
  - **ENTÃO:** **Adicionar `+1 a +2 séries diretas/semana`** no grupo (teto de `+2 séries/grupo` por revisão; no máximo **2 grupos** incrementados simultaneamente).

### 7.4 Auditoria Série a Série: Amplitude (`ROM`), Reordenação, Descanso Real, Cadência e Subestimação de RIR
- **Amplitude (`amplitude_rom` — Full ROM, `PMID: 34170576`):** **SE** a amplitude degradar para `"parcial"` ou `"comprometida"` junto com manutenção/aumento de carga ou fadiga alta → **NÃO considerar progressão válida**; bloquear sugestão de aumento de carga e sinalizar compensação técnica/fadiga no relatório.
- **Reordenação (`ordem_prescrita` vs. `ordem_executada`):** **SE** um exercício for executado em posição significativamente posterior à prescrita (fadiga prévia acumulada) → uma queda pontual de carga/reps/`e1RM` naquela sessão **NÃO deve** ser tratada como regressão real nem disparar deload ou corte de volume.
- **Descanso Real (`descanso_real_seg`) e Tempo de Execução (`tempo_execucao_serie_seg`):** o tempo de preenchimento do formulário pós-série já entra somado em `descanso_real_seg`. **SE** o tempo de descanso real médio for **`> 25%` menor que a meta** (ex.: < 90 s quando meta = 120–180 s) E houver queda > 30% de repetições entre a Série 1 e a última série → corrigir aderência ao descanso **antes** de alterar volume ou carga (`PMID: 39205815`). Usar `tempo_execucao_serie_seg` como indicador complementar de cadência/controle técnico.
- **Detector Objetivo de Subestimação de RIR (*Sandbagging* / Erro de Calibração — `PMID: 33337690`):**
  - **SE** o detector pré-calculado apontar `rir_real` dentro da meta (`1–2 RIR`), **PORÉM** com **platô intra-séries** (mesmo número exato de repetições em 3–4 séries consecutivas com carga fixa e descanso padrão — ex.: `12, 12, 12` ou `10, 10, 10` — repetido em ≥ 2 sessões sem subir carga) **OU** `rir_real` médio ≥ 2 pontos acima da meta:
    - **ENTÃO:** Sinalizar provável subestimação de RIR e prescrever **1 série `tipo_serie: "calibracao"`** (`0–1 RIR` controlada na última série de um isolador/máquina seguro daquele grupo) na próxima semana + subir carga em `+2,5–5%` nos compostos se a calibração confirmar folga ≥ 2 reps.
- **Excesso de Falha Crônica:** **SE** `rir_real` médio ≤ `0,5` nos compostos com fadiga acima do baseline → reforçar teto de `1–2 RIR` em compostos (`PMID: 38393985`).

### 7.5 Substituição de Exercício, Catálogo Fechado e Memória de Bloqueios (`exercicios_bloqueados`)
- **SE** ocorrer: (1) dor em Zona Amarela (`3–4/10`) persistente após ajuste técnico/amplitude; (2) incompatibilidade ergonômica/de carga do equipamento ou desativação manual pelo usuário; OU (3) estagnação real de `e1RM_ajustado_RIR` por **≥ 2 ciclos consecutivos (≥ 40 dias)** com aderência, sono, descanso, ROM e calorias adequados (`PMID: 35438660`):
  - **ENTÃO:** Substituir escolhendo **estritamente** um `exercicio_id` existente em **`catalogo_exercicios_permitidos`** (máx. 50) para o **mesmo `grupo_primario`** (preservando soma exata de séries, disponibilidade em `disponibilidade_dias_semana_lista`/`duracao_por_dia_min` e estabilidade igual ou superior se houve dor; `PMID: 34609100`), registrar o exercício removido em **`exercicios_bloqueados`** (com motivo e data) e documentar no `historico_ajustes` para impedir re-prescrição acidental em revisões futuras. O app também pode incluir ou remover itens de `exercicios_bloqueados` quando o usuário optar manualmente por desativar ou reativar um movimento (sem travamento automático invasivo). *(Lembrete: dor Zona Vermelha `≥ 5/10` ou red flags = STOP clínico, não troca automática.)*

### 7.6 Filtro Estatístico em 2 Níveis para Dieta, Fibras, Hidratação, Creatina e Peso (Opcional)
- **Peso em jejum e cintura são OPCIONAIS:** **SE** peso/cintura estiverem ausentes (`null`) ou com frequência insuficiente (`< 3–4 pesagens/semana` ou `aderencia_registro < 80%`) → **CONGELAR ajustes calóricos** (manter `nutricao_diaria` e relatar *"dados de peso insuficientes para ajuste calórico"*), executando normalmente toda a auditoria de treino, volume, `e1RM`, RIR, descanso, amplitude, desvios, cardio, sono, hidratação, fibras, creatina e fadiga.
- **Separar 2 aderências nos logs (`null` ≠ `0`):** (1) `aderencia_registro` (% de dias registrados ≥ 80%); (2) `aderencia_meta` (% de dias dentro de ±10% das kcal e ±15% da proteína — se < 80%, resolver barreira prática antes de alterar a meta).
- **Variáveis de contexto obrigatórias na análise (`v1.1.0`):**
  - **Creatina (`creatina_tomada` + `data_inicio_creatina`):** automatizar janela de 28 dias (semanas 1–4) para ignorar salto hídrico agudo de `+1,0 a +2,0 kg`.
  - **Origem do registro (`origem_registro`):** se a maioria dos dias vier exclusivamente de `"foto_gemini"` (sem pesagem) e o peso divergir levemente, sinalizar possível imprecisão de estimativa antes de cortar ou subir calorias agressivamente.
  - **Fibras (`fibras_g`) e Hidratação (`agua_ml`):** auditar aderência às metas `nutricao_diaria.fibras_g` e `hidratacao_meta_ml`.
- **Reação em 2 Níveis sobre tendência móvel (janela invariante de 28–40 dias via regressão linear sobre médias semanais, independentemente de `intervalo_revisao_dias`):**
  - **Nível 1 — Desvio Severo (ajuste imediato quando peso suficiente):**
    - *Bulking:* perda de peso (`< 0 kg/sem` pós-janela de 28 dias) → **`+200 kcal/dia`**; OU ganho > `2x` teto (`> +0,65%`/sem ou cintura > `+2,0 cm`/mês) → **`-150 a -200 kcal/dia`**.
    - *Cutting:* ganho de peso → **`-150 kcal/dia`** (ou `+cardio Z2`); OU perda `> 1,0%`/sem com queda de força → **`+150 a +200 kcal/dia`** (`PMID: 34623696`).
  - **Nível 2 — Desvio Leve/Moderado (evitar *overfitting* / *hunting* a ruído hídrico):**
    - Se a inclinação ficar levemente fora da faixa na 1ª ocorrência, **NÃO mexer ainda**: gravar `sinal_pendente_dieta` em `estado_controle`. Se o desvio na mesma direção persistir na revisão seguinte (fechando **28–40 dias** de evidência consistente), aplicar **`±150 kcal/dia`** (em carboidratos, preservando proteína, gordura ≥ 0,8 g/kg e ajustando `fibras_g` ~14 g / 1.000 kcal) e recalcular a curva semanal de peso partindo da média móvel atual.

### 7.7 Ajuste de Cardio e Interferência (Tempo Total Real)
- Somar sempre o **tempo total real** de cardio executado (`duracao_real_min`, incluindo `tempo_prolongado_seg` além da meta, **+** todos os cardios com `is_alternativo == true`).
- **SE** houver queda de `e1RM_ajustado_RIR` em inferiores com logs indicando cardio moderado/intenso (`intensidade != "Z2"`), impacto moderado/alto ou > 30 min realizado `"antes"` ou no mesmo dia de inferiores → realocar para `"descanso"` ou `"pos"` treinos de superiores (Zona 2, baixo impacto; `PMID: 34878640`, `37847373`, `41762427`).
- **SE** em bulking o tempo total real de cardio exceder consistentemente a meta (+50% duração) com peso estagnado → reduzir cardio para o piso de saúde (`2x 20–25 min` Zona 2) ou compensar calorias nos dias de cardio.


