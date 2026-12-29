# OmniPack Express — Sitio Web

Sitio web para la empresa de paquetería y mensajería **OmniPack Express**, organizado con una estructura de carpetas centralizada bajo estándares profesionales de desarrollo web.

## Cómo clonar y ver el proyecto

Sigue estos pasos para descargar el repositorio y visualizar el sitio en tu equipo:

1. **Clona el repositorio** desde tu terminal:
   ```bash
   git clone https://github.com/Brandoon13R/SitioWebVentas.git
   ```

2. **Entra a la carpeta del proyecto**:
   ```bash
   cd SitioWebVentas
   ```

3. **Abre el proyecto en tu navegador**:
   - Haz doble clic en el archivo `index.html`, o
   - Ábrelo con una extensión de servidor local (como **Live Server** en Visual Studio Code) para navegar cómodamente entre las páginas.

## Estado de funcionalidades

### Ya integrado
- [x] **Página de inicio (`index.html`)**: Portada principal, logística con excelencia, resumen de paquetería y mensajería, rastreo inteligente, aliados estratégicos, cobertura nacional, sección conócenos y pie de página.
- [x] **Menú y barra de navegación**: Navegación principal integrada en la parte superior y en el pie de página con diseño responsivo.
- [x] **Página de servicios (`pages/servicios.html`)**: Explicación de qué es paquetería y mensajería, desglose de modalidades de envío, servicios complementarios, tabla comparativa y pasos de envío.
- [x] **Estilos y estructura centralizada**: Hojas de estilo organizadas (`normalize.css`, `estilos.css` y `servicios.css`) dentro de `assets/css/`.

### Próximamente (por integrar)
- [ ] **Apartado de Rastreos (`pages/rastreos.html`)**: Interfaz para que el usuario ingrese su número de guía y consulte el estado de su paquete.
- [ ] **Base de datos PostgreSQL con Supabase**: Conexión a una base de datos en PostgreSQL mediante Supabase para registrar y consultar en tiempo real los envíos realizados por el usuario.
- [ ] **Apartado de Nosotros (`pages/nosotros.html`)**: Página dedicada a la historia, misión, visión y valores de OmniPack Express.
- [ ] **Apartado de Contacto (`pages/contacto.html`)**: Formulario para solicitar cotizaciones o enviar mensajes junto con los canales de atención.
- [ ] **Interactividad con JavaScript (`assets/js/main.js`)**: Lógica del lado del cliente para la consulta de guías, validaciones de formularios y conexión con la base de datos.

## Estructura de carpetas

```text
SitioWebVentas/
├── index.html                  # Página principal (siempre en la raíz)
├── README.md                   # Documentación del proyecto
├── pages/                      # Páginas secundarias del sitio
│   └── servicios.html          # Página de servicios (aquí irán rastreos.html, nosotros.html y contacto.html)
└── assets/                     # Recursos estáticos centralizados
    ├── css/
    │   ├── base/
    │   │   └── normalize.css   # Reseteo base entre navegadores
    │   ├── estilos.css         # Estilos globales, variables y componentes reutilizables
    │   └── pages/
    │       └── servicios.css   # Estilos específicos de cada página
    ├── js/
    │   └── main.js             # Scripts globales del sitio
    ├── img/
    │   ├── banners/            # Imágenes de portada y fondos
    │   └── icons/              # Íconos, logotipos y favicon
    └── fonts/                  # Tipografías locales (si se requieren)
```

## Convenciones utilizadas

- **Nombres en minúsculas y sin espacios** (`nosotros.html` en lugar de `Nosotros.html`) para evitar errores de rutas en servidores Linux.
- **`index.html` en la raíz**: requerido por servidores web y plataformas de despliegue (GitHub Pages, Netlify, Vercel).
- **CSS modular**: `normalize.css` en `assets/css/base/`, sistema de diseño global en `assets/css/estilos.css` y estilos propios de cada vista en `assets/css/pages/`.
- **Rutas relativas limpias**: desde `index.html` se apunta a `assets/...` y `pages/...`; desde archivos dentro de `pages/` se apunta a `../assets/...` y `../index.html`.
