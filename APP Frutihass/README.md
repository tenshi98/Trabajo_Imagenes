# App FrutiHass 🥑🚀

<img src='https://raw.githubusercontent.com/tenshi98/Trabajo_Imagenes/main/APP%20Frutihass/src/presentacion.png' />

---

Aplicación móvil y web desarrollada en **Flutter** con **Clean Architecture** (Arquitectura Limpia) y patrón **Feature-First**. Diseñada para la gestión y seguimiento en campo de campañas agrícolas, sectores, fechas, partidas de cosecha y productos, incorporando navegación por mapa interactivo con enrutamiento vial (OSRM) y geolocalización GPS en tiempo real.

---

## 📋 Tabla de Contenidos

1. [Tecnologías Utilizadas](#-tecnologías-utilizadas)
2. [Características Principales](#-características-principales)
3. [Requisitos](#-requisitos)
4. [Configuración](#-configuración)
5. [Cómo Ejecutar el Proyecto](#-cómo-ejecutar-el-proyecto)
6. [Estructura de Carpetas Completa](#-estructura-de-carpetas-completa)
7. [Explicación de Módulos y Arquitectura](#-explicación-de-módulos-y-arquitectura)
8. [Solución de Problemas (Troubleshooting)](#-solución-de-problemas-troubleshooting)

---

## 🛠️ Tecnologías Utilizadas

* **Entorno Core**: [Flutter SDK](https://flutter.dev) (>= 3.0.0 < 4.0.0) y [Dart](https://dart.dev).
* **Arquitectura**: Clean Architecture + Feature First (Separación en Data, Domain y Presentation).
* **Gestión de Estado**: [Provider](https://pub.dev/packages/provider) para reactividad predecible del flujo de datos en la interfaz.
* **Enrutamiento**: [GoRouter](https://pub.dev/packages/go_router) con soporte declarativo, `ShellRoute` y guards para protección de sesión.
* **Cliente HTTP**: [Dio](https://pub.dev/packages/dio) configurado con interceptores para inyección automática de tokens JWT Bearer, logging estructurado y manejo centralizado de errores.
* **Mapas e Interacción Geográfica**:
  * [Flutter Map](https://pub.dev/packages/flutter_map): Visualización de mapas interactivos OpenStreetMap.
  * [Latlong2](https://pub.dev/packages/latlong2): Manipulación de coordenadas geográficas.
  * **OSRM (Open Source Routing Machine)**: Cálculo de rutas sobre red vial nativa entre la posición del usuario y la partida.
* **Geolocalización GPS**: [Geolocator](https://pub.dev/packages/geolocator) para la lectura de posición del dispositivo en tiempo real.
* **Almacenamiento Seguro**: [Flutter Secure Storage](https://pub.dev/packages/flutter_secure_storage) para la persistencia encriptada del token JWT, ID de usuario y perfil.
* **Integraciones**: [Url Launcher](https://pub.dev/packages/url_launcher) para llamadas telefónicas directas desde fichas de partidas.
* **Utilidades**: [Intl](https://pub.dev/packages/intl) para formateo de fechas y [Logger](https://pub.dev/packages/logger) para trazabilidad en consola.

---

## ✨ Características Principales

* **Filtro en Cascada de Campañas (4 Niveles)**:
  1. **Campaña**: Selección de la campaña activa.
  2. **Fecha**: Carga de las fechas de cosecha disponibles para la campaña.
  3. **Sector**: Selección de sector/fundo agrícola.
  4. **Partidas y Productos**: Carga final de las partidas asociadas y el detalle de sus productos cosechados.
* **Mapa Interactivo de Partidas & Enrutamiento**:
  * Visualización de marcadores de cada partida en el mapa según sus coordenadas GPS.
  * Rastreo de la ubicación GPS en tiempo real del usuario.
  * Trazado de ruta óptima por carreteras utilizando la API de OSRM.
  * Panel desplegable (*Bottom Sheet*) interactivo con detalle de productos, información del productor y botón de llamada rápida a teléfono de contacto.
* **Autenticación JWT Persistente**:
  * Inicio de sesión conectado al backend REST.
  * Guardado encriptado del token y datos de sesión (Nombre, Cargo, Ubicación).
  * Redirección automática de rutas protegidas al caducar o iniciar sesión.
* **Diseño Centralizado Verde Palta / Orgánico**:
  * Paleta de colores orgánicos y cálidos gestionada en `lib/ui_config.dart`.
  * Estados de carga personalizados (*Skeletons*), pantallas de estado vacío (*Empty State*) y manejo amigable de errores de red.

---

## 📌 Requisitos

* **Flutter SDK**: Versión `3.0.0` o superior instalada de forma global.
* **Dart SDK**: Incluido en el Flutter SDK.
* **Permisos de Dispositivo**:
  * **Android**: Permisos de ubicación (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`) y llamadas (`CALL_PHONE` o permisos de marcación) configurados en `AndroidManifest.xml`.
  * **iOS**: Permisos `NSLocationWhenInUseUsageDescription` configurados en `Info.plist`.

---

## 🛠️ Configuración

### 🎨 Paleta de Colores y Tokens UI (`lib/ui_config.dart`)
Toda la identidad de marca (Verde Palta `#40583B`, tonos cálidos, badges, botones e inputs) está centralizada en `UiConfig`. Modificar este archivo actualiza globalmente la apariencia de los componentes de la aplicación.

### 🌐 Endpoints y Red (`lib/core/network/dio_client.dart`)
Define la URL base de las peticiones HTTP y maneja la inyección automática del token de autenticación recuperado desde `StorageService`.

### 🗺️ Servicio de Rutas (`lib/core/services/route_service.dart`)
Gestor del servicio público OSRM para el trazado de rutas geográficas entre coordenadas GPS.

---

## 🚀 Cómo Ejecutar el Proyecto

* **Detectar dispositivos disponibles**:
  ```bash
  flutter devices
  ```

* **Ejecutar en modo Debug (Dispositivo por defecto)**:
  ```bash
  flutter run
  ```

* **Ejecutar en Google Chrome (Web)**:
  ```bash
  flutter run -d chrome
  ```

* **Compilar para Producción**:
  * **Android (APK)**: `flutter build apk --release`
  * **iOS**: `flutter build ipa --release`
  * **Web**: `flutter build web --release`

---

## 📁 Estructura de Carpetas Completa

```text
lib/
├── config.dart                               # Configuración global y tokens de terceros
├── ui_config.dart                            # Sistema de diseño, tokens de color y estilos UI
├── main.dart                                 # Punto de entrada de la app e inicialización de servicios
├── core/                                     # Módulos y servicios compartidos
│   ├── di/
│   │   └── app_shell.dart                    # Estructura base con NavigationBar inferior
│   ├── error/
│   │   └── failures.dart                     # Definición de fallos y excepciones personalizadas
│   ├── network/
│   │   └── dio_client.dart                   # Cliente HTTP Dio con interceptores JWT y logs
│   ├── router/
│   │   └── app_router.dart                   # Enrutador GoRouter con guardias de sesión
│   ├── services/
│   │   └── route_service.dart                # Servicio de enrutamiento vial OSRM
│   ├── storage/
│   │   └── storage_service.dart              # Persistencia encriptada de sesión y tokens
│   ├── theme/
│   │   ├── app_button_style.dart             # Estilos de botones primarios/secundarios
│   │   ├── app_text_button_style.dart        # Estilos de botones de texto
│   │   └── app_theme.dart                    # Configuración de tema global en Material 3
│   ├── utils/
│   │   ├── date_formatter.dart               # Utilidad para formateo de fechas
│   │   └── logger.dart                       # Logger para depuración estructurada en consola
│   └── widgets/
│       ├── campaign_card.dart                # Tarjeta visual de Campaña
│       ├── date_card.dart                    # Tarjeta visual de Fecha de campaña
│       ├── sector_card.dart                  # Tarjeta visual de Sector
│       ├── partida_card.dart                 # Tarjeta detallada de Partida y sus productos
│       ├── skeleton_card.dart                # Tarjeta con efecto Shimmer para pantallas de carga
│       ├── empty_state.dart                  # Widget para listas sin resultados
│       └── error_state.dart                  # Widget para estados de error con opción a reintentar
└── features/                                 # Módulos de negocio (Clean Architecture)
    ├── auth/                                 # MÓDULO DE AUTENTICACIÓN
    │   ├── data/
    │   │   ├── datasources/auth_remote_data_source.dart
    │   │   ├── models/auth_model.dart
    │   │   └── repositories/auth_repository_impl.dart
    │   ├── domain/
    │   │   ├── entities/auth_entity.dart
    │   │   ├── repositories/auth_repository.dart
    │   │   └── usecases/auth_usecases.dart
    │   └── presentation/
    │       ├── providers/auth_provider.dart
    │       └── screens/login_screen.dart
    ├── home/                                 # MÓDULO HOME / INICIO
    │   └── presentation/
    │       └── screens/home_screen.dart
    ├── profile/                              # MÓDULO DE PERFIL DE USUARIO
    │   └── presentation/
    │       └── screens/profile_screen.dart
    └── campanas/                             # MÓDULO DE CAMPAÑAS AGRÍCOLAS Y NAVEGACIÓN
        ├── data/
        │   ├── datasources/services/campanas_service.dart
        │   ├── models/campana_model.dart
        │   ├── models/fecha_campana_model.dart
        │   ├── models/sector_campana_model.dart
        │   ├── models/partida_model.dart
        │   └── repositories/campanas_repository_impl.dart
        ├── domain/
        │   ├── entities/campana_entity.dart
        │   ├── entities/fecha_campana_entity.dart
        │   ├── entities/sector_campana_entity.dart
        │   ├── entities/partida_entity.dart
        │   ├── repositories/campanas_repository.dart
        │   └── usecases/campanas_usecases.dart
        └── presentation/
            ├── controllers/campanas_provider.dart
            └── pages/
                ├── campanas_page.dart        # Selección en cascada de Campaña -> Fecha -> Sector
                └── partidas_productos_page.dart # Mapa interactivo + Lista de partidas y productos
```

---

## 📖 Explicación de Módulos y Arquitectura

### 🟢 Módulo Core
* **`di/app_shell.dart`**: Utiliza `ShellRoute` de GoRouter para ofrecer una navegación persistente mediante una barra inferior (*NavigationBar*) entre **Inicio**, **Campañas** y **Perfil**.
* **`network/dio_client.dart`**: Cliente HTTP que gestiona la inyección del token `Bearer` de forma transparente a través del interceptor `_AuthInterceptor`, registrando además las peticiones con `_LoggingInterceptor`.
* **`services/route_service.dart`**: Conecta con el API de OSRM para convertir pares de coordenadas GPS (origen/destino) en polígonos de ruta navegables sobre el mapa.

### 🔵 Capas Clean Architecture por Feature

Cada módulo (`auth`, `campanas`, `home`, `profile`) está dividido en 3 capas independientes:
1. **Domain (Capa Dominio)**: Define las entidades puras (ej. `CampanaEntity`, `PartidaEntity`, `AuthEntity`), la interfaz de los repositorios y los casos de uso (*Use Cases*). No contiene código de UI ni dependencias de frameworks externos.
2. **Data (Capa Datos)**: Contiene los modelos con serialización JSON, las fuentes de datos remotos (*Data Sources* / *Services*) y la implementación concreta de los repositorios.
3. **Presentation (Capa Presentación)**: Contiene la interfaz visual (*Screens*, *Pages*, *Widgets*) y los controladores de estado reactivo (*Providers*) construidos sobre el paquete `provider`.

---

## 🔍 Solución de Problemas (Troubleshooting)

### 1. Error de permisos de GPS en el Mapa
* **Problema**: El mapa no centra la posición actual del usuario o muestra un error de permisos.
* **Solución**: Asegúrate de conceder los permisos de ubicación en el diálogo flotante del sistema al abrir por primera vez la pantalla de **Partidas y Productos**. En emuladores Android, activa la simulación de ubicación desde las opciones de desarrollo (*Extended Controls -> Location*).

### 2. Error de conexión con el backend
* **Problema**: Las listas de campañas o partidas muestran un mensaje de error o pantalla vacía.
* **Solución**: Verifica la conectividad a internet de tu dispositivo/emulador. Si el token de sesión ha expirado (error HTTP 401), dirígete a **Perfil** y presiona **Cerrar Sesión** para volver a autenticarte.

### 3. Error en entorno Web con llamadas directas
* **Problema**: `url_launcher` lanza una excepción al intentar realizar una llamada telefónica en Google Chrome.
* **Solución**: La acción de llamar por teléfono solo está soportada en dispositivos físicos Android/iOS o simuladores telefónicos.
