# Auditoría ¿QuéComo? — 16 de marzo de 2026

## Resumen ejecutivo

¿QuéComo? es una aplicación Next.js 16 / React 19 funcional y desplegada en producción, con autenticación real, un modelo freemium implementado vía Polar.sh y cuatro features de sugerencia alimentaria con IA (OpenAI). La codebase está ordenada y tiene buenas prácticas generales (TypeScript estricto, RLS en Supabase, streaming de IA). Sin embargo, el producto está lejos de ser completo: **la personalización del usuario es casi inexistente** (no se guardan restricciones dietarias, experiencia ni presupuesto entre sesiones), **no hay historial de lo que el usuario ya comió**, y hay un bug de lógica invertida en el dashboard principal que afecta la navegación entre features. Para convertirse en un producto SaaS real, necesita principalmente un onboarding que capture contexto útil y persistencia de preferencias del usuario.

---

## Hallazgos por categoría

### 1. Arquitectura general

**Estructura del proyecto**
La estructura sigue las convenciones del App Router de Next.js con route groups `(auth)` y `(dashboard)`. La separación entre UI, lógica y API es coherente: los componentes UI en `/components/modules/`, los hooks de negocio en `/hooks/`, las rutas API en `/app/api/`. La nomenclatura es consistente (kebab-case para archivos, PascalCase para componentes).

**Hallazgos:**
- La feature "SOS Antojos / ¿Tienes hambre?" está tratada como un botón hero especial en `quick-options.tsx` y tiene su propia ruta `/dashboard/craving`, pero **no aparece en el array `features` de `constants/features.ts`**. Esto rompe la coherencia: tres features están en el array y una está hardcodeada aparte sin ninguna fuente de verdad centralizada.
- El archivo `constants/cooking.ts` exporta un array `recipes` de 4 recetas estáticas que siempre se muestran en la pantalla de cooking, pero estas recetas **no se alimentan del contexto del usuario** (nivel, presupuesto, preferencias). Son decorativas y no personalizables.

---

### 2. Flujo principal del producto

**¿Cómo se genera la sugerencia?**
Las cuatro features usan OpenAI GPT (modelo `gpt-5-mini` según el código) vía streaming con la librería AI SDK. Los prompts están centralizados en `types/schemas/ai-recommendations.ts` y `constants/prompts.ts`. La arquitectura de prompts es correcta.

**Personalización** — ❌ No implementada de forma persistente
El formulario de cooking pregunta nivel de experiencia, presupuesto y preferencias dietarias en cada sesión. Pero **estos datos nunca se persisten en base de datos**. La tabla `user_preferences` en Supabase solo tiene campos para hidratación (`hydration_enabled`, `hydration_frequency`). Cada vez que el usuario abre la app, tiene que reingresar sus preferencias.

**Guardado de historial** — ❌ No existe
La tabla `saved_menus` guarda plantillas de menú (para reusar el menú del comedor), no un historial de lo que el usuario ya comió. No hay mecanismo para evitar repetir sugerencias.

**Situaciones cotidianas** — ✅ Parcialmente implementado
El feature SOS Antojos permite seleccionar ubicación (tambo, bodega, mercado, casa) y nivel de hambre. Los prompts de ubicación en `constants/prompts.ts` tienen descripciones detalladas y específicas del contexto peruano. Es el feature más contextual de los cuatro.

---

### 3. Calidad del código

**Bug crítico — Lógica invertida en el dashboard** (`components/modules/shared/quick-options.tsx:51`)
```tsx
// Bug: debería ser disabled={!feature.isEnabled}
disabled={feature.isEnabled}
```
La prop `disabled` está invertida: las features habilitadas reciben `disabled={true}`. En la práctica no rompe la navegación (porque `<a>` ignora el atributo HTML `disabled`) pero el código expresa la intención contraria, y si la implementación del Button cambia podría bloquear las features activas.

**Tipos `any` sin tipar** (`types/schemas/ai-recommendations.ts`)
- Línea 15: `data?: any` en la interfaz `RecommendationRequest`
- Línea 100: `data: any` en el parámetro de `buildMenuPrompt()`
- Línea 143: `data: any` en el parámetro de `buildBreakfastPrompt()`
- Línea 174: `data?: any` en el parámetro de `getPromptAndSchema()`

**Variable declarada y no usada** (`app/api/recommendation/route.ts:49`)
```ts
const { prompt, schema } = getPromptAndSchema(type, context, data);
// 'schema' se desestructura pero nunca se usa; se usa snackSchema directamente
```

**Duplicación masiva de lógica de suscripción**
El bloque de verificación `isPro` (consulta a `subscriptions` + evaluación de período) está **copiado textualmente en los 4 routes de IA** (`/api/menu`, `/api/breakfast`, `/api/cooking`, `/api/recommendation`). Si cambia la lógica de Pro, hay que actualizar 4 archivos.

**Duplicación en hooks**
Los métodos `addEntrada` y `addPlato` en `hooks/menu/use-menu-optimizer.ts` (líneas 37-67) tienen lógica idéntica: split por comas, trim, filter, deduplicar, actualizar estado. El único cambio es el nombre de la variable.

**Inconsistencia en actualización de créditos del cliente**
- `use-cooking.ts:38` llama `decrementCredit()` tras el `submit()` para actualizar la UI inmediatamente.
- `use-menu-optimizer.ts` NO llama `decrementCredit()` — el contador de créditos visible no se actualiza hasta la próxima carga de página.

**Texto duplicado en recetas estáticas** (`constants/cooking.ts`)
Las 4 recetas estáticas (lentejas, arroz con pollo, chaufa de quinua, estofado) tienen exactamente el mismo string en el campo `tip`:
> "Guarda las porciones extra en recipientes separados para calentar fácil los próximos días."

**Cobertura de tests**
Hay 4 archivos de test para ~120 archivos fuente. No hay tests para los API routes, los hooks de cooking o craving, ni para la lógica de créditos.

---

### 4. Performance y experiencia

**¿La sugerencia carga rápido?**
Se usa streaming (`streamText` + `useObject`) lo que da buena experiencia percibida. No hay caché de respuestas IA — cada submit hace una llamada nueva a OpenAI, lo que es correcto para el caso de uso (las sugerencias deben ser frescas).

**¿Hay loading state mientras se genera?**
- Menu optimizer: ✅ Tiene `LoaderAI` component
- Breakfast: ✅ Tiene estados de carga
- Cooking: ⚠️ Solo muestra `<div>Generando receta...</div>` — un div sin estilos en `components/modules/cooking/client.tsx:116`. Sin skeleton, sin animación, sin el componente `LoaderAI` que sí se usa en otras pantallas.

**¿Qué pasa si la llamada IA falla?**
No hay fallback explícito para errores de IA. Si OpenAI falla, el `useObject` de AI SDK retorna un error pero no hay manejo de error visible al usuario más allá de un posible toast genérico.

**¿Funciona offline?**
No. No hay Service Worker ni estrategia de caché offline. El manifest.webmanifest existe (hay soporte básico de PWA) pero sin offline capabilities.

---

### 5. UX / Flujos del usuario

**Pasos para llegar a una sugerencia desde que abre la app:**
1. Login (si no hay sesión)
2. Dashboard → clic en "¿Tienes hambre?" (SOS Antojos) → selector de ubicación + hambre → Recomendar (3 pasos desde dashboard)
3. Dashboard → Optimizador de Menú → ingresar entradas + platos → Analizar (4+ pasos, más input)
4. Dashboard → Desayuno en 5 Min → `/breakfast/ingredients` → seleccionar ingredientes → `/breakfast/recipes` → resultado (5 pasos, flujo más largo)

**Fricciones identificadas:**
- El flujo de desayuno tiene **tres pantallas separadas** (dashboard → ingredients → recipes). Para algo tan simple como "qué desayuno puedo hacer con lo que tengo", es excesivo.
- El Optimizador de Menú requiere que el usuario ingrese las opciones del menú manualmente. El nombre en el dashboard dice "Decide mejor el menú del día" pero no es obvio que el usuario deba tipear las opciones él mismo.
- El dashboard no personaliza el saludo — dice "¡Hola! 👋" a todos sin usar el nombre del usuario.

**Empty state**
- La página de cooking siempre muestra las 4 recetas estáticas. No hay empty state diferenciado para cuando el usuario aún no generó una receta con IA vs cuando ya generó una.
- El feature SOS Antojos no tiene empty state si el usuario hace submit sin seleccionar ubicación (depende del valor por defecto).

**Onboarding**
El registro solo captura nombre, email y contraseña. No hay preguntas sobre:
- Restricciones dietarias (vegetariano, sin gluten, alergias)
- Nivel de cocina
- Presupuesto habitual
- Número de personas para las que cocina

Esto significa que el primer día el usuario ya puede usar la IA, pero las sugerencias serán tan genéricas como sin preferencias.

---

### 6. Datos y contenido

**Recetas estáticas**
`constants/cooking.ts` tiene 4 recetas hardcodeadas que siempre se muestran. El dataset es insuficiente para dar variedad real, y no respeta las preferencias del usuario.

**Prompts de IA — ¿centralizados?**
✅ Parcialmente bien. Los prompt builders están en `types/schemas/ai-recommendations.ts` y el system prompt y descripciones de ubicación en `constants/prompts.ts`. Sin embargo, los builders están mezclados con las definiciones de schemas Zod en el mismo archivo — mezcla de responsabilidades.

**Hardcoding de textos**
- El system prompt menciona explícitamente "contexto peruano/latinoamericano" (`constants/prompts.ts:17`). Si se quiere expandir el mercado (e.g., México, Colombia), hay que editar el prompt.
- Las descripciones de ubicación (`tambo`, `bodega`, etc.) son específicas de Perú.
- Los ejemplos de alimentos en `constants/foods.ts` y `constants/breakfasts.ts` son específicos del contexto peruano.

**Dataset de alimentos**
`constants/breakfasts.ts` tiene una lista de ingredientes comunes para sugerir. `constants/foods.ts` tiene ejemplos de entradas y platos. No es un dataset de recetas completo — sirve como autocompletado/sugerencia en la UI.

---

### 7. Seguridad y costos

**API keys**
✅ `OPENAI_API_KEY` y `POLAR_ACCESS_TOKEN` están en variables de entorno del servidor, nunca expuestas al cliente.

**Rate limiting**
⚠️ El único control de llamadas a IA es el sistema de créditos (5/día para usuarios free). No hay rate limiting a nivel de IP ni a nivel de red (e.g., Vercel Edge, middleware de Next.js). Un usuario pro podría hacer cientos de llamadas en segundos.

**Race condition en créditos** (`lib/credits.ts`)
El flujo de reset no es completamente atómico:
1. SELECT para leer créditos actuales
2. UPDATE para resetear a 5
3. RPC `consume_credit_24h` para decrementar

Entre los pasos 1 y 3, dos requests concurrentes al borde de la ventana de 24h podrían resetear dos veces o consumir antes del reset. Para usuarios free con 5 créditos la exposición es baja, pero es técnicamente incorrecto.

**Posible discrepancia de schema**
El archivo de migración `supabase/migrations/create_user_credits.sql` define el campo como `last_reset_date DATE`, pero el código en `lib/credits.ts` accede a `last_reset_timestamp` (TIMESTAMPTZ). Si la migración es la que está en producción, el campo tiene distinto nombre y tipo al que espera el código. Esto podría causar errores silenciosos en el reset de créditos.

**Variables de entorno**
No existe un archivo `.env.example` documentando las variables requeridas. Las variables necesarias deben inferirse del código:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `OPENAI_API_KEY`
- `POLAR_ACCESS_TOKEN`
- `POLAR_SUCCESS_URL`

---

### 8. Deuda técnica

**TODOs y FIXMEs**
No se encontraron comentarios `TODO`, `FIXME`, `HACK` ni `XXX` en el código fuente.

**Features incompletas o parciales**
- **Hidratación**: El feature está en `constants/features.ts` con `isEnabled: false`. La tabla `user_preferences` tiene columnas para hidratación pero el feature no está construido.
- **Cambio de email**: Documentado en `PROFILE_FEATURE.md` como pendiente, sin implementar.
- **Cambio de contraseña**: Documentado como pendiente, sin implementar.
- **Foto de perfil**: `ImageUploader` component existe en `components/modules/shared/image-uploader.tsx` y el hook `useFileUpload` está implementado con drag-drop, validaciones y previews. Sin embargo, no hay integración con el perfil del usuario — el uploader existe pero no guarda nada.
- **Reactivar suscripción cancelada**: Documentado en `SUBSCRIPTION_FLOW.md` como pendiente.

**Dependencias duplicadas/innecesarias**
- `prettier` y `prettier-plugin-tailwindcss` están instalados como devDependencies, pero Biome es el formateador real del proyecto. Son dependencias muertas.

**Cobertura de tests insuficiente**
Solo 4 archivos de test existentes para toda la aplicación. No hay tests de integración para los API routes.

---

### 9. Potencial SaaS

**¿Qué tan lejos está de multi-usuario real?**
Cerca en teoría. Toda la data está correctamente aislada por `user_id` con RLS en Supabase. El modelo freemium con Polar.sh ya está operativo. Sin embargo, hay limitaciones:
- No hay admin panel para gestionar usuarios, ver métricas de uso o moderar contenido.
- No hay analytics de uso (¿qué features se usan más? ¿cuánto gastan en IA?).
- No hay lógica de negocio atada a un usuario hardcodeado específico.

**Lógica acoplada a datos locales**
Las 4 recetas estáticas de `constants/cooking.ts` son contenido hardcodeado en el código, no en base de datos. Para personalizar el catálogo por usuario o por región habría que mover estas recetas a la DB.

**¿Qué habría que cambiar primero para monetizarlo mejor?**
1. El onboarding debe capturar preferencias persistentes para dar valor desde el día 1.
2. El límite de 5 créditos/día es muy bajo — con 4 features, el usuario free se queda sin créditos después de 5 interacciones. Sería más apropiado segmentar el límite por feature o subirlo a 10.
3. Sin historial de lo que el usuario comió, la app no puede demostrar su valor diferencial a largo plazo.
4. No hay email onboarding, retention loops ni notificaciones.

---

## Matriz de prioridad

| # | Hallazgo | Categoría | Impacto | Esfuerzo | Prioridad |
|---|----------|-----------|---------|----------|-----------|
| 1 | Discrepancia `last_reset_date` vs `last_reset_timestamp` entre migración SQL y código | Seguridad / Datos | Alto | Bajo | P1 |
| 2 | Lógica invertida `disabled={feature.isEnabled}` en quick-options.tsx:51 | Calidad | Alto | Bajo | P1 |
| 3 | Variable `schema` desestructurada pero no usada en /api/recommendation/route.ts:49 | Calidad | Medio | Bajo | P1 |
| 4 | `data?: any` en RecommendationRequest y funciones relacionadas | Calidad | Medio | Bajo | P2 |
| 5 | Bloque `isPro` duplicado en 4 API routes | Calidad | Medio | Bajo | P2 |
| 6 | Loading state sin estilos en cooking/client.tsx:116 | UX | Medio | Bajo | P2 |
| 7 | Inconsistencia: `decrementCredit()` se llama en cooking pero no en menu optimizer | UX | Medio | Bajo | P2 |
| 8 | No se persisten preferencias del usuario (dietarias, experiencia, presupuesto) | Producto | Alto | Medio | P1 |
| 9 | Sin historial de comidas consumidas para evitar repeticiones | Producto | Alto | Medio | P2 |
| 10 | Onboarding no captura datos útiles para personalización | Producto | Alto | Medio | P1 |
| 11 | Flujo de desayuno en 3 pantallas (fricción excesiva) | UX | Medio | Medio | P2 |
| 12 | Race condition en reset de créditos (SELECT + UPDATE + RPC no atómico) | Seguridad | Medio | Medio | P2 |
| 13 | Sin rate limiting a nivel de red para usuarios Pro | Seguridad / Costos | Alto | Medio | P2 |
| 14 | 4 recetas estáticas no respetan preferencias del usuario | UX | Medio | Medio | P3 |
| 15 | Tip idéntico en las 4 recetas estáticas de cooking.ts | Calidad | Bajo | Bajo | P3 |
| 16 | `prettier` + `prettier-plugin-tailwindcss` instalados pero no usados | Deuda técnica | Bajo | Bajo | P3 |
| 17 | Prompts mezclados con schemas Zod en el mismo archivo | Arquitectura | Bajo | Bajo | P3 |
| 18 | Dashboard no usa el nombre del usuario en el saludo | UX | Bajo | Bajo | P3 |
| 19 | Contexto geográfico hardcodeado a Perú — no escalable | Producto | Medio | Alto | P3 |
| 20 | Sin admin panel ni analytics de uso | SaaS | Alto | Alto | P3 |
| 21 | ImageUploader implementado pero no conectado al perfil del usuario | Deuda técnica | Bajo | Medio | P3 |
| 22 | Cobertura de tests <5% — sin tests de API routes ni hooks principales | Calidad | Medio | Alto | P3 |
| 23 | Sin fallback explícito cuando la llamada a IA falla | UX | Alto | Bajo | P2 |
| 24 | Sin `.env.example` documentando variables requeridas | DevEx | Bajo | Bajo | P3 |
| 25 | Feature SOS Antojos fuera del array `features` (fuente de verdad fragmentada) | Arquitectura | Bajo | Bajo | P3 |

---

## Quick wins
*(Mejoras de alto impacto y bajo esfuerzo, menos de 1 hora cada una)*

1. **Corregir lógica invertida en quick-options.tsx** — cambiar `disabled={feature.isEnabled}` a `disabled={!feature.isEnabled}` (1 línea).

2. **Eliminar variable `schema` sin usar** en `/api/recommendation/route.ts:49` — quitar del desestructurado.

3. **Extraer lógica `isPro` a función compartida** — crear `lib/subscription/get-is-pro.ts` y reemplazar el bloque duplicado en los 4 API routes.

4. **Reemplazar `<div>Generando receta...</div>` por `<LoaderAI />`** en `cooking/client.tsx:116` — ya existe el componente, solo usarlo.

5. **Agregar `decrementCredit()` en use-menu-optimizer** tras el `submit()` — una línea, igual que en use-cooking.

6. **Personalizar el saludo del dashboard** con el nombre del usuario desde el AuthContext (ya disponible).

7. **Crear `.env.example`** con las variables de entorno requeridas comentadas.

8. **Eliminar `prettier` y `prettier-plugin-tailwindcss`** de devDependencies — son dependencias muertas con Biome instalado.

9. **Centralizar SOS Antojos en el array `features`** de `constants/features.ts` con un flag `isHero: true` para que el quick-options lo trate especialmente, pero manteniendo una sola fuente de verdad.

10. **Agregar manejo de error visible al usuario** cuando `useObject` falla — mostrar un toast o mensaje de error en pantalla en lugar de falla silenciosa.

---

## Roadmap sugerido hacia SaaS

### Fase 1 — Estabilidad (1-2 semanas)
1. Corregir todos los quick wins listados arriba.
2. Verificar y corregir la discrepancia `last_reset_date` vs `last_reset_timestamp` entre la migración SQL y el código TS.
3. Tipar los `any` en `RecommendationRequest` con interfaces propias.
4. Hacer el reset de créditos atómico vía una sola función RPC en Supabase.

### Fase 2 — Personalización real (2-4 semanas)
5. Extender la tabla `user_preferences` con columnas: `dietary_restrictions text[]`, `cooking_experience text`, `budget_level text`, `household_size int`.
6. Agregar un paso de onboarding post-registro (wizard de 2-3 preguntas: restricciones dietarias, nivel de cocina, presupuesto).
7. Leer las preferencias del usuario al inicio de cada sesión y pre-poblar los formularios de cooking y craving.
8. Incluir las preferencias en el contexto de los prompts de IA automáticamente.

### Fase 3 — Historial y retención (3-4 semanas)
9. Crear tabla `meal_history` con `user_id`, `feature`, `suggestion_summary`, `consumed_at`, `rating nullable`.
10. Mostrar historial de sugerencias en el perfil del usuario.
11. Pasar el historial reciente al contexto de los prompts para evitar repeticiones.
12. Añadir un botón "Ya lo comí" / "No me convenció" en las sugerencias.

### Fase 4 — Engagement y retención (4-6 semanas)
13. Implementar el feature de hidratación (la infra ya existe).
14. Conectar el ImageUploader con el perfil del usuario (Supabase Storage).
15. Añadir emails transaccionales: bienvenida, recordatorio de créditos, resumen semanal.
16. Implementar analytics de uso (Posthog, Vercel Analytics) para entender qué features usan más y con qué frecuencia.

### Fase 5 — Escalado y monetización (6-12 semanas)
17. Crear admin panel con métricas: DAU, conversión free→pro, features más usadas, costo promedio de IA por usuario.
18. Ajustar el límite de créditos free según el costo real de IA por usuario (actualmente 5/día puede ser demasiado bajo para retención o demasiado costoso).
19. Añadir tier intermedio (e.g., "Starter" con 20 créditos/día) para reducir fricción de conversión.
20. Internacionalizar los prompts y contenido para poder expandir a otros mercados latinoamericanos (México, Colombia, Argentina) sin cambiar el código.
21. Explorar una API pública o widget embebible para integraciones B2B (comedores de empresa, apps de bienestar corporativo).
