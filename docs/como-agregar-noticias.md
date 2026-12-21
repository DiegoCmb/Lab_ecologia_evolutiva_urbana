# Cómo agregar una noticia

Las noticias están en `sitio/noticias.json`. La sección "Noticias" aparece sola en el sitio cuando hay al menos una; si el archivo está vacío, no se muestra.

Desde GitHub en el navegador: abre `sitio/noticias.json`, pulsa el lápiz (Edit), agrega la noticia y pulsa "Commit changes". En un par de minutos aparece en el sitio.

Cada noticia va entre llaves `{ }`, separadas por comas:

```json
[
  {
    "fecha": "2026-12-15",
    "titulo": "Título de la noticia",
    "texto": "Lo que quieras contar.",
    "imagen": "assets/img/noticias/foto.jpg",
    "enlace": "https://..."
  },
  {
    "fecha": "2026-11-02",
    "titulo": "Otra noticia",
    "texto": "Solo fecha y título son necesarios; imagen y enlace son opcionales."
  }
]
```

- `fecha` en formato año-mes-día. Se ordenan solas, la más reciente arriba.
- Las comillas son rectas (`"`), y no va coma después de la última noticia.
- Para usar una foto, súbela a `sitio/assets/img/noticias/` y pon esa ruta en `imagen`.

## Versión en inglés

La página en inglés (`sitio/en/`) usa el mismo archivo. Si quieres que una noticia salga traducida, agrega `"titulo_en"` y `"texto_en"`; si no, se muestra en español.

# Cómo editar los proyectos de Ecología PARA la Ciudad

Las tarjetas salen de `sitio/proyectos-para.json` (se edita igual que las noticias, desde GitHub en el navegador). Cada proyecto:

```json
{
  "titulo": "Nombre del proyecto",
  "titulo_en": "Project name",
  "texto": "Unas líneas sobre el proyecto.",
  "texto_en": "A few lines in English.",
  "logo": "assets/logos/afiliaciones/archivo.png",
  "enlace": "https://sitio-del-proyecto",
  "en_desarrollo": false,
  "colaboradores": [
    { "nombre": "Nombre o laboratorio", "enlace": "https://..." }
  ]
}
```

- `logo`, `enlace` y `colaboradores` son opcionales (pon `""` o `[]` si no hay).
- `"en_desarrollo": true` muestra la etiqueta "En desarrollo".
- Las tarjetas aparecen en el orden del archivo.
