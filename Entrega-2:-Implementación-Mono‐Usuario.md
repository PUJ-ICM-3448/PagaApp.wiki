#  PagaApp – Entrega 2: Implementación Mono-Usuario

## Descripción general

En esta segunda entrega del proyecto PagaApp se realizó la implementación funcional de la aplicación en un entorno mono-usuario, integrando componentes clave de Android moderno como autenticación, mapas, rutas, sensores y acceso a hardware.

El objetivo de esta fase fue transformar el diseño conceptual en una aplicación interactiva y demostrable, cumpliendo con los requisitos técnicos establecidos.

---

## Arquitectura de la aplicación

La aplicación sigue el patrón arquitectónico **MVVM (Model-View-ViewModel)**:

- **ViewModel:** Manejo de lógica de negocio
- **UI State (StateFlow):** Gestión reactiva del estado
- **Jetpack Compose:** Renderizado declarativo de la interfaz

Esta arquitectura permite una separación clara de responsabilidades y facilita la escalabilidad del proyecto.

---

## Autenticación con Firebase

Se implementó autenticación real mediante **Firebase Authentication**.

### Funcionalidades:
- Registro de usuarios con correo y contraseña
- Inicio de sesión
- Persistencia de sesión

Esto garantiza que la aplicación no utiliza datos simulados, sino usuarios reales gestionados en la nube.

---

## Base de datos – Firebase Firestore

Se integró **Cloud Firestore** como base de datos.

### Implementación:
- Creación de colección `transactions`
- Almacenamiento de ingresos y gastos
- Lectura de datos en tiempo real
- Actualización dinámica del historial y balance

Esto permite persistencia de información entre sesiones.

---

## Localización y mapas

Se integró **Google Maps** utilizando Maps Compose.

### Funcionalidades implementadas:
- Visualización de mapa interactivo
- Ubicación del usuario representada como punto azul
- Generación de puntos cercanos (cajeros y corresponsales)
- Interacción con marcadores

Se utilizó una ubicación de referencia en Bogotá para garantizar consistencia en la demostración.

---

## Rutas entre dos puntos

Se implementó la funcionalidad de rutas mediante:

- Dibujo de polilínea dentro de la aplicación
- Cálculo de ruta entre la ubicación del usuario y un punto seleccionado
- Botón para abrir la ruta en Google Maps externo

Esto permite al usuario visualizar cómo llegar a un punto de servicio.

---

## Acceso a hardware

Se integró el uso de hardware del dispositivo:

### Cámara
- Captura de evidencia de gastos o pagos

### Galería
- Selección de imágenes existentes

Las imágenes se gestionan localmente dentro de la aplicación para efectos de demostración.

---

## Uso de sensores

Se implementaron dos sensores del dispositivo:

- **Acelerómetro**
- **Giroscopio**

### Implementación técnica:
- Uso de `SensorManager`
- Uso de `SensorEventListener`

Estos sensores permiten detectar cambios de movimiento y orientación del dispositivo.

---

## Gestión de transacciones

Se implementó la lógica básica de gestión financiera:

- Registro de ingresos y gastos
- Visualización en historial
- Cálculo dinámico del balance
- Actualización automática en la interfaz

---

## Componentes principales del sistema

- `TrackingViewModel`
- `TrackingUiState`
- `HistoryViewModel`
- `AuthViewModel`
- `AddTransactionScreen`
- `TrackingScreen`
- `HomeScreen`

---

## Diagramas del sistema

### Casos de uso (resumen)

- Registrarse / iniciar sesión
- Ver mapa de puntos cercanos
- Consultar rutas
- Registrar gasto o ingreso
- Adjuntar evidencia

---

### Diagrama de clases (resumen)

- ViewModel controla lógica
- UI consume estado reactivo
- Firebase gestiona autenticación y datos

---

## Limitaciones actuales

- Las rutas pueden usar aproximación si falla la API externa
- Las imágenes no se almacenan en la nube (solo local)
- No se implementa interacción multiusuario en tiempo real en esta fase

---

## Mejoras futuras

- Integración con Firebase Storage
- Rutas reales usando Directions API
- Notificaciones push
- Implementación completa multiusuario
- Sincronización en tiempo real entre usuarios

---

## Cumplimiento de rúbrica

### Funcionalidad de acceso a hardware
- Cámara y galería implementadas

### ✔ Uso de sensores
- Acelerómetro y giroscopio

### ✔ Manejo de mapas y localización
- Google Maps integrado
- Ubicación del usuario

### ✔ Rutas entre dos puntos
- Polilínea + navegación externa

### ✔ Autenticación
- Firebase Authentication implementado

---

##  Conclusión

En esta entrega se logró una aplicación funcional que integra múltiples componentes del ecosistema Android, cumpliendo con los requisitos técnicos y demostrando una base sólida para futuras mejoras.

PagaApp evoluciona de un diseño conceptual a una solución interactiva que permite gestionar gastos, visualizar ubicaciones y utilizar recursos reales del dispositivo.