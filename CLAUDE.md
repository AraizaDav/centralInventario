# Tu Inventario

Suite de gestión de inventario y ventas para negocios pequeños. Dos piezas sobre un
mismo servidor:

- **Tu Inventario Central** — la PC del mostrador. Vende, compra, reporta y manda.
- **Tu Inventario** (Android) — el piso y el almacén. Cuenta, recibe y consulta.

La regla que decide dónde va cada función: **cada una vive donde está el cuerpo del
usuario cuando la necesita.** El cajero está de pie con teclado e impresora; el
almacenista camina entre estantes con una mano ocupada. No son el mismo momento.

Corolario que no se negocia: **la app no vende.** Un punto de venta sin cajón, sin
impresora y sin teclado es peor experiencia, y el foco es lo que hace vendible al
conjunto.

## Estructura

```
central/
├─ movil/      app Android (Java) — repo git propio
├─ servidor/   API + web del central (.NET) — repo git propio
└─ docs/       arquitectura, plan, contrato de API, modelo de datos
```

No crear un repo git en esta raíz: anidaría los dos existentes y git ignoraría su
contenido.

## Stack

| Pieza | Qué es |
|---|---|
| `movil/` | Android, **Java** (no Kotlin), minSdk 24, viewBinding, Room, Retrofit, Glide |
| `servidor/` | ASP.NET Core **.NET 10**, EF Core 10, SQL Server, Swagger |

El servidor es **un solo proyecto** que sirve a la vez la API REST (`/api/...`, para
la app) y la interfaz Blazor Server (`/`, el central). Una instalación, un puerto,
una base de datos, en la PC del negocio.

## Comandos

```bash
# app
cd movil && ./gradlew.bat assembleDebug        # compilar
cd movil && ./gradlew.bat testDebugUnitTest    # tests

# servidor
cd servidor && dotnet build
cd servidor && dotnet run --project InventarioAPI
```

## Cómo se trabaja aquí

- **No hacer commits.** Al terminar un cambio, avisar y dar el comando; David lo
  confirma él.
- **No usar el emulador de Android**: consume demasiados recursos. Verificar
  compilando, y David prueba en su dispositivo.
- **Construir por fases y no dar nada por hecho.** David prueba cada parte antes de
  seguir. Reportar lo que está verificado y lo que no, sin adornar.
- La seguridad (hash de contraseñas, autenticación real) está **deliberadamente
  fuera de alcance** por ahora, por decisión de David. No añadirla sin que la pida;
  sí mencionarla si va a vender el sistema.

## Convenciones de código

Se respetan en las dos piezas, y son bastante estrictas:

- **Todo en español**: clases, métodos, variables, tablas, endpoints. `Producto`,
  `enPapelera`, `obtenerVersion`. No mezclar idiomas.
- **Los comentarios explican el porqué, no el qué.** El estilo dominante documenta
  la decisión y lo que se descartó: *"Restrict y no Cascade a propósito: borrar un
  inventario por error no puede llevarse por delante sus productos"*. Un comentario
  que repite lo que dice el código sobra.
- **Comentarios de código sin acentos** (`asi`, `proposito`, `cache`); los textos
  que ve el usuario —`strings.xml`, mensajes de la API— **sí los llevan**.
- Java: clases `final` e inmutables cuando pueden serlo, `@Nullable` explícito,
  getters que nunca devuelven null en `String` (devuelven `""`).
- C#: `record` para los DTOs, comentarios `<summary>` en lo público.
- Nada de identificadores derivados a mano de otros: el authority del FileProvider
  sale de `${applicationId}` y de `BuildConfig.APPLICATION_ID`, no escrito dos veces.

## Documentos

- `docs/arquitectura.md` — cómo encajan las piezas y por qué así
- `docs/plan.md` — fases de construcción, en orden
- `docs/api.md` — contrato REST actual, endpoint por endpoint
- `docs/modelo-datos.md` — entidades de hoy y las que faltan
