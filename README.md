# Portfolio Profesional — Axel Jair Monteverdi

Sitio estático, mobile-first y listo para publicar en **GitHub Pages** usando HTML, Tailwind CSS (CDN) y JavaScript en un único archivo [`index.html`](./index.html).

## Estructura del proyecto

```text
.
├── index.html                  # Sitio completo (HTML + Tailwind CDN + JS)
├── README.md                   # Esta guía
└── assets/
    ├── cv/                     # Axel Jair Monteverdi.pdf
    ├── certificados/           # certificado introducción IA.pdf y futuros certificados
    └── capturas/               # Capturas curadas de FacuHelps
```

## Cómo agregar nuevos certificados

1. Guardá el PDF en `assets/certificados/`.
2. Abrí `index.html` y buscá el comentario `<!-- BLOQUE_CERTIFICADOS_IA -->` dentro de la sección `#trayectoria`.
3. Duplicá el bloque `<article>` del certificado de DataCamp justo debajo (antes del comentario de cierre).
4. Actualizá los datos visibles:
   - Nombre de la institución / plataforma y título del curso.
   - ID de constancia o credencial, fecha y duración.
   - Atributos `data-cert-*` del botón **"Ver constancia"** (incluyendo `data-cert-file="assets/certificados/tu-archivo.pdf"`, codificando espacios o tildes si corresponde).
5. Subí los cambios a GitHub (`commit` + `push`). El modal reutiliza automáticamente los datos del botón, así que no necesitás tocar el JavaScript.

## Publicar en GitHub Pages

1. Subí este repositorio a GitHub.
2. Ir a **Settings → Pages**.
3. En **Build and deployment**, elegí **Deploy from a branch** → rama `main` y carpeta `/ (root)`.
4. Guardá los cambios y verificá la URL pública generada.
