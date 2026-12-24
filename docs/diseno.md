# Diseño de la app

Cada app tiene su propio diseño y se define acá. No se impone uno común, y el agente no toca la
estética sin que el owner lo pida. Lo escrito abajo son hechos verificados en el código al 2026-12-13;
lo que no se pudo verificar está en «A confirmar por el owner».

## Material You

**Material You: a decidir**

- **sí**: la skill `material-you` aplica sus recomendaciones de Material 3 (tema desde una semilla, componentes, patrones). Es el único caso en que se usa.
- **no**: manda el diseño propio de este repo, descrito abajo. La skill no se instala.
- **a decidir**: se trata como «no» hasta que el owner decida; el valor se actualiza acá.

## Línea de diseño

Estética «industrial oscura» de terminal de juego: fondo casi negro, tipografía monoespaciada en mayúsculas,
rojo como color de acento, rejilla animada, manchas de fondo difusas y una superposición tipo CRT
(`.crt-overlay`).

## Tema y plataforma

| Aspecto | Decisión |
|---|---|
| Modo claro / oscuro | Solo oscuro. No hay selector: el `body` se fija en `#0a0a0a`/`#e5e5e5` en `index.css` y `App.tsx` usa `bg-neutral-950`. La excepción es `BrandFooter`: sus clases `dark:` siguen la preferencia del sistema (`darkMode: 'media'` en `tailwind.config.js`), así que con el sistema en modo claro el pie muestra sus colores claros, aunque se usa con `forceDark` |
| Mobile o desktop primero | A confirmar (ver abajo). Los textos y paddings llevan variantes `md:` (ej. `text-[9px] md:text-xs`), lo que indica que se pensó para pantallas chicas y se agranda en desktop |
| Paleta y tokens | No hay variables de tema. Los colores son clases de Tailwind directas (`red-600`, `zinc-*`, `neutral-950`, `yellow-600`) en los componentes. `index.css` define utilidades propias en CSS puro: `.glass`, `.crt-overlay`, `.bg-grid-pattern`, `.mono`, animaciones (`blob`, `grid-pan`, `pulse-red`, línea de escaneo) |
| Tipografía | `Inter` (sans) y `JetBrains Mono` (mono, clase `.mono`/`font-mono`), cargadas desde Google Fonts en `index.html`. Las familias `sans` y `mono` se declaran en `tailwind.config.js` |
| Librería de componentes | Ninguna: componentes propios (`SetupForm`, `SlotCard`, `StatusBoard`, `HistoryLog`, `BrandFooter`) con Tailwind. Iconos de `lucide-react` |
| Navegación | Ninguna: una sola pantalla (`App.tsx`), sin router |

## Reglas propias

- Tailwind 3 se compila en el build (PostCSS, con `tailwind.config.js`). Las directivas `@tailwind` van al final de `index.css`: con la misma especificidad, las reglas de Tailwind ganan sobre las propias, y moverlas cambia la apariencia.
- `tailwind.config.js` solo mira `index.html`, los `.ts`/`.tsx` de la raíz y `components/`. Una carpeta nueva con clases hay que sumarla a `content`, y las clases tienen que estar escritas completas en el código (no armadas por partes).
- Los textos de la interfaz van en inglés/jerga del juego (`Dealer Status: Operational`) y en mayúsculas; el aviso de la franja amarilla superior está en `App.tsx`.

## A confirmar por el owner

- Si el pie tiene que verse siempre oscuro, también con el sistema en modo claro (hoy sigue al sistema).
- Si es mobile first o desktop first.
- Si el idioma de la interfaz (inglés) es definitivo.
- Material You: a decidir; la estética actual es deliberadamente distinta de Material 3.
