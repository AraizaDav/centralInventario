# Contrato REST actual

Estado a día de hoy, tal como lo sirve `servidor/` y lo consume
`movil/.../data/api/ApiService.java`. **Este documento y ese archivo tienen que
cambiar juntos**: son los dos lados del mismo contrato.

JSON en camelCase. Sin autenticación: no hay tokens ni cabeceras de sesión.

## Productos

| Verbo | Ruta | Devuelve |
|---|---|---|
| GET | `/api/productos/version?inventario=1` | `VersionDto` |
| GET | `/api/productos?inventario=1&pagina=1&tamano=200` | `PaginaDto<ProductoDto>` |
| GET | `/api/productos/papelera?inventario=1&...` | `PaginaDto<ProductoDto>` |
| GET | `/api/productos/{id}` | `ProductoDto` |
| GET | `/api/productos/{id}/imagen` | bytes + ETag |
| GET | `/api/productos/{id}/movimientos?limite=30` | `MovimientoDto[]` |
| POST | `/api/productos` | `ProductoDto` (201) |
| PUT | `/api/productos/{id}` | `ProductoDto` |
| PUT | `/api/productos/MoverAPapelera/{id}` | 204 |
| PUT | `/api/productos/Restaurar/{id}` | 204 |
| DELETE | `/api/productos/Definitivo/{id}` | 204 |

Límites: `tamano` se recorta a 500 (200 por defecto); `limite` de movimientos, a 200
(30 por defecto). Si no se manda `inventario`, el servidor resuelve uno por defecto.

### La firma de versión

`GET /api/productos/version` es el endpoint más consultado del sistema: el sondeo de
la app lo llama cada pocos segundos y **solo descarga la lista si la firma cambió**.

```
firma = "{ticks del MAX(FechaModificacion)}:{total de productos}"
```

El total va dentro **a propósito**: un borrado definitivo *baja* el máximo de
`FechaModificacion` en lugar de subirlo, y sin el conteo el cliente no se enteraría
de que algo desapareció.

Inventario vacío → `{"firma":"0:0","activos":0,"enPapelera":0}`.

### Imágenes

No viajan en el JSON del listado. `ProductoDto` solo dice `tieneImagen` y
`imagenVersion`; los bytes se piden aparte a `/imagen`, que responde con `ETag` y
`Cache-Control: immutable`. Si el cliente ya la tiene, recibe **304 sin cuerpo**.

La clave de caché del cliente es `{id}:{imagenVersion}`: mientras la foto no cambie,
la clave tampoco, y Glide la sirve de disco.

### Crear y editar

`ProductoRequest` lleva dos campos que no son obvios:

- **`cambiarImagen`** — si es `false`, la foto guardada **se deja intacta**. Existe
  porque el PUT escribía la entidad entera, así que editar el precio sin reenviar la
  imagen la borraba sin avisar. Con `cambiarImagen: true` e `imagenBase64` vacío, se
  quita.
- **`rowVersion`** — la versión que el cliente creía tener. Si no coincide con la de
  la fila, responde **409** en vez de pisar el cambio ajeno.

`usuario` y `nota` alimentan el historial de existencias. Solo los cambios de stock
generan movimiento: corregir el nombre o la foto no, o el historial sería ilegible.

### Códigos

- **400** — nombre vacío, código de barras duplicado en ese inventario, unidad no
  válida, `rowVersion` con formato incorrecto
- **404** — producto o inventario inexistente
- **409** — edición simultánea (`rowVersion` desfasada)

## Inventarios

| Verbo | Ruta | Devuelve |
|---|---|---|
| GET | `/api/inventarios` | `InventarioDto[]` |
| GET | `/api/inventarios/{id}` | `InventarioDto` |
| POST | `/api/inventarios` | `InventarioDto` (201) |
| PUT | `/api/inventarios/{id}` | 204 |
| DELETE | `/api/inventarios/{id}` | 204 |

El nombre es único. Dos reglas al borrar, ambas devuelven **409**: no se puede
borrar un inventario **con productos dentro**, ni **el último que quede**.

## Usuarios

| Verbo | Ruta | Devuelve |
|---|---|---|
| POST | `/api/usuarios/login` | `{ usuario, rol }` |

**200** entra, **401** es contraseña incorrecta. El acceso se decide por el código
HTTP, no por ningún campo del cuerpo. Roles: `Admin` y `Usuario` — la app los parsea
de forma tolerante, porque históricamente han llegado también como
`Administrador`/`User`.

Sembrados por migración: `admin/admin` y `user/user`, en texto plano.

## Lo que falta añadir

Ventas, clientes, proveedores, compras, cortes de caja y ajustes. Ver
`docs/modelo-datos.md` y `docs/plan.md`.

Al añadirlos, la regla se mantiene: **lo que la app necesite pasa por REST; lo que
solo use el central va directo por EF Core**, sin inventar endpoints que nadie
llama.
