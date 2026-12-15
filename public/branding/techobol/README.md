# Marca Techobol

Los archivos de esta carpeta son **provisionales**. Para poner el logo oficial,
reemplázalos conservando el nombre (o cambia las rutas en las variables de entorno):

| Archivo | Uso | Variable |
|---|---|---|
| `logo.svg` | Logo sobre fondo claro: barra lateral y login | `APP_LOGO_LIGHT_URL`, `LOGIN_LOGO_LIGHT_URL` |
| `logo-white.svg` | Logo sobre fondo oscuro | `APP_LOGO_DARK_URL`, `LOGIN_LOGO_DARK_URL` |
| `favicon.svg` | Pestaña del navegador y base de los iconos de la app instalada (PWA) | `FAVICON_URL`, `PWA_ICON_URL` |
| `badge.svg` | Icono de notificaciones en Android (silueta blanca, fondo transparente) | `NOTIFICATION_BADGE_URL` |

Formatos: SVG recomendado; también PNG o WebP. El logo de la barra lateral se ve
bien entre 24 y 128 px; el del login, hasta 512 px. Para el favicon y el icono
de la app conviene un símbolo cuadrado, sin texto pequeño.

Las variables están en `.env.techobol.example` (raíz del repositorio).
