# NavView Software 2026 — Toolbar, NavigationView y Fragments

Aplicación Android en Kotlin (Unidad 2 · Tema 8 de Aplicaciones Móviles, UTEQ) que implementa una navegación lateral clásica: una sola `Activity`, un `MaterialToolbar`, un `DrawerLayout` con `NavigationView` y varias pantallas intercambiables mediante `Fragment`s controlados por el Navigation Component.

## Funcionalidades

- **Menú lateral (drawer)** con cabecera personalizada (imagen institucional + foto de perfil con `CircleImageView`) y 7 destinos principales: Inicio, Clientes, Productos, Noticias UTEQ, Revistas UTEQ, Videos UTEQ y TikTok UTEQ.
- **MaterialToolbar** sincronizada con el `NavController` mediante `NavigationUI`: muestra el ícono de menú (☰) en los destinos principales y la flecha "Atrás" (↑) en destinos secundarios, además de actualizar el título automáticamente.
- **Navegación entre fragments** usando un `NavHostFragment` y un `nav_graph.xml` con un destino secundario (`Clientes → Detalle del cliente`) accesible mediante un botón.
- **Manejo del botón Atrás del sistema**:
  - Si el drawer está abierto, lo cierra primero (`OnBackPressedCallback`).
  - Si no, delega la navegación hacia atrás al back stack de Navigation.
- **Edge-to-edge** con `ViewCompat.setOnApplyWindowInsetsListener` para que el contenido no quede tapado por las barras del sistema.
- **Identidad visual por fragment**: cada destino tiene su propio color de fondo, ícono grande y descripción corta, para distinguir de un vistazo en qué sección de la app se está.

## Estructura del proyecto

| Ruta | Contenido |
| --- | --- |
| `app/src/main/java/.../MainActivity.kt` | Conexión de `DrawerLayout`, `MaterialToolbar`, `NavigationView` y `NavController` |
| `app/src/main/java/.../*Fragment.kt` | `HomeFragment`, `ClientesFragment`, `ProductosFragment`, `NoticiasFragment`, `RevistasFragment`, `VideosFragment`, `TikTokFragment`, `DetalleFragment` |
| `app/src/main/res/layout/activity_main.xml` | `DrawerLayout` con Toolbar + `NavHostFragment` + `NavigationView` |
| `app/src/main/res/layout/nav_header.xml` | Cabecera del menú lateral |
| `app/src/main/res/navigation/nav_graph.xml` | Destinos y acción `action_clientes_to_detalle` |
| `app/src/main/res/menu/drawer_menu.xml` | Opciones del menú lateral |

## Capturas de pantalla

Cada fragment tiene su propio color de fondo, ícono y descripción corta para distinguirse a simple vista.

| Inicio | Menú lateral | Clientes |
| :---: | :---: | :---: |
| ![Inicio](img/inicio.png) | ![Menú lateral](img/menu.png) | ![Clientes](img/clientes.png) |

| Detalle del cliente (flecha Up) | Productos | Noticias UTEQ |
| :---: | :---: | :---: |
| ![Detalle del cliente](img/detalle.png) | ![Productos](img/productos.png) | ![Noticias UTEQ](img/noticias.png) |

## Pruebas y verificación

- Compilación `debug`: `./gradlew assembleDebug`.
- Flujo verificado manualmente en emulador (`Medium Phone API 37`):
  1. Abrir la app → se muestra Inicio automáticamente.
  2. Abrir el menú ☰ → se ve la cabecera, los 7 destinos y la opción actual resaltada.
  3. Seleccionar cada destino del menú → cambia el fragment, el título de la Toolbar y la opción marcada.
  4. Clientes → Ver Detalles → aparece la flecha Up y el título "Detalle del cliente".
  5. Atrás / Up desde Detalle → regresa a Clientes.
  6. Con el drawer abierto, Atrás lo cierra antes de salir de la app.

## Referencias

- [NavigationUI y componentes de interfaz](https://developer.android.com/guide/navigation/integrations/ui)
- [Navigation y back stack](https://developer.android.com/guide/navigation/backstack)
- [Versiones de AndroidX Navigation](https://developer.android.com/jetpack/androidx/releases/navigation)
- [Material Components para Android Views](https://github.com/material-components/material-components-android/releases)
- [Versiones estables de AndroidX](https://developer.android.com/jetpack/androidx/versions/stable-channel)
