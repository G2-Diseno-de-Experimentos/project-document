# Diseño As-Is de ElectroLink

El modelo se revisó contra la revisión del backend fijada abajo y contra los metadatos de PostgreSQL 18 en Neon consultados el 02/12/2026. Los nombres de las clases se mantienen en inglés y se escriben en PascalCase. Los atributos Java están en camelCase y las tablas y columnas PostgreSQL en snake_case.

[Código del backend en la revisión 8f19098](https://github.com/G2-Diseno-de-Experimentos/ElectroLink-Backend/tree/8f19098dca1f8f43fac855faf384e1fdd5c7332e/src/main) · [Volver a Product Design](../README.md#capítulo-iv-product-design)

## Diagramas C4

Abre los archivos `.puml` con **Importar → Abrir archivo** en [VPasCode](https://www.vpascode.com/editor/). Las tres vistas usan la biblioteca C4-PlantUML y se exportaron como SVG desde ese editor.

| Nivel | Fuente editable | Imagen |
|---|---|---|
| Contexto | [contexto.puml](diagramas/contexto.puml) | [SVG de contexto](../assets/img/cap4/asis/contexto.svg) |
| Contenedores | [contenedores.puml](diagramas/contenedores.puml) | [SVG de contenedores](../assets/img/cap4/asis/contenedores.svg) |
| Componentes | [componentes.puml](diagramas/componentes.puml) | [SVG de componentes](../assets/img/cap4/asis/componentes.svg) |

## Diccionario de clases

| Contexto | Clases | Responsabilidad |
|---|---|---|
| IAM | `User`, `Role` | Acceso con credenciales, roles, emisión y verificación de JWT. |
| Profiles | `Profile`, `HomeOwner`, `Technician` | Datos de contacto y detalles específicos de propietarios o técnicos. |
| Assets | `Property`, `PropertyStatus`, `ComponentType`, `Component`, `TechnicianInventory`, `ComponentStock` | Inmuebles, catálogo y existencias con umbral de reposición. PropertyStatus existe en el modelo y aún no está asociado a Property. |
| SDP | `Request`, `Bill`, `Photo`, `ServiceEntity`, `Tag`, `ComponentQuantity`, `ScheduleAggregate`, `Schedule` | Solicitud con recibo embebido y fotos, catálogo con políticas y restricciones y agenda. ScheduleAggregate es la clase que usa la API de horarios. |
| Monitoring | `ServiceOperation`, `Report`, `ReportPhoto`, `Rating` | Estado y fechas de atención, evidencia técnica y calificaciones. |

Los diagramas de clases muestran asociaciones y composiciones con líneas continuas. Las dependencias por identificador o por tipo usan líneas discontinuas. El enum Roles de IAM y el enum Role de Profiles pertenecen a contextos distintos. Los tipos Address, Region, District, PersonName, StreetAddress, EmailAddress, Policy y Restriction se incorporan a sus agregados. Bill se persiste como parte de Request.

## Diagramas de clases

Los archivos PlantUML se pueden importar y editar en VPasCode. Las vistas muestran atributos y operaciones seleccionadas de la revisión del backend citada arriba.

### Identidad, perfiles y activos

[Fuente editable](diagramas/clases-identidad-activos.puml)

![Diagrama de clases de Identidad, perfiles y activos](../assets/img/cap4/asis/clases-identidad-activos.svg)

### Solicitudes, catálogo y agenda

[Fuente editable](diagramas/clases-planificacion.puml)

![Diagrama de clases de Solicitudes, catálogo y agenda](../assets/img/cap4/asis/clases-planificacion.svg)

### Operaciones, reportes y calificaciones

[Fuente editable](diagramas/clases-seguimiento.puml)

![Diagrama de clases de Operaciones, reportes y calificaciones](../assets/img/cap4/asis/clases-seguimiento.svg)

## Diagrama relacional

El archivo [electrolink.erd.json](diagramas/electrolink.erd.json) se abre con la extensión [ERD Editor para VS Code](https://marketplace.visualstudio.com/items?itemName=dineug.vuerd-vscode). El modelo recoge 25 tablas, 146 columnas y 11 claves foráneas del esquema `public` de PostgreSQL en Neon.

La notación de pata de cuervo muestra las cardinalidades. Las líneas continuas marcan relaciones identificadoras y las discontinuas marcan relaciones no identificadoras. Las columnas con unicidad llevan la marca UQ. La tabla de referencias por ID documenta los vínculos conceptuales que carecen de una restricción de clave foránea.

Nueve tablas carecen de claves foráneas entrantes y salientes en el esquema observado. Son `component_types`, `properties`, `property_statuses`, `ratings`, `report_photos`, `reports`, `schedule_aggregates`, `schedules` y `service_operations`. Por ejemplo, `reports.request_id` guarda el identificador de una solicitud y PostgreSQL carece de una restricción que exija una fila correspondiente en `requests`. La tabla de referencias por ID documenta esos vínculos del dominio.

[![Diagrama relacional de ElectroLink](../assets/img/cap4/asis/er-electrolink.svg)](../assets/img/cap4/asis/er-electrolink.svg)

## Claves y referencias

| Tabla | Clave primaria | Claves foráneas declaradas |
|---|---|---|
| `component_quantities` | `id` | `service_id` → `service_entities.id` |
| `component_stocks` | `component_stock_uid` | `technician_inventory_id` → `technician_inventories.id`, `component_id` → `components.component_uid` |
| `component_types` | `id` | — |
| `components` | `component_uid` | — |
| `home_owners` | `id` | — |
| `photos` | `id` | `request_id` → `requests.id` |
| `profiles` | `id` | `technician_id` → `technicians.id`, `home_owner_id` → `home_owners.id` |
| `properties` | `id` | — |
| `property_statuses` | `id` | — |
| `ratings` | `rating_id` | — |
| `report_photos` | `report_photo_id` | — |
| `reports` | `id` | — |
| `requests` | `id` | — |
| `roles` | `id` | — |
| `schedule_aggregates` | `id` | — |
| `schedules` | `id` | — |
| `service_entities` | `id` | — |
| `service_entity_forbidden_days` | Sin PK declarada | `service_entity_id` → `service_entities.id` |
| `service_entity_unavailable_districts` | Sin PK declarada | `service_entity_id` → `service_entities.id` |
| `service_operations` | `request_id` | — |
| `tags` | `id` | `service_id` → `service_entities.id` |
| `technician_inventories` | `id` | — |
| `technicians` | `id` | — |
| `user_roles` | `user_id`, `role_id` | `role_id` → `roles.id`, `user_id` → `users.id` |
| `users` | `id` | — |

La base aplica unicidad a users.username, profiles.email, profiles.home_owner_id, profiles.technician_id y property_statuses.name. user_roles usa una PK compuesta. Las dos tablas de restricciones de ServiceEntity son colecciones de valores.

| Referencia por ID en el dominio | Destino conceptual |
|---|---|
| `properties.owner_id` | `home_owners.id` |
| `components.component_type_id` | `component_types.id` |
| `technician_inventories.technician_id` | `technicians.id` |
| `component_quantities.component_id` | `components.component_uid` |
| `requests.property_id` | `properties.id` |
| `requests.service_id` | `service_entities.id` |
| `requests.technician_id` | `technicians.id` |
| `schedules.technician_id` | `technicians.id` |
| `schedule_aggregates.technician_id` | `technicians.id` |
| `reports.request_id` | `requests.id` |
| `service_operations.request_id` | `requests.id` |
| `service_operations.technician_id` | `technicians.id` |
| `report_photos.id` | `reports.id` |
| `ratings.request_id` | `requests.id` |
| `ratings.technician_id` | `technicians.id` |

Las clases y tablas de suscripciones, cobros y notificaciones pertenecen al alcance propuesto del producto. El esquema observado aporta políticas, importes del servicio y datos del recibo, que cumplen funciones distintas. El informe mantiene estas capacidades en el Product Backlog y registra el trabajo pendiente para su entrega.
