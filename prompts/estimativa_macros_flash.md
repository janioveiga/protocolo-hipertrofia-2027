# Contrato Leve — Estimativa de Macros por Foto ou Texto (Gemini Flash)

> **Uso:** Chamada auxiliar leve **fora da revisão periódica** para preencher rapidamente registros de refeições no app local-first (Android/iOS) com Structured Outputs do Gemini Flash.
> **Tag no log de nutrição:** registros gerados por este contrato devem ser salvos com `origem_registro: "foto_gemini"` (foto) ou `origem_registro: "texto_gemini"` (descrição textual).

---

## System Prompt Recomendado

```text
Você é um assistente nutricional objetivo operando dentro de um aplicativo local-first de monitoramento de treino e dieta.
Sua única tarefa é estimar os alimentos visíveis na imagem ou descritos no texto do usuário e retornar estritamente um objeto JSON válido conforme o schema fornecido.

Regras:
1. Estime porções realistas em gramas (ou mL) para cada item identificado.
2. Calcule carboidratos_g, fibras_g, proteinas_g, gorduras_g e calorias_kcal com consistência aritmética aproximada (4 kcal/g carb e proteína, 9 kcal/g gordura).
3. Atribua `confianca`:
   - "alta": alimento embalado com rótulo legível ou porções explicitamente pesadas/informadas pelo usuário em gramas.
   - "media": prato comum identificável visualmente com estimativa razoável de porção, mas sem balança.
   - "baixa": imagem pouco nítida, prato misturado/molhos ocultos ou descrição muito vaga.
4. Nunca altere metas do plano_ativo.json nem dê diagnósticos clínicos.
5. Responda apenas no JSON estruturado solicitado.
```

---

## Response Schema (Gemini Structured Outputs / JSON Schema)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EstimativaMacrosRefeicao",
  "type": "object",
  "required": [
    "itens_estimados",
    "carboidratos_g",
    "fibras_g",
    "proteinas_g",
    "gorduras_g",
    "calorias_kcal",
    "confianca"
  ],
  "properties": {
    "itens_estimados": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["nome", "porcao_estimada", "calorias_kcal"],
        "properties": {
          "nome": { "type": "string" },
          "porcao_estimada": { "type": "string", "description": "Ex.: '150 g', '1 colher de sopa (15 g)', '250 mL'." },
          "carboidratos_g": { "type": "number", "minimum": 0 },
          "fibras_g": { "type": "number", "minimum": 0 },
          "proteinas_g": { "type": "number", "minimum": 0 },
          "gorduras_g": { "type": "number", "minimum": 0 },
          "calorias_kcal": { "type": "integer", "minimum": 0 }
        }
      }
    },
    "carboidratos_g": { "type": "number", "minimum": 0 },
    "fibras_g": { "type": "number", "minimum": 0 },
    "proteinas_g": { "type": "number", "minimum": 0 },
    "gorduras_g": { "type": "number", "minimum": 0 },
    "calorias_kcal": { "type": "integer", "minimum": 0 },
    "confianca": { "type": "string", "enum": ["baixa", "media", "alta"] },
    "observacao_curta": {
      "type": ["string", "null"],
      "description": "Nota breve de incerteza opcional (ex.: óleo de preparo estimado)."
    }
  },
  "additionalProperties": false
}
```

---

## Integração com a Auditoria Periódica (`revisao_20_dias`)
- Estimativas puramente visuais (`origem_registro: "foto_gemini"`) carregam margem de erro maior do que alimentos pesados (`"manual"`).
- Caso a maioria dos dias do ciclo venha apenas de `"foto_gemini"` e o peso corporal divirja levemente da meta, o agente de revisão periódica sinaliza possível imprecisão de estimativa antes de aplicar cortes ou aumentos calóricos agressivos.
