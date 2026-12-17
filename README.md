# Pedidos360-Frontend — FullSport360

> **Aplicación web del proyecto FullSport360 / Pedidos360** · Angular 21 · TypeScript

## Descripción

Frontend de comercio electrónico que integra el catálogo, detalle de productos, carrito, órdenes, pagos, facturación, perfil de usuario y un dashboard de analítica. Consume APIs REST de microservicios backend y utiliza Microsoft Entra ID para autenticación.

## Tecnologías

- Angular **21.2**, TypeScript **5.9** y RxJS.
- Microsoft Authentication Library (MSAL): `@azure/msal-angular` y `@azure/msal-browser`.
- Angular Router con carga diferida de páginas (`loadComponent`).
- Nginx y Docker para empaquetado y servicio de la aplicación web.
- API REST y WebSocket para datos del backend y métricas.

## Funcionalidades y páginas

| Ruta | Funcionalidad |
|---|---|
| `/` | Inicio |
| `/productos` | Catálogo |
| `/productos/:id` | Detalles del producto |
| `/carrito` | Carrito, cupones y flujo de compra |
| `/login` | Inicio de sesión |
| `/perfil` | Perfil de usuario |
| `/ordenes` | Consulta de órdenes (protegida con MSAL Guard) |
| `/facturas` | Consulta de facturas (protegida con MSAL Guard) |
| `/pago-resultado` | Resultado del retorno de Webpay |
| `/dashboard` | Analítica y visualización de métricas |
| `/login-failed` | Manejo del error de inicio de sesión |

Las rutas anteriores fueron identificadas en `src/app/app.routes.ts`. Además, las clases de `src/app/services/` encapsulan el acceso a productos, órdenes, carrito, cupones, pagos, facturas y analítica.

## Arquitectura de integración

```text
Navegador
   │
   ▼
Angular + MSAL
   │
   ├── /api/productos       → MS-Productos (8081)
   ├── /api/carrito         → MS-Carrito (8082)
   ├── /api/profile         → MS-Login (8083)
   ├── /api/ordenes         → MS-Orders (8084)
   ├── /api/notificaciones  → MS-Notificaciones (8085)
   ├── /api/facturas        → MS-Facturación (8086)
   ├── /api/pagos           → MS-Pago (8087)
   ├── /api/analytics       → MS-Analytics (8088)
   ├── /api/cupones         → MS-Cupones (8089)
   └── /ws/metricas         → MS-Analytics (WebSocket)
```

Las rutas anteriores corresponden a la configuración del archivo `nginx.conf.template`, que usa nombres de host configurables para los destinos backend. En desarrollo existe también un `proxy.conf.json` de Angular; **no representa por sí mismo el despliegue AWS**.

## Autenticación y seguridad

- La aplicación utiliza MSAL para autenticación mediante Microsoft Entra ID.
- `src/app/app.config.ts` configura la integración con los servicios de autenticación y el interceptor HTTP.
- `/ordenes` y `/facturas` están protegidas explícitamente con `MsalGuard` en el archivo de rutas.
- Los backend validan de forma independiente el JWT; proteger una pantalla en el navegador no sustituye la autorización del servidor.

## Compra y pagos

El frontend implementa la interacción con el carrito y los cupones, solicita creación de órdenes y dispone de servicio de pagos y una pantalla de resultados de Webpay. El bloqueo antifraude corresponde al backend MS-Pago; el frontend debe mostrar una respuesta de error cuando el inicio de pago sea rechazado. La funcionalidad completa debe probarse contra los servicios que correspondan.

## Estructura principal

```text
src/
├── app/
│   ├── pages/       # Vistas y componentes de página
│   ├── services/    # Clientes y lógica de integración HTTP
│   ├── app.routes.ts
│   └── app.config.ts
└── environments/    # Configuración de la aplicación
public/               # Recursos estáticos
Dockerfile             # Construcción/ejecución en contenedor
nginx.conf.template    # Rutas hacia microservicios en Nginx
proxy.conf.json        # Proxy de desarrollo
package.json           # Dependencias y comandos
```

## Despliegue en AWS

El repositorio contiene un `Dockerfile` y `nginx.conf.template` para servir el frontend con Nginx y direccionar solicitudes a los microservicios. El template utiliza las variables `PRODUCTOS_HOST`, `CARRITO_HOST`, `LOGIN_HOST`, `ORDERS_HOST`, `NOTIFICACIONES_HOST`, `FACTURACION_HOST`, `PAGO_HOST`, `ANALYTICS_HOST` y `CUPONES_HOST`.

Para el despliegue deben definirse los destinos reales, la conectividad, la configuración de Microsoft Entra ID y las reglas de seguridad. **La presencia de estos archivos no confirma por sí sola una publicación activa en AWS**.

## Comandos del proyecto

```bash
npm ci
npm run build
```

Para desarrollo local existe `npx ng serve --proxy-config proxy.conf.json`, pero la configuración oficial de publicación depende del despliegue de Nginx y de los servicios AWS.

## Mantenimiento

Actualizar esta documentación cuando cambien las rutas, mecanismos de autenticación, integración con Webpay o infraestructura de publicación. No incluir secretos ni credenciales en el repositorio.
