# PAGAPP

## Descripción del proyecto

PAGAPP es una aplicación móvil colaborativa orientada a la gestión de gastos compartidos y deudas entre usuarios. Su propósito es facilitar la creación, seguimiento y cierre de obligaciones económicas entre personas que comparten consumos, salidas o compras en común.

A diferencia de una aplicación de finanzas personales tradicional, PAGAPP no se enfoca en presupuestos, ahorro o control financiero individual, sino en la interacción entre varios usuarios dentro de un mismo flujo: registrar un gasto, dividirlo, aceptar o rechazar la participación, generar la deuda, reportar el pago y confirmar su recepción.

La aplicación incorpora funciones del dispositivo móvil como la cámara y la ubicación para complementar la experiencia del usuario. La cámara permite adjuntar evidencia de gastos o pagos, mientras que la ubicación permite mostrar contexto del lugar donde ocurrió el gasto y consultar corresponsales o cajeros cercanos.

---

## Problema

Actualmente, cuando varias personas comparten un gasto, no siempre existe una forma clara, rápida y confiable de registrar quién pagó, cuánto le corresponde a cada uno, quién aceptó participar en ese gasto y si el pago ya fue realizado o confirmado.

Esto genera confusiones, olvidos y desorganización entre amigos, compañeros de estudio, familiares o grupos que comparten gastos frecuentes.

---

## Solución propuesta

PAGAPP propone una solución móvil multiusuario en la que los usuarios pueden interactuar en tiempo real para gestionar gastos compartidos y deudas de manera clara.

La aplicación permite:
- registrar un gasto compartido,
- seleccionar los usuarios involucrados,
- notificarles su participación,
- permitir que acepten o rechacen el gasto,
- generar automáticamente la deuda,
- registrar el pago,
- y confirmar la recepción del mismo.

De esta manera, la app acompaña todo el ciclo del gasto compartido hasta su cierre.

---

## Enfoque del proyecto

Para responder a las recomendaciones del profesor y acercar la propuesta a los requerimientos del proyecto, PAGAPP se acota a un núcleo funcional claro:

**gestión de gastos compartidos y deudas entre usuarios**

Esto significa que se dejan por fuera, como funcionalidades principales, elementos como:
- presupuesto mensual,
- ahorro programado,
- seguimiento financiero personal,
- análisis tipo “vas bien / vas mal”.

Estos aspectos pueden considerarse como mejoras futuras, pero no forman parte del alcance principal del proyecto en esta entrega.

---

## ¿Por qué PAGAPP es multiusuario?

PAGAPP es una aplicación multiusuario porque permite que varios usuarios registrados interactúen entre sí dentro de un mismo flujo funcional.

Todos los usuarios tienen el mismo tipo de cuenta, pero pueden asumir diferentes papeles según la acción realizada:
- quien registra el gasto,
- quien participa en él,
- quien adquiere una deuda,
- quien reporta el pago,
- quien confirma la recepción.

No se trabaja con roles fijos como cliente, conductor o administrador, sino con interacciones dinámicas entre usuarios dentro del sistema.

---

## Funcionalidades principales

### 1. Registro de gasto compartido
Un usuario puede registrar un gasto ingresando:
- valor,
- categoría,
- descripción,
- fecha,
- usuarios con quienes desea dividirlo.

También puede adjuntar una foto del recibo como evidencia.

### 2. Notificación y validación entre usuarios
Los usuarios involucrados reciben una notificación con la solicitud del gasto compartido y pueden:
- aceptar su participación,
- rechazarla,
- o revisar la información registrada.

Cuando el gasto es aceptado, se genera la deuda correspondiente.

### 3. Gestión de deudas
La aplicación permite visualizar:
- deudas activas,
- deudas pendientes,
- deudas cerradas,
- pagos realizados.

### 4. Registro y confirmación de pago
Un usuario puede marcar una deuda como pagada y adjuntar evidencia del pago si lo desea. Posteriormente, el otro usuario puede confirmar la recepción del dinero, cerrando así el ciclo de la deuda.

### 5. Consulta de contexto por ubicación
La app utiliza la ubicación del dispositivo para:
- mostrar el contexto del lugar donde ocurrió el gasto,
- consultar cajeros o corresponsales cercanos,
- apoyar la experiencia del usuario al momento de pagar o registrar el gasto.

### 6. Historial de movimientos compartidos
La aplicación guarda un historial simple de:
- gastos registrados,
- deudas generadas,
- pagos reportados,
- pagos confirmados.

Este historial está enfocado en gastos compartidos, no en finanzas personales completas.

---

## Sensores y recursos del dispositivo utilizados

### Cámara
Se utiliza para capturar evidencia del gasto o del pago, por ejemplo:
- foto del recibo,
- foto del comprobante.

### GPS / ubicación
Se utiliza para:
- mostrar contexto del lugar donde se registró el gasto,
- consultar cajeros o corresponsales cercanos,
- complementar la experiencia del usuario con información de ubicación.

### Notificaciones
Se utilizan para informar eventos importantes en tiempo real, por ejemplo:
- nuevo gasto compartido,
- aceptación o rechazo de participación,
- pago reportado,
- confirmación de pago.

---

## Diferenciación frente a otras aplicaciones

Existen aplicaciones como Splitwise que permiten dividir gastos entre amigos y calcular cuánto debe cada persona. Sin embargo, PAGAPP busca diferenciarse al acompañar de forma más completa el flujo del gasto compartido, integrando interacción entre usuarios en tiempo real, validación de participación, registro de pagos, confirmación entre partes y apoyo de funciones del dispositivo como cámara y ubicación.

En otras palabras, PAGAPP no solo calcula cuánto debe cada usuario, sino que facilita el proceso completo hasta el cierre de la deuda.

---

## Flujo general de la aplicación

1. Un usuario registra un gasto compartido.
2. Selecciona a los usuarios involucrados.
3. Los demás usuarios reciben una notificación.
4. Aceptan o rechazan su participación.
5. Se genera la deuda correspondiente.
6. Un usuario registra el pago.
7. El otro usuario confirma la recepción.
8. La deuda cambia a estado cerrada.
9. El movimiento queda guardado en el historial.

---

## Alcance de esta entrega

Para esta fase del proyecto, el alcance se centra en:

- diseño de la solución,
- definición de funcionalidades principales,
- modelado del sistema,
- prototipos de interfaz,
- implementación básica de pantallas y navegación,
- representación de la interacción multiusuario.

No se busca implementar aún una solución bancaria real ni integración con pagos reales, sino una simulación funcional del flujo principal de la aplicación.

---

## Tecnologías y elementos contemplados

- Aplicación móvil
- Interacción multiusuario
- GPS / mapas
- Cámara / galería
- Backend y almacenamiento
- Notificaciones
- Prototipos de interfaz
- Navegación básica en Android Studio

---

## Estado actual del proyecto

Actualmente el proyecto se encuentra en fase de definición funcional, diseño y estructuración de la aplicación. En esta etapa se está consolidando:

- la descripción final del producto,
- las funcionalidades específicas,
- las historias de usuario,
- los casos de uso,
- el diagrama de clases,
- los mockups,
- y la implementación base de la interfaz.

---

## Integrantes

- Thomas López  
- Samuel Velandia  
- Samuel Daza  
- Sara Muñoz  

---

## Visión general

PAGAPP busca ofrecer una solución clara, útil y colaborativa para gestionar gastos compartidos entre personas, apoyándose en interacción en tiempo real y en recursos del dispositivo móvil para hacer más práctica la experiencia de uso.
