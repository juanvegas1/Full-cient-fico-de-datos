# Módulo 0 — Diagnóstico Técnico (20h)

## Propósito

Determinar si el estudiante tiene la base para emprender el resto del programa sin frustrarse,
y si no, qué refuerzos específicos necesita ANTES de seguir. La industria no perdona el
"saltar" álgebra lineal; el programa tampoco.

## Estructura

| Componente | Peso | Tiempo estimado |
|------------|-----:|------------------|
| Test teórico (100 MCQ) | 60% | 4–6h |
| Problema práctico P1: EDA + clasificador tabular | 13.3% | 4h |
| Problema práctico P2: pipeline de texto a TF-IDF + similitud | 13.3% | 4h |
| Problema práctico P3: implementación numérica desde cero | 13.4% | 4h |
| Lectura previa y revisión | — | 2h |

> Total ≈ 20h. Si te toma significativamente más, eso ya es señal de refuerzo.

## Áreas evaluadas

- **Python avanzado** (25 MCQ): generadores, decoradores, tipado, `asyncio`, GIL,
  manejo de memoria, semántica de mutables, comprensiones, context managers,
  errores comunes (mutable default args, late binding, GIL).
- **Probabilidad y estadística** (25 MCQ): variables aleatorias, esperanza/varianza,
  distribuciones, MLE/MAP, Bayes, intervalos de confianza, p-values, multiple testing,
  bootstrap, A/B testing.
- **Álgebra lineal aplicada** (25 MCQ): rango, autovalores/SVD, normas, producto interno,
  proyecciones, gradientes matriciales, atención y embeddings como operadores lineales.
- **ML básico** (25 MCQ): bias-variance, regularización, validación, métricas
  (precision/recall/AUC), gradient descent, overfitting, evaluación honesta.

## Umbrales de aprobación

Para **aprobar** y desbloquear Módulo 1:

- Total ≥ 85%.
- Test teórico ≥ 70%.
- Práctico (P1+P2+P3) ≥ 70% del máximo (60 puntos).
- Sin área teórica < 60% (bloquea el módulo aunque el promedio aprobara).

**Aprobado condicional** (≥85% global pero alguna parte < 70%): puede avanzar pero con
plan de refuerzo prescriptivo (lecturas + ejercicios extra de la sub-área débil).

## Política antifraude

- El gabarito (`gabarito.json`) NO se sirve por la API; vive solo en el backend.
- El endpoint `/diagnostic/questions` devuelve el banco SIN respuestas correctas.
- Las soluciones de problemas prácticos están en `solutions/` y deben revisarse
  DESPUÉS del envío. La rúbrica auto-corrige sobre ejecución del notebook entregado.
- El test es de un solo intento productivo por ventana de 24h (configurable en el backend).

## Archivos en este módulo

```
module-0-diagnostic/
├── README.md                    # Este archivo
├── banco_preguntas.json         # 100 MCQ públicas
├── gabarito.json                # 100 respuestas correctas (NO exponer al cliente)
├── scoring.py                   # Evaluador puro (importable y testable)
├── test_scoring.py              # Tests del evaluador
├── practical/
│   ├── P1_eda_classifier.md     # Spec del problema 1
│   ├── P2_text_similarity.md    # Spec del problema 2
│   └── P3_from_scratch.md       # Spec del problema 3
└── solutions/
    ├── P1_reference.py          # Solución de referencia
    ├── P2_reference.py
    └── P3_reference.py
```

## Cómo lo ejecutas

```bash
# 1. Lee este README
# 2. Resuelve el banco MCQ; envíalo:
curl -X POST http://localhost:8000/diagnostic/submit-theory \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"answers": {"Q001": "C", "Q002": "B", ...}}'

# 3. Para cada problema práctico, sube el notebook al revisor (humano o auto-evaluador).
#    Envía la nota:
curl -X POST http://localhost:8000/diagnostic/submit-practical \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"problem_id": "P1", "score": 17, "notebook_url": "https://..."}'

# 4. Consulta el resultado consolidado:
curl http://localhost:8000/diagnostic/result/$USER_ID -H "Authorization: Bearer $TOKEN"
```

## Errores comunes en este diagnóstico

1. **"Probé en Colab y funciona"**: Colab no es un sandbox reproducible. Tu pipeline debe
   correr en un venv limpio, con `requirements.txt` y `python -m`.
2. **Memorizar respuestas**: muchas preguntas tienen distractores que parecen correctos
   pero violan una sutileza (mutables, late binding, escala de gradientes). Razona.
3. **No leer la rúbrica antes de programar**: el problema P1 castiga *no separar
   train/test*; el P3 castiga *usar `np.linalg.svd` cuando se pide implementar*.
4. **Tratar el diagnóstico como humillante**: en industria todos hacen take-home.
   Este es el más fácil del programa. Si te cuesta, mejor descubrirlo aquí.

## Lectura previa recomendada (no obligatoria)

- *Hands-On ML* (Géron), capítulos 1–4.
- Goodfellow et al., *Deep Learning*, capítulo 2 (álgebra lineal).
- Wasserman, *All of Statistics*, capítulos 1–4.
- Fluent Python (Ramalho), capítulos sobre `iter`, `dataclasses`, `asyncio`.
