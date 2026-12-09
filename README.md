# Sitio web · Laboratorio de Ecología Evolutiva Urbana (LEEU)

Sitio estático (HTML + CSS + un poco de JS, sin compilación) pensado para versionarse en GitHub
y publicarse automáticamente en Netlify cada vez que se hace un cambio.

## Estructura

```
00-pagina_web_lab/
├── netlify.toml            ← le dice a Netlify que publique la carpeta "sitio/"
├── README.md
├── sitio/                  ← TODO lo que se publica en la web
│   ├── index.html          ← Inicio
│   ├── laboratorio/        ← Sobre el lab (Ecología EN / DE / PARA la ciudad, Arte)
│   ├── investigacion/      ← Proyectos / líneas de investigación
│   ├── equipo/             ← Miembros (descripciones escritas por cada estudiante, sin editar)
│   ├── publicaciones/      ← Lista de publicaciones
│   ├── noticias/           ← Noticias y eventos
│   ├── contacto/           ← Formulario (Netlify Forms) y datos de contacto
│   ├── 404.html
│   ├── datos/              ← publicaciones.json, equipo.json… (contenido fácil de actualizar)
│   └── assets/
│       ├── css/            ← tokens.css (colores, tipografías) + estilos.css
│       ├── js/             ← main.js (menú móvil, filtros de publicaciones)
│       ├── fonts/          ← (opcional) tipografías locales
│       ├── logos/
│       │   ├── svg/        ← logos completos (icono + texto)
│       │   ├── png/        ← mismos logos en PNG transparente
│       │   ├── iconos/     ← solo el pictograma, recortado, color = currentColor
│       │   └── institucionales/ ← unam.png/svg e instituto-ecologia.png/svg
│       └── img/            ← fotos optimizadas para web, por sección
│           ├── inicio/ investigacion/ equipo/ noticias/ arte/ og/
├── docs/                   ← NO se publica: propuestas, guías, notas
│   └── propuesta-estetica/ ← maqueta de la nueva visión visual
└── fuentes/                ← NO se publica: fotos originales en alta resolución, archivos fuente
```

## Pictogramas por línea de investigación

| Icono | Uso propuesto |
|---|---|
| 08 brote original | Logo principal del laboratorio |
| 03 ruderales | Ecología EN la ciudad · plantas banqueteras |
| 01 multiespecífico | Ecología DE la ciudad · interacciones |
| 02 azotea verde | Ecología PARA la ciudad · soluciones basadas en la naturaleza |
| 04 raíces y nódulos | Interacción micorrícica |
| 05 flor minimalista | Sistema reproductivo · Arte |
| 06 herbivoría | Herbivoría / interacciones bióticas |
| 07 ADN y hojas | Genómica urbana |

## Flujo de trabajo (GitHub → Netlify)

1. Editar archivos en `sitio/`.
2. `git add . && git commit -m "descripción del cambio"` y `git push`.
3. Netlify detecta el push y publica la nueva versión en ~1 minuto.
   Cada rama o pull request obtiene además una vista previa propia.

## Regla de contenido

Todo el texto del sitio es de Diego o de cada integrante del laboratorio, copiado tal cual
(ver `docs/contenido-original/`). No se agregan frases, lemas ni descripciones que ellos no hayan escrito.
Si falta un texto, se deja marcado como pendiente.
