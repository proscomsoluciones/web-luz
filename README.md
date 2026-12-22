# Segunda Derivada

Sitio web de *Segunda Derivada*, un medio de noticias, economía y análisis.

**Ver en línea:** [web-luz.vercel.app](https://web-luz.vercel.app)

## Secciones

| Ruta | Contenido |
|---|---|
| `/` | Portada con artículos, entrevistas y podcast |
| `/opinion` | Columnas, editoriales y videos de opinión |
| `/podcast` | Programas de radio y podcast |
| `/media` | Programas y contenido audiovisual |
| `/revista-digital` | Edición mensual y portadas destacadas |
| `/newsletter` | Boletines |
| `/nosotros` | Información del medio |

> **Estado:** maqueta de interfaz. El contenido está escrito en el código y los reproductores son demostrativos; no hay gestor de contenidos ni backend.

## Tecnologías

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4

## Instalación

```bash
npm install
npm run dev
```

El sitio queda disponible en http://localhost:3000. No requiere variables de entorno.

## Estructura

```
app/
├── components/
│   ├── home/      # Bloques de la portada
│   └── opinion/   # Bloques de la sección de opinión
└── <seccion>/page.tsx
```

---

Desarrollado por [Proscom](https://www.proscom.cl).
