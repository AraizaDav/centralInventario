# Plan de construcción

Por fases, y cada una se prueba antes de pasar a la siguiente. La columna que
importa no es "qué código se escribe", sino **cómo sabe David que funciona**.

---

## Fase 0 — Cimientos · completa

- [x] Carpeta `central/` con `movil/` y `servidor/`
- [x] App clonada del original, que sigue intacto en
      `AndroidStudioProjects/TuInventarioMovil`
- [x] Identidad propia de la app: `applicationId = araiza.david.tuinventario`,
      nombre "Tu Inventario", authority del FileProvider derivada del
      `applicationId` para que ambas apps convivan en el mismo teléfono
- [x] `repo_inventario` (un proyecto Android que había quedado anidado) fuera del
      clon
- [x] `CLAUDE.md` y `docs/`
- [x] Repos en GitHub, los dos bajo la cuenta `AraizaDav`: la app en
      `sistemaAppInventario` y el servidor en `InventarioAPI`. Al clon se le había
      quitado el remote a propósito, para que un push distraído no sobrescribiera el
      repo de la app original
- [x] Esta documentación, en su propio repo: `central/` versiona solo `docs/` y
      `CLAUDE.md`, e ignora `movil/` y `servidor/` para no anidar repos

**Probado:** las dos piezas compilan (`app-debug.apk` 8.9 MB; API sin errores ni
advertencias), y el manifest fusionado confirma la identidad nueva.

---

## Fase 1 — Blazor dentro del servidor

Meter la interfaz web en el proyecto que ya existe, sin tocar la API. Login,
catálogo de productos e inventarios: leer y editar **lo que ya hay**.

**Prueba:** abrir el navegador en la PC y ver, y editar, los productos de siempre —
y que la app siga funcionando exactamente igual que antes.

Aquí también se decide la dirección del servidor: `API_BASE_URL` deja de apuntar al
devtunnel y pasa a ser la IP local de la PC.

---

## Fase 2 — Ventas · aquí ya hay producto

`Venta`, `VentaLinea`, `Producto.Costo`, el **punto de venta** y el corte de caja.

Cobrar por código de barras, calcular cambio, cerrar el día.

**Prueba:** cobrar un producto en la PC y ver que **el stock baja solo en la app**,
con su línea en el historial. Ese momento es el que demuestra que la suite es una
sola cosa y no dos programas sueltos.

Al terminar esta fase ya hay algo vendible. Todo lo demás suma.

---

## Fase 3 — Compras y reportes

Proveedores, órdenes de compra, recepción de mercancía con costos. Reportes: ventas
por día, producto y hora; ganancia; productos muertos; rotación; valor del
inventario. Impresión de tickets y etiquetas.

**Prueba:** registrar una compra y ver el margen real en el reporte.

---

## Fase 4 — La app se reenfoca

`Ajuste` en la API, y del lado Android: el conteo pasa a **proponer un ajuste**,
recepción escaneando contra la orden de compra, consulta rápida de precio y stock,
panel del dueño con las ventas del día.

La app **no se reescribe**: el conteo, el escáner, Room y la sincronización se
conservan enteros. Cambia a dónde llega lo que produce.

**Prueba:** contar en el teléfono, aprobar en la PC, y que el stock cuadre.

---

## Fase 5 — Producto

Instalador para la PC del cliente, respaldos automáticos, varias terminales contra
el mismo servidor. Aquí es donde toca revisar lo aplazado: contraseñas hasheadas y
autenticación de verdad.

---

## Fuera de alcance, por ahora

- **Vender desde la app.** Ver `docs/arquitectura.md`: ya se intentó y se retiró con
  buen criterio.
- **Nube.** El servidor vive en la PC del negocio. Un híbrido con respaldo remoto es
  concebible más adelante, pero no antes de la fase 5.
- **Seguridad**, por decisión explícita de David mientras el sistema no salga a
  producción.
