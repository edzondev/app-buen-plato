# Auditoría ¿QuéComo? — 16 de marzo de 2026

## Resumen ejecutivo

¿QuéComo? es una app de sugerencias de comida para trabajadores latinoamericanos, construida con Next.js 16 + React 19 + Supabase + OpenAI. La arquitectura es sólida y bien organizada, con buena separación de responsabilidades y naming consistente. Sin embargo, tiene **2 bugs críticos** (schema hardcodeado en API y lógica `disabled` invertida en el dashboard), **código duplicado masivo** en las 4 rutas API, y **carece de features esenciales** para ser un producto completo: no hay onboarding, no hay historial de sugerencias, no hay cache de respuestas de IA, y no hay manejo de errores en streaming. El dataset estático es muy limitado (4 recetas de cocina, 6 desayunos). La app está a medio camino entre un MVP funcional y un producto listo para usuarios reales.

---

## Hallazgos por categoría

### 1. Arquitectura general

**Estructura del proyecto**: Bien organizada siguiendo convenciones de Next.js App Router.

```
app/                    → Páginas y API routes (App Router)
components/modules/     → Componentes por dominio (auth, breakfast, menu, craving, cooking, etc.)
components/ui/          → Componentes UI reutilizables (Shadcn)
components/providers/   → Context providers (auth, subscription, credits, theme)
hooks/                  → Custom hooks por dominio
lib/                    → Utilidades, Supabase client, credits, subscription
types/                  → TypeScript types y Zod schemas
constants/              → Datos estáticos y configuración
supabase/               → Migraciones SQL
```

**Separación de responsabilidades**: Clara y coherente. UI en `components/`, lógica en `hooks/` y `lib/`, datos en `constants/` y `types/`.

**Naming conventions**: Consistentes en todo el proyecto:
- Archivos: kebab-case (`user-menu.tsx`, `use-auth-actions.ts`)
- Componentes: PascalCase (`UserMenu`, `CreditsDisplay`)
- Hooks: camelCase con prefijo `use` (`useMenuOptimizer`, `useCravingForm`)
- Constantes: UPPER_SNAKE_CASE (`SYSTEM_PROMPT`, `LOCATION_DESCRIPTIONS`)
- Tablas DB: snake_case (`user_credits`, `saved_menus`)

**Problema**: La arquitectura de rutas API no usa ningún middleware compartido, resultando en duplicación masiva (ver sección 3).

---

### 2. Flujo principal del producto

#### Sugerencia diaria
- **No existe** como tal. No hay sugerencia proactiva diaria.
- El usuario debe navegar a una sección específica y solicitar activamente una recomendación.
- Las sugerencias se generan 100% vía IA (OpenAI `gpt-5-mini`) usando el Vercel AI SDK con streaming.

#### Personalización
- **Parcialmente implementada**. El módulo de cocina (`hooks/cooking/use-cooking.ts`) permite seleccionar:
  - Experiencia culinaria (beginner/medium/advanced)
  - Nivel de presupuesto (low/medium/high)
  - Preferencias dietéticas (selección libre)
- **No implementado**: No hay perfil de usuario con preferencias persistentes. Cada sesión empieza desde cero. No hay campos para alergias, restricciones dietéticas, etc. en la tabla `profiles` (solo tiene `id`, `user_id`, `name`).

#### Historial de sugerencias
- **No implementado**. No hay tabla ni lógica para registrar sugerencias pasadas.
- La única persistencia es `saved_menus` para guardar combinaciones de menú favoritas.
- No hay mecanismo para evitar repetir sugerencias.

#### Situaciones cotidianas
- **Implementación real pero limitada**. El flujo de "antojos" (`craving`) mapea:
  - **Ubicación**: Tambo/Oxxo, Bodega, Mercado, Casa — con descripciones detalladas de productos disponibles en cada lugar (`constants/prompts.ts:19-58`).
  - **Nivel de hambre**: Bajo, Normal, Alto — con reglas en el prompt para ajustar sugerencias (`types/schemas/ai-recommendations.ts:81-95`).
  - **Hora actual**: Se envía automáticamente al prompt.
- No hay mapeo de "tengo 10 minutos" ni "sin cocinar" como opciones explícitas (excepto en breakfast que tiene `timeAvailable`).

---

### 3. Calidad del código

#### BUG CRÍTICO — Schema hardcodeado en recommendation route
**Archivo**: `app/api/recommendation/route.ts:49-56`
```typescript
const { prompt, schema } = getPromptAndSchema(type, context, data);
// ⬆️ Obtiene el schema correcto dinámicamente...

const result = streamText({
  model: openai("gpt-5-mini"),
  system: SYSTEM_PROMPT,
  prompt,
  output: Output.object({ schema: snackSchema }), // ⬆️ ...pero SIEMPRE usa snackSchema
});
```
La variable `schema` se obtiene correctamente pero nunca se usa. Todas las recomendaciones desde esta ruta se validan contra `snackSchema`, lo que puede causar datos malformados para tipos que no sean `snack`.

#### BUG — Lógica `disabled` invertida en quick-options
**Archivo**: `components/modules/shared/quick-options.tsx:51`
```typescript
disabled={feature.isEnabled}
```
Debería ser `disabled={!feature.isEnabled}`. Actualmente desactiva los features habilitados y habilita los deshabilitados. En práctica no se nota porque el `Link` tiene `pointer-events-none opacity-50` como fallback, pero la prop `disabled` está invertida.

#### Código duplicado masivo en API routes
Los 4 archivos de API routes (`recommendation`, `breakfast`, `menu`, `cooking`) contienen ~30 líneas idénticas de:
1. Creación de cliente Supabase
2. Obtención del usuario autenticado
3. Verificación de suscripción
4. Validación y consumo de créditos
5. Manejo de error `NO_CREDITS`

**Archivos afectados**:
- `app/api/recommendation/route.ts:14-45`
- `app/api/breakfast/route.ts:14-45`
- `app/api/menu/route.ts:14-45`
- `app/api/cooking/route.ts:14-45`

Debería extraerse a un middleware o función `withAuth()` compartida.

#### Duplicación de lógica de suscripción
La verificación `isPro` se hace de forma distinta en dos lugares:
- **Server (API routes)**: Query directa a Supabase + lógica manual (`app/api/recommendation/route.ts:24-35`)
- **Server (layout)**: Función cacheada `getSubscription()` (`lib/subscription/server.ts:18-52`)

La versión en `getSubscription()` es superior (usa `React.cache()`, maneja errores, está centralizada). Las API routes deberían reutilizarla.

#### Tipos `any` sin tipar
**Archivo**: `types/schemas/ai-recommendations.ts`
- Línea 15: `data?: any` en `RecommendationRequest`
- Línea 100: `data: any` en `buildMenuPrompt()`
- Línea 144: `data: any` en `buildBreakfastPrompt()`
- Línea 174: `data?: any` en `getPromptAndSchema()`

#### Casts inseguros (`as unknown as`)
**Archivo**: `components/modules/ingredients/client.tsx`
- Línea 155: `recipe as unknown as Breakfast` — fuerza un tipo de schema de IA a tipo local
- Línea 179: `(recipe?.ingredients || []) as unknown as string[]`
- Línea 181: `(recipe?.steps || []) as unknown as string[]`

Esto indica que los tipos de respuesta de IA no coinciden con los tipos de componentes UI.

#### Manejo de estado
- **Bien implementado**: Providers para subscription, credits, auth, theme.
- **Problema de sincronización**: El `CreditsProvider` (`components/providers/credits-provider.tsx:36-38`) decrementa créditos de forma optimista en el cliente antes de que el servidor confirme. Si la llamada API falla después de `decrementCredit()`, el conteo del cliente queda desincronizado.

**Archivos con desincronización potencial**:
- `components/modules/craving/client.tsx:72` — `decrementCredit()` antes del `submit()`
- `components/modules/ingredients/client.tsx:54` — `decrementCredit()` antes del `submit()`
- `hooks/cooking/use-cooking.ts:38` — `decrementCredit()` después del `submit()` pero sin esperar respuesta
- `hooks/menu/use-menu-optimizer.ts` — No llama `decrementCredit()` (inconsistente con los demás)

---

### 4. Performance y experiencia

#### Cache de respuestas de IA
- **No existe**. Cada solicitud genera una nueva llamada a OpenAI.
- No hay cache a nivel de respuesta, ni siquiera para consultas idénticas.
- La función `getSubscription()` usa `React.cache()` para deduplicar dentro del mismo request SSR, pero esto no aplica a las llamadas de IA.

#### Loading states
- **Craving** (`components/modules/craving/client.tsx:92`): Usa `LoaderAI` — componente animado con mensajes rotativos, logo y barra de progreso. Buena experiencia.
- **Cooking** (`components/modules/cooking/client.tsx:116`): Usa un simple `<div>Generando receta...</div>` — experiencia pobre e inconsistente.
- **Ingredients/Breakfast** (`components/modules/ingredients/client.tsx:127`): Usa un `Loader2` spinner en el botón, sin loading state en la zona de resultados.
- **Menu**: Usa `isLoading` del hook pero no muestra loading state visible en la UI.

#### Manejo de fallos de IA
- **Craving**: Tiene `try/catch` con toast de error y botón de reintento (`components/modules/craving/client.tsx:73-83`). Pero el `toast.dismiss()` en `finally` elimina el toast de error inmediatamente.
- **Cooking**: No tiene manejo de errores.
- **Ingredients**: No tiene manejo de errores.
- **Menu**: No tiene manejo de errores.

#### Offline
- **No hay soporte offline**. No hay service worker, no hay cache de datos, no hay fallback local. La app requiere conexión para todas las funciones principales.

#### maxDuration
- Todas las API routes tienen `maxDuration = 30` (30 segundos). Apropiado para streaming de IA.

---

### 5. UX / Flujos del usuario

#### Pasos hasta la sugerencia principal (SOS Antojos)
1. Abrir app → Login/Register (si no autenticado)
2. Dashboard → Click "¿Tienes hambre?" (CTA prominente)
3. Seleccionar ubicación (Tambo/Bodega/Mercado/Casa)
4. Seleccionar nivel de hambre (Bajo/Normal/Alto)
5. Click "Analizar"

**Total: 3 pasos desde el dashboard** (bien diseñado, CTA claro).

#### Pantallas sin loading/error/empty states

| Pantalla | Loading | Error | Empty |
|----------|---------|-------|-------|
| Dashboard (quick-options) | N/A | N/A | N/A |
| Craving (antojos) | LoaderAI | Toast parcial | N/A |
| Menu optimizer | No visible | No | No (saved menus vacíos) |
| Cooking (recetas) | Texto simple | No | N/A (tiene recetas estáticas) |
| Breakfast ingredients | Spinner botón | No | N/A |
| Breakfast recipes | N/A (estático) | N/A | N/A |
| Profile | No verificado | No verificado | N/A |

#### Fricciones innecesarias
1. **Cooking**: Requiere abrir un Dialog/Drawer para seleccionar preferencias antes de generar receta. Son 2 clics extra.
2. **Breakfast ingredients**: No hay indicación de cuántos ingredientes mínimos seleccionar.
3. **Menu optimizer**: No hay ejemplo o ayuda para entender qué escribir como "entrada" o "plato" para usuarios nuevos.
4. **`cantMake` alert** en ingredients (`components/modules/ingredients/client.tsx:185-191`): Se muestra siempre que hay resultados, incluso si `cantMake` está vacío, mostrando un alert destructivo sin contenido.

#### Onboarding
- **No existe**. No hay captura de preferencias alimentarias, alergias, presupuesto ni contexto del usuario antes de la primera sugerencia.
- La tabla `profiles` solo almacena `name` — no tiene campos para preferencias.
- Las sugerencias del día 1 son genéricas, sin personalización.

---

### 6. Datos y contenido

#### Dataset estático
| Tipo | Cantidad | Archivo | Suficiente? |
|------|----------|---------|-------------|
| Recetas de cocina | 4 | `constants/cooking.ts` | No — se repiten rápidamente |
| Desayunos | 6 | `constants/breakfasts.ts` | Mínimo — pocas opciones |
| Ingredientes default | 15 (en 5 categorías) | `constants/breakfasts.ts:110-116` | Aceptable como base |
| Entradas ejemplo | 5 | `constants/foods.ts:1-7` | Solo ejemplos UI |
| Platos ejemplo | 5 | `constants/foods.ts:9-15` | Solo ejemplos UI |
| Ubicaciones | 4 | `constants/locations.ts` | Bien para Perú |

**Afirmación falsa**: La página de recetas de desayuno (`app/(dashboard)/(routes)/dashboard/breakfast/recipes/page.tsx:15-19`) dice "Estas recetas se actualizarán cada semana para que siempre tengas nuevas opciones" — pero los datos son estáticos en código. No hay mecanismo de actualización.

#### Prompts de IA
**Bien centralizados** en dos archivos:
- `constants/prompts.ts` — System prompt y descripciones de ubicaciones
- `types/schemas/ai-recommendations.ts` — Builders de prompts por tipo (`buildSnackPrompt`, `buildMenuPrompt`, `buildRecipePrompt`, `buildBreakfastPrompt`)

Los prompts son detallados, contextualizados para Perú/Latinoamérica, y bien estructurados. Buena calidad.

#### Hardcoding de textos
- Todos los textos UI están hardcodeados en español directamente en los componentes.
- No hay sistema de internacionalización (i18n).
- No hay archivo de strings centralizado.
- Para un MVP enfocado en Latinoamérica esto es aceptable, pero escalar a otros idiomas requeriría i18n.

---

### 7. Seguridad y costos

#### API keys
- **API keys de OpenAI**: Gestionadas vía `@ai-sdk/openai` que lee `OPENAI_API_KEY` de variables de entorno del servidor. No expuestas en el cliente.
- **Supabase**: Solo `NEXT_PUBLIC_SUPABASE_URL` y `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` expuestos (es lo esperado).
- **Polar**: `POLAR_ACCESS_TOKEN` y `POLAR_SUCCESS_URL` en servidor (`app/api/checkout/route.ts`).
- **No hay `.env` comprometidos** en el repositorio. `.gitignore` los excluye correctamente.

#### Rate limiting
- **Free users**: 5 créditos cada 24 horas, controlados por tabla `user_credits` con constraints en DB (`credits_remaining` entre 0-5). Consumo atómico vía RPC `consume_credit_24h()`.
- **Pro users**: Sin límite. No hay rate limiting a nivel de API para usuarios Pro.
- **No hay rate limiting a nivel de IP** ni protección contra abuso.
- **Riesgo de costos**: Un usuario Pro podría generar cientos de llamadas a OpenAI en minutos. No hay throttling ni alertas de uso.

#### Race condition en créditos
**Archivo**: `lib/credits.ts:56-75`
La función `validateAndConsumeCredit()` hace un read-then-write no atómico para el reset de créditos:
1. Lee `credits_remaining` y `last_reset_timestamp`
2. Si necesita reset, hace un UPDATE para resetear a 5
3. Luego llama a `consume_credit_24h` RPC

Entre los pasos 2 y 3 podría haber otra request concurrente que también resetea y consume, resultando en uso doble. El RPC `consume_credit_24h` es atómico, pero el reset previo no lo es.

---

### 8. Deuda técnica

#### TODOs y FIXMEs
No se encontraron `TODO`, `FIXME`, `HACK` ni `XXX` en el código fuente (excluyendo `bun.lock`).

#### Features incompletas o parciales
1. **Hidratación** (`constants/features.ts:33-37`): `isEnabled: false`. Aparece en el dashboard como "Próximamente estará disponible".
2. **Perfil de usuario**: La página existe (`app/(dashboard)/(routes)/profile/page.tsx`) pero `profiles` solo tiene `name`. Sin preferencias dietéticas, alergias, ni configuración personal.
3. **Recetas AI generadas en Cooking**: Se generan y muestran, pero no se pueden guardar ni tienen historial.
4. **Saved menus**: Funcionalidad de guardar menús existe (`app/(dashboard)/(routes)/dashboard/menu/actions.ts`) pero no hay pantalla dedicada de "mis menús guardados" accesible desde el dashboard.
5. **Sugerencia tipo "hydration"**: Definida en `RecommendationRequest` type pero no tiene builder de prompt — lanzaría error `Unknown recommendation type` si se usara.

#### Dependencias
- **Potencialmente redundantes**: `clsx` y `tailwind-merge` ambas instaladas — `cn()` en `lib/utils.ts` las combina, pero `clsx` solo se usa a través de `cn()`.
- **`class-variance-authority`**: Instalado, usado por algunos componentes Shadcn. Legítimo.
- **`vaul`**: Instalado, usado para el componente Drawer/Vault. Legítimo.

#### Cobertura de tests
Solo 4 archivos de test:
- `__tests__/hooks/use-file-upload.test.ts`
- `__tests__/hooks/use-menu-optimizer.test.ts`
- `__tests__/schemas/ai-recommendations.test.ts`
- `__tests__/schemas/auth.test.ts`

No hay tests para:
- API routes (auth, credits, subscription check, AI streaming)
- Componentes UI
- Hooks de craving, cooking, ingredients
- Flujo end-to-end
- Lógica de créditos (`lib/credits.ts`)

---

### 9. Potencial SaaS

#### Estado actual de multi-usuario
- **Autenticación**: Implementada con Supabase Auth (email/password). Funcional.
- **Row Level Security**: Implementada en `user_credits` con policies `user_id = auth.uid()`. Las tablas `subscriptions`, `profiles`, `saved_menus` también usan `user_id`.
- **Suscripciones**: Integración con Polar para pagos. Plan free (5 créditos/día) y Pro (ilimitado).
- **Multi-usuario**: Funcional a nivel de datos. Cada usuario tiene sus propios créditos, suscripción y menús guardados.

#### Qué falta para SaaS monetizable
1. **No hay landing page pública** — la app va directo a login.
2. **No hay onboarding** que capture datos para mejorar sugerencias.
3. **No hay historial** para mostrar valor acumulado al usuario.
4. **No hay métricas de uso** ni analytics.
5. **No hay email de bienvenida** ni notificaciones.
6. **No hay plan pricing page** visible antes del registro.
7. **Dataset estático muy limitado** — las recetas se repiten rápido, reduciendo el valor percibido.
8. **No hay social proof** ni testimonios.
9. **Solo autenticación email/password** — falta OAuth (Google, Apple).

#### Lógica de negocio acoplada
- La lógica de negocio NO está acoplada a un usuario hardcodeado. El sistema multi-usuario funciona correctamente.
- Los datos estáticos (recetas, desayunos) son globales, no por usuario — esto es correcto.
- Los prompts de IA son genéricos para el contexto peruano — podrían parametrizarse por país para escalar regionalmente.

---

## Matriz de prioridad

| # | Hallazgo | Categoría | Impacto | Esfuerzo | Prioridad |
|---|----------|-----------|---------|----------|-----------|
| 1 | Schema hardcodeado `snackSchema` en recommendation route | Bug Crítico | Alto | Bajo | P1 |
| 2 | Lógica `disabled` invertida en quick-options | Bug | Medio | Bajo | P1 |
| 3 | Sin manejo de errores en streaming de IA (cooking, ingredients, menu) | UX | Alto | Medio | P1 |
| 4 | Race condition en reset de créditos | Seguridad | Alto | Medio | P1 |
| 5 | Sin rate limiting para usuarios Pro | Costos | Alto | Medio | P1 |
| 6 | Desincronización optimista de créditos cliente/servidor | Calidad | Medio | Medio | P2 |
| 7 | Código duplicado en 4 API routes (~120 líneas) | Deuda técnica | Medio | Bajo | P2 |
| 8 | Tipos `any` en ai-recommendations.ts (4 instancias) | Calidad | Bajo | Bajo | P2 |
| 9 | Loading state inconsistente (LoaderAI vs texto plano) | UX | Medio | Bajo | P2 |
| 10 | Alert `cantMake` se muestra vacío | UX | Bajo | Bajo | P2 |
| 11 | Casts inseguros `as unknown as` en ingredients client | Calidad | Bajo | Medio | P2 |
| 12 | Sin onboarding ni captura de preferencias | Producto | Alto | Alto | P2 |
| 13 | Sin historial de sugerencias | Producto | Alto | Alto | P2 |
| 14 | Dataset estático muy limitado (4+6 recetas) | Contenido | Alto | Medio | P2 |
| 15 | Afirmación falsa "recetas actualizadas cada semana" | UX/Confianza | Medio | Bajo | P2 |
| 16 | Sin cache de respuestas de IA | Performance/Costos | Medio | Alto | P3 |
| 17 | Sin soporte offline | Performance | Bajo | Alto | P3 |
| 18 | `menu` hook no llama `decrementCredit()` | Bug | Medio | Bajo | P1 |
| 19 | Tipo `hydration` en RecommendationRequest sin builder | Deuda técnica | Bajo | Bajo | P3 |
| 20 | Cobertura de tests mínima (4 archivos) | Calidad | Medio | Alto | P3 |
| 21 | Sin i18n — textos hardcodeados en español | Escalabilidad | Bajo | Alto | P3 |
| 22 | `toast.dismiss()` en finally borra toast de error inmediatamente | Bug | Medio | Bajo | P1 |
| 23 | Duplicación de lógica de suscripción (API routes vs getSubscription) | Calidad | Bajo | Bajo | P2 |

---

## Quick wins

Mejoras de alto impacto y bajo esfuerzo (< 1 hora cada una):

1. **Corregir schema hardcodeado** — En `app/api/recommendation/route.ts:55`, cambiar `snackSchema` por `schema` (la variable ya existe en línea 49). ~2 minutos.

2. **Corregir `disabled` invertido** — En `components/modules/shared/quick-options.tsx:51`, cambiar `disabled={feature.isEnabled}` a `disabled={!feature.isEnabled}`. ~1 minuto.

3. **Corregir `toast.dismiss()` prematuro** — En `components/modules/craving/client.tsx:82`, eliminar el `finally { toast.dismiss(); }` que borra el toast de error inmediatamente. ~2 minutos.

4. **Agregar `decrementCredit()` al menu hook** — En `hooks/menu/use-menu-optimizer.ts`, agregar `decrementCredit()` en `handleAnalyzeMenu` como los demás hooks. ~5 minutos.

5. **Extraer middleware de API routes** — Crear un `lib/api/with-auth.ts` que encapsule auth + subscription + credits. Reducir ~120 líneas duplicadas a ~20 líneas. ~30 minutos.

6. **Unificar loading states** — Reemplazar `<div>Generando receta...</div>` en cooking por `<LoaderAI />`. ~5 minutos.

7. **Condicionar alert `cantMake`** — En `components/modules/ingredients/client.tsx:185`, envolver en `{object.cantMake && (...)}`. ~2 minutos.

8. **Tipar `data` en RecommendationRequest** — Reemplazar `any` por tipos discriminados por `type`. ~20 minutos.

9. **Eliminar afirmación falsa** — Quitar o reformular "Estas recetas se actualizarán cada semana" en `breakfast/recipes/page.tsx:16-18`. ~2 minutos.

10. **Agregar error handling básico** — Añadir `try/catch` con toast de error en cooking y ingredients hooks. ~15 minutos.

---

## Roadmap sugerido hacia SaaS

### Fase 1: Estabilización (1-2 semanas)
1. Corregir los 5 bugs identificados (schema, disabled, toast, decrementCredit, race condition créditos)
2. Extraer middleware compartido para API routes
3. Agregar error handling en todos los flujos de IA
4. Implementar rate limiting para usuarios Pro (ej. 100 requests/hora)
5. Unificar loading states

### Fase 2: Producto mínimo viable (2-4 semanas)
6. Crear onboarding de 3 pasos: preferencias dietéticas, restricciones, presupuesto típico
7. Agregar tabla `suggestion_history` y registrar cada sugerencia generada
8. Usar historial para evitar repetir sugerencias en las últimas 48h
9. Ampliar dataset estático a 15+ recetas de cocina y 12+ desayunos
10. Crear landing page pública con propuesta de valor clara

### Fase 3: Retención y valor (2-4 semanas)
11. Implementar cache de respuestas de IA (Redis/Supabase) para consultas similares
12. Agregar "favoritos" — que el usuario marque sugerencias que le gustaron
13. Dashboard de estadísticas: "esta semana comiste variado", patrones, etc.
14. Notificaciones push o email con sugerencia diaria automatizada
15. Agregar OAuth (Google) para reducir fricción de registro

### Fase 4: Monetización y crecimiento (4-8 semanas)
16. Crear pricing page pública con comparación Free vs Pro
17. Agregar plan intermedio (ej. 20 créditos/día) con Polar
18. Implementar referral system (invita amigos, gana créditos)
19. Expandir a otros países (Colombia, México) parametrizando prompts y ubicaciones
20. Agregar analytics (Posthog/Mixpanel) para medir conversión y retención
21. A/B testing en prompts de IA para mejorar calidad de sugerencias
22. API pública para integraciones (WhatsApp bot, Telegram)
