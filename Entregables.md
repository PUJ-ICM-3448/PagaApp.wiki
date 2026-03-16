#Entregables del Proyecto

## 1. Archivo de Presentación de la Propuesta y mockup

https://www.figma.com/make/QRpbNroi0k0FnS2Se6QjPE/Follow-these-instructions?t=yIY9YA3VJGJkjWGH-1&preview-route=%2Fhome

- [Descargar presentación PAGAPP](https://github.com/PUJ-ICM-3448/PagaApp/blob/main/docs/pagapp.pdf)

---

## 2. Diagrama de Casos de Uso

![Diagrama de Casos de Uso](https://github.com/PUJ-ICM-3448/PagaApp/blob/main/casos%20de%20uso.png?raw=true)

### Descripción
El diagrama representa la interacción entre los actores principales:

- Usuario
- Deudor/Acreedor
- Backend
- API externa
- GPS
- Servicio de notificaciones

Las funcionalidades incluyen:

- Iniciar sesión
- Registrar deuda
- Registrar pago
- Confirmar pago
- Registrar gasto
- Crear meta de ahorro
- Configurar presupuesto
- Buscar corresponsal cercano
- Generar ruta
- Recibir notificaciones

---

## 3. Historias de Usuario Iniciales

- Como usuario, quiero registrar una deuda (yo debo / me deben), para tener control claro de mis gastos.
- Como acreedor/deudor, quiero confirmar un pago, para asegurar que ambas partes estén de acuerdo.
- Como usuario, quiero registrar un pago, para actualizar el estado de una deuda.
- Como usuario, quiero buscar el corresponsal más cercano usando GPS y mapa, para retirar o pagar fácilmente.


---

## 4. Diagrama de Clases Inicial

![Diagrama de Clases](https://github.com/PUJ-ICM-3448/PagaApp/blob/main/diagrama%20de_clases.png?raw=true)


### Descripción
El sistema se divide en:

**Dominio**
- Usuario
- Gasto
- Deuda
- Pago
- MetaAhorro
- Ubicación
- PuntoFinanciero

**Aplicación**
- FinanzasService
- UbicacionService
- EvidenciaService

**Infraestructura**
- Repositorios
- GPS Provider
- Camera Provider
- Integración con Firebase
- API REST externa

El diseño sigue una arquitectura modular con separación clara entre lógica de negocio, servicios y acceso a infraestructura.
