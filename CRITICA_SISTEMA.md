# Auditoria Crítica de Sistema — Base Científica, Malha Fechada (20 Dias) e Arquitetura de Dados

> **Escopo:** Auditoria independente em contexto frio (`N5`, 0 loops de retorno) de `CONTEXTO_CIENTIFICO_TREINAMENTO.md` e `SOURCES.json` como motor decisório de um aplicativo de treino e nutrição em malha fechada (telemetria série a série: carga, reps, RIR, descanso real + peso em jejum, calorias/macros, cardio, sono, fadiga 1–5 e nota de exceção).
> **Frameworks aplicados:** (1) Hierarquia de Evidência & Validade Externa; (2) Sinal-Ruído, Confundidores e Viés de Telemetria N=1; (3) Porta 1 vs. Porta 2 & Matriz de Arrependimento Mínimo.
> **Conformidade:** Documentação técnica agnóstica, 100% isenta de dados pessoais.

---

## 1. Veredito e Posicionamento

**APROVAR COM RESTRIÇÕES ESTRUTURAIS (NÃO IMPLANTAR A MATRIZ DA SEÇÃO 7 COMO ESTÁ).** A base fisiológica do documento (Seções 1–6) é tecnicamente sólida e bem ancorada em 39 fontes primárias de alto nível, mas a **Matriz de Decisão em Malha Fechada (Seção 7) falha como algoritmo de controle N=1**: ela traduz médias populacionais de estudos controlados de 8–12 semanas em regras determinísticas `SE → ENTÃO` avaliadas sobre uma janela curta demais (20 dias) e com telemetria ruidosa, incompleta e sujeita a viés comportamental.

Colocada em produção sem correções, a Seção 7 produzirá **quatro falhas previsíveis**: (1) **oscilação calórica crônica (*hunting*)** por reagir a ruído hídrico dentro de 13,5 dias úteis entre médias; (2) **regras inexecutáveis ou paradoxais** no ajuste de volume (exigir DOMS local e "estagnação de hipertrofia em 20 dias", variáveis ausentes ou fisicamente imensuráveis); (3) **vazamento silencioso de fadiga** por contabilizar apenas séries diretas no JSON sem somar sinergistas e carga axial; e (4) **risco clínico de Porta 1** por autorizar trocas automáticas de exercícios diante de dor articular sem uma trava rígida de *red flags* ortopédicos/neurológicos.

**Decisão firme:** Manter a cadência de revisão de 20 dias apenas para **auditoria operacional e segurança**, mas **desacoplar a frequência de revisão da frequência de reação**: exigir confirmação de 2 ciclos ou regressão móvel (28–40 dias) com banda morta para ajustes calóricos/volume, criar gatilhos **intra-ciclo (imediatos)** para dor aguda e falha de adesão, e refatorar `plano_ativo.json` para suportar volume fracional, overrides temporários de deload, diferenciação treino/descanso e memória entre ciclos.

---

## 2. Nível de Confiança + Premissa Crítica

- **Nível de Confiança:** **ALTO** para a identificação das fragilidades estatísticas, algorítmicas, clínicas e de schema; **MÉDIO** para os limiares numéricos exatos dos novos parâmetros de controle (banda morta calórica, z-score de fadiga e teto de carga axial), pois `SOURCES.json` não contém ensaios clínicos de validação de sistemas fechados de *digital coaching* (lacuna real do conjunto documental).
- **Premissa Crítica:** O valor do aplicativo em malha fechada depende menos de "otimizar +5% de hipertrofia teórica" e muito mais de **não introduzir ruído pior do que o problema que tenta corrigir** (erro de controle por sobre-reação) e **não causar lesão evitável** (erro de Porta 1). Se o usuário não registrar dados com consistência mínima (séries de trabalho isoladas do aquecimento, ≥4 pesagens semanais em jejum, logs honestos de calorias e exceções), qualquer regra sofisticada vira gerador de decisões aleatórias.

---

## 3. Auditoria das Evidências

### 3.1 Pilares Sólidos (Evidência Primária Convergente)
| Domínio | Evidência em `SOURCES.json` | Avaliação Crítica |
|---|---|---|
| **Volume, RIR e Descanso** | S4 (`41343037`), S5 (`27433992`), S6 (`38970765`), S7 (`38393985`), S8 (`35015560`), S9 (`39205815`) | Convergência forte: dose-resposta com retornos decrescentes; 1–2 RIR ≈ falha com menor fadiga; descanso >90 s (2–3 min compostos) preserva desempenho; equivalência hipertrófica entre ~6–30 reps. |
| **Máquinas vs. Pesos Livres e Estabilidade de Seleção** | S33 (`34609100`), S34 (`35438660`), S10 (`34170576`), S11 (`40570881`) | Sólido: hipertrofia equivalente (`ES -0,01`), legitimando adaptações por conforto articular; evitar rotação excessiva de exercícios. |
| **Energia, Proteína e Creatina** | S1 (`37914977`), S2 (`31482093`), S13 (`28698222`), S14 (`38039960`), S15 (`37432300`), S39 (`34623696`) | Sólido: superávit moderado limita gordura; déficit ≥500 kcal bloqueia ganho de massa magra; proteína ~1,6–2,2 g/kg; creatina +1–2 kg de retenção intracelular inicial. |
| **Aquecimento e Concorrente (Macro)** | S19 (`39864808`), S20 (`39006036`), S22 (`41762427`), S23 (`34757594`), S25 (`34878640`) | Sólido: aquecimento específico submáximo sem fadiga basta; treino concorrente não prejudica hipertrofia global se espaçado ou ordenado como Força → Cardio. |
| **Deload Não-Cego** | S26 (`37730925`), S27 (`38274324`), S28 (`41730991`) | Direção sólida: deload fixo prematuro pode penalizar força de inferiores (S27) sem perda muscular quando realmente aplicado (S28). |

### 3.2 Pilares Frágeis, Extrapolados ou Internamente Contraditórios
1. **Acurácia de RIR e Viés em Iniciantes / Altas Repetições (S30 vs. S31):**
   - S30 (`37967832`) valida erro médio de `0,65 reps` **apenas em praticantes treinados, no supino, a 75% 1RM**. Extrapolar isso para iniciantes, exercícios de inferiores (agachamento/leg press, onde desconforto metabólico e dispneia mascaram reserva mecânica) e séries >12 reps é inválido.
   - **Contradição lógica na Seção 7.4:** A Seção 2 cita S31 (`33337690`) corretamente (em cargas leves, o usuário *subestima* o RIR — acha que está a 1–2 reps da falha quando tem 4+ na reserva). Porém, a Seção 7.4 tenta detectar isso buscando logs onde o RIR *registrado* seja `≥ 2 pontos acima da meta` (ex.: usuário registra 4 RIR). **Erro de detecção:** se o usuário *subestima* seu RIR real, ele registrará `1–2 RIR` no app — logo, a regra da Seção 7.4 é cega exatamente ao erro descrito por S31!
2. **Cortes Determinísticos de Sono e Fadiga (S17, S32):**
   - S17 (`PMC7785053`) estudou privação total aguda (1 noite, desfecho mecanicista de MPS) e S32 (`30626222`) estudou 2 noites de restrição parcial em protocolo cruzado pequeno. Nenhum dos dois calibra o ponto de corte `< 6,5 h/noite` como gatilho de deload estrutural. Além disso, o sono autorreportado tem erro típico elevado, e a Seção 7.2 cria **colinearidade**: privação de sono derruba performance (Sinal 1), eleva fadiga para ≥4/5 (Sinal 2) e cumpre o corte de sono (Sinal 3) — disparando 3 de 4 sinais simultaneamente e atropelando a própria "Exceção de Sono Isolado".
3. **Interferência de Cardio (S24, S25):**
   - S24 (`37847373`) encontrou pequena interferência de força em membros inferiores **especificamente em homens (`SMD -0,43`)** e S25 (`34878640`) avaliou apenas **homens treinados**. Generalizar a mesma severidade de restrição para usuárias mulheres ou para metas puras de hipertrofia (onde S23 mostra `SMD -0,01`) introduz falso rigor desnecessário.
4. **Reabilitação Clínica Extrapolada para Troca Automática (S36, S37, S38):**
   - S36 (lombar crônica), S37 (dor patelofemoral) e S38 (manguito rotador) são ensaios de **dor crônica já diagnosticada sob manejo clínico/fisioterapêutico**. Usá-los para justificar substituições algorítmicas diante de dor aguda não diagnosticada em academia é falha grave de validade externa.
   - **Inconsistência numérica interna:** A Seção 4 aceita dor `≤ 2/10` no joelho, mas a Seção 7.2 e 7.5 só reagem em dor `> 3/10` em `≥ 2 sessões` — deixando dor `3/10` num limbo e permitindo que uma dor aguda `7/10` espere 2 sessões ou até a revisão de 20 dias.

### 3.3 Lacunas Críticas (Ausentes em `SOURCES.json` e no Documento)
1. **Zero evidência sobre a janela de 20 dias e controle estatístico de peso N=1:** Nenhum estudo valida decisões calóricas baseadas em `média(Sem 3) - média(Sem 1)` em 20 dias.
   - **Prova matemática da fragilidade (Sinal vs. Ruído):** Uma janela de 20 dias contém Semana 1 (dias 1–7, ponto médio dia 4), Semana 2 (dias 8–14) e "Semana 3" incompleta (dias 15–20, apenas 6 dias, ponto médio dia 17,5). O intervalo real entre os pontos médios comparados é de **apenas 13,5 dias (~1,93 semana)** — e com assimetria de dia da semana (efeito fim de semana/sódio).
   - Para um praticante de 70 kg em bulking intermediário (`+0,20%/sem` = `+0,14 kg/sem`), o **sinal verdadeiro** em 1,93 semanas é de apenas **`+0,27 kg`**. Contudo, o desvio-padrão diário de peso por água/glicogênio/bolo fecal é de `~0,5–1,0 kg`. Mesmo com 4 pesagens/semana, o erro padrão da diferença entre duas médias semanais ($\text{SE}_{\Delta} = \sqrt{\text{SE}_1^2 + \text{SE}_3^2}$) é de **`~0,35–0,70 kg`**. Conclusão: **o ruído supera o sinal em 1,3x a 2,6x** em bulking!
2. **Ausência total do ciclo menstrual na curva de peso:** Em usuárias que menstruam, a variação cíclica de retenção hídrica (fase lútea vs. folicular, `1,0–2,5 kg` ao longo de ~28 dias) entra em **batimento (*aliasing*) direto com uma janela de 20 dias**, disparando cortes e aumentos calóricos alternados e completamente espúrios.
3. **Erro de medida da cintura e sub-relato calórico:** A Seção 7.6 usa `cintura > +1,5 cm/mês` como gatilho isolado de corte calórico, ignorando erro inter-medida típico de fita métrica (`±1,0–1,5 cm` por distensão abdominal, tensão da fita e respiração) e o desalinhamento de `mês` (30 dias) com o ciclo de 20 dias. Adicionalmente, `aderência calórica ≥ 80%` é ambígua (80% dos dias *registrados* ou dentro de ±10% da *meta*?) e ignora sub-relato crônico em apps alimentares.
4. **NEAT (passos diários) e compensação energética:** O sistema registra cardio estruturado, mas não exige contagem de passos diários (NEAT). Uma oscilação de 4.000 passos/dia altera o gasto em `~150–250 kcal/dia` — neutralizando ou amplificando inteiramente o ajuste de `±150 kcal` da Seção 7.6.
5. **Telemetria inexistente referenciada na Seção 7.3:** A regra de corte de volume exige *"fadiga local / dor muscular tardia severa persistir até a sessão seguinte"* e a regra de aumento exige *"estagnado em hipertrofia/estímulo percebido"*. Nenhuma dessas variáveis existe no log do app — e **hipertrofia não é mensurável em 20 dias** fora de laboratório (e mesmo em ultrassom, o erro de medida supera o ganho de 3 semanas).
6. **Contabilidade fracional e carga axial invisíveis no JSON:** Jogar o volume indireto de sinergistas (`0,5×`, S4) para "notas técnicas" em texto livre torna o risco de sobrecarga invisível ao algoritmo. Exemplo concreto: 14 séries diretas de peito + 14 de costas + 10 de tríceps + 10 de bíceps + 12 de ombro parecem "moderadas" no JSON direto, mas entregam **17–19 séries efetivas** para braços e **11+ séries** para deltoide anterior, além de **zero rastreamento de fadiga axial** (agachamento + RDL + remada curvada somando fadiga lombar/SNC oculta).
7. **Armadilhas de schema em `plano_ativo.json`:**
   - **Deload sobrescrevendo plano base:** Alterar `series_alvo` e `rir_alvo` direto no plano ativo para aplicar 1 semana de deload faz o sistema perder o baseline e travar o usuário em volume reduzido pelos 13 dias restantes do ciclo.
   - **Contaminação de séries de aquecimento:** Se o log série a série não distinguir `tipo_serie` (`aquecimento | trabalho | calibracao`), as séries da Seção 3 (50–70% carga, 5+ RIR, 60 s descanso) corrompem `RIR médio`, `descanso real` e contagem de volume.
   - **Meta calórica rígida sem diferenciação treino/descanso/cardio:** Conflita diretamente com a Seção 7.7 (`+150–200 kcal` em dias de cardio) e gera falsos alertas de baixa aderência.
   - **Falta de memória entre ciclos (amnesia de estado):** Sem registrar `ultimo_ajuste_calorico`, `exercicios_bloqueados` (com motivo e região anatômica) e `tendencia_ciclo_anterior`, a skill `revisao_20_dias` não consegue aplicar regras de 2 ciclos (40 dias) nem evitar oscilação.

---

## 4. Trade-offs Assumidos

Ao reformular a malha fechada segundo este veredito, assumimos explicitamente os seguintes trade-offs:

1. **Velocidade de reação vs. Estabilidade de controle (Porta 2):**
   - *Escolha:* Sacrificar ajustes calóricos/volume imediatos em desvios pequenos na primeira janela de 20 dias em troca de eliminar oscilações por ruído hídrico (usando regressão linear móvel de 28–40 dias + banda morta).
   - *Custo aceito:* Um erro leve de estimativa de TDEE (~150 kcal) pode levar até ~40 dias (em vez de 20) para ser corrigido — custo desprezível (~0,2–0,4 kg de diferença), muito menor que o custo de entrar em efeito sanfona calórico.
2. **Conservadorismo clínico vs. Autonomia algorítmica (Porta 1):**
   - *Escolha:* Bloquear substituições automáticas diante de *red flags* ou dor `≥ 5/10` e encaminhar para avaliação clínica, mesmo que parte dos casos sejam apenas distensões benignas.
   - *Custo aceito:* Maior taxa de falsos positivos de pausa/encaminhamento — trade-off obrigatório na Matriz de Arrependimento Mínimo, pois um falso negativo ortopédico (carregar tendinopatia aguda ou hérnia discal) custa meses de afastamento.
3. **Simplicidade do JSON vs. Fidelidade fisiológica:**
   - *Escolha:* Aumentar moderadamente a estrutura de `plano_ativo.json` (adicionar `grupos_sinergistas`, `carga_axial`, `tipo_serie`, `override_temporario`, `exercicios_bloqueados` e `memoria_ciclo_anterior`).
   - *Custo aceito:* Pequeno aumento na complexidade de validação do schema nas skills, em troca de eliminar sobrecarga oculta de sinergistas, bugs de deload persistente e amnésia entre ciclos.
4. **Rigor do log vs. Fricção de UX:**
   - *Escolha:* **Não** adicionar questionários extensos de DOMS por músculo nem métricas subjetivas excessivas; manter o log enxuto adicionando apenas: tag de `tipo_serie`, registro opcional de `dor_articular_0_10` (+ local/bandeira aguda) quando houver desconforto, `passos_diarios` (se disponível via wearable/celular) e tipo/momento do cardio.

---

## 5. Steelman do Lado Oposto

A defesa mais forte do modelo original da Seção 7 ("manter regras diretas a cada 20 dias e JSON minimalista apenas com séries diretas") repousa em três argumentos sérios:

1. **Engajamento comportamental e sensação de acompanhamento ativo:** Usuários de apps de treino abandonam sistemas que "não mudam nada" por 40–60 dias. Uma revisão estruturada a cada 20 dias que ajusta `+150 kcal` ou `+1 série` reforça o ciclo de feedback psicológico e mantém a aderência — que, na prática, pesa mais do que a precisão estatística de um erro padrão de 0,4 kg.
2. **Parcimônia de engenharia (*KISS*):** Cada campo adicional em `plano_ativo.json` (`grupos_sinergistas`, `override_temporario`, `memoria_ciclo`) aumenta a superfície de bugs, erros de parsing por LLMs nas skills e chance de o usuário abandonar o preenchimento do log. Contabilizar apenas séries diretas torna a auditoria aritmética trivial e 100% transparente.
3. **Correção rápida de erros grosseiros iniciais:** Na fase inicial de um plano, estimativas de TDEE por fórmula erram com frequência em `±300–500 kcal/dia`. Esperar 40 dias para corrigir um usuário que está perdendo peso em bulking desperdiça 6 semanas de progresso.

**Por que o veredito ainda se sustenta:** O modelo em **duas camadas** captura *todos* os benefícios do Steelman sem seus custos: (a) a revisão de 20 dias continua existindo com relatório ativo, feedback de execução e ajuste **imediato** para erros grosseiros (peso caindo em bulking, déficit >1%/sem, dor articular, erro de descanso/RIR); (b) apenas desvios pequenos dentro da margem de ruído entram em modo "observar + confirmar no 2º ciclo"; e (c) a complexidade extra (`grupos_sinergistas`, `carga_axial`, `override_temporario`) fica **no catálogo/schema interno das skills**, não em campos extras manuais para o usuário digitar todo dia.

---

## 6. Pre-Mortem (6–12 Meses)

*Assuma que, 9 meses após o lançamento das skills `planejamento_inicial` e `revisao_20_dias`, o sistema falhou em gerar resultados consistentes ou causou abandono/lesões. As 3 causas-raiz mais prováveis são:*

1. **Espirais de Oscilação e Fadiga Silenciosa ("Morte por Ruído de 20 Dias"):**
   - Usuários em bulking moderado ou mulheres em ciclo menstrual tiveram ajustes de `+150 kcal` e `-150 kcal` alternados a cada 20 dias seguindo flutuações hídricas. Paralelamente, como a Seção 7.3 permitiu adicionar séries quando o usuário "cumpria reps com facilidade" sem contabilizar sinergistas ou carga axial, o volume efetivo de ombros/cotovelos/lombar subiu para 18–22 séries ocultas até estourar em tendinopatia no mês 4–6.
2. **Cegueira de RIR + Ilusão de Estagnação (Lei de Goodhart no Logbook):**
   - Iniciantes e usuários em faixas de 12–18 reps registraram sistematicamente `1–2 RIR` quando treinavam a `4–5 RIR` reais (viés S31). O algoritmo enxergou "aderência perfeita, fadiga baixa, sem progresso" e respondeu **adicionando volume lixo** em vez de forçar calibração de carga. Do outro lado, usuários estoicos esconderam fadiga (`2/5`), degradaram a técnica para manter o `e1RM` estável e nunca dispararam o deload reativo até se lesionarem.
3. **Incidente de Responsabilidade Clínica + Bugs de Estado no `plano_ativo.json`:**
   - Um usuário com dor lombar ou no ombro aguda (`6/10`) recebeu da skill `revisao_20_dias` uma "adaptação biomecânica" automática trocando o exercício em vez de interrupção imediata e triagem médica, agravando a lesão. Em paralelo, usuários que ativaram uma semana de deload ficaram presos em 50% do volume por todo o ciclo seguinte porque o `plano_ativo.json` sobrescreveu o plano base sem data de expiração do deload, e séries de aquecimento não tipadas distorceram os relatórios de descanso e RIR.

---

## 7. Gatilhos de Revisão (*Kill Criteria*)

Rever imediatamente a arquitetura das skills e dos limiares da Seção 7 se qualquer um dos gatilhos abaixo ocorrer nos primeiros 3–6 meses de operação (ou em simulação/piloto com histórico real):

1. **Taxa de Reversão Calórica (*Flip-Flop*) > 25%:** Mais de 1 em cada 4 ajustes calóricos feitos em uma revisão de 20 dias precisar ser revertido na direção oposta na revisão imediatamente seguinte (prova empírica de *hunting* por ruído hídrico).
2. **Falsos Positivos de Deload > 20% ou Latência Crítica:** Mais de 20% dos deloads disparados ocorrerem após eventos de sono/rotina isolados sem queda real de performance RIR-ajustada, **OU** ocorrência de queda sustentada (>10 dias) sem disparo de alerta intra-ciclo antes do dia 20.
3. **Divergência na Calibração de RIR > 3 reps em > 30% dos usuários:** Nos testes periódicos de série de calibração (`0–1 RIR` em isolador seguro), mais de 30% dos logs mostrarem erro >3 repetições em relação ao RIR registrado habitualmente (exige trocar a dependência do RIR subjetivo por metas de progressão baseada em performance/AMRAP controlado).
4. **Qualquer Evento de Agravamento de Dor Pós-Adaptação Automática:** Ocorrência de piora de dor (`≥ +2 pontos` ou surgimento de *red flag*) após uma substituição biomecânica automática da skill `revisao_20_dias` (exige endurecer imediatamente o gate clínico).
5. **Taxa de Rotatividade de Exercícios > 25% a cada 40 dias por "estagnação":** Indica que a regra de troca de 40 dias está induzindo *program-hopping* em exercícios de progressão lenta (isoladores/intermediários).

---

## 8. Plano de Ação Priorizado

Ordenado do **maior risco/menor custo de correção** (Porta 1 e bugs estruturais) até refinamentos estatísticos de malha fechada:

### Prioridade 1 — Gate Clínico Rígido e Separação Intra-Ciclo vs. Revisão de 20 Dias (Porta 1 — Crítico)
- **Em `revisao_20_dias` e regras de runtime do app:**
  - Implantar **Semáforo de Dor (0–10)** unificado (corrigindo a contradição `≤2/10` vs. `>3/10`):
    - **Verde (`0–2/10`, sem piora em 24 h):** manter plano e monitorar.
    - **Amarelo (`3–4/10`, mecânica localizada, sem *red flags*):** **ação imediata na próxima sessão** (não esperar 20 dias) — reduzir amplitude/carga em 10–15% ou aplicar adaptação biomecânica estável; se persistir >2–3 semanas, encaminhar.
    - **Vermelho (`≥ 5/10` OU qualquer *red flag*: dor aguda súbita/estalo, irradiação/formigamento/dormência, inchaço/falseio, dor noturna/repouso):** **STOP imediato** do padrão afetado, **proibição de troca automática por exercício carregado equivalente** e recomendação obrigatória de avaliação médica/fisioterapêutica.
  - Criar **alerta intra-ciclo** (fora da espera de 20 dias) para: dor vermelha/amarela recorrente e queda brusca de performance + fadiga por ≥7 dias consecutivos.

### Prioridade 2 — Refatoração do Schema de `plano_ativo.json` (Eliminação de Bugs de Estado)
- Incorporar obrigatoriamente os 6 blocos estruturais abaixo no schema usado por `planejamento_inicial` e `revisao_20_dias`:
  1. **`tipo_serie` no log (`aquecimento | trabalho | calibracao`):** Filtrar estritamente `tipo_serie == "trabalho"` no cálculo de volume, RIR médio, descanso médio e queda de reps (e usar `calibracao` para auditar acurácia de RIR).
  2. **Contabilidade dupla de volume + carga axial por exercício:** Manter `grupo_primario` (soma exata de séries diretas = validação rígida) **+** `grupos_sinergistas` (array com peso padrão `0.5`) **+** `carga_axial` (`baixa | media | alta`). Definir teto de alerta no motor de revisão para `volume_efetivo_estimado` (`diretas + 0,5 × indiretas` > 20–22 séries/sem) e acúmulo de séries de `carga_axial == "alta"`.
  3. **Separação `plano_base` vs. `override_temporario`:** Todo deload ou semana de retomada pós-exceção deve ser gravado em `override_temporario` com `tipo`, `data_inicio`, `data_fim`, `fator_volume` (ex.: `0.55`), `rir_override` (`3-4`) e `auto_reverter: true` — nunca sobrescrevendo `plano_base`.
  4. **Metas nutricionais e cardio sensíveis ao dia:** Em `metas_nutricionais`, suportar `media_semanal_kcal`, `meta_dia_treino` e `meta_dia_descanso` (ou delta `ajuste_dia_cardio_kcal`), e no log de cardio exigir `intensidade` (`Z2 | moderada | alta`), `modalidade_impacto` (`baixo | alto`) e `relacao_treino` (`antes | pos | separado_3h+ | descanso`).
  5. **Ancoragem dinâmica de peso:** Substituir listas fixas anuais por `fase_atual`, `taxa_alvo_semanal_pct_min/max`, `peso_ancora_ciclo`, `inicio_creatina_data` (para automatizar a carência de 28 dias) e flag `acompanhar_ciclo_menstrual` (opcional, para comparação pareada de fase/janela de 28–40 dias).
  6. **Memória de estado entre ciclos (`estado_controle` e `exercicios_bloqueados`):** Gravar `ultimo_ajuste_calorico` (data, delta, sinal), `sinal_pendente_confirmacao` (para regra de 2 ciclos), `baseline_fadiga_pessoal` (mediana móvel 40–60 dias) e lista estruturada `exercicios_bloqueados` (`exercicio_id`, `motivo`, `regiao_dor`, `data`).

### Prioridade 3 — Filtro Estatístico na Regra Calórica (Fim do *Hunting* de 20 Dias)
- **Em `revisao_20_dias` (Seção 7.6):**
  - Substituir `média(Sem 3) - média(Sem 1)` pela **inclinação de regressão linear (OLS) × 7 dias** (ou diferença entre médias móveis EWMA) calculada sobre os **últimos 28–40 dias** (mínimo ≥4 pesagens/sem; excluir pesagens marcadas com exceção aguda).
  - Separar **aderência de registro** (`≥ 80%` dos dias logados) de **aderência à meta** (média semanal dentro de `±8–10%` da meta calórica).
  - Aplicar **regra de reação em 2 níveis (banda morta / histerese):**
    - *Desvio leve* (fora da meta, mas dentro de ±0,15%/sem de banda morta): registrar `sinal_pendente_confirmacao` em `estado_controle` e **só ajustar `±150 kcal` se confirmar no 2º ciclo consecutivo** (ou se a regressão de 40 dias confirmar).
    - *Desvio severo/claro* (peso caindo em bulking após semana 4; perda >1,0%/sem em cutting; ganho >+0,6%/sem com tendência de cintura em 2 medições padronizadas): **ajustar imediatamente em 20 dias**.
  - **Cintura:** Exigir protocolo padronizado (jejum, manhã, mesma referência anatômica) e tendência confirmada em **≥2 ciclos (40 dias)** em vez de 1 medida isolada de `+1,5 cm/mês`.
  - **NEAT:** Se o usuário possuir dados de passos diários, checar variação média >2.000 passos/dia antes de atribuir platô de peso à dieta.

### Prioridade 4 — Reescrita das Regras de Volume, Deload, RIR e Troca de Exercício
- **Volume (Seção 7.3):**
  - **Remover** os critérios não-telemetrados ("DOMS local severo" e "estagnação de hipertrofia em 20 dias").
  - **Regra de corte (`-2 séries/sem`):** Performance **RIR-ajustada** (`e1RM_RIR = carga × [1 + (reps + RIR)/30]`, válida até ~12 reps) em queda ou estagnada por 20 dias **E** (volume efetivo incluindo sinergistas >14–16 séries **OU** queda intra-sessão de reps >25–30% com descanso cumprido **OU** fadiga acima do baseline pessoal).
  - **Regra de aumento (`+1–2 séries/sem`):** Somente quando (a) carga/RIR estiverem comprovadamente calibrados (sem folga artificial de reps!), (b) aderência ≥85%, sono adequado e fadiga ≤ baseline pessoal, (c) volume efetivo (diretas + 0,5× indiretas) abaixo do teto da fase, **E** (d) progressão estagnada por **2 ciclos (40 dias)** sem dor articular. Se o usuário "cumpre o topo da faixa com facilidade", a ação correta é **subir carga (Progressão Dupla)**, nunca adicionar séries!
- **Deload Reativo (Seção 7.2):**
  - Usar **`e1RM` ajustado por RIR** (para capturar estoicos que mascaram fadiga indo a 0 RIR) e **excluir a 1ª sessão pós-aumento de carga** da Progressão Dupla (elimina falsos positivos).
  - Eliminar a colinearidade sono/fadiga: tratar **sono < baseline pessoal - 1 h** (ou <6,5 h) como **variável moderadora prévia** (tratar sono primeiro, como uma ramificação hierárquica antes de somar pontos no placar de 4 sinais).
  - Calibrar fadiga 1–5 com **âncoras comportamentais fixas** na UI e avaliar **`fadiga_7d ≥ max(3,8 ; mediana_pessoal + 1,0)`**.
- **Calibração de RIR (Seção 7.4):**
  - Como subestimação de RIR (S31) produz logs falsamente "dentro da meta" (`1–2 RIR`), adicionar dois detectores objetivos: (1) **flag de platô intra-séries** (ex.: 3–4 séries seguidas com exatamente as mesmas reps e mesma carga todas logadas como `1–2 RIR` com descanso ≤2 min) e (2) **série de calibração guiada** (`0–1 RIR` na última série de 1 isolador/máquina seguro por padrão motor na última semana do bloco, e obrigatório em iniciantes após adaptação).
- **Substituição de Exercício por Estagnação (Seção 7.5):**
  - Diferenciar compostos principais (avaliar troca após **40–60 dias** de platô real com descanso/calorias/RIR validados) de isoladores com salto grande de halteres (estender faixa de reps em +2–4 reps ou usar microprogressão antes de trocar; exigir **≥ 60 dias** de estagnação real para evitar *program-hopping*).
