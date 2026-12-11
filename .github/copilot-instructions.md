# Instrucciones para GitHub Copilot - Buckshot Tracker Pro

Las reglas de este repo viven en `AGENTS.md`: leelo entero antes de empezar.

Lo que más se rompe:

- Las tareas viven en GuarNote, con el `project_id` que declara `AGENTS.md`, pasado en cada llamada. Esta herramienta no tiene el MCP `guarnote`: no carga tareas, devuelve los pendientes en su respuesta.
- Los commits van en `dev`; `main` solo entra por PR que autoriza el owner. El PR se abre solo cuando el owner pide el merge y lo siguiente es mergearlo.
- No se crean `TODO.md` de pendientes ni `.agents/tasks/`.

## Contexto del proyecto

Buckshot Tracker Pro es una aplicación web para llevar la cuenta de las balas en el juego Buckshot Roulette: registrar partidas, seguir las balas disparadas y obtener estadísticas de rendimiento.

**Stack:** React + Vite + TypeScript.
**Filosofía de diseño:** «Minimalista, Lujoso y Oscuro». **Mobile-First**: experiencia impecable en móvil que escala a escritorio.

## Reglas de código

- **Reutilización sobre creación:** antes de crear un componente, buscar uno parecido y adaptarlo por props. Componentes en PascalCase sin sufijo especial.
- **Mobile-First:** clases base para móvil; los breakpoints de Tailwind (`sm`, `md`, `lg`) son para pantallas grandes.
- **Feedback al usuario:** loading, mensajes de éxito y de error claros; errores manejados con `try/catch`, sin fallar en silencio. Páginas de error coherentes con la marca.
- **Comunicación:** informar en el chat, no con comandos de terminal (`Write-Host`, `echo`), salvo la marca de finalización.

## Marca de finalización

Al terminar CADA respuesta, ejecutá:

```powershell
echo "✅ Fin de la respuesta"
```
