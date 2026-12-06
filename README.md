# adrian-ui

Registro de shadcn con el tema y los componentes por defecto de mis proyectos.

## Usar en un proyecto

```bash
npx shadcn@latest registry add "@adrian=https://adrian-ui.vercel.app/r/{name}.json"
npx shadcn@latest add @adrian/theme @adrian/button -o
```

En proyectos Base UI (`style` empieza por `base-` en `components.json`) usa `@adrian/button-base` en vez de `@adrian/button`.

## Componentes

| Nombre | Qué instala |
| --- | --- |
| `theme` | Poppins (400–700) y `--radius: 0.5rem` |
| `font-poppins` | Solo la fuente |
| `button` | Botón estilo Untitled UI con Radix (`new-york`, `radix-*`) |
| `button-base` | El mismo botón con Base UI (`base-*`) |

El color del botón sale de `--primary` de cada proyecto.

## Añadir o cambiar componentes

1. Edita o crea el archivo en `registry/`.
2. Añádelo a `registry.json`.
3. `pnpm build` genera `public/r/*.json`. Vercel lo hace solo al hacer push.
