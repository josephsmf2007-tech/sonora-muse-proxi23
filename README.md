# Proxy de SONORA para Muse (Vercel)

Este proyecto es un proxy CORS pequeño para la búsqueda de YouTube Music mediante Muse. **No descarga ni extrae audio**; solo retransmite las peticiones de búsqueda/datos que Muse realiza.

## Desplegar en Vercel

1. Descarga y descomprime este ZIP.
2. Sube la carpeta a un repositorio nuevo de GitHub (por ejemplo `sonora-muse-proxy`).
3. Entra en https://vercel.com, inicia sesión y elige **Add New → Project**.
4. Importa el repositorio recién creado.
5. Framework Preset: **Other**. No hace falta Build Command.
6. Pulsa **Deploy**. Vercel te dará una dirección similar a `https://sonora-muse-proxy-xxxx.vercel.app`.
7. En el proyecto Vercel entra a **Settings → Environment Variables** y añade:
   - `SONORA_ALLOWED_ORIGIN` = el origen desde el que alojas SONORA, por ejemplo `https://tu-sonora.vercel.app`.
   - Si solo pruebas SONORA en local, puedes dejar la variable sin crear temporalmente; el proxy usa `*` para pruebas. En producción fija el origen exacto.
8. Después de añadir/cambiar variables, vuelve a **Deployments → Redeploy**.

## Prueba básica

Abre:
`https://TU-PROXY.vercel.app/api/proxy`

Debe responder `400 Missing url query parameter`. Eso significa que la función está viva.

## Conectar con SONORA

En `SONORA/js/config.js`, configura:

```js
window.SONORA_CONFIG = {
  museProxyUrl: "https://TU-PROXY.vercel.app/api/proxy",
  googleClientId: ""
};
```

La URL debe incluir `/api/proxy`, no solo el dominio.

## Seguridad / límites

- El proxy solo acepta HTTPS y destinos en una lista permitida: `music.youtube.com`, `youtubei.googleapis.com` y `www.youtube.com`. Esto evita que se use como proxy abierto hacia cualquier sitio (protección SSRF básica).
- Para producción, define `SONORA_ALLOWED_ORIGIN` con el dominio exacto de SONORA. El origen es la URL base, sin ruta, por ejemplo `https://mi-sonora.vercel.app`.
- El proxy no requiere ni guarda una API Key de YouTube.
- No añadas cookies ni credenciales de Google a este proxy.
- Al ser una API interna/no oficial, Muse o YouTube pueden cambiar y romper la búsqueda. No se garantiza disponibilidad.

## Importante

Este código es un punto de partida que restringe el proxy; aún debe probarse con las solicitudes reales que haga la versión de Muse que usa SONORA. Si el proxy devuelve `403 Target host not allowed`, revisa la consola para identificar el host de YouTube Music que Muse está llamando y agrégalo solo si es legítimo y necesario.
