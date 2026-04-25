# Data Scientist especializado en LLMs y Sistemas de IA (Nivel Anthropic)

Programa formativo de **400+ horas reales de trabajo efectivo**, orientado a empleabilidad en
posiciones de Data Scientist / ML Engineer en laboratorios frontier (Anthropic, OpenAI,
DeepMind, Mistral, Cohere) o en equipos de ML aplicado de empresas que despliegan LLMs en
producción.

El programa NO es académico-divulgativo. Cada módulo exige código ejecutable, decisiones de
ingeniería defendibles, y métricas cuantitativas. Los exámenes son auto-corregibles y los
proyectos se evalúan con rúbricas estrictas.

---

## Distribución de horas (mínimo 400h)

| # | Módulo | Horas | Output verificable |
|---|--------|------:|--------------------|
| 0 | Diagnóstico Técnico | 20 | 100 MCQ + 3 problemas prácticos auto-evaluados |
| 1 | Fundamentos Matemáticos para LLMs | 60 | Implementaciones desde cero (NumPy/PyTorch) |
| 2 | Ingeniería de Datos a Escala | 60 | Pipeline reproducible C4/Pile/FineWeb |
| 3 | ML/DL Moderno y Transformers | 80 | Mini-GPT entrenado desde cero + LoRA fine-tune |
| 4 | Evaluación de LLMs | 50 | Suite eval + dashboard con lm-eval-harness |
| 5 | RLHF y Alignment | 50 | Reward model + PPO + Constitutional AI parcial |
| 6 | Sistemas de Producción | 40 | API tipo Claude (FastAPI + vLLM) con SLOs medidos |
| 7 | Análisis de Datos y Experimentación | 30 | A/B test real con análisis causal |
| 8 | Seguridad, Robustez y Red Teaming | 20 | Dataset adversarial + reporte de jailbreaks |
| 9 | Capstone Projects | 40 | RAG en producción + entrenamiento end-to-end |
|   | **Total** | **450** | |

> Las 50 horas extra son colchón realista: deuda técnica, depuración, lectura de papers, y
> entrevistas de práctica. La industria no se mueve en horarios académicos.

## Requisitos previos (verificados en Módulo 0)

- Python intermedio: clases, decoradores, generadores, `asyncio` básico, tipos.
- Cálculo y álgebra lineal a nivel undergrad (derivadas parciales, autovalores).
- Probabilidad: variables aleatorias, esperanza, distribuciones comunes.
- ML básico: regresión, clasificación, validación cruzada, sobreajuste.
- Git, Linux CLI, virtualenvs.

Si fallas el Módulo 0 con <70%, el programa indica refuerzos antes de continuar.

## Evaluación global

- **Exámenes por módulo** (30% del módulo): MCQ + problemas cortos, auto-corregidos.
- **Proyecto del módulo** (70% del módulo): rúbrica fija.
  - Código: 40%
  - Resultados / métricas: 30%
  - Claridad técnica (README, decisiones documentadas): 20%
  - Trade-offs y decisiones de ingeniería: 10%

Para certificarse: ≥85% global, sin módulo por debajo de 70%, capstone aprobado por revisor humano.

## Stack base del programa

- **Python** 3.11+
- **PyTorch** 2.x (también referencias a JAX/Flax para escalado)
- **HuggingFace** `transformers`, `datasets`, `accelerate`, `peft`, `trl`
- **vLLM** o **TGI** para serving
- **Weights & Biases** o **MLflow** para tracking
- **Airflow** o **Prefect** para pipelines de datos
- **DuckDB** + **PyArrow** para análisis de datasets multi-GB
- **FastAPI** + **Pydantic v2** para APIs

Datasets públicos usados (NUNCA datos internos de Anthropic):
- C4, The Pile, FineWeb, RedPajama, OpenWebText
- HuggingFaceH4/ultrachat_200k, Anthropic/hh-rlhf (público), OpenAssistant/oasst1
- HELM, MMLU, GSM8K, HumanEval, MT-Bench, AlpacaEval, ARC, TruthfulQA
- ToxiGen, BOLD, BBQ para sesgos

## Estructura del repositorio

```
.
├── README.md                       # Este archivo
├── modules/
│   ├── module-0-diagnostic/        # Diagnóstico técnico (20h)
│   ├── module-1-math/              # Matemáticas para LLMs (60h)
│   ├── module-2-data/              # Ingeniería de datos (60h)
│   ├── module-3-modeling/          # ML/DL moderno (80h)
│   ├── module-4-evaluation/        # Evaluación de LLMs (50h)
│   ├── module-5-rlhf/              # RLHF + alignment (50h)
│   ├── module-6-production/        # Producción (40h)
│   ├── module-7-analytics/         # Analítica (30h)
│   ├── module-8-security/          # Red team (20h)
│   └── module-9-capstone/          # Capstone (40h)
├── platform/                       # FastAPI: scoring, tutor, certificación
├── verification/                   # CLI para verificar certificados
└── docs/                           # Diseño del programa, rubrica global
```

## Cómo usar este programa

1. Clona el repo.
2. Lanza la plataforma local: `cd platform && pip install -r requirements.txt && uvicorn main:app --reload`.
3. Empieza por `modules/module-0-diagnostic/README.md`.
4. Cada módulo te pregunta si continuar al siguiente; puedes pedir hints, soluciones o code review.

## Licencia y origen

Material original creado para este programa. Datasets y herramientas referenciadas son públicas.
No se reproducen datos internos de ningún laboratorio de IA.
