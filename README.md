# NexusWeb · Boilerplate web con Flexbox

Plantilla de sitio web estático construida con **HTML5 y CSS3**, con un diseño minimalista inspirado en Apple.com. Está pensada como base reutilizable: cabecera con navegación, contenido principal con barra lateral, tarjetas de artículos, pie de página y un botón flotante para volver arriba.

## Vista previa

> Añade aquí una captura de pantalla del sitio, por ejemplo:
> `![Vista previa](docs/preview.png)`

Demo en GitHub Pages: `https://TU-USUARIO.github.io/TU-REPOSITORIO/`

## Estructura del proyecto

```
.
├── index.html    # Estructura y contenido de la página
├── style.css     # Estilos (variables, layout con Flexbox, componentes)
├── design.md     # Especificación de diseño estético
└── README.md
```

## Características

- Diseño limpio y minimalista centrado en el contenido y la legibilidad.
- **Flexbox** en cabecera, estructura principal (contenido + sidebar), tarjetas de artículos y pie de página.
- Ancho del sitio dinámico entre `1000px` y `2000px` (`min-width` / `max-width`).
- Cabecera fija (`position: sticky`) con menú de navegación mediante enlaces internos.
- Desplazamiento suave (`scroll-behavior: smooth`).
- Botón flotante (`position: fixed`) anclado a 24px de la esquina inferior derecha.
- Estilos organizados con **variables CSS** (`:root`) para colores, tipografía, espaciados y radios.
- Atributos `alt` descriptivos en imágenes y `aria-label` en los iconos de redes sociales.

## Secciones de la página

| Sección | ID | Descripción |
|---|---|---|
| Inicio | `#inicio` | Bienvenida y contenedor principal |
| Servicios | `#servicios` | Presentación de los servicios |
| Artículos | `#articulos` | Cuadrícula de tarjetas con imagen, texto y botón |
| Contacto | `#contacto` | Barra lateral con email y horario |

## Diseño

Resumen de `design.md`:

**Paleta de colores**

| Uso | Color |
|---|---|
| Principal (textos y footer) | `#1d1d1f` |
| Secundario / acción (botones, enlaces) | `#0066cc` |
| Fondo general | `#f5f5f7` |
| Contenedores y tarjetas | `#ffffff` |

**Tipografía:** [Roboto](https://fonts.google.com/specimen/Roboto) desde Google Fonts.

- Títulos (h1/h2): Bold (700)
- Subtítulos (h3): Regular (400)
- Cuerpo de texto: Light/Regular (300/400)

## Tecnologías y recursos externos

- HTML5 y CSS3 (Flexbox, variables CSS)
- [Normalize.css 8.0.1](https://cdnjs.com/libraries/normalize) — normalización de estilos
- [Google Fonts](https://fonts.google.com/) — fuente Roboto
- [Font Awesome 6.5.1](https://fontawesome.com/) — iconos
- [Unsplash](https://unsplash.com/) — imágenes de ejemplo de las tarjetas

Todo se carga mediante CDN, por lo que no hace falta instalar dependencias (aunque sí conexión a internet).

## Cómo usarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   ```
2. Abre la carpeta del proyecto.
3. Abre `index.html` en tu navegador (doble clic, o con la extensión *Live Server* de VS Code).

## Despliegue en GitHub Pages

1. Sube el proyecto a un repositorio de GitHub.
2. Ve a **Settings → Pages**.
3. En *Source* elige la rama `main` y la carpeta `/ (root)`.
4. Guarda y espera un par de minutos: tu sitio quedará publicado en `https://TU-USUARIO.github.io/TU-REPOSITORIO/`.

## Personalización

- **Colores, fuentes y espaciados:** edita las variables de la sección `:root` en `style.css`.
- **Contenido:** modifica los textos, enlaces e imágenes en `index.html`.
- **Nuevas tarjetas:** copia un bloque `<article class="card">` dentro de `#articulos`.

## Limitaciones conocidas

- El contenedor principal tiene `min-width: 1000px`, por lo que el diseño está pensado para escritorio y **no es adaptable a móviles** por ahora.
- Los datos de contacto (`contacto@tudominio.com`) y los enlaces de redes sociales son marcadores de posición.

## Licencia

Proyecto de uso educativo. Añade aquí la licencia que prefieras (por ejemplo, [MIT](https://choosealicense.com/licenses/mit/)).
