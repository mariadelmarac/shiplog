# ShipLog — Planificación del proyecto

ShipLog será una aplicación sencilla para developers donde puedan registrar los proyectos en los que trabajan y llevar un historial de las cosas que van construyendo.

**Stack:** Next.js, TypeScript y Tailwind CSS.

## Preguntas pendientes de respuesta

### Sobre el modelo de datos
1. ¿Un usuario puede tener varios proyectos, y cada proyecto varias entradas de log? ¿O algo más simple?
2. ¿Qué contiene una entrada de log? ¿Solo texto libre, o también cosas como: tipo de avance (feature/fix/deploy), links, imágenes, tags?
3. ¿Las entradas se asocian a una fecha automáticamente, o el usuario puede loguear algo "retroactivo"?

### Sobre el flujo principal
4. ¿El registro es manual (el usuario escribe qué hizo) o se integra con GitHub desde el inicio (jalar commits/PRs automáticamente)?
5. ¿La vista principal es un timeline/feed por proyecto, un dashboard global, o ambos?

### Sobre usuarios y acceso
6. ¿Es multiusuario desde el inicio (con auth y datos privados por usuario), o empieza como app personal de un solo usuario?
7. Si es multiusuario: ¿los logs son privados, públicos, o el usuario elige? (tipo "build in public")

### Sobre infraestructura
8. ¿Supabase para DB + auth, u otra opción (ej. SQLite/Prisma, Clerk)?
9. ¿Deploy en Vercel?

### Sobre alcance
10. ¿Hay algo que definitivamente queda *fuera* del MVP? (ej. métricas/streaks, compartir en redes, exportar, recordatorios semanales)

## Próximos pasos
- Responder las preguntas anteriores.
- Con las respuestas, definir un MVP pequeño y un plan de implementación dividido en tareas.
- No escribir código hasta aprobar explícitamente el plan.
