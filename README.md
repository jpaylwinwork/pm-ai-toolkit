# PM AI Toolkit

Stack personal de IA para trabajo de producto, construido sobre Claude Code. Reemplaza el trabajo manual de research, análisis y documentación — permitiendo pasar de pregunta a decisión en minutos en vez de días.

---

## Qué Hay en Este Repo

```
pm-ai-toolkit/
├── agents/              # Sub-agentes especializados con roles definidos
├── frameworks/          # Frameworks de estrategia y análisis
└── workflows/
    ├── prd/             # Templates y proceso para escribir PRDs
    └── data-analysis/   # Frameworks para análisis de datos e impacto
```

---

## Agentes

El toolkit usa tres agentes especializados que funcionan en paralelo o secuencialmente dentro de Claude Code. Cada uno tiene un rol, estilo de comunicación y estructura de output definidos.

### `(@_@) engineer` — Revisión Técnica
Evalúa la factibilidad técnica de features, estima complejidad de implementación y detecta gaps en specs antes de llegar al equipo de ingeniería.

**Cuándo usarlo:** al escribir un PRD, antes de presentar una propuesta técnica, cuando necesitas estimar esfuerzo de implementación.

```
¿Puede construirse esto? ¿Cuánto cuesta? ¿Qué va a romper?
```

### `(^◡^) user-researcher` — Síntesis de Research
Analiza entrevistas, tickets de soporte y feedback de usuarios. Identifica patrones, prioriza pain points y traduce hallazgos cualitativos en implicaciones de producto.

**Cuándo usarlo:** después de entrevistas de usuario, al revisar tickets de soporte, cuando tienes feedback desestructurado que necesita síntesis.

```
¿Qué le duele al usuario realmente? ¿Qué patrón hay detrás de estos 50 tickets?
```

### `(ಠ_ಠ) executive` — Comunicación Ejecutiva
Convierte updates técnicos en resúmenes ejecutivos, anticipa preguntas de liderazgo y ayuda a enmarcar el trabajo en términos de impacto de negocio.

**Cuándo usarlo:** antes de un meeting con dirección, al escribir business cases, cuando necesitas convertir un análisis técnico en lenguaje de negocio.

```
¿Cómo le presento esto al CEO en 3 bullets?
```

### Cómo Se Usan en la Práctica

Los agentes se invocan desde Claude Code y pueden correr en paralelo. Ejemplo real:

```
Tengo el borrador de este PRD. Quiero que:
1. El engineer lo revise por factibilidad técnica
2. El user-researcher valide que los pain points estén bien priorizados
3. El executive me diga cómo presentarlo en el próximo board
```

Claude Code lanza los tres en paralelo y consolida los resultados.

---

## Workflows

### PRD Writing

Proceso iterativo para escribir PRDs de calidad usando IA como co-autor, no como autocomplete.

**Templates incluidos:**
- `Lenny's PRD Template` — estructura moderna orientada a outcomes
- `Carl's PRD Template` — más detallado, útil para features complejas

**El proceso:**
1. Brief inicial con contexto del problema
2. Claude hace preguntas socrátcas para forzar claridad
3. Draft v1 → review del agente engineer → v2 → review del agente executive → final
4. Output: PRD listo para presentar a ingeniería y stakeholders

### Data Analysis

Framework para analizar datos de producto y construir casos de impacto.

**Incluye:**
- `impact-estimation-framework.md` — cómo estimar el impacto de una feature antes de construirla, con rangos de confianza y sensibilidad
- `activation-problem-analysis.md` — ejemplo de análisis de funnel de activación con datos reales de CSV

**El proceso:**
1. Cargar CSVs de datos de uso, experimentos o encuestas directamente en Claude Code
2. Claude analiza, detecta patrones y genera hipótesis
3. Se corre el agente executive para convertir el análisis en un readout ejecutivo

### Strategy Frameworks

Frameworks para construir estrategias de producto sólidas:

- **Rumelt Strategy Kernel** — diagnosis → guiding policy → coherent actions
- **Gibson-Biddle DHM** — Delight customers, Hard to copy, Margin-enhancing
- **SWOT Analysis** — análisis estructurado de posición competitiva
- **Devil's Advocate** — método para desafiar estrategias y detectar puntos ciegos antes de presentarlas

---

## Casos de Uso Reales

Este stack fue usado para:

- **Benchmark competitivo de Fintual** — investigación paralela con 4 agentes simultáneos analizando modelo de negocio, funnel, producto 107 LIR y estrategia de crecimiento. Resultado: 6 documentos de análisis en menos de 30 minutos.
- **PRD iterativo** — 5 versiones de un PRD con reviews de engineer y executive en cada iteración, incorporando cuestionamiento socrático para forzar claridad en los requisitos.
- **Análisis de activación** — análisis de CSVs de funnel con estimación de impacto y ROI proyectado para una propuesta de onboarding guiado.
- **Estrategia H1 2026** — documento de estrategia de producto completo usando el kernel de Rumelt + DHM, con slides ejecutivos generados automáticamente desde el markdown.

---

## Stack Técnico

- **Claude Code** — CLI de Anthropic para interacción con el codebase y orquestación de agentes
- **Sub-agentes personalizados** — definidos en `.claude/agents/` con roles, herramientas y estilos de comunicación específicos
- **Markdown como formato base** — todos los outputs son markdown, exportables a cualquier formato
- **Skills personalizados** — incluyendo generación automática de .pptx desde documentos de estrategia

---

## Por Qué Este Approach

La mayoría de los PMs usan IA como un buscador avanzado o para generar texto genérico. Este toolkit está diseñado para otra cosa: **usar IA como un equipo de especialistas disponibles en cualquier momento**, cada uno con un rol definido, que pueden trabajar en paralelo y producir outputs estructurados listos para usar.

El resultado: un PM solo puede hacer el trabajo de research, análisis, documentación y comunicación que antes requería semanas y múltiples personas — en horas.
