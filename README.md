# MiVoTunning · Comercio electrónico de accesorios de automóvil

**[Visitar tienda en producción](https://mivotunning.com/)** · **[Vista previa estática](https://rubenpalsis.github.io/tiendaCoches/)**

Proyecto de comercio electrónico con catálogo, carrito, pagos, pedidos y administración. La aplicación principal se sirve mediante infraestructura de Cloudflare y la vista previa de GitHub Pages permite revisar la interfaz sin operaciones reales.

**Tecnologías:** HTML + CSS + JavaScript servidos por
Cloudflare Workers (web + servidor), Firebase en plan gratuito Spark (Authentication + Firestore),
fotos en Cloudinary, emails con Brevo, pagos con Stripe Checkout y envíos con GLS (gestión manual con cálculo de tarifa). Los servicios externos están sujetos a sus cuotas y condiciones; las transacciones pueden tener comisiones.

- **Compradores:** sin registro. Catálogo con búsqueda instantánea, filtros, ficha de producto,
  carrito, checkout, códigos promocionales, cálculo de envío, pago en Stripe, confirmación y consulta de pedido.
- **Vendedor:** panel en `/admin` (móvil primero) para publicar piezas con fotos, gestionar pedidos y
  seguimiento GLS, categorías, promociones configurables por categoría, ajustes de envío y estadísticas.

## Documentación

| Documento | Para quién |
|---|---|
| [docs/puesta-en-produccion.md](docs/puesta-en-produccion.md) | Pasos exactos para publicar la tienda en planes gratuitos (Cloudflare, Firebase Spark, Cloudinary, email, Stripe, dominio) |
| [docs/manual-vendedor.md](docs/manual-vendedor.md) | Manual sencillo del panel para el cliente |
| [docs/arquitectura.md](docs/arquitectura.md) | Arquitectura, modelo de datos, seguridad, costes y decisiones técnicas |
| [docs/gls.md](docs/gls.md) | Envíos GLS: flujo manual actual y plan de integración futura |
| [docs/preguntas-cliente.md](docs/preguntas-cliente.md) | Información pendiente del cliente |

## Vista previa en GitHub Pages (sin operaciones reales)

Versión estática para enseñar y revisar la tienda: catálogo real, búsqueda, filtros, fichas, carrito
y textos legales. **Los pagos, pedidos y el panel están desactivados únicamente en esta vista previa**. La tienda real está en mivotunning.com.

- Se publica sola con cada push a `main` (`.github/workflows/pages.yml`) en
  `https://rubenpalsis.github.io/tiendaCoches/`.
- Probar en local: `node scripts/build-static.js --serve` → <http://localhost:8000/tiendaCoches/>
- Datos: `demo/` (productos, categorías, ajustes y fotos). Para actualizar el catálogo desde Wallapop:

```bash
node scripts/wallapop-import.js fetch ID_DEL_VENDEDOR   # descarga anuncios y fotos (data/, no se sube)
node scripts/wallapop-import.js demo                 # regenera demo/
```

Nombre, textos, redes y logo de la vista previa: `demo/settings.json`.

## Desarrollo local

Requisitos: Node 22+, Java 21+ (emuladores), `npm i -g firebase-tools`.

```bash
npm install
npm run dev          # emuladores de Firebase + Worker local: tienda en http://localhost:5000, UI en http://localhost:4000
npm run seed         # (otra terminal) catálogo de demo/ + ajustes de prueba + admin: admin@demo.test / demo1234
```

No necesita ninguna cuenta: Firebase en emuladores (proyecto `demo-tienda`), el Worker con
`wrangler dev --env dev` (configuración en `wrangler.toml` → `[env.dev]`) y las fotos en un almacén
simulado en lugar de Cloudinary. Sin claves de Stripe el checkout muestra «Los pagos todavía no están
configurados» (esperado). Para probar Stripe o el envío de emails en local, crea `.dev.vars` (git lo ignora) con
`STRIPE_SECRET_KEY=…`, etc.

Tarjetas de prueba de Stripe (modo test; cualquier fecha futura y CVC):

| Tarjeta | Resultado |
|---|---|
| `4242 4242 4242 4242` | el pago sale bien |
| `4000 0000 0000 0002` | el pago se rechaza |
| `4000 0025 0000 3155` | pide confirmación del banco (3D Secure) |

## Publicación en producción

La tienda real se despliega mediante el workflow [Publicar MiVoTunning en Cloudflare](.github/workflows/deploy-cloudflare.yml), iniciado manualmente desde `main`. La vista previa se construye de forma independiente desde GitHub Pages. No se deben incluir claves de servicios, datos de clientes ni archivos de pedidos en este repositorio público.

## Tests

```bash
npm test                 # reglas + servidor (arranca sus propios emuladores: para `npm run dev` antes)
npm run test:e2e         # navegador: comprador, panel y roles (requiere `npm run dev` + `npm run seed`)
npm run test:responsive  # capturas 320–1920 px y detección de scroll horizontal
```

## Estructura

```
public/                 web estática servida por Cloudflare (sin paso de compilación); _headers = cabeceras
  css/tokens.css        identidad visual (colores, tipografías) ← cambiar por cliente
  js/shared/            código compartido navegador/servidor (precios, envíos, validación…)
  js/pages/             una entrada por página de la tienda
  js/admin/             panel de administración (SPA por hash)
  legal/                plantillas legales (revisar con un profesional)
server/src/             Cloudflare Worker: API, checkout, webhook Stripe, SEO/SSR, emails, panel, fotos
  worker.js             punto de entrada y rutas
  lib/firestore.js      Firestore por API REST (misma forma que firebase-admin)
wrangler.toml           configuración de Cloudflare (variables públicas; secretos con `wrangler secret put`)
firestore.rules         reglas de seguridad (probadas en tests/rules)
scripts/                copy-shared, seed-demo (solo emulador), wallapop-import, build-static
demo/                   catálogo estático (vista previa en GitHub Pages y datos del emulador)
tests/                  rules/, server/, e2e/
```

## Reutilizar para otro cliente

1. `public/css/tokens.css` (colores/tipografías), colores de emails en `server/src/email/templates.js`,
   `public/assets/img/logo-mark.svg` + `favicon.svg`, y logo/imagen de portada (Ajustes → Tienda: `logoUrl`, `heroImage`).
2. Nombre, datos legales, contacto, envíos: desde el panel → Ajustes (se guardan en Firestore).
3. Productos y categorías: desde el panel.
4. Nuevo proyecto Firebase (Spark), Worker de Cloudflare (`name` en `wrangler.toml`), Cloudinary,
   el servicio de email configurado y la cuenta Stripe del cliente (ver puesta en producción).
