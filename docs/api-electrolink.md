# ElectroLink API

La especificación se obtuvo al ejecutar el backend del commit 8f19098 en un entorno local con PostgreSQL 17 el 02/12/2026. Se añadieron ejemplos con datos ficticios y las URL del despliegue y del entorno local. El contrato describe 65 operaciones de la API principal y un alias histórico de Roles.

[Swagger en Render](https://electrolink-backend-9u9l.onrender.com/swagger-ui/index.html) · [Especificación OpenAPI con ejemplos](openapi-electrolink.json) · [Evidencias del informe](../README.md#526-implemented-restful-api-andor-serverless-backend-evidence)

## Forma de las solicitudes

La URL base de producción es https://electrolink-backend-9u9l.onrender.com. En local se utiliza http://localhost:8091. Para operaciones con cuerpo se envía Content-Type: application/json. Para rutas protegidas se añade la cabecera de autorización con el token obtenido al iniciar sesión.

```http
GET /api/v1/users/me HTTP/1.1
Host: electrolink-backend-9u9l.onrender.com
Accept: application/json
Authorization: Bearer <TOKEN_DE_SESION>
```

El acceso, la documentación y las rutas de perfiles distintas de /profiles/me tienen acceso público según la configuración revisada. Los ejemplos que modifican datos se destinan a un entorno de prueba con identificadores de sus propios registros. Reemplaza los IDs ficticios por los generados durante la sesión de prueba.

## Verificación técnica

Se ejecutaron **13 comprobaciones HTTP** contra un backend local empaquetado desde el commit 8f19098, usando una instancia PostgreSQL de prueba. Se comprobó la persistencia del número de dirección después de actualizarlo y la respuesta 404 después de eliminar el registro. La consulta a la URL pública del contrato agotó el tiempo de espera durante la revisión. La evidencia del despliegue que sí respondió se conserva en [7.3.2](../README.md#732-production-deployment-pipeline-components).

| Método | Ruta | HTTP observado |
|---|---|---:|
| GET | `/v3/api-docs` | 200 |
| POST | `/api/v1/authentication/sign-up` | 201 |
| POST | `/api/v1/authentication/sign-in` | 200 |
| GET | `/api/v1/users/me` | 200 |
| GET | `/api/v1/roles` | 200 |
| GET | `/api/v1/component-types` | 200 |
| GET | `/api/v1/services` | 200 |
| POST | `/api/v1/properties` | 201 |
| GET | `/api/v1/properties/{propertyId}` | 200 |
| PUT | `/api/v1/properties/{propertyId}` | 200 |
| GET | `/api/v1/properties/{propertyId}` | 200 |
| DELETE | `/api/v1/properties/{propertyId}` | 204 |
| GET | `/api/v1/properties/{propertyId}` | 404 |

## Catálogo de operaciones

Los ejemplos de ruta se añaden a la URL base. Las operaciones con cuerpo enlazan el JSON correspondiente. Cada bloque indica el controlador que define las rutas.

### Autenticación

[AuthenticationController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/iam/interfaces/rest/AuthenticationController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `POST /api/v1/authentication/sign-in` | Autentica con usuario y contraseña y devuelve un JWT. | — | `POST /api/v1/authentication/sign-in` | [SignInResource](#signinresource) |
| `POST /api/v1/authentication/sign-up` | Registra una cuenta con el rol indicado. | — | `POST /api/v1/authentication/sign-up` | [SignUpResource](#signupresource) |

### Usuarios

[UsersController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/iam/interfaces/rest/UsersController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/users` | Lista las cuentas registradas. | — | `GET /api/v1/users` | — |
| `GET /api/v1/users/me` | Consulta la cuenta asociada a la sesión. | — | `GET /api/v1/users/me` | — |
| `GET /api/v1/users/{userId}` | Consulta la cuenta por ID. | `userId` (path, int64) | `GET /api/v1/users/1` | — |

### Roles

[RolesController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/iam/interfaces/rest/RolesController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /ap/v1/roles` | Alias histórico del listado de roles. La ruta principal es /api/v1/roles. | — | `GET /ap/v1/roles` | — |
| `GET /api/v1/roles` | Lista los roles del sistema. | — | `GET /api/v1/roles` | — |

### Perfiles

[ProfilesController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/profiles/interfaces/rest/ProfilesController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/profiles` | Lista los perfiles. | — | `GET /api/v1/profiles` | — |
| `POST /api/v1/profiles` | Registra un perfil según su rol. | — | `POST /api/v1/profiles` | [CreateProfileResource](#createprofileresource) |
| `GET /api/v1/profiles/me` | Consulta el perfil de la cuenta autenticada. | — | `GET /api/v1/profiles/me` | — |
| `GET /api/v1/profiles/search` | Filtra perfiles por email, rol, nombre o apellido. | `email` (query, string opcional); `role` (query, string opcional); `firstName` (query, string opcional); `lastName` (query, string opcional) | `GET /api/v1/profiles/search?email=alex%40example.test` | — |
| `GET /api/v1/profiles/{profileId}` | Consulta un perfil por ID. | `profileId` (path, int64) | `GET /api/v1/profiles/1` | — |
| `PUT /api/v1/profiles/{profileId}` | Actualiza los datos de un perfil. | `profileId` (path, int64) | `PUT /api/v1/profiles/1` | [ProfileResource](#profileresource) |
| `DELETE /api/v1/profiles/{profileId}` | Elimina el perfil por ID. | `profileId` (path, int64) | `DELETE /api/v1/profiles/1` | — |

### Propiedades

[PropertyController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/assets/interfaces/rest/PropertyController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/properties` | Lista las propiedades registradas. | — | `GET /api/v1/properties` | — |
| `POST /api/v1/properties` | Registra una propiedad para el propietario indicado. | — | `POST /api/v1/properties` | [CreatePropertyResource](#createpropertyresource) |
| `GET /api/v1/properties/{propertyId}` | Consulta la propiedad por UUID. | `propertyId` (path, uuid) | `GET /api/v1/properties/11111111-1111-4111-8111-111111111111` | — |
| `PUT /api/v1/properties/{propertyId}` | Actualiza la dirección, la región y el distrito de una propiedad. | `propertyId` (path, uuid) | `PUT /api/v1/properties/11111111-1111-4111-8111-111111111111` | [UpdatePropertyResource](#updatepropertyresource) |
| `DELETE /api/v1/properties/{propertyId}` | Elimina una propiedad por UUID. | `propertyId` (path, uuid) | `DELETE /api/v1/properties/11111111-1111-4111-8111-111111111111` | — |
| `GET /api/v1/properties/owner/{ownerId}` | Lista las propiedades asociadas al propietario indicado. | `ownerId` (path, int64) | `GET /api/v1/properties/owner/1` | — |

### Tipos de componente

[ComponentTypeController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/assets/interfaces/rest/ComponentTypeController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/component-types` | Lista los tipos de componente. | — | `GET /api/v1/component-types` | — |
| `POST /api/v1/component-types` | Agrega un tipo de componente. | — | `POST /api/v1/component-types` | [CreateComponentTypeResource](#createcomponenttyperesource) |

### Componentes

[ComponentController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/assets/interfaces/rest/ComponentController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/components` | Lista los componentes. | — | `GET /api/v1/components` | — |
| `POST /api/v1/components` | Registra un componente de un tipo existente. | — | `POST /api/v1/components` | [CreateComponentResource](#createcomponentresource) |
| `GET /api/v1/components/{componentId}` | Consulta un componente por ID. | `componentId` (path, int64) | `GET /api/v1/components/1` | — |
| `PUT /api/v1/components/{componentId}` | Actualiza datos de un componente. | `componentId` (path, int64) | `PUT /api/v1/components/1` | [UpdateComponentResource](#updatecomponentresource) |
| `DELETE /api/v1/components/{componentId}` | Elimina un componente cuando las reglas del inventario lo permiten. | `componentId` (path, int64) | `DELETE /api/v1/components/1` | — |

### Inventario técnico

[TechnicianInventoryController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/assets/interfaces/rest/TechnicianInventoryController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `POST /api/v1/technician-inventories` | Crea el inventario para el técnico autenticado. La operación no recibe cuerpo. | — | `POST /api/v1/technician-inventories` | — |
| `GET /api/v1/technician-inventories/low-stock` | Consulta inventarios con existencias bajas. | — | `GET /api/v1/technician-inventories/low-stock` | — |
| `GET /api/v1/technician-inventories/technician/{technicianId}` | Consulta el inventario del técnico. | `technicianId` (path, int64) | `GET /api/v1/technician-inventories/technician/1` | — |
| `POST /api/v1/technician-inventories/technician/{technicianId}/stocks` | Añade un componente y su cantidad al stock. | `technicianId` (path, int64) | `POST /api/v1/technician-inventories/technician/1/stocks` | [AddComponentStockResource](#addcomponentstockresource) |
| `GET /api/v1/technician-inventories/technician/{technicianId}/stocks/{componentId}` | Consulta la cantidad y el umbral de un componente del inventario. | `technicianId` (path, int64); `componentId` (path, int64) | `GET /api/v1/technician-inventories/technician/1/stocks/1` | — |
| `PUT /api/v1/technician-inventories/technician/{technicianId}/stocks/{componentId}` | Modifica cantidad y umbral. | `technicianId` (path, int64); `componentId` (path, int64) | `PUT /api/v1/technician-inventories/technician/1/stocks/1` | [UpdateComponentStockResource](#updatecomponentstockresource) |
| `DELETE /api/v1/technician-inventories/technician/{technicianId}/stocks/{componentId}` | Retira un componente del inventario. | `technicianId` (path, int64); `componentId` (path, int64) | `DELETE /api/v1/technician-inventories/technician/1/stocks/1` | — |

### Catálogo de servicios

[ServiceController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/sdp/interfaces/rest/ServiceController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/services` | Lista el catálogo de servicios. | — | `GET /api/v1/services` | — |
| `POST /api/v1/services` | Registra un servicio con sus políticas, restricciones y componentes. | — | `POST /api/v1/services` | [CreateServiceResource](#createserviceresource) |
| `GET /api/v1/services/{serviceId}` | Consulta un servicio. | `serviceId` (path, int64) | `GET /api/v1/services/1` | — |
| `PUT /api/v1/services/{serviceId}` | Actualiza un servicio del catálogo. | `serviceId` (path, int64) | `PUT /api/v1/services/1` | [CreateServiceResource](#createserviceresource) |
| `DELETE /api/v1/services/{serviceId}` | Elimina un servicio del catálogo. | `serviceId` (path, int64) | `DELETE /api/v1/services/1` | — |

### Solicitudes

[RequestController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/sdp/interfaces/rest/RequestController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `POST /api/v1/requests` | Registra una solicitud con el inmueble, servicio y datos del caso. | — | `POST /api/v1/requests` | [CreateRequestResource](#createrequestresource) |
| `GET /api/v1/requests/{id}` | Consulta una solicitud por ID. | `id` (path, int64) | `GET /api/v1/requests/1` | — |
| `PUT /api/v1/requests/{id}` | Edita la solicitud. | `id` (path, int64) | `PUT /api/v1/requests/1` | [CreateRequestResource](#createrequestresource) |
| `DELETE /api/v1/requests/{id}` | Elimina la solicitud. | `id` (path, int64) | `DELETE /api/v1/requests/1` | — |
| `GET /api/v1/requests/clients/{clientId}/requests` | Lista las solicitudes del cliente indicado. | `clientId` (path, string) | `GET /api/v1/requests/clients/1/requests` | — |

### Agenda

[ScheduleController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/sdp/interfaces/rest/ScheduleController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `POST /api/v1/schedules` | Registra un horario del técnico. | — | `POST /api/v1/schedules` | [CreateScheduleResource](#createscheduleresource) |
| `PUT /api/v1/schedules/{scheduleId}` | Cambia un horario. | `scheduleId` (path, int64) | `PUT /api/v1/schedules/1` | [UpdateScheduleResource](#updatescheduleresource) |
| `DELETE /api/v1/schedules/{scheduleId}` | Elimina un horario. | `scheduleId` (path, int64) | `DELETE /api/v1/schedules/1` | — |
| `GET /api/v1/technicians/{technicianId}/schedules` | Lista la disponibilidad registrada de un técnico. | `technicianId` (path, string) | `GET /api/v1/technicians/1/schedules` | — |

### Operaciones de servicio

[ServiceOperationsController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/monitoring/interfaces/rest/ServiceOperationsController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/service-operations` | Lista las operaciones de servicio. | — | `GET /api/v1/service-operations` | — |
| `POST /api/v1/service-operations` | Crea una operación de servicio para el técnico indicado. | — | `POST /api/v1/service-operations` | [CreateServiceOperationResource](#createserviceoperationresource) |
| `PUT /api/v1/service-operations/status` | Actualiza el estado de atención de la solicitud. | — | `PUT /api/v1/service-operations/status` | [UpdateServiceStatusResource](#updateservicestatusresource) |
| `GET /api/v1/service-operations/{serviceOperationId}` | Consulta una operación de servicio. | `serviceOperationId` (path, int64) | `GET /api/v1/service-operations/1` | — |
| `GET /api/v1/service-operations/technicians/{technicianId}` | Lista las operaciones de un técnico. | `technicianId` (path, int64) | `GET /api/v1/service-operations/technicians/1` | — |

### Reportes

[ReportsController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/monitoring/interfaces/rest/ReportsController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/reports` | Lista los reportes. | — | `GET /api/v1/reports` | — |
| `POST /api/v1/reports` | Agrega un reporte a una solicitud. | — | `POST /api/v1/reports` | [CreateReportResource](#createreportresource) |
| `GET /api/v1/reports/{reportId}` | Consulta el reporte por ID. | `reportId` (path, int64) | `GET /api/v1/reports/1` | — |
| `DELETE /api/v1/reports/{reportId}` | Elimina un reporte. | `reportId` (path, int64) | `DELETE /api/v1/reports/1` | — |
| `GET /api/v1/reports/requests/{requestId}` | Lista los reportes de la solicitud. | `requestId` (path, int64) | `GET /api/v1/reports/requests/1` | — |

### Fotos de reportes

[ReportPhotoController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/monitoring/interfaces/rest/ReportPhotoController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `POST /api/v1/photos` | Adjunta a un reporte la URL de una fotografía. | — | `POST /api/v1/photos` | [CreateReportPhotoResource](#createreportphotoresource) |

### Calificaciones

[RatingsController.java](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main/java/com/hampcoders/electrolink/monitoring/interfaces/rest/RatingsController.java)

| Método y ruta | Descripción | Parámetros | Ejemplo | Cuerpo JSON |
|---|---|---|---|---|
| `GET /api/v1/ratings` | Lista las calificaciones. | — | `GET /api/v1/ratings` | — |
| `POST /api/v1/ratings` | Registra la valoración de una atención. | — | `POST /api/v1/ratings` | [CreateRatingResource](#createratingresource) |
| `PUT /api/v1/ratings` | Actualiza puntaje y comentario de una calificación. | — | `PUT /api/v1/ratings` | [UpdateRatingResource](#updateratingresource) |
| `GET /api/v1/ratings/{ratingId}` | Consulta una calificación. | `ratingId` (path, int64) | `GET /api/v1/ratings/1` | — |
| `DELETE /api/v1/ratings/{ratingId}` | Elimina una calificación. | `ratingId` (path, int64) | `DELETE /api/v1/ratings/1` | — |
| `GET /api/v1/ratings/requests/{requestId}` | Lista las calificaciones de una solicitud. | `requestId` (path, int64) | `GET /api/v1/ratings/requests/1` | — |
| `GET /api/v1/ratings/technicians/{technicianId}` | Lista las calificaciones del técnico. | `technicianId` (path, int64) | `GET /api/v1/ratings/technicians/1` | — |

## Ejemplos de cuerpo JSON

Los valores de inicio de sesión y los identificadores son ficticios. Para PUT y POST con el mismo recurso se aplica el cuerpo del esquema indicado en la tabla.

### SignUpResource

```json
{
  "username": "alex@example.test",
  "password": "CLAVE_FICTICIA_DEMO",
  "roles": [
    "ROLE_HOMEOWNER"
  ]
}
```

### SignInResource

```json
{
  "username": "alex@example.test",
  "password": "CLAVE_FICTICIA_DEMO"
}
```

### CreateProfileResource

```json
{
  "firstName": "Alex",
  "lastName": "Ejemplo",
  "email": "alex@example.test",
  "street": "Av. Ejemplo 123",
  "role": "HOMEOWNER",
  "additionalInfoOrCertification": "Perfil de prueba"
}
```

### ProfileResource

```json
{
  "id": 1,
  "firstName": "Alex",
  "lastName": "Ejemplo",
  "email": "alex@example.test",
  "street": "Av. Ejemplo 123",
  "role": "HOMEOWNER",
  "additionalInfoOrCertification": "Perfil de prueba"
}
```

### CreatePropertyResource

```json
{
  "ownerId": "1",
  "address": {
    "street": "Av. Ejemplo",
    "number": "123",
    "city": "Lima",
    "postalCode": "15001",
    "country": "Peru",
    "latitude": -12.04,
    "longitude": -77.04
  },
  "region": "Lima",
  "district": "Lima"
}
```

### UpdatePropertyResource

```json
{
  "address": {
    "street": "Av. Ejemplo",
    "number": "124",
    "city": "Lima",
    "postalCode": "15001",
    "country": "Peru",
    "latitude": -12.04,
    "longitude": -77.04
  },
  "region": "Lima",
  "district": "Lima"
}
```

### CreateComponentTypeResource

```json
{
  "name": "Interruptores",
  "description": "Elementos de protección"
}
```

### CreateComponentResource

```json
{
  "name": "Interruptor termomagnético",
  "description": "Interruptor de prueba",
  "componentTypeId": 1,
  "isActive": true
}
```

### UpdateComponentResource

```json
{
  "name": "Interruptor termomagnético",
  "description": "Interruptor de tablero",
  "componentTypeId": 1,
  "isActive": true
}
```

### AddComponentStockResource

```json
{
  "componentId": 1,
  "quantity": 6,
  "alertThreshold": 2
}
```

### UpdateComponentStockResource

```json
{
  "newQuantity": 5,
  "newAlertThreshold": 2
}
```

### CreateServiceResource

```json
{
  "name": "Inspección eléctrica",
  "description": "Inspección de tablero",
  "basePrice": 90.0,
  "estimatedTime": "60 min",
  "category": "Mantenimiento",
  "isVisible": true,
  "createdBy": "1",
  "policy": {
    "cancellationPolicy": "24 horas",
    "termsAndConditions": "Servicio de prueba"
  },
  "restriction": {
    "unavailableDistricts": [],
    "forbiddenDays": [],
    "requiresSpecialCertification": false
  },
  "tags": [
    {
      "name": "Revisión"
    }
  ],
  "components": [
    {
      "componentId": "1",
      "quantity": 1
    }
  ]
}
```

### CreateScheduleResource

```json
{
  "technicianId": "1",
  "day": "MONDAY",
  "startTime": "09:00",
  "endTime": "12:00"
}
```

### UpdateScheduleResource

```json
{
  "technicianId": "1",
  "day": "MONDAY",
  "startTime": "09:00",
  "endTime": "13:00"
}
```

### CreateRequestResource

```json
{
  "clientId": "1",
  "technicianId": "1",
  "propertyId": "11111111-1111-4111-8111-111111111111",
  "serviceId": "1",
  "problemDescription": "Revisión de un tablero",
  "scheduledDate": "2026-12-10",
  "bill": {
    "billingPeriod": "2026-11",
    "energyConsumed": 145.0,
    "amountPaid": 110.5,
    "billImageUrl": "https://example.test/recibo.jpg"
  },
  "photos": [
    {
      "photoId": "foto-01",
      "url": "https://example.test/tablero.jpg"
    }
  ]
}
```

### CreateServiceOperationResource

```json
{
  "technicianId": 1
}
```

### UpdateServiceStatusResource

```json
{
  "requestId": 1,
  "newStatus": "COMPLETED"
}
```

### CreateReportResource

```json
{
  "requestId": 1,
  "reportType": "OBSERVATION",
  "description": "Revisión del tablero completada"
}
```

### CreateReportPhotoResource

```json
{
  "reportId": 1,
  "url": "https://example.test/reporte.jpg"
}
```

### CreateRatingResource

```json
{
  "requestId": 1,
  "score": 5,
  "comment": "Atención puntual",
  "raterId": "1",
  "technicianId": 1
}
```

### UpdateRatingResource

```json
{
  "ratingId": 1,
  "score": 4,
  "comment": "Comentario actualizado"
}
```
