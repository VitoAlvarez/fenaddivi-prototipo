# Sistema de Información Institucional y Deportiva FENADDIVI

Prototipo académico demostrativo (Magíster en Gestión Deportiva, Universidad Andrés Bello). **No es un sitio oficial de FENADDIVI.**

## Cómo verlo

- **Sin instalar nada:** abrir `fenaddivi-prototipo.html` (o `dist/fenaddivi-prototipo.html`) con un navegador.
- **En desarrollo** (Node 20 o superior): `npm install` y `npm run dev`, luego http://localhost:3000.
- **Publicar:** `npm run build` genera la carpeta `out/`, apta para cualquier hosting estático en la raíz del dominio.

## Estructura

| Carpeta | Contenido |
|---|---|
| `src/app` | Rutas de Next.js |
| `src/views` | Una vista por módulo |
| `src/components` | Encabezado, pie, componentes e ilustraciones |
| `src/data` | Contenido en JSON |
| `src/lib` | Acceso a datos y rutas de multimedia |
| `src/styles` | Estilos y temas |
| `preview`, `scripts` | Versión de un archivo, generación de video y PDF, pruebas |

## Cambiar contenido

- Competencias, resultados, documentos, memoria e institucional: editar los JSON de `src/data`.
- Fotografías: copiar el archivo autorizado a `public/media` y declararlo en `fotos`, en `src/components/Art.tsx`, con texto alternativo y crédito. La versión de un archivo requiere además incrustar la imagen como `data:`.
- PDF y video: `python3 scripts/media.py` (requiere Playwright y ffmpeg).

## Pruebas

`npm run typecheck`, `npm run build`, `npm run standalone`, `python3 scripts/test.py`.

La prueba recorre las páginas y enlaces internos, ejecuta axe-core en modo normal y alto contraste, mide desbordes entre 320 y 1280 px (con texto hasta 200 %), y comprueba teclado, filtros, descarga, formulario, administración, galería y video.

## Accesibilidad: lo que falta

No se declara conformidad con WCAG 2.2 AA. Falta: auditoría manual, pruebas con NVDA, JAWS, VoiceOver y TalkBack, pruebas con personas usuarias, validación PDF/UA de los documentos, y una audiodescripción hablada del video (hoy tiene subtítulos y transcripción).

## Antes de un uso real

- Validar con la federación antecedentes, contacto y clubes (fuentes en `src/data/institucional.json`, consultadas el 27-12-2026).
- Obtener autorización para usar el nombre, fotografías y documentos.
- Reemplazar todos los datos demostrativos.

## Integración futura

`src/lib/data.ts` es el único punto de lectura de datos: ahí se conectaría Supabase/PostgreSQL, un CMS o una API REST. El panel `/administracion` no tiene autenticación ni persistencia; en producción necesita ambas, con control de permisos en el servidor, y abandonar la exportación estática si se usan funciones de servidor.
