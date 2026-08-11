# Modelo de datos

## Lo que existe

`servidor/InventarioAPI/Data/InventarioContext.cs`. Cinco entidades:

```
Inventario 1──n Producto 1──1 ProductoImagen
                    │
                    └──n MovimientoStock

Usuario (suelto)
```

### Inventario
Catálogos independientes: negocios, almacenes o temporadas que no deben mezclarse.
Nombre **único** — dos iguales serían indistinguibles en la lista de la app.

### Producto
Pertenece a uno y solo un inventario. Deliberadamente ligero: la foto vive aparte.

Decisiones que están en los índices y conviene no deshacer:

- **Código de barras único por inventario, no global** (índice filtrado sobre
  `InventarioId + Codigo`). El mismo artículo puede estar de alta en dos almacenes.
  Filtrado porque los productos sin código son legítimos y pueden ser muchos.
- **`OnDelete(Restrict)` hacia Inventario**, no Cascade: borrar un inventario por
  error no puede llevarse por delante todos sus productos sin que nadie lo confirme.
- Índice sobre `FechaModificacion` — la firma de versión es un `MAX` de esa columna.
- `Unidad` guarda el **código** (`PIEZA`, `CAJA`, `KILO`), no el nombre traducido:
  guardar el nombre ataría los datos a un idioma.

### ProductoImagen
Tabla aparte para que listar el inventario no arrastre megabytes. `Version` es la
huella del contenido y hace de ETag y de clave de caché. Cascade desde Producto.

### MovimientoStock
De dónde salió, a dónde llegó, cuándo y quién. **No es un kardex contable**:
responde a "aquí faltan tres, ¿quién los movió?". Índice por `ProductoId + Fecha`.

### Usuario
Nombre único, rol `Admin`/`Usuario`. **Contraseña en texto plano** — ver deudas en
`docs/arquitectura.md`.

## Lo que hay que añadir

Nada de lo anterior cambia. Encima van:

| Entidad | Para qué | Nota |
|---|---|---|
| `Venta` + `VentaLinea` | Punto de venta | Cada línea genera un `MovimientoStock` con nota "Venta" |
| `Cliente` | Fiado, apartados, historial | Opcional en la venta: la mayoría son al contado |
| `Proveedor` | A quién se le compra | |
| `Compra` + `CompraLinea` | Recepción de mercancía y **costo** | |
| `Producto.Costo` | Precio de compra | Un campo, no una entidad |
| `CorteCaja` | Apertura, cierre, arqueo | |
| `Ajuste` + `AjusteLinea` | El conteo de la app, hecho documento | Une las dos piezas |
| `Usuario.Permisos` | Más allá de admin/usuario | |

### Por qué `Producto.Costo` no es opcional

Sin costo no hay margen, y sin margen los reportes no dicen nada que el dueño no
sepa ya. Es el campo que convierte "cuánto vendí" en "cuánto gané".

### Por qué `Ajuste` es una entidad y no un movimiento suelto

El conteo de la app hoy calcula descuadres y muere ahí. Como documento, tiene autor,
fecha, estado (propuesto / aprobado / rechazado) y sus líneas. El almacenista
propone desde el teléfono; el dueño aprueba desde el central, y **solo entonces** se
escriben los `MovimientoStock`.

### Ventas y stock

Una venta **no** escribe el stock a mano: genera movimientos, igual que cualquier
otro cambio. Así el historial de un producto sigue siendo la única fuente de verdad
sobre por qué su existencia es la que es.

## Migraciones

EF Core, en `servidor/InventarioAPI/Migrations/`. La historia hasta hoy:

```
Inicial → AgregarPapelera → AgregarUsuarios → base64
       → ImagenesAparteYVersionado → HistorialDeExistencias
       → VentasEnMovimientos → UnidadDeMedida → QuitarVentas
       → VariosInventarios
```

`VentasEnMovimientos` y `QuitarVentas` son el intento de ventas en la app que se
retiró por no ser funcional en el móvil. La fase 2 retoma esa idea del lado del
central.

La app versiona en paralelo su esquema Room en `movil/app/schemas/`, para que un
diff enseñe si un cambio de entidad rompe la base ya instalada en los teléfonos.
