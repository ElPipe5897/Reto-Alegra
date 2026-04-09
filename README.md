
# Reto Alegra — Agente de Automatización IA

> Reto técnico para la posición de **Ingeniero de Automatizaciones IA** en **Alegra**.
> Por **Iván Felipe Pinzón Moreno** · [LinkedIn](https://www.linkedin.com/in/ifpm/)

---

## Sobre el reto

El reto pide construir un agente que automatice un rol real, demostrando coordinación de **mínimo 2 agentes**, **mínimo 2 integraciones**, y **lógica de decisión** que vaya más allá de una secuencia fija.

Elegí automatizar el rol de **Analista de Competitive Intelligence** dentro de Alegra como caso de demo. Lo importante no es el caso CI en sí, sino mostrar **un patrón de automatización replicable** a cualquier otro equipo de Alegra (Soporte, Producto, Pricing, GTM…), construido con el stack no-code que se usa día a día en el rol al que postulo.

---

## Por qué elegí este rol

El equipo de Competitive Intelligence en Alegra hoy hace investigación manual: horas semanales buscando en internet, copiando a Excel, y construyendo a mano un brief para el CEO. Es **alto volumen, baja variación, y altamente estructurable** — exactamente el perfil de proceso que más valor genera al automatizar.

Pero más allá del caso específico, lo elegí por tres razones que aplican al rol de Ingeniero de Automatizaciones IA:

1. **Es un patrón reusable.** El ciclo *recolectar → enriquecer/clasificar con LLM → almacenar histórico → entregar* aplica idéntico a:
   - **Soporte**: monitorear menciones en redes y categorizar por urgencia
   - **Producto**: trackear feedback de usuarios en reviews y agruparlo por temas
   - **Pricing**: detectar cambios en planes de la competencia
   - **People**: alertas de movimientos clave en LinkedIn de competidores
   La misma plantilla, distinto destinatario.

2. **Combina las 3 capas que importan en automatización con IA:** integración con APIs externas, razonamiento estructurado con LLM (clasificación, dedup, scoring, redacción), y entrega en el canal donde el stakeholder ya vive (correo, no un dashboard más).

3. **Tiene un techo claro de lo que NO se debe automatizar.** El análisis estratégico profundo, las hipótesis de negocio y la conversación con el CEO siguen siendo del humano. El sistema le devuelve al analista **el tiempo que hoy gasta en research mecánico** para que se concentre en lo que solo él puede hacer.

---

## % automatizable del rol

Mi estimación, desglosada por subtarea del Analista de CI:

| Subtarea | Tiempo semanal | % Automatizable | Cómo |
|---|---|---|---|
| Recolección de noticias de competidores | ~6h | **100%** | Tavily API + research-agent |
| Filtrado y deduplicación | ~2h | **95%** | LLM (intelligence-agent) compara contra histórico |
| Categorización (producto, pricing, GTM…) | ~2h | **90%** | LLM clasifica con criterios definidos |
| Scoring de relevancia (0-100) | ~1h | **90%** | LLM aplica rúbrica |
| Redacción del brief semanal | ~3h | **80%** | LLM redacta, humano revisa tono y contexto local |
| Envío y distribución | ~30min | **100%** | Gmail node automatizado |
| Alertas críticas inmediatas | manual reactivo | **100%** | Lógica condicional `score >= 85` → tabla `alerts` |
| **Análisis estratégico / hipótesis de negocio** | ~3h | **0%** | Esto sigue siendo del humano y es lo más valioso |
| **Reuniones con el CEO y áreas internas** | ~2h | **0%** | No automatizable ni deseable automatizar |

**Total ponderado: ~72% del tiempo del rol queda automatizado**, liberando al analista para que dedique el 28% restante a lo que realmente mueve la aguja: análisis estratégico y conversación con stakeholders.

> Esta es una estimación honesta. Decidí no inflar el número diciendo "100% automatizable": un buen ingeniero de automatizaciones debe **saber dónde parar** para que la automatización potencie al humano, no lo reemplace.

---

## Arquitectura

```mermaid
flowchart TB
    subgraph Triggers
        T1[Manual Trigger / Cron semanal]
    end

    subgraph "Agente 1: Research"
        R1[Get Competitors<br/>Supabase] --> R2[Loop Competitors]
        R2 --> R3[Tavily Search API<br/>topic=news, days=180]
        R3 --> R4[Normalize + Filter<br/>Code node]
        R4 --> R5[Insert news<br/>Supabase]
    end

    subgraph "Agente 2: Intelligence"
        I1[Get Pending News<br/>status=pending] --> I2[Get History<br/>últimos 30 días]
        I2 --> I3[Build Prompt<br/>Code node]
        I3 --> I4[OpenAI gpt-4o-mini<br/>JSON mode]
        I4 --> I5[Parse Response]
        I5 --> I6[Update News<br/>category, score, insight, dedup]
        I6 --> IF{score &gt;= 85<br/>AND not duplicate?}
        IF -->|sí| I7[Insert Alert]
        IF -->|no| I8[end]
    end

    subgraph "Agente 3: Brief Semanal"
        B1[Compute Week Range] --> B2[Get Week News<br/>score &gt;= 50]
        B2 --> B3[Build Brief Prompt]
        B3 --> B4[OpenAI gpt-4o-mini<br/>temperature 0.4]
        B4 --> B5[Parse + Render HTML<br/>email-safe template]
        B5 --> B6[Insert Brief<br/>Supabase]
        B6 --> B7[Send Gmail<br/>al CEO]
    end

    subgraph Storage
        DB[(Supabase Postgres<br/>4 tablas)]
    end

    subgraph Frontend
        UI[Dashboard Lovable<br/>React + Tailwind]
    end

    T1 --> R1
    R5 -.-> DB
    I6 -.-> DB
    I7 -.-> DB
    B6 -.-> DB
    DB --> UI

    style R5 fill:#0d9488,color:#fff
    style I7 fill:#dc2626,color:#fff
    style B7 fill:#0d9488,color:#fff
```

**3 agentes (workflows n8n)** que se coordinan por estado en Supabase, NO por llamadas directas entre sí. Esto los hace reentrantes, debuggeables por separado, y permite que el `intelligence-agent` deduplique contra histórico ya guardado en lugar de solo contra el batch actual.

---

## Stack y por qué cada pieza

| Pieza | Por qué |
|---|---|
| **n8n** (self-hosted local) | Orquestador no-code estándar de la industria. Permite que un PM o analista pueda inspeccionar, modificar y ejecutar workflows sin tocar código. Cumple el espíritu del rol: **empoderar a equipos no-técnicos**. |
| **Supabase** (Postgres) | Storage relacional con API REST automática (PostgREST). Free tier suficiente. Permite que cualquier herramienta (Lovable, Retool, n8n, scripts) consuma los mismos datos sin glue code. |
| **OpenAI gpt-4o-mini** | Calidad/precio óptima para clasificación y redacción en español neutro LATAM. Soporta `response_format: json_object` que garantiza output parseable. |
| **Tavily** (search API) | Devuelve **items granulares** (URL + título + snippet + fecha) que el LLM procesa individualmente. Comparada con Perplexity, **no pre-sintetiza**, lo cual es crítico para poder clasificar y deduplicar item por item. |
| **Lovable** | Generación de UI no-code con conexión nativa a Supabase. La idea es construir el dashboard en menos de 1h sin escribir React a mano. |
| **Gmail** (OAuth2) | El consumidor final del brief (CEO, líder de área) ya vive en el correo. No tiene sentido obligarlo a entrar a otra herramienta para leer su brief semanal. |

---

## Coordinación de agentes y lógica de decisión

El reto pide explícitamente "lógica de decisión real, no solo una secuencia fija". Aquí están los puntos donde el sistema **decide**, no solo ejecuta:

1. **Filtro de relevancia en `Normalize Items`** (research-agent): cada resultado de Tavily pasa por 3 reglas (dominio propio del competidor → keep automático; o nombre del competidor + keyword del sector contable). Esto descarta noticias irrelevantes **antes** de gastar tokens del LLM en clasificarlas.

2. **Deduplicación contra histórico** (intelligence-agent): el LLM recibe las noticias nuevas **y** las últimas 200 procesadas, y decide cuáles describen el mismo evento aunque cambie el wording.

3. **Scoring 0-100 con rúbrica** (intelligence-agent): el LLM aplica criterios diferenciados (90-100 = lanzamiento disruptivo, 0-49 = ruido/PR genérico) en lugar de tratar todas las noticias igual.

4. **Branching condicional `IF score >= 85 AND !is_duplicate`**: las alertas críticas se disparan **inmediatamente** y se guardan en la tabla `alerts`, sin esperar al brief semanal. Las no-críticas siguen el flujo normal.

5. **Selección dinámica de qué entra al brief** (weekly-brief): solo entran items con `processed_at` en los últimos 7 días, `is_duplicate = false`, `relevance_score >= 50`, ordenados por score descendente. Si una semana no tiene nada relevante, el brief no se manda (skip).

6. **Configuración runtime sin código** (dashboard): la lista de competidores monitoreados es leída por el research-agent en cada ejecución desde la tabla `competitors`. El dashboard expone un botón "Agregar competidor" y un toggle de activo/inactivo, así que **modificar el alcance del monitoreo no requiere editar n8n ni código** — un PM lo hace en 10 segundos desde la UI y el siguiente run lo respeta.

---

## Decisiones técnicas

### Por qué 3 workflows separados y no uno solo

La opción "obvia" sería un solo workflow gigante: research → clasificar → brief → enviar. La rechacé por tres razones:

- **Deduplicación contra histórico real:** el `intelligence-agent` necesita comparar las noticias nuevas contra las **ya guardadas y clasificadas** previamente. Si todo fuera un solo workflow, solo podría deduplicar contra el batch actual, perdiendo el efecto de histórico.
- **Cadencias diferentes:** el research puede correrse diariamente, el brief semanalmente. Workflows separados permiten triggers independientes.
- **Debug y reentrancia:** si OpenAI falla a mitad del proceso, no quiero perder las noticias ya recolectadas. Cada workflow es idempotente y puede re-ejecutarse sin efectos secundarios (gracias al `unique(url)` en `news` y al filtro `status='pending'`).

### Por qué OpenAI gpt-4o-mini y no Claude o GPT-4o

Empecé con la idea de usar Claude Sonnet por calidad en español. Cambié a **gpt-4o-mini** por dos razones prácticas:

- Tenía créditos disponibles de OpenAI (decisión de costo cero para la demo).
- Para clasificación con rúbrica clara y JSON estructurado, gpt-4o-mini da resultados indistinguibles de modelos más caros y cuesta ~10x menos. Si esto se llevara a producción con cientos de competidores, el ahorro escala linealmente.

`response_format: { type: "json_object" }` garantiza que la salida sea siempre parseable, evitando regex frágiles para extraer JSON de respuestas en lenguaje natural.

### Por qué Gmail y no Slack

El reto sugiere Slack pero no lo tengo ni el equipo donde corre la demo lo usa. Más importante: en la realidad, **el CEO de Alegra abre su correo todas las mañanas, no necesariamente Slack**. Llevar el brief al canal donde el stakeholder ya vive es parte del trabajo de un buen ingeniero de automatizaciones.

### Por qué dos consumidores: dashboard + correo

El sistema entrega valor por **dos canales con propósitos distintos**:

- **Correo (CEO / líderes de área):** brief semanal, lectura de 5 minutos los lunes en la mañana. Es donde el stakeholder de negocio ya vive. No tiene sentido obligarlo a entrar a otra herramienta.
- **Dashboard (analista de CI / equipo):** superficie operativa para explorar histórico, filtrar por competidor / categoría / score, leer briefs anteriores, gestionar alertas críticas, **y administrar la lista de competidores monitoreados directamente desde la UI** (botón "Agregar competidor" que escribe a Supabase sin que nadie tenga que tocar SQL ni n8n).

Esa última pieza es la que cierra el ciclo del rol de Ingeniero de Automatizaciones IA: **la persona que mantiene la automatización no necesita ser técnica**. Un PM o un analista puede agregar Bsale, eliminar Defontana o pausar QuickBooks desde el dashboard, y el research-agent automáticamente toma esa nueva configuración en su próximo run. **El sistema es operable end-to-end por equipos no-técnicos.**

### Por qué hacer el sistema configurable desde Supabase

La tabla `competitors` es la fuente de verdad de qué se monitorea. Para agregar un nuevo competidor, **un PM puede hacer un INSERT en Supabase sin tocar n8n ni código**. Esto es central al rol: las automatizaciones que construye un Ingeniero de Automatizaciones IA deben poder mantenerlas equipos no-técnicos.

---

## Edge cases reales que aparecieron y cómo los resolví

Esta sección es honesta: documenta los problemas que **realmente** aparecieron durante la construcción, no una lista hipotética.

### 1. Tavily devolvía ruido (Samsung, Vivo, Bitcoin) para competidores niche

**Problema:** los primeros runs trajeron noticias completamente irrelevantes — Samsung Galaxy, vivo X300, Bitcoin mining. Tavily indexa más prensa anglosajona que LATAM SaaS niche, y al no encontrar matches reales para "Siigo" o "Xubio" devolvía noticias en inglés que contenían "accounting" como fallback.

**Iteración 1:** ajusté la query para usar nombre entre comillas + keywords del sector contable. Mejoró pero seguía colando ruido.

**Iteración 2 (fix definitivo):** agregué un **filtro de relevancia en el Code node `Normalize Items`** con 3 reglas:
1. Si la fuente es el dominio propio del competidor → keep automático
2. El texto debe mencionar al competidor por nombre
3. Y debe mencionar al menos una keyword del sector contable LATAM

**Resultado:** del orden de 90 candidatos por run a ~40 limpios, sin un solo Samsung. Queda loggeado en consola para auditoría.

> Aprendizaje: los LLMs son buenos clasificando, pero **son caros**. Filtrar antes de invocar al LLM ahorra tokens y reduce la superficie de errores.

### 2. El nodo `Get History` devolvía vacío y bloqueaba el flujo

**Problema:** en el primer run del intelligence-agent, no había noticias procesadas todavía, así que `Get History` retornaba `[]`. n8n por default no propaga ejecución cuando un nodo HTTP devuelve 0 items, y el flujo quedaba muerto.

**Solución:** activé **"Always Output Data"** en el nodo Settings. Ahora siempre emite al menos 1 item aunque la respuesta sea vacía, y el Code node downstream maneja el caso `history.length === 0` sin romper.

### 3. El nodo `IF Critical` no leía `relevance_score` después del PATCH

**Problema:** el `Update News` usa header `Prefer: return=minimal` (para ahorrar payload), lo cual hace que Supabase devuelva `{}` en lugar de la fila actualizada. El IF posterior intentaba leer `$json.relevance_score` y obtenía `undefined`, así que **ningún item pasaba por la rama de alertas críticas**.

**Solución:** cambié las expresiones del IF y del Insert Alert para leer desde `$('Parse Response').item.json.relevance_score` en lugar de `$json`, usando el `.item` de n8n para hacer match por índice contra el output del nodo anterior. Así no dependo del payload del PATCH.

### 4. Strings vs números en el IF

**Problema:** Supabase devolvía `relevance_score` como string (`" 50 "`) en algunos casos, y el IF marcaba `Wrong type: ' 50 ' is a string but was expecting a number`.

**Solución:** activé "Convert types where required" en el IF node, y como respaldo envolví la expresión en `Number(...)`.

### 5. El primer Parse Brief tenía errores de syntax por caracteres especiales

**Problema:** la primera versión del HTML email usaba template literals con caracteres unicode (▸ ◆ ↗) y el parser de n8n tiraba "Illegal return statement".

**Solución:** reescribí el código sin template literals (concatenación con `+`), reemplacé los caracteres unicode por **HTML entities** (`&#9656;`, `&#9670;`), y eliminé optional chaining para máxima compatibilidad. Más feo de leer, pero estable.

### 6. Campos de debug filtrándose a Supabase

**Problema:** agregué dos campos `_competitor_name` y `_filtered_from` al output del Normalize Items para debug, pero como el Insert News manda todo el `$json` a Supabase, el PostgREST devolvía `PGRST204: Could not find the '_competitor_name' column`.

**Solución:** moví el debug a `console.log` (que sale solo a la consola de n8n) y dejé el `$json` limpio con solo los campos del schema.

---

## Cómo correr la demo

> Los workflows tienen API keys hardcoded por simplicidad de demo. Para producción se mueven a credenciales de n8n. Las versiones públicas en GitHub son los archivos `.example` con las keys removidas.

### Pre-requisitos
- Cuenta gratuita en Supabase, OpenAI (con créditos), Tavily, Gmail
- n8n self-hosted (`npx n8n` o Docker)

### Setup
1. **Supabase:** crear proyecto, ejecutar `supabase/schema.sql` en el SQL Editor
2. **n8n:** importar los 3 workflows desde `n8n/`
3. **Variables:** reemplazar las API keys hardcoded por las tuyas (o usar credenciales n8n)
4. **Lovable:** crear cuenta, conectar Supabase con la URL + publishable key, pegar el prompt en `docs/lovable-prompt.md`

### Ejecución
1. Disparar `research-agent` → llena `news` con `status='pending'`
2. Disparar `intelligence-agent` → clasifica, scorea, dedupea; genera alertas si score >= 85
3. Disparar `weekly-brief` → genera y envía el brief por Gmail
4. Abrir el dashboard de Lovable para explorar los datos

---

## Estructura del repo

```
reto_alegra/
├── README.md                       ← este archivo
├── supabase/
│   └── schema.sql                  ← schema completo (4 tablas + seed)
├── n8n/
│   ├── research-agent.example.json     ← workflow A (sin API keys)
│   ├── intelligence-agent.example.json ← workflow B (sin API keys)
│   ├── weekly-brief.example.json       ← workflow C (sin API keys)
│   └── parse-brief-code.js             ← código del nodo Parse Brief comentado
├── prompts/
│   ├── intelligence.md             ← prompt de clasificación
│   └── brief.md                    ← prompt de redacción del brief
├── docs/
│   ├── architecture.md             ← arquitectura detallada
│   ├── demo-script.md              ← guion del video demo
│   ├── lovable-prompt.md           ← prompt para regenerar el dashboard
│   └── playbook.md                 ← cómo modificar el sistema (para no-técnicos)
└── .env.example                    ← variables sin secretos
```

---

## Cómo se replica este patrón a otros equipos de Alegra

El mismo esqueleto (3 workflows + Supabase + LLM + canal de entrega) sirve para casos como:

| Caso | Recolección | Clasificación LLM | Entrega |
|---|---|---|---|
| **Soporte: monitor de menciones en redes** | Twitter/Reddit API | Categoriza por urgencia y sentiment | Slack al equipo |
| **Producto: feedback de reviews** | Capterra/G2 API | Agrupa por tema y feature request | Notion sync |
| **Pricing: cambios de competencia** | Scraping + Tavily | Detecta delta vs snapshot anterior | Email + alerta |
| **People: movimientos en LinkedIn** | LinkedIn (vía proxy) | Clasifica por seniority y rol | Email RRHH |

Cada caso requiere ajustar las queries, los prompts y el destino, pero **la arquitectura es idéntica**. Eso es lo que un Ingeniero de Automatizaciones IA construye: **plantillas mantenibles**, no soluciones únicas.

---

## Links

- 🌐 **Dashboard live:** _(pendiente — botón Publish en Lovable)_
- 🎥 **Video demo (5 min):** _(pendiente)_
- 💾 **Repo:** este mismo

---

## Próximos pasos si esto fuera a producción

- Mover API keys a credenciales de n8n (no hardcoded)
- Schedule trigger semanal en research-agent (cron)
- Reemplazar Tavily por una mezcla de fuentes (RSS de blogs oficiales + scraping ligero) para ganar precisión en LATAM
- Agregar tabla `runs` con observabilidad (cuántas noticias procesadas, errores, costo de tokens por ejecución)
- Permitir que cada equipo configure su propia rúbrica de scoring desde Supabase
- Auth en el dashboard (Supabase Auth con magic link)
- Slack como canal alternativo a Gmail según preferencia del consumidor

---

## Autor

**Iván Felipe Pinzón Moreno**
LinkedIn: [linkedin.com/in/ifpm](https://www.linkedin.com/in/ifpm/)

Postulando a **Ingeniero de Automatizaciones IA** en Alegra.
