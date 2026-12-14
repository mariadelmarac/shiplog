# ShipLog — Planificación del proyecto

ShipLog será una aplicación sencilla para developers donde puedan registrar los proyectos en los que trabajan y llevar un historial de las cosas que van construyendo.

**Stack:** Next.js, TypeScript y Tailwind CSS.

## Objetivo
- **Para quién:** _(por definir)_ — ej. developers que quieren un registro personal de su progreso, con opción futura de compartirlo.
- **Problema:** _(por definir)_ — ¿qué aporta frente a un Notion, una nota suelta o un `CHANGELOG.md`?
- **Criterio de éxito del MVP:** _(por definir)_ — ej. "puedo registrar 5 entradas en una semana sin fricción y revisarlas en un timeline".

## Preguntas pendientes de respuesta

Cada pregunta trae una **propuesta por defecto** para acelerar la decisión. Ninguna está aprobada todavía.

### 1. Usuarios y acceso (responder primero: condiciona el modelo de datos y la infra)
1. ¿Es multiusuario desde el inicio (con auth y datos privados por usuario), o empieza como app personal de un solo usuario?
   - **Propuesta:** multiusuario con auth desde el inicio.
2. Si es multiusuario: ¿los logs son privados, públicos, o el usuario elige? (tipo "build in public")
   - **Propuesta:** privados en el MVP; visibilidad pública después.

### 2. Modelo de datos
3. ¿Un usuario puede tener varios proyectos, y cada proyecto varias entradas de log? ¿O algo más simple?
   - **Propuesta:** User → Projects → Entries.
4. ¿Qué contiene una entrada de log? ¿Solo texto libre, o también cosas como: tipo de avance (feature/fix/deploy), links, imágenes, tags?
   - **Propuesta:** texto (markdown), tipo (feature / fix / deploy / otro) y un link opcional. Sin imágenes ni tags en el MVP.
5. ¿Las entradas se asocian a una fecha automáticamente, o el usuario puede loguear algo "retroactivo"?
   - **Propuesta:** fecha de hoy por defecto, editable.
6. ¿Se pueden editar y borrar entradas (y proyectos)?
   - **Propuesta:** sí, ambas.

### 3. Flujo principal
7. ¿El registro es manual (el usuario escribe qué hizo) o se integra con GitHub desde el inicio (jalar commits/PRs automáticamente)?
   - **Propuesta:** manual; GitHub fuera del MVP.
8. ¿La vista principal es un timeline/feed por proyecto, un dashboard global, o ambos?
   - **Propuesta:** timeline por proyecto + feed global simple.
9. ¿Hace falta búsqueda o filtros (por tipo, fecha, proyecto)?
   - **Propuesta:** solo filtro por tipo en el MVP.

### 4. Infraestructura y técnica
10. ¿Supabase para DB + auth, u otra opción (ej. SQLite/Prisma, Clerk)?
    - **Propuesta:** Supabase (DB + auth).
11. ¿Deploy en Vercel?
    - **Propuesta:** sí.
12. ¿App Router o Pages Router de Next.js?
    - **Propuesta:** App Router.
13. ¿Qué nivel de tests queremos?
    - **Propuesta:** tests unitarios para la lógica de datos + un test e2e del flujo principal (crear proyecto → crear entrada → verla en el timeline).

### 5. Producto y UI
14. ¿La interfaz va en español, inglés o ambos?
    - **Propuesta:** _(por definir)_.
15. ¿Tiene que funcionar bien en móvil?
    - **Propuesta:** responsive básico desde el inicio.

### 6. Alcance
16. ¿Hay algo que definitivamente queda *fuera* del MVP? (ej. métricas/streaks, compartir en redes, exportar, recordatorios semanales)
    - **Propuesta:** fuera del MVP: streaks/métricas, compartir en redes, exportar, recordatorios, logs públicos, integración con GitHub, imágenes y tags.

## Decisiones
Registro de cada respuesta aprobada y su porqué.

| # | Decisión | Motivo | Fecha |
|---|----------|--------|-------|
| — | _(ninguna todavía)_ | | |

## Próximos pasos
- Completar la sección **Objetivo**.
- Responder las preguntas (confirmar o cambiar cada propuesta) y registrarlas en **Decisiones**.
- Con las respuestas, definir un MVP pequeño y un plan de implementación dividido en tareas.
- No escribir código hasta aprobar explícitamente el plan.
