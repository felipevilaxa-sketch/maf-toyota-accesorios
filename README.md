# Crédito Automotriz Toyota: copia estática

Copia local de https://www.mafchile.com/credito-automotriz-toyota, tomada el 16-12-2026, para intervenirla después.

## Cómo verla

Desde la carpeta del proyecto (`Maf - Contador`):

```
node serve.js
```

Después abre http://localhost:5173/credito-automotriz-toyota/

## Qué contiene

- `index.html`: el HTML que entrega el servidor de MAF (Angular SSR), sin Angular, sin Google Tag Manager y sin el pixel de Facebook.
- `styles-WQLWHOHY.css`: el CSS original del sitio, que incluye Bootstrap 5.3.
- `js/jquery-bootstrap.js`: jQuery 3.7.1 y Bootstrap 5.3.8, tomados del sitio. Manejan el dropdown "Portal Privado".
- `js/menu.js`: reemplaza el comportamiento del header que hacía Angular:
  - Mega menú desktop: Nosotros, Crédito Automotriz y Ayuda abren su panel; Seguros lleva a /seguros.
  - Hamburguesa y acordeón en mobile.
- `assets/`, `media/`, `external/`: imágenes, íconos y la fuente Rubik descargados del sitio y del CMS (adm.mafchile.com).

## Cambios sobre la copia

### Nueva sección "Financia hoy los accesorios de tu Toyota"

- Reemplaza al módulo "Toma el control del crédito y disfruta la mejor vida útil del Toyota que te gusta", en la misma posición: después del aviso legal y antes de "Nuestros clientes nos prefieren por".
- El HTML está en `index.html`, dentro de `<section id="accesorios">`. Los estilos están en `css/accesorios.css`, todos acotados a `#accesorios`.
- Logo: `assets/img/logo-toyota-accesorios.png`, recortado del archivo que entregó el cliente.
- **Foto:** `assets/img/accesorios-hilux.webp` (Toyota Hilux con bicicleta, 1983 × 793).
  - Desktop: el fondo de toda la sección es `assets/img/accesorios-hilux-amplia.webp`, la misma foto con más cielo arriba (1983 × 898).
    - Se ajusta al alto del bloque y va corrida a la derecha, para que la camioneta quede completa entre las tarjetas y el borde. Un degradado gris a la izquierda permite leer los textos, y el logo va directo sobre el cielo.
  - Tablet y mobile: la foto se muestra como bloque propio (`<img class="acc__media">`), completa en tablet y 4:3 en mobile, encuadrada en la camioneta.
- Responsive:
  - Desktop: textos y tarjetas a la izquierda; logo y foto a la derecha.
  - Tablet y desktop angosto (bajo 1200px): todo en una columna.
  - Mobile (bajo 768px): todo centrado y tarjetas horizontales, con el ícono a la izquierda.

## Recursos extra

- `assets/img/banner-toyota-sin-fondo.png`: versión del banner principal con fondo transparente y sin el logo. No se usa en la página, que muestra la imagen original.

## Diferencias conocidas con el sitio en vivo

- El sitio en vivo muestra el título "Financia tu Toyota con el crédito más conveniente" **dos veces**. Es un error de hidratación de Angular, porque el HTML del servidor lo trae una sola vez. La copia lo muestra una vez.
- El buscador de concesionarios (selects de Región y Concesionario) no carga resultados, porque eso venía de la API de MAF. Se ve igual que el sitio en su estado inicial.
- Los enlaces a otras páginas apuntan al sitio real (www.mafchile.com). Los links internos de los menús que Angular manejaba sin `href` no navegan.
