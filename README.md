# El Palomar de San Vicente de Paúl (Alicante)

Sitio web oficial del proyecto de promoción social de la mujer y familias en situación de vulnerabilidad en Alicante (**AIC - Asociación Internacional de Caridades de San Vicente de Paúl**).

---

## 🚀 Desvinculación de Mobirise

Este proyecto fue originalmente creado con Mobirise y ha sido **desvinculado y limpiado completamente** para funcionar como un sitio web estático independiente, ligero y libre de dependencias propietarias:

- **Sin marcas de agua ni backlinks ocultos**: Eliminados los enlaces forzados a `mobirise.com` y `mobiri.se`.
- **Protección DRM neutralizada**: Eliminado el script ofuscado en `assets/theme/js/script.js` que borraba las hojas de estilo (`mbr-additional.css`) si faltaba el banner promocional de Mobirise.
- **Inyección SEO eliminada**: Eliminada la inserción oculta en el DOM de enlaces publicitarios (`AI Website Maker`).
- **Accesibilidad y SEO mejorados**: Corregidas las etiquetas `alt` genéricas, enlaces del logotipo a la raíz de la web, metadatos y etiquetas semánticas.
- **Pie de página propio**: Incorporado un pie de página formal con copyright y mención a la asociación.

---

## 📁 Estructura del Proyecto

```text
├── index.html           # Página web principal (Bootstrap 5 + componentes)
├── assets/
│   ├── bootstrap/       # Framework CSS y JS de Bootstrap
│   ├── dropdown/        # Menú de navegación responsive
│   ├── gallery/         # Galería de imágenes y visor lightbox
│   ├── images/          # Fotografías y logotipos del proyecto
│   ├── theme/           # Estilos base y scripts del tema (script.js limpio)
│   └── mobirise/        # Hoja de estilos del diseño personalizado (mbr-additional.css)
├── fonts/               # Tipografías locales (Inter Tight)
├── project.mobirise     # (Archivo histórico de configuración original de Mobirise)
└── README.md            # Documentación del proyecto
```

---

## 💻 Visualización y Desarrollo Local

Puedes abrir directamente el archivo `index.html` en cualquier navegador web, o iniciar un servidor local para probar todas las funciones (vídeos, galerías, navegación):

### Con Python:
```bash
python3 -m http.server 8000
```
Luego abre en tu navegador: [http://localhost:8000](http://localhost:8000)

### Con Node.js / npx:
```bash
npx serve .
```

---

## ✏️ Cómo realizar cambios futuros

Ya no es necesario tener instalado Mobirise. Para modificar contenidos:

1. **Textos y enlaces**: Edita directamente [index.html](file:///home/arnau/desarrollo/web/index.html).
2. **Imágenes**: Añade las nuevas imágenes en `assets/images/` y actualiza la ruta correspondiente en `index.html`.
3. **Colores y estilos**: Se pueden ajustar en `assets/mobirise/css/mbr-additional.css` o añadiendo estilos personalizados en la cabecera.