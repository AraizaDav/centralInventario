# Arquitectura

## De dónde viene esto

"Tu Inventario Móvil" era una app Android contra una API REST. Funciona, pero un
inventario a secas no se vende: hay apps gratis que lo hacen. Lo que sí se vende es
un inventario **que se descuenta solo al vender y que al final del día dice cuánto
se ganó**.

El giro es ese, y la base ya estaba puesta: `MovimientoStock` es un kardex a medio
hacer, así que una venta no es más que un movimiento con precio.

Hubo un intento previo de meter ventas en la app (migraciones `VentasEnMovimientos`
y, tres días después, `QuitarVentas`). Se retiró porque **no resultaba funcional en
el móvil**, y ese juicio era correcto: vender de pie en un mostrador, con lector,
cajón e impresora, es trabajo de PC. Las ventas vuelven en la fase 2, pero del lado
del central.

## La forma

Un solo proyecto .NET, instalado en la PC del negocio, que sirve dos cosas a la vez:

```
              PC del negocio (Windows)
        ┌────────────────────────────────────┐
        │  servidor/ (.NET 10)               │
        │   ├─ /          → Blazor Server    │──► navegador: el central
        │   └─ /api/...   → REST             │──► Wi-Fi local: la app
        │            ↓ EF Core               │
        │        SQL Server                  │
        └────────────────────────────────────┘
```

### Por qué un solo proyecto y no dos

Separar API y central en dos proyectos obligaría a mantener un contrato entre ellos
y a arrancar dos procesos. Con uno solo: los componentes Blazor hablan con EF Core
**directamente**, sin dar la vuelta por HTTP, y el negocio instala una sola cosa.

La API REST sigue existiendo tal cual porque la app **sí** la necesita.

### Por qué Blazor Server y no WebAssembly

En una PC local, WASM solo añadiría descarga inicial y una capa HTTP intermedia para
llegar a una base de datos que está en la misma máquina. Server arranca al instante
y usa EF Core directo.

### Por qué el servidor vive en la PC del negocio

Sin renta mensual y sin depender de internet: para un negocio pequeño eso es un
argumento de venta, no un detalle técnico. La app ya tiene la URL del servidor
configurable, así que apunta a la IP local de esa PC.

Requisito operativo: **esa PC necesita IP fija en el Wi-Fi del negocio**, o la app
perderá el servidor cuando el router reasigne direcciones.

### Por qué .NET y no Spring Boot

La API que ya funciona es ASP.NET Core. Reescribirla en Spring no aportaría nada y
metería un tercer lenguaje. Así quedan dos: **C# en el servidor, Java en la app.**

## Reparto de funciones

**Central (Blazor, en el mostrador)** — punto de venta con lector, corte de caja,
compras y recepción con costos, catálogo masivo con edición en tabla e importación
desde Excel, reportes (ventas por día/producto/hora, ganancia, productos muertos,
rotación, valor del inventario), impresión de tickets y etiquetas, aprobación de
ajustes, usuarios y permisos, respaldos.

**App (Android, en el piso)** — conteo físico que **propone un ajuste**, recepción
escaneando contra la orden de compra, consulta rápida de precio y stock, alta rápida
con foto, alertas de stock bajo, panel del dueño con las ventas del día. Y todo lo
que ya hace, **sin conexión**.

### La pieza que une las dos

`Ajuste`. Hoy el conteo de la app calcula descuadres y ahí muere. Con esta entidad,
el almacenista cuenta en el teléfono y **propone**; el dueño **aprueba** desde el
central. Ese ida y vuelta es la razón de que existan dos piezas y no una.

## Lo que ya está resuelto y no hay que rehacer

La app trae cosas que costaron y se conservan enteras:

- **Offline-first** con Room, y sincronización por firma de versión: el sondeo
  pregunta `GET api/productos/version` y solo descarga si la firma cambió.
- **Concurrencia optimista** con `RowVersion`: dos ediciones simultáneas dan 409 en
  vez de pisarse en silencio.
- **Imágenes fuera del JSON**, en tabla aparte, servidas con ETag y caché inmutable.
- **Conteo reanudable** con escáner, que sobrevive a cerrar la app.

## Deudas conocidas

- `[Timestamp] byte[] RowVersion` es **exclusivo de SQL Server**. Si algún día se
  cambia de motor —SQL Server Express pesa al instalarlo en la PC de un cliente—,
  ese campo hay que rehacerlo (en PostgreSQL sería `xmin`).
- Las contraseñas se guardan **en texto plano**, y el usuario de los movimientos es
  el que la app declara: vale como pista, no como prueba. Decisión consciente de
  David mientras el sistema no salga a producción.
- `API_BASE_URL` en `movil/app/build.gradle.kts` apunta a un devtunnel de
  desarrollo. Pasará a ser la IP local del servidor.
