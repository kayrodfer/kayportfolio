# Portafolio de Kay Rodríguez


Sitio estático (HTML + CSS + JavaScript puros). No necesita instalación, Node, `npm`, build ni librerías de movimiento: todas las animaciones están escritas en el propio `index.html`.

## Estructura (no cambies nombres ni carpetas)

```
portafolio-vercel/
├── index.html
├── README.md
└── assets/
    ├── cv/
    │   └── CV_Kay_Rodriguez.pdf
    ├── perfil/
    │   └── kay-credencial.jpg
    ├── carpetas/
    │   ├── bajo-la-manga-producto.jpg
    │   ├── bajo-la-manga-logo.png
    │   ├── funda-power-sitio-web.jpg
    │   ├── funda-power-logo.png
    │   ├── koralli-recepcion.jpg
    │   └── koralli-logo.png
    ├── bajo-la-manga/
    │   ├── cartas-flotando.webp
    │   ├── bolsas-enlazados.jpg
    │   ├── caja-y-cartas.jpg
    │   └── carta-en-mano.jpg
    ├── funda-power/
    │   ├── video-promocional.mp4
    │   ├── sitio-01-inicio.jpg
    │   ├── sitio-02-jornadas.jpg
    │   ├── sitio-03-campanas.jpg
    │   ├── sitio-04-testimonios.jpg
    │   └── sitio-05-empresas-aliadas.jpg
    └── koralli/
        ├── logo-coral-ventana.jpg
        ├── recepcion-hotel.jpg
        ├── koralli-care.jpg
        ├── tarjetas.webp
        ├── sitio-web-e-instagram.jpg
        └── door-hangers.jpg
```

## Qué va en cada lugar

| Archivo | Dónde se ve |
|---|---|
| `assets/perfil/kay-credencial.jpg` | Foto de la credencial en "Quién está detrás" |
| `assets/carpetas/*` | Miniaturas que asoman de las tres carpetas de proyectos (producto a la izquierda, logo a la derecha) |
| `assets/bajo-la-manga/*` | Galería de la vista del proyecto Bajo la Manga |
| `assets/funda-power/*` | Video y capturas de la vista del proyecto Funda Power |
| `assets/koralli/*` | Galería de la vista del proyecto Koralli |
| `assets/cv/CV_Kay_Rodriguez.pdf` | Botones "Descargar CV" (barra superior y pie de página) |

Para cambiar una imagen, reemplaza el archivo conservando exactamente el mismo nombre y extensión.

## Probarlo en tu computadora (opcional)

Abre una terminal dentro de la carpeta `portafolio-vercel` y ejecuta `python3 -m http.server 8000`; luego entra a http://localhost:8000. También funciona con la extensión Live Server de VS Code. Abrir `index.html` con doble clic funciona casi todo, pero para ver todo igual que en producción usa un servidor local.

## Publicar en Vercel

Ver los pasos en la respuesta del chat. Resumen: subir esta carpeta a un repositorio de GitHub e importarlo en Vercel con el preset "Other" (sin comando de build y con la carpeta raíz como directorio de salida), o arrastrar la carpeta con la CLI `vercel`.
