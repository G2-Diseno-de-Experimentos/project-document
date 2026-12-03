# Trazabilidad del Product Backlog y los sprints del AV1

El [Product Backlog](../README.md#33-product-backlog) conserva 66 historias ordenadas por prioridad y estimadas en Story Points. Las [historias de usuario y técnicas](../README.md#32-user-stories) describen el rol, la necesidad, el beneficio y las condiciones de aceptación. Los puntos de historia miden esfuerzo relativo. Las horas del sprint corresponden a tareas de ingeniería.

| Capacidad | Historias | Alcance contrastado | Comprobación pendiente |
|---|---|---|---|
| Landing e información del producto | US-01 a US-12 | Sitio estático con propuesta de valor, plan, equipo y acceso a la plataforma. | Verificar enlaces y experiencia en anchos móvil y escritorio. |
| Cuenta, autenticación y perfil por rol | US-13 a US-30 | La API expone registro, inicio de sesión y perfiles. Angular tiene formulario de acceso y paneles por rol. | Repetir la navegación a registro y confirmar verificación por correo, recuperación y preferencias con evidencia específica. |
| Propiedades, catálogo de componentes e inventario | US-31 a US-39, US-62 | Componentes, tipos, propiedades y stock disponen de operaciones REST. Hay pruebas de integración con Karate y un caso de sistema para el CRUD de propiedades. | Verificar aislamiento por propietario y confirmar la deducción de stock al completar un servicio. |
| Contratación, seguimiento e historial | US-40 a US-47, US-58, US-59, US-63 | El backend recibe datos de ubicación, recibo y servicio en las solicitudes. Conserva estados de atención y permite consultar solicitudes por cliente y operaciones por técnico. | Verificar de extremo a extremo el asistente, la cancelación visible para el cliente, el límite por plan y la notificación de asignación. |
| Agenda, cobertura y catálogo del técnico | US-48 a US-56 | La API maneja horarios y servicios con componentes, restricciones y políticas. Karate prueba solicitudes, servicios y horarios. | Verificar en interfaz los bloqueos, traslados y precios por zona. |
| Beneficios de suscripción | US-12, US-57 y las historias técnicas de EP-09 | Las pantallas muestran los planes y su propuesta de valor. | Confirmar cobro, historial de facturación y reglas de prioridad antes de acreditar la suscripción operativa. |
| Evidencias, reportes y reputación | US-28, US-60, US-61, US-64 a US-66 | Monitoring expone operaciones de servicio, reportes, fotos y calificaciones. Existen pruebas de integración para esos grupos. | Verificar el recorrido del técnico y del propietario en la aplicación y la asociación de las evidencias con una atención. |

Los intervalos de la matriz cubren US-01 a US-66. Algunas historias se relacionan con más de una capacidad. La cobertura del backlog describe el alcance planificado. La cobertura comprobada proviene de [los reportes de Karate](../README.md#612-core-integration-tests) y [los casos de sistema](../README.md#614-core-system-tests).

## Sprint 1

Las tareas reflejan el registro previo del equipo con identificadores propios y estimaciones revisadas. El estado indica qué evidencia se pudo relacionar con cada tarea.

| Tarea | Historia | Evidencia | Verificación restante |
|---|---|---|---|
| SP1-T01 | US-08 | La landing y la sección [perfiles del equipo](../README.md#112-perfiles-de-integrantes-del-equipo) presentan a la startup y a sus integrantes. | Revisar enlaces y texto alternativo en cada publicación. |
| SP1-T02 | US-27 | ST-WEB-01 abre el panel del propietario y ST-WEB-02 comprueba la vista de propiedades. | Repetir la prueba en la versión web publicada. |
| SP1-T03 | US-27 | Las evidencias de [aplicación web](../README.md#523-implemented-frontend-web-application-evidence) muestran el panel del técnico. | Ejecutar un recorrido autenticado de agenda y seguimiento como técnico. |
| SP1-T04 | US-13 | El formulario está documentado. ST-WEB-03 registró una redirección incorrecta al abrir el registro desde el login. | Aprueba cuando el enlace abre el formulario y la cuenta sintética puede completar el registro. |
| SP1-T05 | US-17 | ST-WEB-01 pasó con una cuenta sintética de propietario. | Extender la prueba al rol de técnico. |
| SP1-T06 | TS-13 | [Render](../README.md#732-production-deployment-pipeline-components) muestra el arranque con Neon y Swagger publicado. | Registrar nuevamente la consulta de salud en el siguiente despliegue. |

## Sprint 2

Las siete tareas del sprint suman 42 horas estimadas. SP2-T01 a SP2-T03 cubren reglas y correcciones de inventario. SP2-T04 y SP2-T05 reúnen las suites de integración y sus escenarios. SP2-T06 y SP2-T07 integran evidencias y colaboración. Las horas son estimaciones añadidas al revisar el informe. El tablero conserva el registro del sprint original.

[Planificación y tareas del Sprint 2](../README.md#sprint-planning-2) · [Tablero de ElectroLink](https://trello.com/b/vEA621A6/electrolink-product-backlog) · [Evidencia del Capítulo VI](../assets/evidence/cap6/av2/README.md)
