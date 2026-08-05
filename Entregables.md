<details>

<summary>Entregable - Sprint #0</summary>

# Sprint #0

## 1. Generalidades del Proyecto

- ### Descripción del problema y su solución software:

UniEstilos es una empresa dedicada a la confección de prendas textiles que actualmente gestiona gran parte de sus procesos mediante documentos físicos, hojas de cálculo y comunicación verbal entre las diferentes áreas de trabajo. Esta forma de operar genera dificultades para conocer el estado real de cada pedido, realizar seguimiento a las actividades pendientes, mantener la trazabilidad de las órdenes y coordinar eficientemente el trabajo entre los distintos responsables del proceso productivo.

La información relacionada con cada pedido se encuentra distribuida entre diferentes personas, archivos y medios de comunicación, lo que incrementa la dependencia del administrador de la empresa, quien concentra gran parte del conocimiento sobre el estado de las órdenes. Como consecuencia, la empresa presenta dificultades para identificar retrasos, priorizar pedidos, detectar inconsistencias y acceder rápidamente a información confiable para la toma de decisiones.

Como solución se propone desarrollar una plataforma web para la gestión y seguimiento de órdenes de producción, basada en las capacidades de un sistema ERP y adaptada al flujo de trabajo de UniEstilos. La plataforma permitirá centralizar toda la información de cada orden en un único sistema, controlar el avance de las diferentes etapas del proceso, gestionar usuarios según sus responsabilidades, almacenar documentos y evidencias, generar notificaciones y facilitar la consulta del estado de la producción mediante un tablero general.

Adicionalmente, se integrará un asistente basado en inteligencia artificial que permitirá al administrador realizar consultas sobre el estado de la producción y generar reportes de manera rápida utilizando la información almacenada en el sistema.

- ### Personas y roles del proyecto:

| Integrante | Correo institucional | Rol |
|------------|----------------------|-----|
| Juan José Diaz | jjdiazr@eafit.edu.co |  |
| Jerónimo Campuzano | jcampuzanc@eafit.edu.co |  |
| Leidy D. Roldán | ldroldano@eafit.edu.co |  |
| Juan José Escobar | jjescobars@eafit.edu.co |  |
| Juan Sebastián Lizcano | jslizcanou@eafit.edu.co |  |

- ### Público objetivo y contexto:

La solución está dirigida principalmente a pequeñas y medianas empresas del sector textil y de confección que requieren mejorar el seguimiento y la gestión de sus órdenes de producción mediante herramientas digitales.

En su primera versión, el sistema será desarrollado específicamente para UniEstilos, cuyos principales usuarios serán:

- **Administrador de la empresa:** responsable de registrar las órdenes, supervisar el estado general de la producción, consultar reportes y realizar seguimiento a los pedidos.
- **Secretaria:** encargada de registrar información administrativa relacionada con las órdenes y apoyar la gestión documental.
- **Diseñadora:** responsable de elaborar y adjuntar las fichas técnicas, diseños y especificaciones de cada pedido.
- **Responsables de producción:** personal encargado de las etapas de corte, logística, terminación y despacho, quienes actualizarán el avance de cada orden.

Todos estos usuarios interactuarán con una plataforma web centralizada mediante computadores o dispositivos móviles con acceso a Internet, dependiendo de sus funciones dentro de la empresa.

El sistema también interactuará con una base de datos central para almacenar toda la información de las órdenes, un sistema de almacenamiento de documentos y un módulo de inteligencia artificial encargado de facilitar consultas e informes sobre el estado de la producción.

- ### Descripción del proceso de interacción:

El sistema propuesto digitaliza el flujo de producción de UniEstilos permitiendo que cada orden avance de forma controlada entre las diferentes áreas de la empresa. Cada usuario interactúa únicamente con las actividades correspondientes a su rol, mientras que toda la información permanece centralizada y disponible para consulta según los permisos asignados.

El proceso inicia cuando el administrador registra una nueva orden de producción, ingresando la información general del pedido, como cliente, productos solicitados, precios y fecha de entrega. Posteriormente, la orden es asignada para su programación y continúa hacia el área de diseño, donde se adjuntan la ficha técnica y las especificaciones necesarias para la fabricación.

A continuación, la secretaria registra la validación de insumos y verifica la disponibilidad de materiales. En caso de que existan faltantes, el sistema genera una alerta para realizar los ajustes necesarios antes de continuar con la producción.

Una vez validada la disponibilidad de insumos, la orden avanza por las diferentes etapas de producción (corte, procesos de logística y despacho hacia los talleres satélite), donde cada responsable registra el avance de las actividades bajo su responsabilidad.

Los talleres satélite realizan la confección de las prendas y posteriormente reportan el retorno del trabajo a la empresa. Una vez recibidas las prendas, se realiza la verificación de calidad. Si se detectan inconsistencias o defectos, la orden puede regresar a una etapa anterior para su corrección, manteniendo siempre el historial de cambios y responsables.

Cuando la producción finaliza satisfactoriamente, el área de terminación registra la finalización del proceso y la secretaria genera la documentación necesaria para el despacho y la facturación correspondiente. Finalmente, la orden cambia a estado Despachada, quedando almacenado todo su historial dentro del sistema.

Durante todo el ciclo de vida de la orden, el administrador puede consultar un tablero general que muestra el estado de cada pedido en tiempo real, así como utilizar un asistente basado en inteligencia artificial para realizar consultas e informes sobre la producción sin necesidad de revisar manualmente cada orden.

<img width="1619" height="720" alt="to_be_2" src="https://github.com/user-attachments/assets/9f77e24b-571f-4275-b84f-03dd8a0e1903" />

- ### Acuerdo con el Cliente:

El desarrollo del sistema para UniEstilos se realiza en el marco de la asignatura Proyecto de Ingeniería de Software, con fines académicos y sin costo durante el semestre. El alcance corresponde a lo definido en el levantamiento de requisitos: gestión centralizada de órdenes, trazabilidad por etapas, roles y permisos, documentación y evidencias por pedido, notificaciones, tablero de seguimiento y el asistente de IA para consultas y reportes.

Por su parte, UniEstilos se compromete a facilitar la información necesaria durante el levantamiento de requisitos, designar un representante que atienda las consultas del equipo a lo largo del proyecto, y brindar retroalimentación oportuna sobre el funcionamiento del software a medida que avanza el desarrollo.

Al finalizar el desarrollo, UniEstilos tendrá un período de prueba de algunas semanas para usar el sistema en su operación real e integrarlo a su flujo de trabajo. Durante ese tiempo se compromete a probar el sistema activamente y reportar oportunamente los errores o inconvenientes que encuentre, mientras el equipo estará disponible para corregirlos y resolver dudas sobre lo entregado dentro del alcance acordado; solicitudes de funcionalidades nuevas se evaluarán aparte y no hacen parte de esta corrección.

Terminado el período de prueba, cualquier soporte adicional, mantenimiento o nuevas funcionalidades pasan a ser un servicio pagado, acordado por separado — este es el punto donde el proyecto podría recibir financiación. Hasta ahí, todo el desarrollo es gratuito por ser parte del curso.

Dos aclaraciones importantes: si el sistema se despliega en un servidor o servicio contratado por UniEstilos (por ejemplo un VPS con Odoo), el equipo no responde por fallas del proveedor de hosting, cortes de energía o de Internet, ni por daños físicos del servidor; y una vez cerrado el proyecto, UniEstilos es responsable de mantener sus propias copias de seguridad, salvo que contrate un servicio de mantenimiento posterior. El software y la documentación quedan para uso de UniEstilos, y el equipo conserva el derecho de usar el código fuente como evidencia académica sin divulgar información confidencial de la empresa.

[ACUERDO DE COLABORACIÓN PARA EL DESARROLLO DEL PROYECTO INTEGRADOR 2.pdf](https://github.com/user-attachments/files/30754543/ACUERDO.DE.COLABORACION.PARA.EL.DESARROLLO.DEL.PROYECTO.INTEGRADOR.2.pdf)

- ### Evidencias de ceremonias:

## Evidencia 1 – Reunión de levantamiento de información

Fecha: 22 de julio de 2026

### Descripción de la reunión:

Se realizó la reunión de inicio con la empresa Uniestilo, ubicada en Marinilla, liderada por la señora Laura, hija del propietario de la empresa, el señor Néstor.

Durante la sesión se presentó la empresa, su actividad principal dentro del sector de confección y el contexto general de su operación. Se explicó el funcionamiento actual de la empresa, haciendo énfasis en la gestión manual de los pedidos y en la forma en que estos avanzan a través de las diferentes etapas del proceso productivo.

Esta reunión permitió al equipo obtener una visión general del negocio, comprender la estructura básica de la organización y conocer el contexto sobre el cual se desarrollará el proyecto.

<img width="799" height="448" alt="image" src="https://github.com/user-attachments/assets/5432938c-fd7b-4fc5-bd48-0d6ec56dc2a6" />


## Evidencia 2 – Reunión de análisis del proceso de negocio

Fecha: 27 de julio de 2026

### Descripción de la reunión:

En esta sesión se profundizó en el flujo de trabajo de cada una de las áreas involucradas en el proceso de confección.

La empresa explicó detalladamente cómo se gestionan actualmente los pedidos y las principales dificultades que enfrentan, destacando que el señor Néstor es quien concentra toda la información relacionada con el estado de cada pedido y el seguimiento del proceso productivo.

También se explicó el proceso de distribución de telas e insumos hacia los talleres satélite, conformados principalmente por madres cabeza de hogar, quienes realizan gran parte de la confección de las prendas antes de devolverlas a la empresa para continuar con las etapas posteriores del proceso.

Como resultado de esta reunión, el equipo logró comprender con mayor detalle las funciones de cada área, el flujo operativo de la empresa y las principales oportunidades de mejora que podrían abordarse mediante el desarrollo del sistema.

<img width="793" height="447" alt="image" src="https://github.com/user-attachments/assets/3a374d2e-1bb5-4c4b-b16a-0ae6e602628e" />

## Evidencia 3 – Validación del proceso y levantamiento de requisitos

Fecha: 29 de julio de 2026

### Descripción de la reunión:

Durante esta reunión el equipo presentó a la empresa el diagrama de flujo elaborado a partir de la información recopilada en las sesiones anteriores.

El señor Néstor y la señora Laura realizaron observaciones y correcciones al flujo propuesto, permitiendo validar cada una de las actividades y asegurar que el proceso representara de manera fiel la operación real de la empresa.

Posteriormente, se realizó un análisis conjunto de cada etapa del proceso con el objetivo de identificar los requisitos funcionales y las necesidades específicas de cada área. Se discutieron aspectos relacionados con la gestión de los talleres satélite, el seguimiento de los pedidos y la información que el sistema debería proporcionar para facilitar el control de la producción.

Adicionalmente, se definieron los diferentes perfiles de usuario y los permisos que tendrá cada área dentro de la aplicación. Se estableció que el señor Néstor contará con una visión integral del proceso, permitiéndole monitorear el estado de cada pedido, identificar retrasos, detectar inconvenientes durante la producción y realizar un seguimiento más eficiente de toda la operación.

Como resultado de esta reunión, se consolidó el alcance funcional inicial del sistema y se obtuvieron los insumos necesarios para la definición de los requisitos del Sprint 0.

<img width="802" height="463" alt="image" src="https://github.com/user-attachments/assets/1ed52204-0ff3-4091-8738-667bab7c490f" />


- ### Glosario de términos:

| Término | Definición |
|----------|------------|
| **ERP (Enterprise Resource Planning)** | Sistema de planificación de recursos empresariales que integra y centraliza diferentes procesos de una organización en una única plataforma. |
| **Trazabilidad** | Capacidad de conocer el recorrido, estado, responsables y cambios realizados sobre una orden durante todo su ciclo de vida. |
| **Taller satélite** | Taller externo encargado de confeccionar las prendas asignadas por UniEstilos. |
| **Ficha técnica** | Documento que contiene las especificaciones necesarias para fabricar una prenda, incluyendo materiales, medidas y características de diseño. |
| **Tablero de seguimiento** | Vista general que permite consultar el estado y avance de todas las órdenes registradas en el sistema. |
| **Asistente de inteligencia artificial** | Componente del sistema que permite realizar consultas y generar reportes utilizando la información almacenada en la plataforma mediante lenguaje natural. |
| **Orden de producción** | Registro que contiene toda la información necesaria para fabricar un pedido solicitado por un cliente. |
| **Rol** | Conjunto de permisos y responsabilidades asignados a un usuario dentro del sistema. |

---

## 2. Determinación de Necesidades

La información fue recopilada mediante reuniones con el cliente, análisis del proceso actual, elaboración de diagramas de flujo y validación conjunta de la información obtenida. A partir de estas actividades se identificaron las necesidades del negocio y los requisitos funcionales iniciales que deberá cubrir la solución propuesta.

- ## Técnicas de elicitación utilizadas

Para recopilar, analizar y validar la información proporcionada por la empresa se utilizaron diferentes técnicas de elicitación de requerimientos.

| Técnica | Descripción | Objetivo | Resultado obtenido |
|---|---|---|---|
| Entrevista semiestructurada | Se realizaron reuniones con preguntas previamente definidas y preguntas adicionales que surgieron durante la conversación con los representantes de la empresa. | Conocer el funcionamiento general de Uniestilo, comprender sus procesos e identificar las principales dificultades del negocio. | Se obtuvo información sobre la gestión actual de los pedidos, las áreas involucradas, el trabajo realizado por los talleres satélite y las necesidades iniciales de la empresa. |
| Análisis del proceso actual | El equipo analizó la información suministrada por el cliente para comprender el recorrido de un pedido a través de las diferentes etapas del proceso de confección. | Identificar el orden de las actividades, los responsables, las validaciones y los puntos críticos del proceso. | Se identificó que gran parte de la información se gestiona manualmente y que el propietario concentra el conocimiento sobre el estado de los pedidos. |
| Modelado de procesos | A partir de la información recopilada se elaboró un diagrama de flujo para representar gráficamente el proceso actual de la empresa. | Facilitar la comprensión del flujo de trabajo y comprobar que el equipo hubiera interpretado correctamente la información proporcionada. | Se obtuvo una representación inicial del proceso de confección, la cual posteriormente fue revisada por el cliente. |
| Validación con el cliente | El diagrama de flujo y la información recopilada fueron presentados a los representantes de la empresa para recibir observaciones y correcciones. | Confirmar que la documentación representara correctamente el funcionamiento real de la empresa. | Se corrigieron y complementaron algunas etapas del proceso y se aclararon las necesidades específicas de cada área. |
| Análisis de necesidades | Después de validar el proceso, el equipo examinó las dificultades mencionadas por el cliente y las relacionó con posibles funcionalidades del sistema. | Transformar las necesidades del negocio en requisitos funcionales iniciales. | Se identificaron funcionalidades relacionadas con la gestión de pedidos, seguimiento de etapas, control de talleres satélite, usuarios, permisos, alertas y consulta del estado de la producción. |

Las técnicas utilizadas permitieron obtener la información de manera progresiva. Inicialmente se conoció el contexto general de la empresa; posteriormente se profundizó en cada una de las etapas del proceso y, finalmente, se validó la información con el cliente para identificar los requisitos de la solución.

- ## Participantes en el proceso de elicitación

En las actividades de elicitación participaron representantes de la empresa Uniestilo y los integrantes del equipo encargado del desarrollo del proyecto.

| Participante | Rol dentro del proceso | Responsabilidad |
|---|---|---|
| Néstor | Propietario de Uniestilo y principal interesado del proyecto | Explicar el funcionamiento general de la empresa, detallar el proceso de producción, comunicar las principales dificultades y validar las necesidades que deberá atender el sistema. |
| Laura | Representante de Uniestilo e hija del propietario | Presentar el contexto general de la empresa, apoyar la explicación de los procesos y participar en la validación de la información recopilada. |
| Equipo del proyecto | Equipo de análisis y desarrollo | Preparar y realizar las entrevistas, recopilar la información, analizar los procesos, elaborar el diagrama de flujo, identificar las necesidades y documentar los requisitos funcionales iniciales. |

- ### Requisitos Funcionales:

| Requisito Funcional | Módulo | Descripción | Historias de Usuario Relacionadas | 
|:--------------------|:-------|:------------|:----------------------------------|
| **RF-01** | Gestión de pedidos | Registrar y administrar la información de las órdenes de producción desde su creación hasta su finalización. | HU-01, HU-02 |
| **RF-02** | Gestión de diseño | Gestionar la programación del área de diseño, la ficha técnica y la planificación de materiales. | HU-03, HU-04, HU-05 |
| **RF-03** | Gestión de telas e insumos | Controlar la disponibilidad de telas e insumos necesarios para iniciar la producción y gestionar alertas cuando exista material faltante. | HU-06, HU-07, HU-22, HU-23 |
| **RF-04** | Gestión de producción | Registrar y realizar el seguimiento de las diferentes etapas del proceso de confección, incluyendo corte, logística y talleres satélite. | HU-08, HU-09, HU-10, HU-11, HU-18 |
| **RF-05** | Gestión de despacho | Administrar las actividades finales del proceso, incluyendo marcación, terminación, documentación de despacho y facturación. | HU-12, HU-13, HU-19, HU-20 |
| **RF-06** | Tablero de seguimiento | Visualizar el estado de todas las órdenes, consultar su avance, mostrar alertas y permitir consultas mediante un asistente en lenguaje natural. | HU-14, HU-15, HU-21 | 
| **RF-07** | Gestión de usuarios y permisos | Controlar el acceso al sistema mediante autenticación y permisos según el rol de cada usuario. | HU-16, HU-17 | 

- ### Análisis de la competencia:

| Aplicación | Empresa | Costo aproximado | Funcionalidades principales | Diferenciador frente a la solución propuesta |
|:-----------|:--------|:----------------:|:----------------------------|:--------------------------------------------|
| **Odoo Manufacturing (MRP)** | Odoo S.A. | Desde **USD 31.10 por usuario/mes** (dependiendo del plan) | Gestión de órdenes de producción, inventario, compras, fabricación, reportes y planificación de recursos. | Es una plataforma ERP muy completa, pero requiere configurar numerosos módulos. La solución propuesta estará enfocada exclusivamente en el proceso de confección de Uniestilo, evitando funcionalidades innecesarias y adaptándose completamente a su flujo de trabajo. |
| **Katana Cloud Inventory** | Katana Technologies | Desde **USD 179 por mes** | Control de producción, inventario, órdenes de fabricación, materias primas y seguimiento del proceso productivo. | Está orientado a empresas manufactureras de diferentes sectores. El sistema propuesto incorpora el manejo específico de talleres satélite, el seguimiento detallado por áreas y los procesos particulares utilizados por Uniestilo. |
| **MRPeasy** | MRPeasy | Desde **USD 49 por usuario/mes** | Planeación de producción, órdenes de trabajo, inventario, compras, ventas y reportes. | Aunque ofrece herramientas de manufactura muy completas, su funcionamiento es genérico. La propuesta desarrollada estará diseñada específicamente para las necesidades identificadas durante la elicitación de requerimientos con Uniestilo, incluyendo el seguimiento personalizado de pedidos y la gestión de usuarios según el flujo operativo de la empresa. |
---

## 3. User Story Mapping y Backlog del Producto

- ### User Story Mapping:

<img width="1018" height="1080" alt="Story Mapping Uniestilo - tablero v1" src="https://github.com/user-attachments/assets/85595350-b649-4e7c-b972-d1eed83ddbda" />

- ### Backlog: 

**Enlace:** https://github.com/users/NoprauxX12/projects/7/views/3

**Reparto:** 8 / 8 / 7 · Must 11 (48%), Should 6, Could 6.

| ID | Historia | Épica | Prioridad | Sprint |
|---|---|---|---|---|
| HU-01 | Como **administrador**, cuando ingrese una orden, el sistema me debe pedir: # orden de compra, razón social, NIT, fecha de ingreso, fecha de entrega, contacto, celular, descripción, cantidad, tallas, valor y observaciones | Registro | Must | 1 |
| HU-08 | Como **corte**, cuando termine el proceso, el sistema debe permitirme marcar la sección como completada | Producción | Must | 1 |
| HU-10 | Como **logística**, cuando despache un lote a un taller —que es lo mismo que la orden entre a confección—, debo poder registrar en texto libre a qué taller fue y la descripción de las prendas | Producción | Must | 1 |
| HU-11 | Como **logística**, cuando reciba las prendas del taller, debo poder marcar que llegaron todas según lo enviado | Producción | Must | 1 |
| HU-12 | Como **marcación**, cuando llegue una orden, debo poder marcar que ya llegó | Despacho | Must | 1 |
| HU-19 | Como **terminación** (Marcela), cuando la orden esté lista, debo poder marcar que está preparada para despachar | Despacho | Must | 1 |
| HU-13 | Como **secretaria**, cuando la orden pase marcación, debo poder reportar las etiquetas, generar los documentos de despacho y marcar que ya se generó la factura. Con eso la orden queda completada | Despacho | Must | 1 |
| HU-14 | Como **administrador**, en el tablero debo poder ver todos los avances de cada sector sobre una orden | Tablero | Must | 1 |
| HU-16 | Como **usuario**, cuando ingrese debo poder hacerlo con mi propio usuario y mi rol, para que lo que reporte quede a mi nombre | Acceso | Must | 2 |
| HU-17 | Como **administrador**, el sistema debe mostrarle a cada usuario solo lo de su rol; únicamente yo veo todas las órdenes y etapas | Acceso | Must | 2 |
| HU-15 | Como **administrador**, cuando le pregunte al asistente en lenguaje natural por un pedido, debe responderme en qué etapa va. No toma decisiones: solo informa | Tablero | Must | 2 |
| HU-02 | Como **secretaria**, cuando envíe la cotización, debo poder marcar que se envió y que el cliente la aprobó. Sin adjuntar archivos | Registro | Should | 2 |
| HU-04 | Como **diseño**, cuando termine la ficha técnica, debo poder subir el archivo de Excel a la orden y marcar la sección completada | Diseño | Should | 2 |
| HU-06 | Como **secretaria**, cuando valide telas y falte material, debo poder enviar una alerta con el número de orden y detalles al administrador | Telas | Should | 2 |
| HU-07 | Como **administrador**, la alerta de tela me debe aparecer en el tablero dentro de la aplicación (no por correo), y debo poder marcarla como resuelta | Telas | Should | 2 |
| HU-22 | Como **secretaria**, cuando lleguen las telas pedidas, debo poder marcar que ya están en la empresa para liberar la orden hacia corte | Telas | Should | 2 |
| HU-18 | Como **administrador**, cuando el chequeo de calidad detecte un defecto y el contrato lo permita, debo poder crear una nueva orden de corrección enlazada a la original | Producción | Should | 3 |
| HU-03 | Como **secretaria**, en la programación a diseño debo poder armar una lista de 5 o 6 clientes en orden, con # de programación, razón social, referencias y totales por referencia | Diseño | Could | 3 |
| HU-05 | Como **secretaria**, cuando programe una orden, debo poder tomar la descripción de cada ítem y programar la cantidad de tela | Diseño | Could | 3 |
| HU-09 | Como **logística**, cuando reciba el lote clasificado tras el corte (sublimado, bordado o estampado), debo poder marcar si está recogido y si está bordado | Producción | Could | 3 |
| HU-23 | Como **secretaria**, cuando valide los insumos, debo poder sacar el listado según la orden de compra y marcarlos como validados. Sin alerta | Telas | Could | 3 |
| HU-20 | Como **administrador**, cuando una orden se acerque a su fecha de entrega, el sistema debe alertarme a mí y al área donde está parada | Despacho | Could | 3 |
| HU-21 | Como **administrador**, el asistente me debe señalar las órdenes atrasadas, notificaciones pendientes y sugerencias, sin decidir por mí | Tablero | Could | 3 |

- ### Sprint 1 Planning:

**Objetivo:** Que una orden atraviese el sistema de punta a punta. Se crea el pedido → corte marca → logística despacha al taller y recibe de vuelta → marcación → terminación → secretaría cierra con etiquetas, despacho y factura → todo visible en el tablero.

| ID | Historia | Criterios de Aceptación | Esfuerzo | Responsable |
|---|---|---|---|---|
| HU-01 | Como **administrador**, cuando ingrese una orden, el sistema me debe pedir: # orden de compra, razón social, NIT, fecha de ingreso, fecha de entrega, contacto, celular, descripción, cantidad, tallas, valor y observaciones | • El formulario pide los 12 campos definidos<br>• Observaciones es el único opcional; los otros 11 son obligatorios<br>• No permite guardar si falta un obligatorio, y señala cuál<br>• La fecha de entrega no puede ser anterior a la de ingreso<br>• No se pueden registrar dos órdenes con el mismo # de orden de compra<br>• Al guardar, la orden aparece en el tablero con estado *Registrada* | 8 | Juan José Díaz |
| HU-08 | Como **corte**, cuando termine el proceso, el sistema debe permitirme marcar la sección como completada | • Hay una acción en la orden para marcar corte como completado<br>• Al marcarla, la orden avanza de etapa y el tablero lo refleja de inmediato<br>• Queda registro de quién marcó y cuándo<br>• Si la orden no está registrada, la acción no está disponible<br>• Una etapa ya marcada no se puede volver a marcar | 3 | Leidy Roldán |
| HU-10 | Como **logística**, cuando despache un lote a un taller —que es lo mismo que la orden entre a confección—, debo poder registrar en texto libre a qué taller fue y la descripción de las prendas | • El formulario pide el taller (texto libre) y la descripción de las prendas<br>• No permite marcar como despachado si el taller está vacío<br>• Al despachar, la orden queda en estado *En confección*<br>• Queda registro de quién despachó y cuándo<br>• No se puede despachar si corte no está completado<br>• El taller registrado queda visible en la orden | 5 | Juan José Escobar |
| HU-11 | Como **logística**, cuando reciba las prendas del taller, debo poder marcar que llegaron todas según lo enviado | • Hay una acción para confirmar la recepción de las prendas<br>• Al confirmar se muestra la descripción de lo que se envió (HU-10) para comparar<br>• Solo se puede confirmar si la orden fue despachada antes<br>• Al confirmar, la orden avanza de etapa y el tablero lo refleja<br>• Queda registro de quién confirmó y cuándo | 3 | Juan José Díaz |
| HU-12 | Como **marcación**, cuando llegue una orden, debo poder marcar que ya llegó | • Hay una acción para marcar que la orden llegó a marcación<br>• Solo está disponible si logística ya confirmó la recepción (HU-11)<br>• Al marcarla, la orden aparece en el tablero en la etapa de marcación<br>• Queda registro de quién marcó y cuándo<br>• La marca no se puede repetir sobre la misma orden | 2 | Leidy Roldán |
| HU-13 | Como **secretaria**, cuando la orden pase marcación, debo poder reportar las etiquetas, generar los documentos de despacho y marcar que ya se generó la factura. Con eso la orden queda completada | • Las tres cosas se reportan por separado: etiquetas, documentos de despacho y factura generada<br>• La orden no se puede completar si falta cualquiera de las tres<br>• Solo se puede cerrar una orden en estado *Lista para despachar* (HU-19)<br>• Al completar las tres, la orden pasa a *Completada* y sale del listado de órdenes en curso<br>• Queda registro de quién cerró la orden y cuándo<br>• Una orden completada ya no admite cambios en sus etapas | 8 | Juan José Escobar |
| HU-14 | Como **administrador**, en el tablero debo poder ver todos los avances de cada sector sobre una orden | • El tablero muestra una fila por orden y una columna por etapa<br>• Cada etapa se ve como completada o pendiente, sin ambigüedad<br>• Al abrir una orden se ve quién reportó cada etapa y cuándo<br>• El tablero muestra # de orden de compra, razón social y fecha de entrega<br>• Cuando un área marca su etapa, el cambio se ve sin recargar manualmente<br>• Si no hay órdenes, muestra un mensaje en vez de una pantalla vacía | 8 | Juan Sebastián Lizcano |
| HU-19 | Como **terminación** (Marcela), cuando la orden esté lista, debo poder marcar que está preparada para despachar | • Hay una acción para marcar que terminación dejó todo listo<br>• Solo está disponible si la orden ya pasó por marcación (HU-12)<br>• Al marcarla, la orden queda *Lista para despachar* y le aparece a secretaría<br>• Queda registro de quién marcó y cuándo | 2 | Jerónimo Campuzano |
---

## 4. Diseño de Arquitectura

- ### Alcance: 

- ### Dimensiones del sistema y Requisitos no funcionales:

- ### Modelado del dominio:

- ### Descripción de los componentes:

- ### Diagrama de componentes del sistema:

---

## 5. Diseño de Interfaces

- ### Prototipo: 

**Enlace:** https://guitar-insert-95761565.figma.site/

- ### Prueba de prototipo:

</details>

---

<!-- # Sprint 1 -->

<!-- # Sprint 2 -->

<!-- # Sprint 3 -->

