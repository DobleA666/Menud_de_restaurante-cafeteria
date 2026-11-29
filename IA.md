# Declaración de uso de IA

## Herramienta utilizada

- **Claude** (Anthropic), mediante la interfaz de chat.

## Tecnología declarada del proyecto

La tecnología real utilizada y declarada en el proyecto es:

- **Ionic CLI** para la creación y estructura del proyecto.
- **Ionic/Angular** para las vistas, rutas, pestañas y componentes.
- **`provideHttpClient`** para la lectura de datos.
- **`menu.json`** como fuente de datos de prueba.
- **Archivos `environment`** para la configuración de la URL del menú.
- **Capacitor** para la integración nativa.
- **Android Studio** para la generación del `app-debug.apk`.
- **`npm run build`** como verificación de compilación.
- **`ionic serve`** para pruebas funcionales en el navegador.
- **Git y commits progresivos** para el control de versiones.
- Pruebas en dos dispositivos reales: **Android 9** y **Android 16**.

## Prompts principales

| N.º | Prompt (resumen) | Resultado y uso aplicado |
|---|---|---|
| 1 | “Genera un archivo JSON en español con productos de cafetería, platos, postres y 3 sucursales con horarios y direcciones” | Estructura completa de datos ficticios para `src/assets/data/menu.json`. |
| 2 | “Genera las reglas CSS/SCSS para dar diseño a tarjetas `ion-card`, badges y alinear botones `+` / `−` en Ionic” | Estilos aplicados en los archivos `.scss` de las pestañas y el carrito de pedidos. |
| 3 | “Ayúdame con la lógica reactiva para actualizar las cantidades y calcular el total acumulado en `PedidoServicio`” | La IA sugirió inicialmente un enfoque basado en RxJS (`BehaviorSubject`), pero se adaptó e implementó finalmente utilizando **Angular Signals** (`signal()` y `computed()`) para mantener el estado reactivo del carrito. |
| 4 | “¿Cómo estructurar el manejo de errores HTTP y el filtro por categorías en el componente de Menú?” | Se consultó el uso de `catchError`, pero **no quedó incorporado** en el código final. El filtrado dinámico se implementó mediante **`computed()`** reaccionando al evento **`ionChange`** de `ion-segment`. |
| 5 | “Error `TS2339`: Property `urlMenu` does not exist on type en Angular al compilar con `npm run build`” | Orientación para tipar y sincronizar las propiedades en `environment.ts` y `environment.prod.ts`. |
| 6 | “Comandos actuales para empaquetar una app Ionic Angular con Capacitor hacia Android sin usar Cordova” | Referencia de comandos (`npx cap add android`, `npx cap sync`) y configuración base de `capacitor.config.ts`. |

## Distribución del desarrollo: IA vs. desarrollo propio

| Archivo o carpeta | Origen | Detalle de intervención y modificaciones manuales |
|---|---|---|
| `src/assets/data/menu.json` | **Generado con IA** | El contenido JSON fue generado con IA. Revisé manualmente la estructura y las rutas de las imágenes locales. |
| `src/app/paginas/**/*.scss` | **Generado con IA** | Las hojas de estilo de las vistas fueron generadas con IA y ajustadas visualmente en el navegador. |
| `src/app/servicios/*.ts` | **Desarrollo mixto (IA + propio)** | Implementé manualmente la estructura de `MenuServicio` y `PedidoServicio`. En MenuServicio utilicé HttpClient para realizar la solicitud HTTP y Observable como tipo de retorno, obteniendo la URL desde los archivos environment. En `PedidoServicio` adapté la lógica reactiva del carrito utilizando Angular Signals (`signal`, `computed`, `update` y `set`), tomando como referencia conceptual las sugerencias de IA. Descarté propuestas que no quedaron incorporadas, como BehaviorSubject y catchError.
| `src/app/paginas/**/*.ts` | **Desarrollo mixto (IA + propio)** | Desarrollé de forma propia el ciclo de vida `ngOnInit`, la gestión de estados de carga (`ion-spinner`) y error, y la vinculación de eventos. Recibí apoyo puntual de IA para estructurar el filtrado reactivo mediante **`computed()`** conectado al evento **`ionChange`** de `ion-segment`, y para la configuración del objeto de opciones de `ion-alert`. |
| `src/app/paginas/**/*.html` y `src/app/tabs/**` | **Desarrollo propio** | Creación del proyecto con Ionic CLI, configuración de rutas (`tabs.routes.ts`), renombrado de las 3 pestañas (*Menú*, *Pedido*, *Sucursales*), selección de íconos y maquetación completa de las plantillas HTML con componentes Ionic y flujo de control moderno de Angular (`@for`, `@if`). |
| `src/app/modelos/*.ts` y `src/app/utilidades/formato.util.ts` | **Desarrollo propio** | Definición manual de las interfaces TypeScript en español (`DatosMenu`, `ProductoMenu`, `ItemPedido`, `Sucursal`) y funciones auxiliares de formato. |
| `src/main.ts`, `src/environments/*.ts` y `capacitor.config.ts` | **Desarrollo propio con consulta puntual** | Configuración de `provideHttpClient()`, resolución del error `TS2339` en los archivos `environment` y ajuste de parámetros nativos en Capacitor. |
| `android/` | **CLI / configuración propia** | Generado mediante Capacitor CLI (`npx cap add android`) y compilado manualmente desde Android Studio para obtener `app-debug.apk`. |

## Trabajo realizado por mí

**Planificación y decisiones**
- Elegí el tema 9 (menú de restaurante o cafetería) y decidí realizar el proyecto de forma individual.

**Desarrollo y verificación**

- Inicialicé el proyecto utilizando Ionic CLI y posteriormente organicé y adapté su estructura, creando las carpetas correspondientes a modelos, servicios, páginas y utilidades. Gestioné el control de versiones mediante commits progresivos y descriptivos.
- Maqueté íntegramente las vistas HTML de las tres pestañas, integrando componentes nativos de Ionic (`ion-segment`, `ion-card`, `ion-button`, `ion-badge`, `ion-accordion`, `ion-alert`, `ion-spinner`) con la sintaxis moderna de control de flujo de Angular (`@for` y `@if`) y vinculación de eventos (`ionChange`, `click`).
- Desarrollé la arquitectura base de los servicios, el tipado estricto en español y la lógica de estado reactivo basada en Angular Signals.
- Compilé con `npm run build` durante el desarrollo, después de los principales avances, y probé la aplicación con `ionic serve`. Confirmé que las tres pestañas navegaban sin errores y que los datos del JSON se recibían correctamente durante las pruebas. Para esta verificación utilicé temporalmente `console.log()`, que posteriormente no quedó incorporado en el código final.
- Detecté un error de compilación (`TS2339`: la propiedad `urlMenu` no existía en `environment`), lo reporté con el mensaje completo, apliqué la corrección en los archivos correspondientes de `environments` y verifiqué que el proceso de compilación volviera a completarse correctamente.

**Control de versiones**
- Mantuve commits progresivos por módulo funcional y revisé el estado con `git status`.
- Identifiqué que las carpetas `tab1`, `tab2` y `tab3` habían quedado eliminadas sin confirmar, y las confirmé en un commit propio para dejar el repositorio limpio.
- Verifiqué que `android/` se subiera sin carpetas de compilación.

**Compilación nativa**
- Configuré Android Studio, generé el `app-debug.apk` y lo instalé y probé en dos dispositivos reales, uno con Android 9 y otro con Android 16. Funcionó correctamente en ambos.