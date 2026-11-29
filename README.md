# Menú de Cafetería — Ionic + Angular

Aplicación móvil de menú para una cafetería, desarrollada como proyecto final de la asignatura Programación VI. Permite explorar productos por categoría, agregar productos a un pedido, modificar cantidades, consultar el total y visualizar información de las sucursales.

## Integrante

- **Alan Rene Rojas Diaz**
- **Carrera:** Ingeniería Informática
- **Curso:** Cuarto curso
- **Asignatura:** Programación VI

## Tema del proyecto

**Tema 9: Menú de restaurante o cafetería.**

La aplicación cuenta con tres pestañas principales: **Menú, Pedido y Sucursales**.

## Funcionalidades

### Menú
- Visualización de productos organizados por categorías.
- Filtrado dinámico mediante `ion-segment`.
- Tarjetas de productos con nombre, descripción y precio.
- Identificación de productos no disponibles mediante `ion-badge` con la etiqueta "Agotado".
- Indicador de carga con `ion-spinner`.
- Mensaje de error y opción para reintentar la carga de datos.
- Posibilidad de agregar productos disponibles al pedido.

### Pedido
- Incorporación de productos desde la pestaña Menú.
- Incremento y disminución de cantidades mediante botones `+` y `−`.
- Cálculo automático de subtotales y del total a pagar.
- Contador de unidades en la pestaña Pedido.
- Confirmación del pedido mediante `ion-alert`.

### Sucursales
- Visualización de las tres sucursales disponibles.
- Información de dirección, ciudad, horario y teléfono.
- Secciones desplegables mediante `ion-accordion`.
- Botón para realizar llamadas telefónicas a cada sucursal.

## Fuente de datos

La aplicación utiliza un archivo JSON local como fuente de datos:

`src/assets/data/menu.json`

El archivo contiene tres secciones:

- `categorias`: categorías disponibles para organizar los productos.
- `productos`: información de los productos, precios, descripciones y disponibilidad.
- `sucursales`: información de las sucursales, direcciones, horarios y teléfonos.

La URL del archivo JSON se configura mediante la propiedad `urlMenu` en los archivos de entorno de Angular (`environment.ts`, `environment.development.ts` y `environment.prod.ts`).

El servicio `MenuServicio` utiliza `HttpClient` para realizar la solicitud HTTP y `Observable` como tipo de retorno.

## Tecnologías utilizadas

- **Ionic Framework:** componentes e interfaz de la aplicación.
- **Angular:** estructura, componentes, rutas y lógica de la aplicación.
- **Angular Signals:** gestión reactiva del estado del pedido.
- **TypeScript:** desarrollo y tipado de la aplicación.
- **SCSS:** estilos y presentación visual.
- **Capacitor:** integración y compilación para Android.
- **Git y GitHub:** control de versiones y alojamiento del repositorio.

## Versiones principales

Las versiones declaradas en las dependencias del proyecto son:

| Tecnología | Versión |
|---|---|
| Angular | 22.2.6 |
| Angular CLI | 22.2.7 |
| Ionic Angular | 9.0.0 |
| Capacitor Core | 8.6.2 |
| Capacitor CLI | 8.6.2 |
| Capacitor Android | 8.6.x |
| TypeScript | 6.0.x |

**Requisitos generales:** Node.js y npm en versiones compatibles con Angular CLI 22. Para generar la aplicación Android también se necesita Android Studio, el SDK de Android y JDK 21.

## Estructura del proyecto

```text
src/
├── app/
│   ├── modelos/           # Interfaces y modelos TypeScript
│   ├── servicios/         # MenuServicio y PedidoServicio
│   ├── paginas/
│   │   ├── menu/          # Pantalla del menú
│   │   ├── pedido/        # Pantalla del pedido
│   │   └── sucursales/    # Pantalla de sucursales
│   ├── tabs/              # Barra de navegación por pestañas
│   └── utilidades/        # Funciones auxiliares de formato
├── assets/
│   └── data/
│       └── menu.json     # Datos locales del menú
├── environments/          # Configuración de entornos
├── main.ts
└── theme/                 # Variables y tema visual

android/                   # Proyecto nativo Android generado con Capacitor
capacitor.config.ts        # Configuración de Capacitor
angular.json               # Configuración de Angular
package.json               # Dependencias y scripts
```

## Cómo clonar y ejecutar el proyecto

### 1. Clonar el repositorio

```bash
git clone https://github.com/DobleA666/Menud_de_restaurante-cafeteria.git menu-restaurante
cd menu-restaurante
```

### 2. Instalar las dependencias

```bash
npm install
```

### 3. Instalar Ionic CLI

Si todavía no tienes Ionic CLI instalado globalmente:

```bash
npm install -g @ionic/cli
```

### 4. Ejecutar la aplicación

```bash
ionic serve
```
La aplicación estará disponible en:

`http://localhost:4200`

También puedes utilizar el script de inicio configurado en `package.json`:

```bash
npm start
```
La aplicación estará disponible en:

`http://localhost:4200`

## Cómo generar el APK para Android

### Requisitos

- Android Studio.
- Android SDK.
- JDK 21.
- Dependencias del proyecto instaladas.

### 1. Compilar la aplicación web

Desde la raíz del proyecto, ejecutar:

```bash
npm run build
```

### 2. Sincronizar con Capacitor

```bash
npx cap sync android
```

### 3. Abrir el proyecto Android

```bash
npx cap open android
```

### 4. Generar el APK desde Android Studio

En Android Studio, seleccionar:

**Build → Build Bundle(s) / APK(s) → Build APK(s)**

Una vez finalizada la compilación, el APK de depuración se encontrará en:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

### Descarga del APK

Si se encuentra publicado, el APK también puede descargarse desde la sección [Releases del repositorio](https://github.com/DobleA666/Menud_de_restaurante-cafeteria/releases).

La aplicación fue probada en dispositivos físicos con **Android 9 y Android 16**.

## Capturas de pantalla

| Menú | Pedido | Sucursales |
|---|---|---|
| ![Menú](capturas/menu.jpg) | ![Pedido](capturas/pedido.jpg) | ![Sucursales](capturas/sucursales.jpg) |

Mensaje de error con reintento:

![Error](capturas/error.jpg)

## Uso de inteligencia artificial

La descripción detallada de las herramientas utilizadas, los prompts principales y la distribución del trabajo entre IA y desarrollo propio se encuentra documentada en [IA.md](IA.md).