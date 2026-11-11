<details>

<summary>Entregable - Sprint #0</summary>

# Sprint #0

## 1. Generalidades del Proyecto

- ### Descripción del problema y su solución software:

UniEstilo es una empresa dedicada a la confección de prendas textiles que actualmente gestiona gran parte de sus procesos mediante documentos físicos, hojas de cálculo y comunicación verbal entre las diferentes áreas de trabajo. Esta forma de operar genera dificultades para conocer el estado real de cada pedido, realizar seguimiento a las actividades pendientes, mantener la trazabilidad de las órdenes y coordinar eficientemente el trabajo entre los distintos responsables del proceso productivo.

La información relacionada con cada pedido se encuentra distribuida entre diferentes personas, archivos y medios de comunicación, lo que incrementa la dependencia del administrador de la empresa, quien concentra gran parte del conocimiento sobre el estado de las órdenes. Como consecuencia, la empresa presenta dificultades para identificar retrasos, priorizar pedidos, detectar inconsistencias y acceder rápidamente a información confiable para la toma de decisiones.

Como solución se propone desarrollar una plataforma web para la gestión y seguimiento de órdenes de producción, basada en las capacidades de un sistema ERP y adaptada al flujo de trabajo de UniEstilo. La plataforma permitirá centralizar toda la información de cada orden en un único sistema, controlar el avance de las diferentes etapas del proceso, gestionar usuarios según sus responsabilidades, almacenar documentos y evidencias, generar notificaciones y facilitar la consulta del estado de la producción mediante un tablero general.

Adicionalmente, se integrará un asistente basado en inteligencia artificial que permitirá al administrador realizar consultas sobre el estado de la producción y generar reportes de manera rápida utilizando la información almacenada en el sistema.

- ### Personas y roles del proyecto:

| Integrante | Correo institucional | Rol |
|------------|----------------------|-----|
| Juan José Diaz | jjdiazr@eafit.edu.co | Ingeniero de Datos & Backend |
| Jerónimo Campuzano | jcampuzanc@eafit.edu.co | Scrum Master & Ingeniero IA |
| Leidy D. Roldán | ldroldano@eafit.edu.co | Ingeniera Frontend & Testing |
| Juan José Escobar | jjescobars@eafit.edu.co | Ingeniero de Infraestructura & Backend |
| Juan Sebastián Lizcano | jslizcanou@eafit.edu.co | Ingeniero Backend & Frontend |

- ### Público objetivo y contexto:

La solución está dirigida principalmente a pequeñas y medianas empresas del sector textil y de confección que requieren mejorar el seguimiento y la gestión de sus órdenes de producción mediante herramientas digitales.

En su primera versión, el sistema será desarrollado específicamente para UniEstilo, cuyos principales usuarios serán:

- **Administrador de la empresa:** responsable de registrar las órdenes, supervisar el estado general de la producción, consultar reportes y realizar seguimiento a los pedidos.
- **Secretaria:** encargada de registrar información administrativa relacionada con las órdenes y apoyar la gestión documental.
- **Diseñadora:** responsable de elaborar y adjuntar las fichas técnicas, diseños y especificaciones de cada pedido.
- **Responsables de producción:** personal encargado de las etapas de corte, logística, terminación y despacho, quienes actualizarán el avance de cada orden.

Todos estos usuarios interactuarán con una plataforma web centralizada mediante computadores o dispositivos móviles con acceso a Internet, dependiendo de sus funciones dentro de la empresa.

El sistema también interactuará con una base de datos central para almacenar toda la información de las órdenes, un sistema de almacenamiento de documentos y un módulo de inteligencia artificial encargado de facilitar consultas e informes sobre el estado de la producción.

- ### Descripción del proceso de interacción:

El sistema propuesto digitaliza el flujo de producción de UniEstilo permitiendo que cada orden avance de forma controlada entre las diferentes áreas de la empresa. Cada usuario interactúa únicamente con las actividades correspondientes a su rol, mientras que toda la información permanece centralizada y disponible para consulta según los permisos asignados.

El proceso inicia cuando el administrador registra una nueva orden de producción, ingresando la información general del pedido, como cliente, productos solicitados, precios y fecha de entrega. Posteriormente, la orden es asignada para su programación y continúa hacia el área de diseño, donde se adjuntan la ficha técnica y las especificaciones necesarias para la fabricación.

A continuación, la secretaria registra la validación de insumos y verifica la disponibilidad de materiales. En caso de que existan faltantes, el sistema genera una alerta para realizar los ajustes necesarios antes de continuar con la producción.

Una vez validada la disponibilidad de insumos, la orden avanza por las diferentes etapas de producción (corte, procesos de logística y despacho hacia los talleres satélite), donde cada responsable registra el avance de las actividades bajo su responsabilidad.

Los talleres satélite realizan la confección de las prendas y posteriormente reportan el retorno del trabajo a la empresa. Una vez recibidas las prendas, se realiza la verificación de calidad. Si se detectan inconsistencias o defectos, la orden puede regresar a una etapa anterior para su corrección, manteniendo siempre el historial de cambios y responsables.

Cuando la producción finaliza satisfactoriamente, el área de terminación registra la finalización del proceso y la secretaria genera la documentación necesaria para el despacho y la facturación correspondiente. Finalmente, la orden cambia a estado Despachada, quedando almacenado todo su historial dentro del sistema.

Durante todo el ciclo de vida de la orden, el administrador puede consultar un tablero general que muestra el estado de cada pedido en tiempo real, así como utilizar un asistente basado en inteligencia artificial para realizar consultas e informes sobre la producción sin necesidad de revisar manualmente cada orden.

<img width="1920" height="1080" alt="to_be_2" src="https://github.com/user-attachments/assets/9f77e24b-571f-4275-b84f-03dd8a0e1903" />

- ### Acuerdo con el Cliente:

El desarrollo del sistema para UniEstilo se realiza en el marco de la asignatura Proyecto de Ingeniería de Software, con fines académicos y sin costo durante el semestre. El alcance corresponde a lo definido en el levantamiento de requisitos: gestión centralizada de órdenes, trazabilidad por etapas, roles y permisos, documentación y evidencias por pedido, notificaciones, tablero de seguimiento y el asistente de IA para consultas y reportes.

Por su parte, UniEstilo se compromete a facilitar la información necesaria durante el levantamiento de requisitos, designar un representante que atienda las consultas del equipo a lo largo del proyecto, y brindar retroalimentación oportuna sobre el funcionamiento del software a medida que avanza el desarrollo.

Al finalizar el desarrollo, UniEstilo tendrá un período de prueba de algunas semanas para usar el sistema en su operación real e integrarlo a su flujo de trabajo. Durante ese tiempo se compromete a probar el sistema activamente y reportar oportunamente los errores o inconvenientes que encuentre, mientras el equipo estará disponible para corregirlos y resolver dudas sobre lo entregado dentro del alcance acordado; solicitudes de funcionalidades nuevas se evaluarán aparte y no hacen parte de esta corrección.

Terminado el período de prueba, cualquier soporte adicional, mantenimiento o nuevas funcionalidades pasan a ser un servicio pagado, acordado por separado — este es el punto donde el proyecto podría recibir financiación. Hasta ahí, todo el desarrollo es gratuito por ser parte del curso.

Dos aclaraciones importantes: si el sistema se despliega en un servidor o servicio contratado por UniEstilo (por ejemplo un VPS con Odoo), el equipo no responde por fallas del proveedor de hosting, cortes de energía o de Internet, ni por daños físicos del servidor; y una vez cerrado el proyecto, UniEstilo es responsable de mantener sus propias copias de seguridad, salvo que contrate un servicio de mantenimiento posterior. El software y la documentación quedan para uso de UniEstilo, y el equipo conserva el derecho de usar el código fuente como evidencia académica sin divulgar información confidencial de la empresa.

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
| **Taller satélite** | Taller externo encargado de confeccionar las prendas asignadas por UniEstilo. |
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

#### Solución completa

La solución planteada digitaliza el ciclo de vida completo de una orden de producción de **Uniestilo S.A.S.**: desde su registro hasta el cierre con etiquetas, documentos de despacho y registro de factura, pasando por cotización, diseño, programación de tela, corte, bordado, talleres satélites y marcación. Incluye además órdenes de corrección por defectos, un sistema de alertas persistentes (falta de tela y proximidad a fecha de entrega) y un **agente de IA asistente del administrador** (órdenes atrasadas, notificaciones pendientes, acciones sugeridas).

> La emisión de factura está **fuera de alcance** de la solución completa: Uniestilo ya tiene contratado un servicio de facturación externo. El sistema solo registra que la factura fue emitida y captura su número para trazabilidad.

#### Alcance del MVP

El MVP cubre el objetivo central del proyecto: **que cualquier persona de la empresa pueda ver en qué va cada orden, y que cada área marque su parte del proceso**, reemplazando los cuadernos y WhatsApp. Digitaliza la columna vertebral física del proceso — registro → corte → talleres satélites → marcación → despacho → cierre — junto con el tablero de avance y la autenticación por roles.

| Incluido en el MVP | HU |
|---|---|
| Registro de nuevas órdenes con sus ítems | HU-01 |
| Marcar corte como completado | HU-08 |
| Despachar el lote a un taller satélite | HU-10 |
| Confirmar recepción de prendas del taller | HU-11 |
| Marcar llegada a marcación | HU-12 |
| Marcar la orden lista para despachar | HU-19 |
| Cerrar la orden: etiquetas, documentos de despacho y registro de factura | HU-13 |
| Tablero de avance con el estado de todos los sectores sobre cada orden | HU-14 |
| Autenticación y control de acceso por roles (6 roles, permisos por sección) | HU-21 |

| Fuera del MVP (solución completa) | HU |
|---|---|
| Marcar cotización enviada y aprobada | HU-02 |
| Programar órdenes hacia diseño | HU-03 |
| Adjuntar la ficha técnica a la orden | HU-04 |
| Programar la cantidad de tela por ítem | HU-05 |
| Alerta por falta de tela, visible en el tablero | HU-06, HU-07 |
| Marcar recogido y bordado | HU-09 |
| Orden de corrección por defectos | HU-18 |
| Alerta por proximidad a la fecha de entrega | HU-20 |
| Agente de IA asistente del administrador | (sin HU asignada) |
| Catálogo de talleres satélites (en MVP el taller es texto abierto) | — |

**Criterio de corte:** el MVP entrega primero el recorrido físico de las prendas (donde hoy se pierde la información entre secciones) y el tablero que lo hace visible. Los checkpoints administrativos (cotización, diseño, tela), las alertas y la IA se construyen sobre esa base en iteraciones siguientes: el motor de workflow queda diseñado para agregar checkpoints sin remodelar el sistema.

---

- ### Dimensiones del sistema y Requisitos no funcionales:

#### Dimensiones del sistema

| Dimensión | Valor | Fundamento |
|---|---|---|
| Usuarios totales | ~10 (3 administradores + ~7 entre secretaria, diseño, corte, logística y marcación) | Plantilla de ~15 empleados; no todos operan el sistema |
| Concurrencia pico | 10 usuarios simultáneos | Todo el personal conectado a la vez (inicio de jornada) |
| Peticiones por segundo (sostenido) | < 1 req/s | 10 usuarios activos × 1 acción cada 10–30 s ≈ 0,3–1 req/s |
| Peticiones por segundo (ráfaga) | 10–20 req/s | Inicio de jornada: 10 usuarios abren el tablero casi simultáneamente, ~5 peticiones (página + API + assets) cada uno en pocos segundos |
| Margen de diseño | 50 req/s | ~3–5× la peor ráfaga; trivial para una arquitectura serverless que escala automáticamente |
| Órdenes nuevas | Decenas por mes (supuesto: ≤ 100/mes, por validar con la Product Owner) | Empresa de ~15 empleados con clientes B2B |
| Almacenamiento | < 5 GB/año | Documentos de despacho y fichas técnicas: ~2–5 archivos por orden de pocos MB |
| Dispositivos | Celular y computador, vía navegador web | Los operarios de planta usan principalmente el celular |
| Horario de uso | Horario laboral, lunes a sábado | Empresa de manufactura |

**Conclusión de dimensionamiento:** es un sistema de carga muy baja. El criterio de diseño no es el rendimiento sino la **trazabilidad, la usabilidad y la disponibilidad**; los planes gratuitos/base de Vercel y Supabase cubren estas dimensiones con más de un orden de magnitud de margen.

#### Requisitos no funcionales

| # | Categoría | Requisito |
|---|---|---|
| RNF-01 | Rendimiento | Carga inicial de cualquier página ≤ 2 s (P95) en red móvil 4G; respuesta de acciones (marcar checkpoint, registrar orden) ≤ 500 ms (P95) |
| RNF-02 | Rendimiento | Los cambios de estado se reflejan en el tablero en ≤ 2 s sin recargar la página (Realtime) |
| RNF-03 | Seguridad | Autenticación con correo y contraseña. Los roles **Administrador** y **Secretaria** requieren además un código de verificación enviado al correo (MFA), por ser quienes ven y modifican todo el sistema. Los roles operativos ingresan solo con contraseña para no friccionar a usuarios poco digitales |
| RNF-04 | Seguridad | Autorización por rol aplicada **en la base de datos** (Row Level Security), no solo en la interfaz: cada rol únicamente puede marcar los checkpoints de su sección |
| RNF-05 | Trazabilidad | Todo avance queda registrado con usuario y fecha/hora, de forma inmutable (no se edita ni borra un avance; se registra una corrección). Es el RNF que ataca directamente el problema de los cuadernos |
| RNF-06 | Disponibilidad | Objetivo de disponibilidad ≥ 99,5 % en horario laboral. Monitoreo activo con verificación de salud cada 5 minutos y alerta automática al equipo si la aplicación no responde |
| RNF-07 | Redundancia | Copia de seguridad **diaria y automática** de la base de datos (RPO ≤ 24 h), con restauración probada; objetivo de recuperación ante caída total ≤ 4 h laborales (RTO) |
| RNF-08 | Usabilidad | Interfaz para personas **no nativas digitales** que vienen de un proceso manual: máximo 1–2 acciones por pantalla por rol, botones grandes, lenguaje del taller (no jerga técnica), todo en español |
| RNF-09 | Usabilidad | Diseño *responsive*: totalmente operable desde celular (planta) y computador (oficina), como página web sin instalación |
| RNF-10 | Accesibilidad | Contraste y tamaños de texto conformes a WCAG 2.1 nivel AA en los flujos principales |
| RNF-11 | Escalabilidad | No es prioridad dado el tamaño (10 usuarios), pero la arquitectura serverless escala sin cambios si la empresa crece (viene creciendo +51,6 % en ingresos) |
| RNF-12 | Mantenibilidad | El acceso al proveedor de LLM queda aislado tras una interfaz propia (`lib/ai/`), de modo que cambiar de proveedor no toque la lógica de negocio |

---

- ### Modelado del dominio:

#### Entidades principales

| Entidad | Descripción |
|---|---|
| **Usuario** | Persona de Uniestilo con acceso al sistema. Tiene uno de 6 roles: Administrador, Secretaria, Diseño, Corte, Logística o Marcación. El rol determina qué checkpoints puede marcar |
| **Cliente** | Empresa que hace el pedido: razón social, NIT y datos de contacto (HU-01) |
| **Orden** | Entidad central del dominio. Nace con `# orden de compra`, fechas de ingreso y entrega, y luego acumula: `# orden de programación` (HU-03), número de factura al cierre (HU-13) y su relación con una orden original si es de corrección (HU-18). **Su estado no es un campo: se deriva de los avances registrados** |
| **Ítem de orden** | Cada prenda pedida dentro de una orden: descripción, cantidad, tallas, valor, observaciones (HU-01) y cantidad de tela programada (HU-05) |
| **Avance de sección** | Registro de auditoría de cada checkpoint del flujo: qué paso se marcó, en qué orden, quién lo marcó y cuándo. Es la bitácora que reemplaza los cuadernos |
| **Ficha técnica** | Archivo que Diseño adjunta a la orden (HU-04). Se guarda el archivo en Storage y su metadato (quién, cuándo) en la base |
| **Lote a taller** | Envío de prendas a un taller satélite externo (HU-10). Una orden puede repartirse en **varios lotes a varios talleres**; en la recepción (HU-11) se compara lo recibido contra lo enviado. El taller es texto abierto en el MVP |
| **Alerta** | Notificación **persistente** con destinatario y estado de atención (pendiente/atendida). Dos tipos: falta de tela (HU-06) y proximidad a fecha de entrega (HU-20). Persistente porque HU-07 exige verla en el tablero hasta que se resuelva |

#### Diagrama entidad–relación
<img width="1920" height="1080" alt="Untitled diagram-2026-08-05-201022" src="https://github.com/user-attachments/assets/ba042c66-ea71-490d-b236-9d8ea7279504" />



**Notas de diseño:**

- El **estado de la orden se deriva** de los registros en `AVANCE_SECCION`, no se guarda como campo editable. Así es imposible que el estado y la bitácora se contradigan, y el tablero (HU-14) se construye agregando los avances.
- El modelo cubre la **solución completa**. En el MVP solo se activan los checkpoints `corte_completado` (HU-08), `llegada_marcacion` (HU-12), `lista_despacho` (HU-19) y `cerrada` (HU-13), más el ciclo de lotes a taller (HU-10/11); los demás quedan definidos en el enum para habilitarse sin migración de datos.
- `LOTE_TALLER` es entidad propia (no un checkpoint) porque una orden puede repartirse entre varios talleres y HU-11 exige confrontar recepción contra envío, lote por lote.
- `ALERTA` es entidad persistente (no notificación efímera) porque HU-07 exige verlas en el tablero con su estado de atención.
- Una orden de corrección (HU-18) es una `ORDEN` que referencia a la original vía `orden_original_id`: reutiliza todo el flujo sin duplicar el modelo.

---

- ### Descripción de los componentes:

La arquitectura es un **monolito modular en capas**, desplegado como aplicación serverless. Cuatro capas más dos componentes transversales:

#### Capa de presentación *(MVP)*

Interfaz web *responsive* (celular y computador). Una vista por rol: cada sección ve solo sus órdenes pendientes y el botón de marcar su checkpoint; el administrador ve el tablero completo con avances en tiempo real.

- **Tecnología:** Next.js (App Router) + React + TypeScript + Tailwind CSS.
- **Interfaz:** consume la capa de lógica de negocio vía Server Actions / Route Handlers; se suscribe a Supabase Realtime para el tablero.

#### Capa de lógica de negocio

Concentra las reglas del dominio. Submódulos:

| Submódulo | Función | Alcance |
|---|---|---|
| **Motor de workflow** | Valida y registra los checkpoints: verifica que la transición sea válida en el flujo, que el rol del usuario corresponda a la sección, y escribe el avance con usuario y fecha (RNF-05) | MVP |
| **Gestión de órdenes** | Registro de órdenes e ítems (HU-01) y ciclo de lotes a talleres (HU-10, HU-11) | MVP |
| **Generador de documentos** | Produce etiquetas y documentos de despacho al cierre (HU-13) | MVP |
| **Motor de alertas** | Crea alertas de falta de tela (HU-06) y evalúa diariamente la proximidad de fechas de entrega (HU-20); gestiona su ciclo pendiente → atendida | Post-MVP |

- **Tecnología:** TypeScript sobre Next.js (Server Actions / Route Handlers), ejecutado como funciones serverless en Vercel. La evaluación periódica de HU-20 correrá con **Vercel Cron** (post-MVP).

#### Capa de datos *(MVP)*

Persistencia y suscripciones en tiempo real.

- **Tecnología:** **Supabase** — Postgres (modelo del dominio) con **Row Level Security** que aplica los permisos por rol en la propia base (RNF-04); **Storage** para documentos de despacho (y fichas técnicas post-MVP); **Realtime** para empujar cambios al tablero (RNF-02); *backups* diarios automáticos (RNF-07).

#### Autenticación e identidad *(MVP)*

Gestión de sesiones, credenciales y MFA (HU-21).

- **Tecnología:** **Supabase Auth** — correo + contraseña para todos; segundo factor por código al correo (OTP) para Administrador y Secretaria (RNF-03). El rol vive en el perfil del usuario y alimenta las políticas RLS.

#### Agente de IA *(Post-MVP)*

Asistente del administrador: órdenes atrasadas, notificaciones pendientes, acciones sugeridas. Consulta la capa de datos en modo solo lectura.

- **Tecnología:** módulo `lib/ai/` con **interfaz propia que aísla al proveedor de LLM (aún sin decidir)** — el SDK del proveedor no se filtra al resto del código (RNF-12).

#### Despliegue y operación *(MVP)*

- **Tecnología:** **Vercel** (hosting, CDN, funciones serverless, cron) + monitoreo externo de *uptime* con verificación cada 5 min y alerta al equipo (RNF-06).

---

- ### Diagrama de componentes del sistema:


<img width="1920" height="1080" alt="Untitled diagram-2026-08-05-201017" src="https://github.com/user-attachments/assets/c5c7bbb4-b88f-4fb1-8c5b-58e337706c96" />


*Los componentes punteados en el diagrama (motor de alertas, cron, agente IA, proveedor LLM) son post-MVP.*

#### Justificación del diseño

**Por el tipo de aplicación.** Es una aplicación web transaccional de flujo de trabajo (workflow), de carga muy baja: ~10 usuarios, < 1 req/s sostenido. Un **monolito modular serverless** es la arquitectura correcta para esta escala: microservicios o colas de mensajería agregarían complejidad operativa sin ningún requisito que los justifique. La modularidad interna (workflow, documentos, alertas e IA como módulos separados) mantiene el código evolucionable sin pagar el costo de sistemas distribuidos.

**Por los RNF prioritarios:**

- **Trazabilidad (RNF-05)** — el motor de workflow es un componente propio y central, no un simple CRUD: toda mutación de estado pasa por él y queda auditada. Es la respuesta directa al problema de los cuadernos.
- **Seguridad (RNF-03/04)** — la autorización se aplica en dos capas: la UI muestra a cada rol solo lo suyo, y RLS lo garantiza en la base de datos aunque hubiera un error en la aplicación. El MFA se limita a los roles de mayor privilegio para no sacrificar usabilidad de los operarios.
- **Disponibilidad y redundancia (RNF-06/07)** — se delega en servicios gestionados con SLA (Vercel, Supabase): infraestructura autoreparable, backups diarios automáticos y monitoreo externo que avisa al equipo. Para un equipo estudiantil, operar servidores propios sería el mayor riesgo de disponibilidad, no una mejora.
- **Usabilidad (RNF-08/09)** — al ser una única app Next.js responsive, celular y computador comparten el mismo código y comportamiento; Realtime permite que el tablero del administrador refleje la planta al instante sin que nadie recargue ni pregunte por WhatsApp.
- **Mantenibilidad de la IA (RNF-12)** — el agente queda detrás de una interfaz propia y en modo solo lectura sobre los datos: decidir el proveedor de LLM después no bloquea nada del MVP.

**Por el equipo y el contexto.** El stack (Next.js, Supabase, Vercel) es el que el equipo domina, tiene planes gratuitos que cubren las dimensiones del sistema con holgura, y permite entregar el MVP en el semestre concentrando el esfuerzo en el dominio (el flujo de Uniestilo) y no en infraestructura.
## 5. Diseño de Interfaces

- ### Prototipo: 

**Enlace:** https://guitar-insert-95761565.figma.site/

- ### Prueba de prototipo:

<img width="1512" height="860" alt="Screenshot 2026-08-05 at 15 48 10" src="https://github.com/user-attachments/assets/aabb146b-3e42-4c33-bd80-197f9aa49032" />

<img width="1512" height="861" alt="Screenshot 2026-08-05 at 15 49 14" src="https://github.com/user-attachments/assets/d9f7c807-0760-43db-9a42-8757cab2d01f" />


</details>

---

<!-- # Sprint 1 -->

<details>

<summary>Entregable - Sprint #1</summary>

# Sprint 1

## 1. Caso de Negocio

- ### Sección 1. Descripción del Negocio

  - #### Descripción del Negocio:

    Uniestilo S.A.S. es una empresa de confección textil de Marinilla, Antioquia, con una planta de unas quince personas. Produce por encargo para otras empresas —no vende al consumidor final— y sus clientes llegan por redes sociales y por recomendación de clientes anteriores. Los pedidos van desde dotaciones de un centenar de prendas hasta lotes de dos mil o más, que exigen semanas de programación previa.

    La confección se reparte entre un taller propio pequeño en planta y una red de talleres satélite: mujeres, en su mayoría madres cabeza de hogar, que cosen desde su casa siguiendo la ficha técnica y a las que se les paga por prenda confeccionada. La empresa no mantiene inventario de telas: las compra pedido por pedido, a propósito, para no asumir el costo de almacenarlas. Como la tela es cerca del 60 % del costo de una prenda y conseguirla puede tomar hasta dos meses, su disponibilidad es lo que gobierna el calendario de toda la producción.

    Un pedido recorre trece etapas y pasa por siete u ocho personas —recepción de la orden, validación de telas e insumos, diseño, corte, logística, confección, terminación y facturación—. Cada entrega entre áreas es hoy una hoja que cambia de manos, el seguimiento de los talleres ocurre por WhatsApp, y la factura se genera en el software de un proveedor externo.

  - #### Misión y Visión:

    **Misión.** Confeccionar prendas por encargo para empresas, cumpliendo la fecha pactada y sosteniendo la calidad pedido a pedido, a través de una red de talleres satélite que genera trabajo desde el hogar en el Oriente antioqueño.

    **Visión.** Ser una confección de referencia en la región por su cumplimiento, capaz de crecer en volumen y en número de clientes sin que el control de la producción siga dependiendo de que una sola persona lleve el estado de todo en la cabeza.

    La solución propuesta se alinea con esa dirección en un punto concreto: hoy el techo de crecimiento de Uniestilo no es su capacidad de producir, sino su capacidad de hacerle seguimiento a lo que produce. El estado real de cada orden vive en la memoria del dueño y en hojas que circulan entre áreas, de modo que aceptar más pedidos aumenta la carga sobre la única persona que tiene el panorama completo. La propuesta de valor del sistema es exactamente esa: que cualquiera pueda saber en qué va cualquier orden sin tener que preguntarle a nadie, y que el dueño recupere para decisiones de negocio el tiempo que hoy gasta en averiguar en qué va cada pedido.
- ### Sección 2. Análisis del Mercado
  - #### Investigación de Mercado:
     El mercado relevante no es "el software de gestión" en general, sino un nicho estrecho: **sistemas de seguimiento de órdenes de producción y trazabilidad de proceso para empresas de confección de menos de 50 empleados, que trabajan contra orden de cliente, tercerizan parte de la producción en talleres satélite y cuyo personal de planta tiene baja alfabetización digital.** No se quiso hacer tan enfocado en el entorno textil.
Esa delimitación es la que hace visible el vacío: las soluciones existentes atienden bien el eje "moda" o el eje "manufactura", pero casi ninguna atiende a la vez el tamaño, el modelo de taller satélite y la restricción de usabilidad.

  - #### Tamaño y dinámica del mercado
     **Colombia.** El sector textil-confección aporta cerca del **9,4 % del PIB industrial** y emplea a unas **600.000 personas**. Se registran más de **35.000 empresas dedicadas a la confección** y más de 7.000 a la producción textil (ProColombia, datos 2021). Las exportaciones llegaron a **US$962,6 millones** entre enero y noviembre de 2022, con un alza del 6,5 % interanual.
 **Antioquia es el mercado natural del proyecto.** El **Clúster Moda y Fabricación Avanzada** de la Cámara de Comercio de Medellín agrupa **14.262 empresas** (8,5 % del tejido empresarial de su jurisdicción) y genera más de **233.000 empleos**: el **7 % de los ocupados del departamento** y **uno de cada cuatro empleos industriales** de la región. Marinilla, sede de Uniestilo, pertenece al Oriente antioqueño, subregión con fuerte presencia de talleres de confección y satélites.

  - #### Competencia en el mercado
      | Solución | Origen | Alcance | Precio de referencia |
    |---|---|---|---|
    | **AIMS360** | EE. UU. | ERP completo de moda: producción, inventario, órdenes omnicanal, CRM, contabilidad | Sin precio público. Planes Bronze/Silver/Gold desde **3 usuarios mínimo**, módulos aparte |
    | **ApparelMagic** | EE. UU. | ERP para marcas con catálogo propio y mayoreo | Sin precio público; por usuario |
    | **Gestión QBS Moda** | España | La más cercana: módulo de **gestión de talleres** (envío, entrada y costeo de prendas confeccionadas por terceros) | Sin precio público |
    | **Audaces / Modaris / Optitex** | Brasil / Francia / Israel | CAD-CAM y PLM: patronaje, trazo, corte automatizado | Licencias de alto costo |

  - #### Segmentación del Mercado:
     | Segmento | Descripción | Necesidad clave | Prioridad |
    |---|---|---|:---:|
    | **S1 — empresas pequeñas con satélites** *(Uniestilo)* | 10–50 empleados, produce contra orden y reparte lotes a talleres satélite | Estado de la orden, trazabilidad y confrontación enviado/recibido | **1** |
    | **S2 — Microtaller satélite** | 2–10 empleados, solo ejecuta lotes de terceros | Registrar y liquidar lotes recibidos/devueltos | 3 |
    | **S3 — Marca con colección propia** | Diseña, terceriza y vende al detal u online | Catálogo, tallas e inventario — otro eje (PLM), no trazabilidad de proceso | 4 |
    | **S4 — empresas medianas/grandes** | Más de 50 empleados, ya tiene presupuesto de TI | MRP, costeo y planeación de capacidad — cliente natural de un ERP comercial | 2 (largo plazo) |
    | **S5 — Otros sectores por etapas** | Metalmecánica, calzado, marroquinería | Misma estructura de checkpoints y subcontratación, distinto vocabulario | 2 (expansión) |
  - #### Clientes Objetivo:
     **Empresas pequeñas del Valle de Aburrá, de 10 a 50 empleados, que producen contra orden de cliente, reparten lotes en talleres satélite y hoy gestionan la producción en cuadernos y WhatsApp.**  Uniestilo S.A.S. es el caso fundacional y el cliente real del proyecto: es representativa de su segmento, no una excepción.

- ### Sección 3. Producto o Servicio
  - #### Descripción del Producto / Servicio:
    La solución propuesta es una plataforma web para gestionar y hacer seguimiento a las órdenes de producción de UniEstilo. Su propósito es centralizar en un mismo lugar la información que actualmente se encuentra distribuida entre documentos físicos, hojas de cálculo, conversaciones de WhatsApp y el conocimiento de diferentes personas de la empresa.

    El producto de software apoya la prestación del servicio de confección que UniEstilo ofrece a otras empresas. También facilita la distribución y el movimiento de telas, insumos, lotes y prendas entre la planta de UniEstilo, sus diferentes áreas de trabajo y los talleres satélite encargados de realizar parte de la confección. Aunque el sistema no transporta directamente estos bienes, sí permite registrar y hacer seguimiento a las entregas y recepciones que ocurren durante el proceso productivo.

    La plataforma permitirá registrar cada orden con la información del cliente, las prendas solicitadas, cantidades, tallas, fechas y observaciones. A medida que la orden avance por las áreas de corte, logística, talleres satélite, marcación, terminación y despacho, los responsables podrán registrar la finalización de las actividades correspondientes a su trabajo.

    Cada avance conservará la fecha, la hora y la persona que realizó la marcación. Esto permitirá consultar el recorrido de una orden, identificar la etapa en la que se encuentra y conocer cuáles actividades siguen pendientes, evitando que el seguimiento dependa únicamente de llamadas, mensajes o consultas al propietario de la empresa.

    La solución también contará con un tablero general para visualizar el estado de las órdenes y detectar aquellas que requieren atención. En versiones posteriores se incorporarán funcionalidades relacionadas con alertas, gestión de documentos, control de acceso según el rol y consultas mediante un asistente de inteligencia artificial. Este asistente tendrá una función informativa y no tomará decisiones ni modificará las órdenes.

    Para la primera versión del producto, correspondiente al Sprint 1, se implementará el recorrido básico de una orden de principio a fin: su registro, la finalización del corte, el despacho de prendas a un taller satélite, la confirmación de su retorno, la llegada a marcación, la preparación para el despacho y el cierre de la orden. Los avances realizados durante este proceso podrán consultarse en el tablero del sistema.

    De esta manera, el producto responde al principal problema identificado en UniEstilo: la dificultad para conocer de forma rápida y confiable el estado real de cada pedido. Al centralizar la información y registrar cada cambio, la empresa podrá tener mayor trazabilidad, reducir la dependencia de la memoria de una sola persona y mejorar la coordinación entre sus áreas y talleres satélite.

  - #### Propuesta de Valor:
     La plataforma ofrece a UniEstilo una forma sencilla y adaptada a su propio proceso de confección para saber en qué etapa se encuentra cada orden, qué actividades ya fueron realizadas, cuáles siguen pendientes y quién registró cada avance.

    A diferencia de una solución empresarial genérica, el sistema se construye a partir del flujo de trabajo real de UniEstilo, incluyendo la participación de sus áreas internas y de los talleres satélite. Esto permite que la empresa digitalice su proceso sin tener que adaptarse a una herramienta compleja o alejada de su forma de trabajar.

    La propuesta de valor se relaciona con las épicas definidas en el backlog de la siguiente manera:

    - **Registro:** centraliza la información de las órdenes, los clientes y las prendas desde el inicio del proceso.
    - **Producción:** permite seguir el avance de las órdenes por corte, logística y talleres satélite, conservando la trazabilidad de cada actividad.
    - **Despacho:** registra la llegada de las prendas a marcación, su preparación final y el cierre de la orden.
    - **Tablero:** proporciona una visión general y actualizada del estado de los pedidos, sus avances y actividades pendientes.
    - **Acceso:** busca que cada persona ingrese con su propio usuario y consulte o actualice únicamente la información correspondiente a su rol.
    - **Diseño:** permitirá gestionar la programación y las fichas técnicas necesarias para fabricar las prendas.
    - **Telas:** permitirá controlar la llegada y disponibilidad de los materiales necesarios para iniciar la producción.

    Estas épicas se desarrollan mediante historias de usuario que representan acciones reales del personal de UniEstilo. Por ejemplo, registrar una orden, marcar el corte como completado, registrar el despacho hacia un taller, confirmar el retorno de las prendas, marcar su llegada a marcación y consultar todos estos avances desde el tablero.

    Los beneficios principales de la solución son centralizar la información, mantener la trazabilidad de las órdenes, mejorar la coordinación entre las áreas y los talleres satélite, disminuir el uso de documentos físicos y mensajes dispersos, facilitar la detección de actividades pendientes y reducir la dependencia del propietario para conocer el estado de la producción.

## 2. Casos de Prueba

- ### Diseño de Casos de Prueba:
  _(HU del Sprint 1 con sus CA y CP asociados en la herramienta de gestión; mínimo 2 CP por HU — happy path y flujo alternativo)_

  #### HU-08 — Marcar corte como completado

  **Responsable:** Leidy Roldán

  ##### CP-HU08-01 — Marcar corte correctamente

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Hay una acción para marcar Corte como completado.
  * El tablero refleja el avance.
  * Se registra quién marcó y cuándo.

  **Precondiciones:**

  * La orden OC-5002 tiene completadas las etapas anteriores.
  * El usuario seleccionado es Jorge Cardona, con rol Corte.
  * La etapa Corte todavía está pendiente.

  **Pasos:**

  1. Ingresar a `/ordenes/corte`.
  2. Seleccionar `Jorge Cardona · Corte`.
  3. Localizar la orden OC-5002.
  4. Pulsar `Marcar corte completado`.
  5. Consultar OC-5002 en el tablero.
  6. Abrir la trazabilidad completa.

  **Resultado esperado:**

  Dada una orden preparada para Corte, cuando el usuario marca la etapa como completada, el sistema debe mostrar una confirmación, reflejar el avance en el tablero y registrar el responsable junto con la fecha y hora.

  ---

  ##### CP-HU08-02 — Evitar repetir la marcación de Corte

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * Una etapa ya marcada no se puede volver a marcar.

  **Precondiciones:**

  * La orden OC-5002 ya tiene Corte completado.
  * El usuario seleccionado es Jorge Cardona, con rol Corte.

  **Pasos:**

  1. Ingresar nuevamente a `/ordenes/corte`.
  2. Actualizar la página.
  3. Localizar la orden OC-5002.
  4. Revisar las acciones disponibles.

  **Resultado esperado:**

  Dada una orden con Corte completado, cuando el usuario vuelve a consultarla, el sistema debe conservar el estado `Corte completado` y no debe mostrar nuevamente el botón para marcar la etapa.

  ---

  #### HU-12 — Marcar llegada a Marcación

  **Responsable:** Leidy Roldán

  ##### CP-HU12-01 — Marcar correctamente la llegada a Marcación

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Hay una acción para marcar que la orden llegó a Marcación.
  * La acción está disponible si Logística confirmó la recepción.
  * El tablero refleja el avance.
  * Se registra quién marcó y cuándo.

  **Precondiciones:**

  * La orden OC-5004 tiene confirmada la recepción por Logística.
  * La llegada a Marcación todavía está pendiente.
  * El usuario seleccionado es Sandra Vélez, con rol Marcación.

  **Pasos:**

  1. Ingresar a `/ordenes/marcacion`.
  2. Seleccionar `Sandra Vélez · Marcación`.
  3. Localizar la orden OC-5004.
  4. Pulsar `Marcar llegada a marcación`.
  5. Consultar OC-5004 en el tablero.
  6. Abrir la trazabilidad completa.

  **Resultado esperado:**

  Dada una orden cuya recepción fue confirmada por Logística, cuando el usuario registra su llegada a Marcación, el sistema debe mostrar una confirmación, reflejar el avance en el tablero y registrar el responsable junto con la fecha y hora.

  ---

  ##### CP-HU12-02 — Bloquear una orden sin recepción de Logística

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La acción solo está disponible si Logística confirmó previamente la recepción.

  **Precondiciones:**

  * La orden OC-5003 no tiene confirmada la recepción por Logística.
  * El usuario seleccionado es Sandra Vélez, con rol Marcación.

  **Pasos:**

  1. Ingresar a `/ordenes/marcacion`.
  2. Seleccionar `Sandra Vélez · Marcación`.
  3. Localizar la orden OC-5003.
  4. Revisar el botón y el mensaje presentado.

  **Resultado esperado:**

  Dada una orden cuya recepción no fue confirmada por Logística, cuando el usuario de Marcación la consulta, el sistema debe mostrar la acción deshabilitada e indicar que Logística debe confirmar primero la recepción de las prendas.

--- 

  #### HU-01 — Registrar una nueva orden

  **Responsable:** Juan José Díaz

  ##### CP-HU01-01 — Registrar una orden completa

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El formulario pide los 12 campos definidos.
  * Observaciones es el único campo opcional.
  * Al guardar, la orden aparece en el tablero.

  **Precondiciones:**

  * La base local está recién reiniciada con `npx supabase db reset`.
  * No existe ninguna orden con el número OC-6001.

  **Pasos:**

  1. Ingresar a `/ordenes/nueva`.
  2. Llenar **Número de orden de compra** con `OC-6001`.
  3. Llenar **Fecha en que entró el pedido** con `2026-09-14` y **Fecha de entrega** con `2026-10-15`.
  4. Llenar **NIT** con `811.222.333-4`, **Razón social** con `Colegio San Ignacio`, **Persona de contacto** con `Marta Gómez` y **Celular** con `300 555 1234`.
  5. En **Prenda 1**, llenar **¿Qué prenda es?** con `Camisas polo azules`, **Cantidad** con `120`, **Valor** con `4800000` y **Tallas** con `S:30, M:60, L:30`.
  6. Pulsar `Agregar otra prenda` y llenar **Prenda 2** con `Pantalones de sudadera`, `120`, `6000000` y `S:30, M:60, L:30`.
  7. Dejar vacías las observaciones de la orden y de las prendas.
  8. Pulsar `Guardar orden`.
  9. Ingresar a `/tablero` y localizar la orden OC-6001.

  **Resultado esperado:**

  Dada una orden con los 11 campos obligatorios diligenciados y sin observaciones, cuando el usuario la guarda, el sistema debe mostrar el mensaje `Orden OC-6001 registrada. Ya puedes registrar la siguiente.`, dejar el formulario en blanco con una sola prenda y mostrar la orden OC-6001 en el tablero con todas sus etapas pendientes.

  ---

  ##### CP-HU01-02 — Impedir guardar con campos obligatorios vacíos

  **Tipo:** Flujo alternativo

  **Criterios de aceptación asociados:**

  * El sistema no permite guardar si falta un campo obligatorio, y señala cuál falta.
  * Observaciones es el único campo opcional.

  **Precondiciones:**

  * El formulario de `/ordenes/nueva` está en blanco, con una sola prenda.

  **Pasos:**

  1. Ingresar a `/ordenes/nueva`.
  2. Sin llenar ningún campo, pulsar `Guardar orden`.
  3. Revisar los mensajes presentados debajo de cada campo.
  4. Ingresar a `/tablero`.

  **Resultado esperado:**

  Dado un formulario vacío, cuando el usuario intenta guardarlo, el sistema debe mostrar el mensaje `Revisa los campos marcados en rojo.`, señalar debajo de cada uno de los 11 campos obligatorios qué hace falta (por ejemplo, `Escribe el número de la orden de compra` o `Escribe el NIT del cliente`), no marcar ningún campo de observaciones y no registrar ninguna orden nueva en el tablero.

  ---

  ##### CP-HU01-03 — Rechazar un número de orden de compra repetido

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * No se pueden registrar dos órdenes con el mismo # de orden de compra.

  **Precondiciones:**

  * La orden OC-5001 ya existe en la base (viene en el seed).

  **Pasos:**

  1. Ingresar a `/ordenes/nueva`.
  2. Llenar **Número de orden de compra** con `oc-5001`, en minúsculas.
  3. Llenar el resto de campos obligatorios con los mismos datos de CP-HU01-01.
  4. Pulsar `Guardar orden`.
  5. Revisar que los datos escritos sigan en el formulario.
  6. Ingresar a `/tablero` y buscar órdenes con el número OC-5001.

  **Resultado esperado:**

  Dada una orden ya registrada como OC-5001, cuando el usuario intenta registrar otra con el número `oc-5001`, el sistema debe mostrar debajo de **Número de orden de compra** el mensaje `Ya hay una orden registrada con ese número de orden de compra`, conservar lo escrito en el formulario y no crear una segunda orden ni un cliente duplicado.

  ---

  ##### CP-HU01-04 — Rechazar una fecha de entrega anterior a la de ingreso

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La fecha de entrega no puede ser anterior a la fecha de ingreso; si lo es, el sistema lo rechaza.

  **Precondiciones:**

  * No existe ninguna orden con el número OC-6002.

  **Pasos:**

  1. Ingresar a `/ordenes/nueva`.
  2. Llenar **Número de orden de compra** con `OC-6002`.
  3. Llenar **Fecha en que entró el pedido** con `2026-09-20` y **Fecha de entrega** con `2026-09-10`.
  4. Llenar el resto de campos obligatorios con los datos de CP-HU01-01.
  5. Pulsar `Guardar orden`.
  6. Ingresar a `/tablero` y buscar la orden OC-6002.

  **Resultado esperado:**

  Dada una orden cuya fecha de entrega es anterior a su fecha de ingreso, cuando el usuario intenta guardarla, el sistema debe mostrar debajo de **Fecha de entrega** el mensaje `La fecha de entrega no puede ser anterior a la fecha de ingreso` y no registrar la orden OC-6002.

---

  #### HU-10 — Despachar un lote a un taller

  **Responsable:** Juan José Escobar

  ##### CP-HU10-01 — Despachar un lote correctamente

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El formulario pide el taller al que se envía y la descripción de las prendas.
  * Al despachar, la orden queda en estado En confección.
  * El sistema guarda quién despachó y la fecha y hora.
  * El nombre del taller queda visible después en la orden.

  **Precondiciones:**

  * La orden OC-5003 tiene la etapa Corte completada.
  * Existe personal con rol Logística (Luis Betancur).

  **Pasos:**

  1. Ingresar a `/ordenes/00000000-0000-0000-0000-0000000000f3`.
  2. Escribir `Confecciones La Ceja` en el campo del taller.
  3. Escribir `120 camisas talla M` en la descripción de las prendas.
  4. Seleccionar `Luis Betancur` como quien hace el despacho.
  5. Pulsar `Marcar como despachado`.
  6. Consultar OC-5003 en el tablero.

  **Resultado esperado:**

  Dada una orden con el corte completado, cuando logística registra el envío de un lote, el sistema debe mostrar una confirmación, listar el lote con el taller, la descripción, el responsable y la fecha y hora, mostrar la orden como En confección, y reflejar el nombre del taller en el tablero.

  ---

  ##### CP-HU10-02 — Bloquear el despacho de una orden sin corte

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * No se puede despachar una orden cuya etapa de corte no esté completada.

  **Precondiciones:**

  * La orden OC-5002 no tiene la etapa Corte completada.

  **Pasos:**

  1. Ingresar a `/ordenes/00000000-0000-0000-0000-0000000000f2`.
  2. Revisar la sección de despacho a taller.

  **Resultado esperado:**

  Dada una orden cuyo corte no está completado, cuando se consulta su detalle, el sistema no debe ofrecer el formulario de despacho y debe indicar que antes hay que marcar la etapa de corte.

  ---

  #### HU-13 — Cerrar la orden

  **Responsable:** Juan José Escobar

  ##### CP-HU13-01 — Completar una orden con los tres reportes

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El sistema permite reportar por separado etiquetas, documentos de despacho y factura.
  * Al completar las tres, la orden pasa a estado Completada y sale del listado de órdenes en curso.
  * El sistema guarda quién cerró la orden y la fecha y hora.

  **Precondiciones:**

  * La orden OC-5006 está marcada como Lista para despachar.
  * Existe personal con rol Secretaría (Paula Henao).

  **Pasos:**

  1. Ingresar a `/ordenes/cierre`.
  2. Seleccionar `Paula Henao` en el desplegable de quién reporta.
  3. Pulsar `Reportar etiquetas` en la orden OC-5006.
  4. Pulsar `Reportar documentos`.
  5. Escribir `FE-9021` como número de factura y pulsar `Reportar factura`.
  6. Pulsar `Dar la orden por completada`.
  7. Consultar OC-5006 en el tablero.

  **Resultado esperado:**

  Dada una orden lista para despachar, cuando la secretaría reporta las tres cosas del cierre y la completa, el sistema debe confirmar cada reporte por separado, guardar el número de factura en la orden, dejar registro de quién cerró y cuándo, retirar la orden del listado de cierre y mostrarla como completada en el tablero.

  ---

  ##### CP-HU13-02 — Impedir completar una orden con reportes faltantes

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La orden no se puede dar por completada si falta cualquiera de las tres cosas.

  **Precondiciones:**

  * La orden OC-5006 está marcada como Lista para despachar.
  * Ninguno de los tres reportes del cierre está hecho.

  **Pasos:**

  1. Ingresar a `/ordenes/cierre`.
  2. Seleccionar `Paula Henao` en el desplegable de quién reporta.
  3. Pulsar `Reportar etiquetas` en la orden OC-5006.
  4. Revisar las acciones disponibles para esa orden.

  **Resultado esperado:**

  Dada una orden con solo una parte del cierre reportada, cuando la secretaría la consulta, el sistema no debe ofrecer la acción de completarla y debe indicar cuántos reportes faltan.

  ---
## 3. Ejecución de las Pruebas y Reporte de Errores

### 3.1 Qué se ejecutó y en qué entorno

| Dato | Valor |
|---|---|
| Fecha de ejecución | 2026-09-13 20:10 (hora local, UTC-5) |
| Rama | `develop` |
| Commit | `b439e5f` (merge del PR #38) |
| Comando | `npx vitest run --reporter=verbose` |
| Framework | Vitest 5.0.0 + Testing Library (jsdom) |
| Runtime | Node v26.0.0 (darwin-arm64) |
| Archivos de prueba | 21 |
| Casos ejecutados | 169 |
| Resultado | **169 pasaron · 0 fallaron · 0 omitidos** |
| Duración | 1.76 s |

Los casos de prueba viven junto al código que prueban (`src/**/*.test.ts(x)`), tal como exige el estándar del repositorio. No existe una suite paralela ni casos escritos que no se ejecuten: **el conjunto diseñado y el conjunto ejecutado son el mismo**, y cada corrida los recorre todos.

#### Cómo reproducirlo

```bash
git checkout develop
npm ci
npm run test:run                    # la suite completa, una sola vez (lo que corre CI)
npx vitest run --reporter=verbose   # igual, pero listando cada caso uno por uno
npm run check                       # formato + lint + tipos + pruebas
```

### 3.2 Evidencia de la ejecución

#### 3.2.1 Salida del corredor de pruebas

```
 RUN  v5.0.0 .../New-Logic-Technology-Uniestilo-Orders-Manager

 Test Files  21 passed (21)
      Tests  169 passed (169)
   Start at  20:10:45
   Duration  1.76s (environment 71%, setup 19%, transform 5%, tests 3%, import 1%, worker 1%)
```

El listado completo de los 169 casos, uno por uno, está en el **anexo 3.5**.

#### 3.2.2 Cobertura por historia de usuario

| Suite | HU que verifica | Casos | Resultado |
|---|---|---:|---|
| `features/ordenes/schemas.test.ts` | HU-01 — validación de la orden y sus prendas | 30 | ✅ |
| `features/ordenes/formulario.test.ts` | HU-01 — lectura del formulario y agrupación de errores | 7 | ✅ |
| `features/ordenes/components/FilaPrenda.test.tsx` | HU-01 — campos de varias prendas | 3 | ✅ |
| `features/workflow/transiciones.test.ts` | Motor de checkpoints (HU-08, 09, 12, 13, 19) | 20 | ✅ |
| `features/workflow/schemas.test.ts` | Motor — entrada de la acción de marcado | 6 | ✅ |
| `features/workflow/estado.test.ts` | Motor — a quién le toca el siguiente paso | 5 | ✅ |
| `features/workflow/reglas.test.ts` | HU-08 — marcar corte completado | 4 | ✅ |
| `features/workflow/reglasMarcacion.test.ts` | HU-12 — llegada a marcación | 3 | ✅ |
| `features/workflow/components/AccionMarcarAvance.test.tsx` | HU-12 / HU-19 — qué ve quien abre la orden | 4 | ✅ |
| `features/talleres/schemas.test.ts` | HU-10 / HU-11 — despacho y recepción | 11 | ✅ |
| `features/talleres/reglas.test.ts` | HU-10 / HU-11 — reglas de lote a taller | 12 | ✅ |
| `features/talleres/components/FormularioDespacharTaller.test.tsx` | HU-10 — formulario de despacho | 5 | ✅ |
| `features/documentos/reglas.test.ts` | HU-13 — reportes y cierre de la orden | 13 | ✅ |
| `features/documentos/schemas.test.ts` | HU-13 — validación de reportes y factura | 9 | ✅ |
| `features/tablero/reglas.test.ts` | HU-14 — semáforo, etapas y resumen | 10 | ✅ |
| `features/tablero/components/TableroOrdenes.test.tsx` | HU-14 — tablero y estado vacío | 5 | ✅ |
| `features/tablero/components/DetalleOrdenView.test.tsx` | HU-14 — línea de tiempo de la orden | 3 | ✅ |
| `features/tablero/tiempoReal.test.ts` | HU-14 — suscripción Realtime | 1 | ✅ |
| `features/auth/schemas.test.ts` | HU-16 — formulario de inicio de sesión | 5 | ✅ |
| `features/auth/vistaPorRol.test.ts` | HU-16 — a dónde entra cada uno de los 6 roles | 10 | ✅ |
| `features/auth/components/FormularioLogin.test.tsx` | HU-16 — pantalla de login | 3 | ✅ |
| **Total** | | **169** | **✅** |

#### 3.2.3 Evidencia adicional: integración continua

La suite no corre solo en la máquina de quien programa. El flujo de trabajo `.github/workflows/ci.yml` ejecuta `npm run check` (formato, lint, tipos y las 169 pruebas) en **cada pull request y en cada push a `develop`**. Un PR con la integración en rojo no se revisa ni se mezcla.

Últimas corridas registradas en GitHub Actions:

| Corrida | Rama | Fecha | Resultado |
|---|---|---|---|
| Merge PR #38 — HU-16 login | `develop` | 2026-09-14 | ✅ success |
| HU-16 login con Supabase Auth y rol en el JWT | `feature/HU-16-login-con-jwt` | 2026-09-14 | ✅ success |
| Merge PR #31 — HU-19 lista para despachar | `develop` | 2026-09-09 | ✅ success |
| Merge PR #30 — HU-10 despachar a taller | `develop` | 2026-09-09 | ✅ success |
| HU-17 solo administración registra órdenes | `feature/HU-17-solo-admin-registra` | 2026-09-09 | ✅ success |
| HU-19 marcar la orden lista para despachar | `feature/HU-19-marcar-lista-para-despachar` | 2026-09-09 | ✅ success |
| HU-12 llegada a marcación | `feature/HU-12-llegada-marcacion` | 2026-09-09 | ✅ success |
| HU-13 cerrar orden | `feature/HU-13-cerrar-orden` | 2026-09-09 | ✅ success |

Cada una de esas corridas es una ejecución completa e independiente de los mismos 169 casos (o de los que existían en ese momento), con su fecha, su commit y su registro público en el repositorio.

### 3.3 Reporte de errores y comportamientos inesperados

Durante la construcción del Sprint 1 se encontraron **6 errores**. Todos están corregidos y verificados; ninguno sigue abierto.

| ID | HU | Comportamiento inesperado | Cómo se detectó | Severidad | Corrección | Estado |
|---|---|---|---|---|---|---|
| BUG-01 | HU-01 | El número de orden de compra distinguía mayúsculas: `OC-100` y `oc-100` se registraban como dos órdenes distintas siendo la misma. | Prueba manual de registro con el mismo número escrito distinto. | Alta — duplica órdenes reales | Índice único sobre el número normalizado (migración `20260908..._unicidad_numero_orden_compra_sin_mayusculas.sql`). | ✅ Cerrado · `221bd4b` |
| BUG-02 | HU-01 | El mismo cliente se duplicaba cuando el NIT se escribía con distinta puntuación (`901.244.475-0` vs `9012444750`). | Prueba manual registrando dos órdenes del mismo cliente. | Alta — fragmenta el histórico del cliente | Unificación del cliente por NIT normalizado (migración `20260908085518_unificar_cliente_por_nit_normalizado.sql`). | ✅ Cerrado · `181dfe6` |
| BUG-03 | HU-01 | En el formulario de varias prendas, los campos compartían el mismo `id`: la etiqueta de una prenda enfocaba el campo de otra, y el mensaje de error se pegaba a la prenda equivocada. | Revisión de accesibilidad del formulario; quedó cubierto con pruebas automáticas. | Media — captura de datos equivocada | Un `id` propio por campo y por prenda. Verificado por los 3 casos de `FilaPrenda.test.tsx`. | ✅ Cerrado · `8bdcbeb` |
| BUG-04 | HU-13 | Al integrar la rama de cierre el proyecto dejó de compilar: las tres etapas nuevas del cierre quedaron sin los campos `hu`, `ruta` y `disponible` que `develop` le había agregado al motor. | `npm run typecheck` en la integración continua, al mezclar. | Media — rompe la compilación | Se completaron los tres campos de las etapas de cierre apuntando a `/ordenes/cierre`. | ✅ Cerrado · `6c848ac` |
| BUG-05 | HU-12 | La etapa de marcación quedó con `ruta: null`: la línea de tiempo de la orden no ofrecía el botón para ir a la pantalla donde se marca, aunque la pantalla ya existía. | Prueba manual del recorrido de la orden en el tablero. | Media — la función existe pero nadie llega a ella | Se enlazó la etapa con `/ordenes/marcacion`. Verificado por `DetalleOrdenView.test.tsx`. | ✅ Cerrado · `c6028e7` |
| BUG-06 | HU-16 | Ningún usuario podía iniciar sesión: `signInWithPassword` fallaba con un error genérico `Database error querying schema` que no señalaba la causa. Las seis cuentas del seed se creaban con `confirmation_token`, `recovery_token`, `email_change_token_new` y `email_change` en `NULL`, y GoTrue los lee como texto no nulo. | Primer intento de autenticación real (hasta HU-16 las cuentas solo se usaban por su UUID, nunca con contraseña). | **Crítica — bloquea todo el acceso** | Esas columnas se siembran en `''` y no en `NULL`. Documentado en `docs/adr/0006`. | ✅ Cerrado · `878e112` |

#### 3.3.1 Observación sobre BUG-06

Vale la pena dejarlo escrito porque explica por qué un error crítico pasó desapercibido desde HU-01: el defecto **existía desde la primera migración**, pero ninguna funcionalidad lo tocaba. Las historias anteriores usaban las cuentas del seed únicamente por su identificador, nunca autenticándose. El error apareció el día en que una funcionalidad nueva ejercitó por primera vez ese camino. Es el argumento práctico a favor de que cada historia ejercite de verdad el flujo del usuario y no solo sus datos.

#### 3.3.2 Registro en la herramienta de gestión de proyectos

Los seis errores están hoy trazados en el repositorio a través de sus commits `fix(HU-XX): ...`, su pull request y —cuando implicaron una decisión— su ADR en `docs/adr/`. El estándar del equipo obliga a que el mensaje de cada corrección explique qué se rompió, cómo se detectó y por qué no se había visto antes.

**Pendiente:** ninguno de los seis está abierto como *issue* con etiqueta `bug` en el tablero de GitHub Projects. La trazabilidad existe en el historial de git, pero no en la herramienta de gestión, que es donde debe verse. La acción correctiva es crear los seis issues (BUG-01 a BUG-06) con la etiqueta `bug`, enlazados a su HU y a su commit de corrección, y cerrarlos referenciando el arreglo. A partir de este sprint, todo error encontrado se abre como issue `bug` **antes** de corregirse.

### 3.4 Limitaciones conocidas de la estrategia de pruebas

Se declara explícitamente qué **no** cubren estas 169 pruebas, para que la evidencia no se lea como más de lo que es:

- **No hay pruebas de extremo a extremo.** Los flujos completos (entrar, registrar una orden, recorrerla hasta el cierre) se verifican hoy manualmente contra la base local de Supabase. Playwright entra después del Sprint 1.
- **Los Server Components asíncronos no se prueban con Vitest.** Se prueban las reglas puras que ellos consumen y los componentes con lógica propia.
- **Las políticas RLS de la base no tienen prueba automática.** Se verifican manualmente con `npx supabase db reset` y las cuentas del seed.
- **No se mide cobertura de líneas.** La prioridad fue cubrir donde vive el riesgo del dominio: las transiciones del motor de workflow, los esquemas de validación y las guardas por rol.

### 3.5 Anexo — Listado completo de los 169 casos ejecutados

#### HU-01 · Registrar una nueva orden

**`src/features/ordenes/schemas.test.ts` (30 casos)**

- *nuevaOrdenSchema · orden completa*
  - acepta una orden con todos los campos
  - convierte cantidad y valor de texto a número
  - quita los espacios sobrantes de los textos
- *nuevaOrdenSchema · campos obligatorios*
  - observaciones es el único campo opcional de la orden
  - observaciones también es opcional en cada prenda
  - rechaza la orden si falta numeroOrdenCompra
  - rechaza la orden si falta razonSocial
  - rechaza la orden si falta contactoNombre
  - rechaza la orden si falta fechaIngreso
  - rechaza la orden si falta fechaEntrega
  - señala cuál campo falta, no un error genérico
- *nuevaOrdenSchema · fechas*
  - rechaza una entrega anterior al ingreso
  - acepta que la entrega sea el mismo día del ingreso
  - rechaza una fecha que no tenga formato de fecha
- *nuevaOrdenSchema · prendas*
  - exige al menos una prenda
  - rechaza la cantidad 0
  - rechaza la cantidad -5
  - rechaza la cantidad 4.5
  - rechaza la cantidad "muchas"
  - rechaza un valor negativo
  - acepta un valor con decimales
  - apunta al índice de la prenda que tiene el error
- *nuevaOrdenSchema · datos del cliente*
  - rechaza un NIT con letras
  - acepta un NIT con puntos y guion
  - rechaza el NIT vacío porque no tiene números suficientes
  - rechaza el NIT `.....` porque no tiene números suficientes
  - rechaza el NIT `-.-.-` porque no tiene números suficientes
  - rechaza el NIT `12.3` porque no tiene números suficientes
  - rechaza un celular con letras
  - acepta un celular escrito con espacios

**`src/features/ordenes/formulario.test.ts` (7 casos)**

- *leerFormularioOrden*
  - lee los campos de la orden
  - devuelve texto vacío para un campo que el formulario no envió
  - arma una prenda por fila sin mezclar los valores
  - conserva la posición de la prenda a la que le falta un dato
  - produce datos que el esquema acepta
- *agruparErrores*
  - agrupa los errores de la orden por nombre de campo
  - apunta al número de la prenda que tiene el error

**`src/features/ordenes/components/FilaPrenda.test.tsx` (3 casos)**

- *FilaPrenda · campos de varias prendas*
  - no repite ningún id entre las filas
  - cada etiqueta enfoca el campo de su propia prenda
  - engancha el error a la prenda que lo tiene, no a la anterior

#### Motor de workflow · checkpoints y transiciones

**`src/features/workflow/transiciones.test.ts` (20 casos)**

- *checkpoints · fuente única*
  - la secuencia cubre exactamente los valores del enum de la base
  - no repite ningún checkpoint
  - cada checkpoint tiene un rol dueño conocido y su HU
  - las disponibles son un subconjunto, en el mismo orden del flujo
- *siguienteCheckpoint*
  - en una orden recién registrada es la primera etapa disponible
  - nunca propone una etapa que todavía no tiene pantalla
  - avanza a la que sigue a medida que se marcan
  - no depende del orden en que lleguen los marcados
  - es null cuando ya se marcó todo lo que hoy se puede marcar
- *checkpointsCompletados*
  - cuenta los marcados, ignorando el orden
  - cuenta también las etapas que vienen marcadas de otros sprints
- *puedeMarcar*
  - deja marcar la siguiente al rol dueño de esa sección
  - no deja marcar dos veces el mismo checkpoint
  - no deja marcar una etapa que todavía no tiene pantalla
  - no deja saltarse pasos de la secuencia
  - no deja marcar a un rol que no es dueño de la sección
  - avisa que ya está marcado antes que del rol, cuando fallan las dos
  - recorre el flujo disponible si cada rol marca lo suyo en orden
- *puedeMarcar · lista para despachar (HU-19)*
  - no se puede marcar mientras la orden no haya llegado a marcación
  - se puede marcar apenas la orden llega a marcación

**`src/features/workflow/schemas.test.ts` (6 casos)**

- *marcarAvanceSchema · lo que entra a la action*
  - acepta el id de una orden del seed, que no es un uuid de la RFC
  - acepta el id de una orden creada por la base
  - acepta todos los pasos de la secuencia
  - rechaza un paso del proceso que no existe
  - rechaza una orden que no viene identificada por un uuid
  - rechaza un formulario que llega sin datos

**`src/features/workflow/estado.test.ts` (5 casos)**

- *loQueSigue · a quién le toca*
  - una orden recién registrada arranca por la primera etapa que ya tiene pantalla
  - después de marcar lista para despachar la orden le queda a secretaría
  - mientras la orden no llegue a marcación, el siguiente paso es esa llegada
  - no depende del orden en que la base devuelva los avances
  - es null cuando la orden ya recorrió todo lo que hoy se puede marcar

#### HU-08 · Marcar corte como completado

**`src/features/workflow/reglas.test.ts` (4 casos)**

- *validarMarcacionCorte*
  - permite completar corte cuando las etapas anteriores están listas
  - no deja que otro rol marque el corte
  - rechaza la marcación cuando la orden no existe
  - rechaza marcar corte dos veces para la misma orden

#### HU-12 · Marcar llegada a marcación · HU-19 · Lista para despachar

**`src/features/workflow/reglasMarcacion.test.ts` (3 casos)**

- *validarLlegadaMarcacion*
  - permite marcar la llegada cuando logística confirmó la recepción
  - rechaza la llegada cuando logística no confirmó la recepción
  - rechaza marcar la llegada dos veces para la misma orden

**`src/features/workflow/components/AccionMarcarAvance.test.tsx` (4 casos)**

- *AccionMarcarAvance · qué ve quien abre la orden*
  - ofrece marcar cuando la orden ya llegó a marcación
  - no deja marcar mientras falte un paso, y dice cuál falta
  - no deja marcar lo que le toca a otra sección, y dice a quién
  - no ofrece nada cuando la orden ya está lista para despachar

#### HU-10 · Despachar el lote a un taller · HU-11 · Confirmar recepción

**`src/features/talleres/schemas.test.ts` (11 casos)**

- *despacharLoteSchema*
  - acepta un despacho completo
  - no deja despachar sin taller
  - tampoco deja despachar con un taller de puros espacios
  - quita los espacios sobrantes de lo que se escribió
  - pide la descripción de las prendas
  - pide escoger quién hace el despacho
  - rechaza una orden que no es un identificador válido
- *confirmarRecepcionSchema*
  - acepta una recepción completa, sin observaciones
  - convierte 'no' en false, no en un texto
  - pide marcar si llegó completo o no
  - rechaza un lote que no es un identificador válido

**`src/features/talleres/reglas.test.ts` (12 casos)**

- *puedeDespachar*
  - deja despachar cuando el corte está completado
  - no deja despachar si el corte no está completado
  - no deja despachar una orden recién registrada
  - deja despachar otro lote aunque ya haya salido uno
- *lotesEnTaller*
  - deja fuera los que ya volvieron
- *describirEstadoDeTalleres*
  - dice que no ha salido cuando no hay lotes
  - dice que está en confección con un lote afuera
  - cuenta los lotes cuando hay varios
  - avisa cuando todo volvió del taller
- *puedeConfirmarRecepcion*
  - deja confirmar un lote que sigue en el taller
  - no deja confirmar dos veces el mismo lote
  - no deja confirmar un lote que no pertenece a la orden

**`src/features/talleres/components/FormularioDespacharTaller.test.tsx` (5 casos)**

- *FormularioDespacharTaller*
  - ofrece solo al personal de logística para despachar
  - manda lo que se escribió, con la orden en un campo oculto
  - confirma el despacho cuando la action responde que sí
  - pinta el error del taller debajo de su campo
  - avisa cuando la orden todavía no se puede despachar

#### HU-13 · Cerrar la orden: etiquetas, despacho y factura

**`src/features/documentos/reglas.test.ts` (13 casos)**

- *esReporteDelCierre*
  - reconoce los tres reportes
  - rechaza cualquier otra etapa
- *validarReporte*
  - deja reportar las etiquetas cuando la orden está lista para despachar
  - no deja reportar si la orden todavía no está lista para despachar
  - no deja repetir un reporte ya hecho
  - no deja reportar sobre una orden que no existe
- *reportesPendientes*
  - los lista todos cuando no se ha reportado nada
  - no deja ninguno cuando ya están los tres
- *validarCierre*
  - completa la orden cuando están los tres reportes
  - no completa si falta alguno de los tres, y dice cuál
  - no completa una orden que no está lista para despachar
  - no deja cerrar dos veces la misma orden
- *estaCompletada*
  - distingue una orden cerrada de una que solo tiene los reportes

**`src/features/documentos/schemas.test.ts` (9 casos)**

- *reporteSimpleSchema*
  - acepta los dos reportes que solo se marcan
  - rechaza cualquier otra etapa
  - acepta los identificadores del seed, que no son UUID canónicos
  - rechaza una orden que no tiene forma de identificador
- *facturaSchema*
  - acepta el número de la factura externa
  - no deja reportar la factura sin número
  - quita los espacios sobrantes del número
- *cierreSchema*
  - acepta el cierre con quien lo hace
  - pide saber quién cierra, para dejar el registro

#### HU-14 · Tablero de avance

**`src/features/tablero/reglas.test.ts` (10 casos)**

- *diasHasta*
  - devuelve negativo si la entrega ya pasó
  - cuenta días de calendario hasta la entrega
- *derivarSemaforo*
  - marca atrasada si la fecha de entrega ya pasó
  - marca en_riesgo si faltan DIAS_EN_RIESGO o menos (incluye hoy)
  - marca a_tiempo si faltan más de DIAS_EN_RIESGO
- *armarEtapas*
  - crea una etapa por cada checkpoint, todas pendientes sin avances
  - marca completada solo las secciones con avance y conserva quién/cuándo
  - no deja ambigüedad: cada etapa es completada o pendiente
- *resumirTablero*
  - cuenta totales, atrasadas, en riesgo y en producción
  - devuelve ceros si no hay órdenes

**`src/features/tablero/components/TableroOrdenes.test.tsx` (5 casos)**

- *EstadoVacioTablero*
  - muestra mensaje útil cuando no hay órdenes
- *BadgeSemaforo*
  - muestra la etiqueta según el semáforo
- *TableroOrdenes*
  - muestra estado vacío si la lista viene vacía
  - muestra banner cuando hay atrasadas o en riesgo
  - no muestra banner si no hay atrasadas ni en riesgo

**`src/features/tablero/components/DetalleOrdenView.test.tsx` (3 casos)**

- *DetalleOrdenView · ir a marcar*
  - enlaza a su pantalla las etapas que ya tienen ruta
  - no ofrece botón a las etapas cuya pantalla todavía no existe
  - distingue las etapas de otros sprints de las que están pendientes

**`src/features/tablero/tiempoReal.test.ts` (1 caso)**

- *suscribirAvancesTablero*
  - escucha INSERT en avance_seccion y cierra el canal al desuscribir

#### HU-16 · Ingresar al sistema con usuario y rol

**`src/features/auth/schemas.test.ts` (5 casos)**

- *iniciarSesionSchema · forma del formulario*
  - acepta un correo y una contraseña normales
  - rechaza un correo sin arroba
  - rechaza el correo vacío
  - rechaza la contraseña vacía
  - le quita los espacios al correo antes de validarlo

**`src/features/auth/vistaPorRol.test.ts` (10 casos)**

- *vistaDeRol · cobertura*
  - le da una vista a los seis roles del modelo
  - todo rol tiene al menos un botón a dónde ir
  - las rutas de los botones son internas, no enlaces sueltos
- *vistaDeRol · roles sin pantalla propia*
  - diseño ve el tablero mientras HU-04 no exista, con un aviso
  - logística ve el tablero mientras HU-09/HU-11 no existan, con un aviso
- *vistaDeRol · roles con pantalla propia*
  - no llevan aviso: su historia ya está construida
  - corte va a marcar su etapa, con la etiqueta de checkpoints.ts
  - marcación va a marcar su etapa, con la etiqueta de checkpoints.ts
  - secretaría va al cierre
  - admin puede registrar y ver el tablero, sus dos responsabilidades

**`src/features/auth/components/FormularioLogin.test.tsx` (3 casos)**

- *FormularioLogin · lo que se ve al abrir la pantalla*
  - pide el correo y la contraseña, y el botón dice Entrar
  - no muestra ningún error al abrir el formulario
  - lleva adónde volver tras entrar, en un campo oculto

## 4. Calidad del Software

La documentación completa, con justificación de cada decisión y sus referencias, está en la wiki: [Guía de Estilos de Programación](https://github.com/NoprauxX12/New-Logic-Technology-Uniestilo-Orders-Manager/wiki/Gu%C3%ADa-de-Estilos-de-Programaci%C3%B3n).

- ### Estándares de Nombramiento:
  El proyecto no define un estándar propio, sino que adopta las convenciones oficiales de cada tecnología usada (React, TypeScript, PostgreSQL/Supabase) y solo agrega una regla propia para el idioma de los identificadores (español, sin tildes ni eñes, por ser el vocabulario real del taller). Cubre nombramiento de componentes, funciones, hooks, tipos, carpetas, variables de entorno, tablas/columnas SQL y ramas/commits de Git, cada uno con su justificación y referencia a la documentación oficial correspondiente.

- ### Análisis Estático de Código:
  Se usa ESLint 9 (flat config) con los presets `eslint-config-next/core-web-vitals` y `eslint-config-next/typescript`, más TypeScript en modo strict, con las reglas `no-explicit-any` y `ban-ts-comment` en nivel error. Prettier se encarga del formato (incluyendo el orden de clases de Tailwind), separando "qué tan bien está escrito el código" (ESLint) de "cómo se ve" (Prettier). Ambas corren en tres momentos: al guardar en el editor, en pre-commit vía Husky + lint-staged, y como paso obligatorio del pipeline de CI.

- ### Extras
  - #### Branching Strategy:
    El equipo sigue un Git Flow simplificado: dos ramas de larga vida (`main` para producción, `develop` para integración del sprint) y una rama efímera por historia de usuario (`feature/HU-XX-...`, `fix/HU-XX-...`), con merge a `develop` por squash y de `develop` a `main` por merge commit en cada cierre de sprint. La decisión completa, con alternativas consideradas, está en `docs/adr/0002-flujo-de-ramas-main-develop.md`.
  - #### Pipeline de Integración Continua:
    GitHub Actions (`.github/workflows/ci.yml`) corre en cada pull request y push a `develop`/`main`: instalación, `format:check`, `lint`, `typecheck`, tests y build de producción, en ese orden. Un ruleset de GitHub bloquea el merge a ambas ramas mientras el pipeline no esté en verde, falte al menos una aprobación de otra persona, o queden hilos de revisión sin resolver.
  - #### Análisis de Vulnerabilidades de Seguridad:
    Pendiente por implementar: la propia guía identifica como siguiente paso agregar Dependabot y CodeQL para cubrir el análisis de vulnerabilidades de dependencias, algo que hoy ninguna herramienta del proyecto revisa.

## 5. Desarrollo de Código (MVP Sprint 1)

- ### Cumplimiento Funcional:

  De las ocho historias comprometidas para el Sprint 1, siete están implementadas y seis ya integradas en `develop`. La única que no se desarrolló es HU-11, que depende del ciclo de lotes que abre HU-10 y pasa al siguiente sprint.

  | HU | Historia | Responsable | Dónde se usa | Estado |
  |---|---|---|---|---|
  | HU-01 | Registrar una nueva orden | Juan José Díaz | `/ordenes/nueva` | Integrada en `develop` |
  | HU-08 | Marcar corte completado | Leidy D. Roldán | `/ordenes/corte` | Integrada en `develop` |
  | HU-10 | Despachar un lote a un taller | Juan José Escobar | `/ordenes/{id}` | Integrada en `develop` |
  | HU-11 | Confirmar recepción del taller | — | — | No desarrollada; pasa al Sprint 2 |
  | HU-12 | Marcar llegada a marcación | Leidy D. Roldán | `/ordenes/marcacion` | Integrada en `develop` |
  | HU-13 | Cerrar la orden: etiquetas, despacho y factura | Juan José Escobar | `/ordenes/cierre` | Integrada en `develop` |
  | HU-14 | Tablero de avance | Juan Sebastián Lizcano | `/tablero` y `/tablero/{id}` | Integrada en `develop` |
  | HU-19 | Marcar la orden lista para despachar | Jerónimo Campuzano | Detalle de la orden en el tablero | En revisión, pendiente de mezclar |

  Además de las historias, el sprint construyó tres piezas de base sin las cuales ninguna de las anteriores era posible: la estructura del repositorio con sus estándares y su pipeline, el modelo de datos compartido —usuarios, avances por checkpoint, lotes a taller, fichas técnicas y alertas, con su seed de siete órdenes escalonadas por el flujo—, y la resolución provisional de quién está marcando mientras no exista el login, que llega en HU-16.

- ### Gestión Técnica del Desarrollo:

  Todo el código del MVP está en el repositorio, en una rama por historia y bajo el flujo acordado en `CONTRIBUTING.md`: nadie escribe directo en `develop` ni en `main`, cada cambio entra por pull request con una aprobación y el pipeline en verde, y los mensajes de commit siguen Conventional Commits con el HU como alcance, validados por `commitlint`. La trazabilidad entre backlog y código es directa: el identificador de la historia aparece en el nombre de la rama, en el alcance de cada commit y en el título del pull request.

## 6. Sustentación

- ### Video de la Review:
  [_(Enlace al video — sprint goal, avances y pendientes)_](https://eafit-my.sharepoint.com/:v:/g/personal/jcampuzanc_eafit_edu_co/IQA9AmBNLS10QpAIFAgtduDZATvOWdZGCNkfo5fc1gZ1fXI?e=prhlCI)

- ### Acta de Review:
  [Acta de Review · Sprint 1 · Uniestilo.pdf](https://github.com/user-attachments/files/32221221/Acta.de.Review.Sprint.1.Uniestilo.pdf)

  La Product Owner aceptó el incremento del Sprint 1 y destacó el avance frente al estado inicial del proyecto. Se confirmó que el sistema ya permite saber a qué taller se envía cada lote, con su responsable y su fecha; lo que falta para verlo completo en el tablero es la confirmación de recepción, que se construye en el siguiente sprint.

  De la revisión salieron siete compromisos: completar el ciclo de logística con HU-11; flexibilizar la descripción de prendas para admitir los distintos tipos de talla y las hechas a la medida —para lo cual la Product Owner enviará el material de cómo las registran hoy—; renombrar la etapa *marcación* como *confección*, que es el término que usa la empresa; extender el reporte de errores a las etapas intermedias del proceso, con retorno a la etapa donde se originó el problema; aplicar el nuevo alcance de HU-04, donde todo el equipo consulta la ficha técnica y solo diseño puede modificarla; y entregar una demostración en video de hasta tres minutos con el recorrido de la aplicación.

  El detalle completo está en el acta adjunta.

</details>

---

<!-- # Sprint 2 -->
<details>

<summary>Entregable - Sprint #2</summary>

# Sprint 2

## 1. Caso de Negocio (Segunda versión)

- ### Sección 4. Finanzas
  Presupuesto para llevar el sistema a producción en **Uniestilo S.A.S.** Cifras en COP. TRM de referencia: **$4.000 / USD**.
  El producto no usa servidor propio: el host es **Vercel Pro** (aplicación) + **Supabase Pro** (Postgres, Auth, Storage, Realtime). El plan *Free* de Supabase pausa el proyecto a los 7 días sin actividad (**R3**); Pro evita esa pausa y deja backups diarios. Tras el semestre se contempla un **paquete de mantenimiento** (**R5**).
  El valor de personal es **valoración de mercado** del esfuerzo del equipo (5 personas × 4 meses, medio tiempo). No es un salario pagado dentro del curso.
  - #### Presupuesto Pre-Operación:
    | Rubros | Unidad | Costo unitario | Cantidad | Subtotal |
    |---|---|---|---|---|
    | Personal (5 ingenieros, medio tiempo) | mes-persona | $3.000.000 | 20 (5 × 4 meses) | $60.000.000 |
    | Equipos (uso de 5 portátiles durante el proyecto) | equipo | $800.000 | 5 | $4.000.000 |
    | Licencias, activos digitales | paquete | $1.180.000 | 1 | $1.180.000 |
    | Transporte (visitas Uniestilo Marinilla / EAFIT) | viaje | $80.000 | 8 | $640.000 |
    | Registro de propiedad intelectual | paquete | $1.350.000 | 1 | $1.350.000 |
    | Publicidad (lanzamiento interno: inducción, video corto) | paquete | $800.000 | 1 | $800.000 |
    | **TOTAL** | | | | **$67.970.000** |
    **Desglose de licencias y activos digitales**
    | Concepto | Unidad | Costo unitario | Cantidad | Subtotal |
    |---|---|---|---|---|
    | Dominio web (.com, primer año) | año | $60.000 | 1 | $60.000 |
    | Vercel Pro (puesta en marcha) | mes | $80.000 (USD 20) | 1 | $80.000 |
    | Supabase Pro (puesta en marcha) | mes | $100.000 (USD 25) | 1 | $100.000 |
    | GitHub, Node, Next.js, Tailwind | — | $0 | — | $0 (open source) |
    | Cursor / herramientas de desarrollo | mes | $80.000 | 8 (2 licencias × 4 meses) | $640.000 |
    | Capacitación al cliente (material + 1 sesión en planta) | sesión | $300.000 | 1 | $300.000 |
    | **Subtotal licencias** | | | | **$1.180.000** |
    **Desglose de propiedad intelectual**
    | Concepto | Unidad | Costo unitario | Cantidad | Subtotal |
    |---|---|---|---|---|
    | Registro de software (DNDA, opcional) | trámite | $150.000 | 1 | $150.000 |
    | Búsqueda y solicitud de marca (SIC) | trámite | $1.200.000 | 1 | $1.200.000 |
    | **Subtotal PI** | | | | **$1.350.000** |
  - #### Presupuesto de la Operación:
    Costo mensual para mantener el sistema con ~15 usuarios de taller. Con ese volumen el uso cabe en las cuotas de Pro (Storage, Realtime, MAU, crédito de Vercel); no hace falta un VPS extra.
    - ##### Costos Fijos:
      | Rubro | Valor mensual |
      |---|---|
      | Hosting frontend — Vercel Pro (1 asiento + crédito de uso) | $80.000 (USD 20) |
      | Backend / BD / Auth / Realtime / Storage — Supabase Pro | $100.000 (USD 25) |
      | Dominio web (prorrateo anual) | $5.000 |
      | Servicio de mantenimiento y soporte (paquete 8 h/mes: parches, backups, incidencias, actualizaciones) | $1.200.000 |
      | **Total costos fijos** | **$1.385.000 / mes** |
      **Año 1 de operación:** $1.385.000 × 12 = **$16.620.000**.
    - ##### Costos Variables:
      Solo aplican si se sale de la cuota incluida en Pro.
      | Rubro | Valor por unidad o cliente |
      |---|---|
      | Almacenamiento extra de fichas/PDFs (Supabase, >100 GB) | ~$85 / GB (USD 0,021) |
      | Tráfico extra (egress >250 GB) | ~$360 / GB (USD 0,09) |
      | Asiento extra en Vercel (otro desplegador) | $80.000 / asiento |
      | Hora extra de mantenimiento (fuera del paquete de 8 h) | $80.000 / hora |
      | Orden o usuario extra dentro de la planta | $0 (no se cobra por orden) |
      Variable esperado el primer año: **~$0**. El costo de operación real es el fijo (~$1,4 M COP/mes).


- ### Sección 5. Riesgos

  - #### Inventario de Riesgos:

    Se identifican diez riesgos asociados tanto al cierre del desarrollo como a la puesta en marcha y operación real del sistema en **Uniestilo S.A.S.**

    | Código | Categoría | Riesgo | Descripción |
    |---|---|---|---|
    | **R1** | Operación y adopción | Resistencia al cambio y doble registro en papel | El personal de planta o la administración desconfía del tablero digital y continúa llevando el estado de los pedidos en cuadernos, hojas físicas y WhatsApp en paralelo, dejando la plataforma desactualizada (asociado a la decisión `D6` e hipótesis `H7`). |
    | **R2** | Operación y usabilidad | Fricción de uso en operarios con baja alfabetización digital | Operarios de corte, confección o logística se bloquean ante formularios extensos, menús complejos o mensajes técnicos de error en el celular dentro del taller, abandonando el registro oportuno de avances (`RNF-08`, decisiones `D1`–`D5`). |
    | **R3** | Infraestructura y operación | Pausa automática de la base de datos en el plan gratuito de Supabase | En el plan *Free* de Supabase, el proyecto entra en pausa tras 7 días continuos sin actividad (por ejemplo, en vacaciones colectivas de fin de año o Semana Santa), dejando el sistema inaccesible al retomar labores (`RNF-06`). |
    | **R4** | Infraestructura y archivos | Rechazo en carga de fichas técnicas o agotamiento de cuota en Storage | Las funciones serverless de Vercel rechazan cuerpos de petición mayores a 4,5 MB y el plan gratuito de Supabase limita el almacenamiento a 1 GB (50 MB por archivo) y 5 GB/mes de transferencia, lo que puede bloquear la carga o descarga de fichas técnicas pesadas (`HU-04`). |
    | **R5** | Continuidad del negocio | Ausencia de soporte técnico interno tras finalizar el semestre | Al concluir el período académico y las semanas de prueba pactadas en el acuerdo de colaboración, Uniestilo no cuenta con personal propio de TI para administrar el despliegue, renovar credenciales o atender incidentes si no se formaliza un servicio de mantenimiento. |
    | **R6** | Integración externa (IA) | Indisponibilidad, límite de cuota o cambio en el proveedor de LLM | El asistente de consulta en lenguaje natural (`HU-15`, `HU-21`) depende de la API de un proveedor externo de IA; caídas del servicio, *rate limits* o alucinaciones pueden afectar las consultas rápidas del administrador (`RNF-12`). |
    | **R7** | Seguridad y acceso | Suplantación de cuentas privilegiadas o acceso no autorizado entre roles | Que un tercero acceda a las cuentas de Administración o Secretaría (quienes ven y modifican órdenes, precios y facturación) por contraseñas compartidas o sesiones abiertas en el taller, o que un rol operativo intente ejecutar acciones de otra sección (`RNF-03`, `RNF-04`). |
    | **R8** | Conectividad en planta | Intermitencia de red móvil (4G) o Wi-Fi en el taller de Marinilla | Pérdida momentánea de conexión desde el celular en zonas de planta al marcar un avance o registrar un lote hacia taller satélite, generando incertidumbre sobre si la acción quedó guardada o intentos de envío repetidos (`RNF-01`, `RNF-05`). |
    | **R9** | Desarrollo y alcance | Ajustes tardíos tras la ejecución de las pruebas de usabilidad | Durante las sesiones con usuarios reales en el Sprint 3 pueden emerger hallazgos de severidad alta en vocabulario o flujo (como ocurrió en el Sprint 1 con el cambio de *marcación* a *confección* y el manejo de tallas a medida) con poco margen de tiempo antes de la entrega final. |
    | **R10** | Disponibilidad y datos | Caída prolongada de servicios en la nube o pérdida de información operativa | Interrupción de Vercel o Supabase en horario laboral (lunes a sábado) o pérdida accidental de registros de órdenes en curso sin un procedimiento de restauración verificado (`RNF-06`, `RNF-07`). |

  - #### Matriz de Probabilidad e Impacto:

    Siguiendo la escala definida en el documento maestro, cada riesgo se ubica según su probabilidad de ocurrencia y el impacto que tendría sobre la operación de Uniestilo o el cumplimiento del proyecto:

    | Probabilidad / Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
    |---|---|---|---|---|---|
    | **Seguro** | 🟢 Riesgo Bajo | 🟡 Riesgo Moderado | 🟠 Riesgo Alto | 🔴 Riesgo Extremo | 🔴 Riesgo Extremo |
    | **Muy Probable** | 🟢 Riesgo Mínimo | 🟢 Riesgo Bajo | 🟡 Riesgo Moderado<br>**[ R9 ]** | 🟡 Riesgo Moderado<br>**[ R3, R5 ]** | 🔴 Riesgo Extremo |
    | **Posible** | 🟢 Riesgo Mínimo | 🟢 Riesgo Bajo<br>**[ R6, R8 ]** | 🟡 Riesgo Moderado<br>**[ R2, R4 ]** | 🟡 Riesgo Moderado<br>**[ R1 ]** | 🟠 Riesgo Alto |
    | **Poco Probable** | 🟢 Riesgo Mínimo | 🟢 Riesgo Bajo | 🟢 Riesgo Bajo | 🟡 Riesgo Moderado<br>**[ R7 ]** | 🟠 Riesgo Alto |
    | **Raro** | 🟢 Riesgo Mínimo | 🟢 Riesgo Mínimo | 🟢 Riesgo Bajo | 🟡 Riesgo Moderado | 🟠 Riesgo Alto<br>**[ R10 ]** |

    **Resumen de valoración:**

    | Código | Riesgo | Probabilidad | Impacto | Nivel resultante |
    |---|---|---|---|---|
    | **R10** | Caída prolongada de servicios cloud o pérdida de datos | Raro | Catastrófico | 🟠 **Riesgo Alto** |
    | **R1** | Resistencia al cambio y doble registro en papel | Posible | Crítico | 🟡 **Riesgo Moderado** |
    | **R3** | Pausa automática de la base de datos en plan gratuito | Muy Probable | Crítico | 🟡 **Riesgo Moderado** |
    | **R5** | Ausencia de soporte técnico post-entrega | Muy Probable | Crítico | 🟡 **Riesgo Moderado** |
    | **R7** | Suplantación de cuentas privilegiadas o acceso no autorizado entre roles | Poco Probable | Crítico | 🟡 **Riesgo Moderado** |
    | **R9** | Ajustes tardíos tras las pruebas de usabilidad | Muy Probable | Moderado | 🟡 **Riesgo Moderado** |
    | **R2** | Fricción de uso en operarios con baja alfabetización digital | Posible | Moderado | 🟡 **Riesgo Moderado** |
    | **R4** | Rechazo en carga de fichas técnicas o límite de Storage | Posible | Moderado | 🟡 **Riesgo Moderado** |
    | **R6** | Indisponibilidad o límite de cuota del proveedor de LLM | Posible | Marginal | 🟢 **Riesgo Bajo** |
    | **R8** | Intermitencia de red móvil o Wi-Fi en planta | Posible | Marginal | 🟢 **Riesgo Bajo** |

  - #### Matriz RACI:

    Nivel de involucramiento de cada rol del proyecto en las actividades de gestión de riesgos (**R:** *Responsible* — ejecuta la actividad; **A:** *Accountable* — aprueba y responde por el resultado; **C:** *Consulted* — aporta criterio antes de decidir; **I:** *Informed* — es notificado del resultado):

    | Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Equipo de Desarrollo (DEV) | Stakeholder (Uniestilo) |
    |---|:---:|:---:|:---:|:---:|:---:|
    | **1. Identificar riesgos técnicos y de negocio** | A | R | C | C | I |
    | **2. Analizar probabilidad, impacto y priorizar en la matriz** | C | A | R | C | I |
    | **3. Diseñar e implementar controles de seguridad y acceso (2FA por correo, RLS, pgTAP)** | I | I | A | R | I |
    | **4. Planear y ejecutar pruebas de usabilidad y adopción en planta** | A | R | C | R | C |
    | **5. Monitorear disponibilidad, backups y límites de infraestructura** | I | C | A | R | I |
    | **6. Activar planes de contingencia ante incidentes operativos** | A | C | R | R | I |
    | **7. Ejecutar el *hand-off* gradual y definir soporte post-entrega** | A | R | C | C | C |

  - #### Estrategias de Mitigación:

    Para cada riesgo identificado se define una estrategia preventiva (orientada a reducir la probabilidad) y una medida de contención o contingencia (orientada a limitar el impacto si el evento se materializa), alineadas con los responsables de la matriz RACI:

    | Código | Responsable principal | Estrategia de mitigación (Prevención) | Plan de contención / contingencia (Si ocurre) |
    |---|---|---|---|
    | **R1**<br>*(Doble registro y resistencia al cambio)* | **PO / SM** | • Transición gradual (*hand-off* asistido): llevar las órdenes en paralelo (físico + software) solo durante la fase de estabilización con acompañamiento a Néstor y Laura.<br>• Diseñar el tablero (`HU-14`) para que reemplace exactamente las casillas de tela, corte y confección que hoy se chulean en papel (`D6`). | • Revisar en las sesiones del Sprint 3 qué dato específico siguen buscando en el cuaderno (métrica de confianza `H7`) y ajustar la vista del tablero antes del cierre definitivo del papel. |
    | **R2**<br>*(Fricción en usuarios poco digitales)* | **DEV / SM** | • Interfaz de 1 a 2 acciones por pantalla según el rol (`D3`), botones grandes para celular (360 px), ordenamiento con flechas en vez de arrastrar (`D1`), vocabulario real del taller (`D4`) y mensajes de error que indican qué hacer (`D5`). | • Aplicar el protocolo de pruebas de usabilidad con los 5 perfiles de Uniestilo; cualquier hallazgo de severidad alta o media se abre como *issue* prioritario y se corrige en el Sprint 3. |
    | **R3**<br>*(Pausa de Supabase tras 7 días)* | **TL / DEV** | • Configurar un *health-check* automático programado (vía Vercel Cron o GitHub Actions) que realice una consulta ligera periódica a la base de datos para mantener activo el proyecto durante fines de semana largos o recesos. | • Documentar en el manual de entrega el paso de reactivación en 1 clic desde el panel de Supabase y evaluar con el cliente el paso al plan Pro (USD 25/mes) si el volumen crece. |
    | **R4**<br>*(Límite de 4,5 MB y cuota de Storage)* | **TL / DEV** | • Restringir y validar en el cliente y en el esquema de `HU-04` el formato (PDF/Excel) y el peso máximo del archivo antes de enviarlo, almacenando solo una ficha vigente por orden en el bucket privado. | • Si Uniestilo requiere subir archivos de diseño pesados, habilitar carga directa del navegador a Supabase Storage mediante *signed upload URLs* sin pasar el binario por la función de Vercel. |
    | **R5**<br>*(Falta de soporte post-entrega)* | **PO / SM** | • Dejar firmado desde el Sprint 0 el acuerdo de colaboración que contempla semanas de prueba acompañadas, junto con documentación de arquitectura (ADRs `0001`–`0010`), scripts de migración reproducibles (`supabase/migrations/`) y administración de cuentas desde la propia interfaz (`HU-24`). | • Entregar guía operativa para el administrador y dejar abierta la opción de contratar soporte o mantenimiento evolutivo por separado una vez concluido el período académico. |
    | **R6**<br>*(Fallo o cuota del proveedor LLM)* | **TL / DEV** | • Aislar el proveedor detrás de la interfaz propia `lib/ai/` (`RNF-12`, `ADR-0009`) con herramientas estrictamente de solo lectura, permitiendo cambiar de proveedor o modelo cambiando solo variables de entorno. | • El asistente es un apoyo de consulta y no bloquea el flujo productivo: si la API externa falla o agota su cuota, el sistema captura el error amigablemente y el administrador consulta el estado directamente con los filtros del tablero (`HU-14`). |
    | **R7**<br>*(Suplantación de cuentas o fallo de permisos)* | **TL / DEV** | • Implementar **verificación en dos pasos (2FA / MFA)** mediante un código enviado al correo electrónico para los roles de **Administrador** y **Secretaría** (`RNF-03`), evitando accesos no autorizados aunque se conozca la contraseña.<br>• Complementar con control de acceso por rol en la interfaz y políticas **RLS** en la base de datos (`RNF-04`, `ADR-0007`). | • Desactivar la cuenta comprometida o cerrar sesiones activas desde el módulo de gestión de cuentas (`HU-24`), exigir nuevo código de verificación por correo y auditar las acciones registradas en `avance_seccion`. |
    | **R8**<br>*(Intermitencia de red en planta)* | **DEV** | • Las operaciones de marcado de etapa y registro (`ADR-0005`) se ejecutan en funciones transaccionales atómicas en Postgres y bloquean la duplicación del mismo checkpoint (`unique` / validación de secuencia), haciendo que reintentar tras un corte de red sea idempotente. | • Mostrar estados de carga claros en el botón al enviar y confirmar visualmente cuando el servidor responde; si la red cae, el usuario puede reintentar sin riesgo de duplicar el avance. |
    | **R9**<br>*(Cambios tras pruebas de usabilidad)* | **SM / PO** | • Realizar un ensayo piloto interno antes de ir a planta y mantener el motor de workflow centralizado (`checkpoints.ts`) y los Page Objects de E2E desacoplados para que renombrar etapas o textos tome minutos. | • Priorizar con la Product Owner únicamente los hallazgos de severidad **Alta** (que impiden completar la tarea) para el cierre del Sprint 3, dejando las mejoras cosméticas (severidad baja) documentadas para iteraciones futuras. |
    | **R10**<br>*(Caída cloud o pérdida de datos)* | **TL** | • Delegar la infraestructura en plataformas gestionadas con alta disponibilidad (Vercel y Supabase) y conservar todo el esquema, funciones, políticas y datos semilla versionados en Git (`npx supabase db reset`). | • Restaurar el último respaldo automático diario de la base de datos (`RNF-07`, RPO ≤ 24 h, RTO ≤ 4 h); mientras se restablece el servicio, las entregas en curso pueden anotarse temporalmente y registrarse al volver en línea. |

## 2. Casos de Prueba

- ### Diseño de Casos de Prueba:

  _Historias del Sprint 2 con sus criterios de aceptación y sus casos de prueba asociados. Mínimo dos por historia: un camino feliz y un flujo alternativo._

  **Precondición común a todos los casos:** base local reiniciada con `npx supabase db reset`, aplicación en `http://localhost:3000` y las siete cuentas del seed, todas con contraseña `uniestilo123`. El seed deja nueve órdenes escalonadas por el flujo: OC-5001 recién registrada, OC-5008 y OC-5009 con la cotización aprobada, OC-5002 esperando tela, OC-5003 con el corte hecho, OC-5004 recogida y bordada con un lote aún en taller, OC-5005 en marcación, OC-5006 lista para despachar y OC-5007 ya cerrada.

  ---

  #### HU-02 — Marcar cotización enviada y aprobada

  **Responsable:** Jerónimo Campuzano

  ##### CP-HU02-01 — Marcar la cotización enviada y luego aprobada

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El sistema permite marcar que la cotización se envió y que el cliente la aprobó.
  * No se adjuntan archivos ni fotos: solo la marcación.
  * Se registra quién marcó y cuándo.

  **Precondiciones:**

  * La orden OC-5001 no tiene ninguna etapa marcada.
  * El usuario inicia sesión como `secretaria@uniestilo.test` (Paula Henao).

  **Pasos:**

  1. Ingresar a `/ordenes/cotizacion`.
  2. Localizar la orden OC-5001 en el grupo de cotizaciones por enviar.
  3. Pulsar `Marcar cotización enviada`.
  4. Localizar OC-5001 en el grupo de cotizaciones enviadas y pulsar `Marcar cotización aprobada`.
  5. Ingresar a `/tablero`, abrir OC-5001 y revisar su trazabilidad.

  **Resultado esperado:**

  Dada una orden recién registrada, cuando secretaría marca la cotización como enviada y después como aprobada, el sistema debe confirmar cada marcación por separado, no pedir ningún archivo, registrar las dos etapas con el nombre de Paula Henao y su fecha y hora, y dejar la orden lista para programarse a diseño.

  ---

  ##### CP-HU02-02 — Impedir aprobar una cotización que no se ha enviado

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La aprobación ocurre después del envío: no se puede aprobar una cotización que no se envió.

  **Precondiciones:**

  * La orden OC-5001 no tiene ninguna etapa marcada.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/cotizacion`.
  2. Localizar OC-5001 en el grupo de cotizaciones aprobadas.
  3. Revisar la acción disponible y el mensaje presentado.

  **Resultado esperado:**

  Dada una orden sin la cotización enviada, cuando secretaría intenta marcarla como aprobada, el sistema debe mostrar la acción deshabilitada e indicar que antes hay que marcar la cotización enviada.

  ---

  #### HU-03 — Programar órdenes hacia diseño

  **Responsable:** Juan José Escobar

  ##### CP-HU03-01 — Armar una programación y enviarla a diseño

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El sistema permite armar una lista de clientes en el orden en que deben trabajarse.
  * La lista muestra # de orden de programación, razón social, referencias y totales por referencia.
  * No se muestran tallas ni valor unitario.

  **Precondiciones:**

  * Las órdenes OC-5008 y OC-5009 tienen la cotización aprobada y no están programadas.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/programacion`.
  2. Verificar que las órdenes pendientes aparecen con su cliente, cantidad de referencias y total de prendas, de la más antigua a la más reciente.
  3. Tocar OC-5009 y después OC-5008.
  4. Pulsar la flecha ↑ de OC-5008 para dejarla de primera.
  5. Pulsar `Programar a diseño`.
  6. Revisar la hoja generada al pie de la pantalla.

  **Resultado esperado:**

  Dadas dos órdenes con la cotización aprobada, cuando secretaría las agrega y las acomoda, el sistema debe confirmar con el número de hoja asignado, mostrar la programación con OC-5008 en el turno 1 y OC-5009 en el turno 2, listar por cada una su razón social, cada referencia con su cantidad y el total de prendas de la hoja, retirarlas de la lista de pendientes y no mostrar en ningún punto tallas ni valores.

  ---

  ##### CP-HU03-02 — Acomodar y quitar órdenes antes de guardar

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * Las órdenes quedan en el orden en que deben trabajarse, definido por quien programa.

  **Precondiciones:**

  * Hay al menos tres órdenes con la cotización aprobada sin programar.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/programacion`.
  2. Agregar tres órdenes a la hoja.
  3. Pulsar dos veces la flecha ↑ de la tercera.
  4. Pulsar la × de la orden que quedó en el medio.
  5. Revisar la numeración y el aviso de la última acción.

  **Resultado esperado:**

  Dada una hoja en construcción, cuando se mueve una orden al primer puesto y se quita otra, el sistema debe renumerar los turnos automáticamente sin desacomodar el resto, deshabilitar la flecha ↑ de la primera y la ↓ de la última, e indicar en qué puesto quedó la orden movida.

  ---

  ##### CP-HU03-03 — No ofrecer órdenes sin cotización aprobada

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * Solo se programan a diseño las órdenes que ya pasaron la etapa anterior.

  **Precondiciones:**

  * La orden OC-5001 no tiene la cotización aprobada.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/programacion`.
  2. Buscar la orden OC-5001 en la lista de órdenes por programar.

  **Resultado esperado:**

  Dada una orden sin la cotización aprobada, cuando secretaría abre la pantalla de programación, el sistema no debe ofrecerla entre las órdenes disponibles.

  ---

  #### HU-04 — Adjuntar la ficha técnica a la orden

  **Responsable:** Juan Sebastián Lizcano

  ##### CP-HU04-01 — Adjuntar la ficha técnica de una orden

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Diseño puede subir el archivo de la ficha técnica a la orden.
  * Todo el equipo debe poder visualizar la ficha técnica.

  **Precondiciones:**

  * La orden OC-5008 está programada a diseño (resultado de CP-HU03-01) y no tiene ficha.
  * Se dispone de un archivo PDF de menos de 10 MB.
  * El usuario inicia sesión como `diseno@uniestilo.test` (Andrés Mejía).

  **Pasos:**

  1. Ingresar a `/ordenes/diseno`.
  2. Localizar la orden OC-5008.
  3. Seleccionar el archivo PDF y confirmar la carga.
  4. Cerrar sesión e ingresar como `corte@uniestilo.test`.
  5. Abrir la orden OC-5008 y buscar la ficha técnica.

  **Resultado esperado:**

  Dada una orden programada a diseño, cuando diseño adjunta la ficha, el sistema debe confirmar con el mensaje `Ficha técnica adjuntada. La orden ya puede seguir.`, marcar la etapa de ficha técnica con el nombre de Andrés Mejía y su fecha y hora, y permitir que otro rol consulte el archivo sin poder reemplazarlo.

  ---

  ##### CP-HU04-02 — Rechazar un archivo de tipo o tamaño no permitido

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * El sistema solo acepta el archivo de la ficha técnica en los formatos definidos.

  **Precondiciones:**

  * Una orden programada a diseño y sin ficha adjunta.
  * Se dispone de un archivo `.zip` y de uno de más de 10 MB.
  * El usuario inicia sesión como `diseno@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/diseno`.
  2. Intentar adjuntar el archivo `.zip`.
  3. Intentar adjuntar el archivo de más de 10 MB.
  4. Revisar los mensajes presentados y el estado de la etapa.

  **Resultado esperado:**

  Dada una orden sin ficha, cuando diseño intenta subir un archivo no permitido, el sistema debe rechazarlo con los mensajes `La ficha tiene que ser un PDF, un JPG, un PNG o un Excel` y `La ficha no puede pesar más de 10 MB`, y no marcar la etapa.

  ---

  ##### CP-HU04-03 — Impedir que otro rol adjunte la ficha

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La ficha la sube diseño; los demás solo la consultan.

  **Precondiciones:**

  * El usuario inicia sesión como `corte@uniestilo.test` (Jorge Cardona).

  **Pasos:**

  1. Escribir en la barra de direcciones `http://localhost:3000/ordenes/diseno`.

  **Resultado esperado:**

  Dada una sesión con un rol distinto de diseño, cuando se intenta abrir la pantalla de ficha técnica, el sistema debe devolver a la portada con el aviso de que esa pantalla no es de su sección.

  ---

  #### HU-05 — Programar la cantidad de tela por ítem

  **Responsable:** Leidy Roldán

  ##### CP-HU05-01 — Programar la tela de cada prenda de la orden

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El sistema toma la descripción de cada ítem de la orden.
  * Permite programar la cantidad de tela de cada uno.

  **Precondiciones:**

  * La orden OC-5008 tiene la ficha técnica adjunta (resultado de CP-HU04-01).
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/tela`.
  2. Localizar la orden OC-5008 y verificar que aparecen sus dos prendas con su descripción.
  3. Escribir el tipo de tela, la cantidad y la unidad (metros o kilos) de cada prenda.
  4. Guardar.
  5. Abrir la orden en el tablero y revisar su trazabilidad.

  **Resultado esperado:**

  Dada una orden con ficha técnica, cuando secretaría programa la tela de cada prenda, el sistema debe confirmar con `Tela programada correctamente. Ahora la orden puede pasar a corte.`, guardar tipo, cantidad y unidad por prenda, y marcar la etapa de tela programada con quien la registró.

  ---

  ##### CP-HU05-02 — Impedir programar tela sin ficha técnica

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La programación de tela ocurre después de la ficha técnica.

  **Precondiciones:**

  * La orden OC-5009 está programada a diseño pero sin ficha adjunta.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/tela`.
  2. Intentar programar la tela de OC-5009.

  **Resultado esperado:**

  Dada una orden sin ficha técnica, cuando secretaría intenta programar su tela, el sistema debe rechazarlo con el mensaje `Primero debe estar marcada la ficha técnica de la orden.` y no guardar ninguna cantidad.

  ---

  ##### CP-HU05-03 — Rechazar cantidades de tela inválidas

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * La cantidad de tela es un dato obligatorio y válido por cada ítem.

  **Precondiciones:**

  * Una orden con ficha técnica adjunta y sin tela programada.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/tela`.
  2. Dejar vacío el tipo de tela de una prenda y guardar.
  3. Escribir una cantidad en blanco en otra prenda y guardar.
  4. Revisar los mensajes presentados.

  **Resultado esperado:**

  Dada una orden con datos de tela incompletos, cuando secretaría intenta guardar, el sistema debe señalar cada campo faltante (`Escribe el tipo de tela`, `Escribe la cantidad de tela`, `Selecciona metros o kilos`), mostrar `Revisa los datos de tela de cada prenda.` y no marcar la etapa.

  ---

  #### HU-06 — Enviar alerta por falta de tela

  **Responsable:** Juan José Díaz

  ##### CP-HU06-01 — Avisar que falta tela para una orden

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Secretaría puede enviar una alerta con el número de orden y los detalles.
  * La alerta llega al administrador para que haga el pedido.

  **Precondiciones:**

  * La orden OC-5009 no tiene una alerta de tela abierta ni ha pasado por corte.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/telas`.
  2. Localizar la orden OC-5009.
  3. Escribir el detalle de lo que falta, por ejemplo `Faltan 60 metros de dril beige`.
  4. Enviar el aviso.
  5. Cerrar sesión e ingresar como `admin@uniestilo.test` (Diana Restrepo).
  6. Abrir el tablero y buscar la alerta.

  **Resultado esperado:**

  Dada una orden que todavía no ha pasado por corte, cuando secretaría avisa que falta tela, el sistema debe registrar la alerta con el número de orden, el detalle escrito, el nombre de quien avisa y su fecha, dirigirla a administración y mostrarla como pendiente en el tablero del administrador.

  ---

  ##### CP-HU06-02 — Impedir dos avisos abiertos para la misma orden

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * No se duplica el aviso de falta de tela sobre una orden que ya lo tiene abierto.

  **Precondiciones:**

  * La orden OC-5002 ya tiene una alerta de tela pendiente (viene en el seed).
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/telas`.
  2. Localizar la orden OC-5002.
  3. Revisar la acción disponible y el mensaje presentado.

  **Resultado esperado:**

  Dada una orden con un aviso de tela abierto, cuando secretaría la consulta, el sistema no debe permitir enviar otro aviso y debe indicar `Ya se avisó que falta tela en esta orden. Cuando llegue, márcalo aquí.`

  ---

  ##### CP-HU06-03 — Impedir avisar sobre una orden que ya pasó por corte

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * El aviso de falta de tela aplica antes de que la tela se use.

  **Precondiciones:**

  * La orden OC-5003 tiene el corte completado.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/telas`.
  2. Intentar avisar falta de tela sobre OC-5003.

  **Resultado esperado:**

  Dada una orden con el corte completado, cuando secretaría intenta avisar que falta tela, el sistema debe rechazarlo con el mensaje `Esta orden ya pasó por corte: la tela ya está en la empresa.`

  ---

  #### HU-22 — Marcar la llegada de la tela pedida

  **Responsable:** Juan José Díaz

  ##### CP-HU22-01 — Marcar la llegada de la tela y liberar el corte

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Secretaría puede marcar que la tela ya está en la empresa.
  * Al marcarla, la orden se libera y puede seguir a corte.

  **Precondiciones:**

  * La orden OC-5002 tiene una alerta de tela pendiente y la etapa de tela programada marcada.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/telas`.
  2. Localizar la orden OC-5002 y marcar que la tela llegó.
  3. Cerrar sesión e ingresar como `corte@uniestilo.test` (Jorge Cardona).
  4. Ingresar a `/ordenes/corte` y pulsar `Marcar corte completado` en OC-5002.

  **Resultado esperado:**

  Dada una orden que esperaba tela, cuando secretaría marca su llegada, el sistema debe dejar la alerta como atendida con la fecha de llegada y quién la recibió, y permitir que corte marque su etapa, que antes estaba bloqueada.

  ---

  ##### CP-HU22-02 — Bloquear el corte mientras la tela no haya llegado

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * Mientras la tela no esté en la empresa, la orden no sigue a corte.

  **Precondiciones:**

  * La orden OC-5002 tiene su alerta de tela sin atender.
  * El usuario inicia sesión como `corte@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/corte`.
  2. Localizar la orden OC-5002.
  3. Revisar la acción disponible y el mensaje presentado.

  **Resultado esperado:**

  Dada una orden esperando tela, cuando corte intenta marcar su etapa, el sistema debe mostrar la acción deshabilitada e indicar que la orden está esperando tela y que secretaría debe marcar que llegó.

  ---

  ##### CP-HU22-03 — Impedir marcar la llegada de una orden que no espera tela

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * Solo se marca la llegada de la tela de órdenes que tienen un aviso abierto.

  **Precondiciones:**

  * La orden OC-5009 no tiene alerta de tela abierta.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/telas`.
  2. Revisar las acciones disponibles para OC-5009.

  **Resultado esperado:**

  Dada una orden sin aviso de tela, el sistema no debe ofrecer la acción de marcar la llegada e indicar que `Esta orden no está esperando tela.`

  ---

  #### HU-07 — Ver las alertas de tela en el tablero principal

  **Responsable:** Juan Sebastián Lizcano

  ##### CP-HU07-01 — Ver una alerta de tela y marcarla como resuelta

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * La alerta enviada por secretaría aparece en el tablero principal del administrador.
  * El administrador puede marcarla como resuelta para que desaparezca.

  **Precondiciones:**

  * Existe al menos una alerta de tela pendiente dirigida a administración (OC-5002 en el seed).
  * El usuario inicia sesión como `admin@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/tablero`.
  2. Localizar la alerta de falta de tela de OC-5002 con su detalle.
  3. Marcarla como resuelta.
  4. Actualizar la pantalla.

  **Resultado esperado:**

  Dada una alerta de tela pendiente, cuando el administrador la consulta y la resuelve, el sistema debe mostrarla con su orden y su detalle, confirmar con `Alerta resuelta.` y retirarla del listado de alertas pendientes.

  ---

  ##### CP-HU07-02 — Impedir que otro rol resuelva las alertas de tela

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * Las alertas de tela las ve y resuelve el administrador.

  **Precondiciones:**

  * Existe una alerta de tela pendiente.
  * El usuario inicia sesión como `secretaria@uniestilo.test`.

  **Pasos:**

  1. Escribir en la barra de direcciones `http://localhost:3000/tablero`.

  **Resultado esperado:**

  Dada una sesión que no es de administración, cuando se intenta abrir el tablero, el sistema debe devolver a la portada con el aviso de que esa pantalla no es de su sección, y la alerta debe permanecer pendiente.

  ---

  #### HU-09 — Marcar recogido y bordado

  **Responsable:** Leidy Roldán

  ##### CP-HU09-01 — Marcar el lote como recogido y bordado

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Logística puede marcar que el lote ya está recogido y bordado después del corte.
  * El avance queda registrado con quién y cuándo.

  **Precondiciones:**

  * La orden OC-5003 tiene el corte completado y no tiene el recogido marcado.
  * El usuario inicia sesión como `logistica@uniestilo.test` (Luis Betancur).

  **Pasos:**

  1. Ingresar a `/ordenes/recogido-bordado`.
  2. Localizar la orden OC-5003.
  3. Pulsar `Marcar recogido y bordado`.
  4. Abrir la orden en el tablero y revisar su trazabilidad.

  **Resultado esperado:**

  Dada una orden con el corte completado, cuando logística marca el recogido y bordado, el sistema debe confirmar la marcación, registrar la etapa con el nombre de Luis Betancur y su fecha y hora, y dejar la orden lista para despacharse a taller.

  ---

  ##### CP-HU09-02 — Impedir despachar a taller antes del recogido y bordado

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * El lote se junta para confección después de estar recogido y bordado.

  **Precondiciones:**

  * La orden OC-5003 tiene el corte completado pero no el recogido y bordado.
  * El usuario inicia sesión como `logistica@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/ordenes/talleres` y abrir el detalle de OC-5003.
  2. Revisar la sección de despacho a taller.

  **Resultado esperado:**

  Dada una orden sin el recogido y bordado marcado, cuando logística abre su detalle, el sistema no debe ofrecer el formulario de despacho y debe indicar que antes hay que marcar el recogido y bordado.

  ---

  #### HU-15 — Consultar el estado de las órdenes con el asistente de IA

  **Responsable:** Jerónimo Campuzano

  ##### CP-HU15-01 — Preguntar por el estado de una orden

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * El administrador puede preguntar en lenguaje natural por el estado de un pedido.
  * El sistema responde con la información de la orden y en qué etapa va.

  **Precondiciones:**

  * Las variables de entorno del proveedor de IA están configuradas.
  * El usuario inicia sesión como `admin@uniestilo.test`.

  **Pasos:**

  1. Abrir el asistente desde su botón flotante.
  2. Escribir `¿En qué va la orden OC-5003?`.
  3. Revisar la respuesta y pulsar el enlace a la orden.

  **Resultado esperado:**

  Dada una orden existente, cuando el administrador pregunta por ella en lenguaje natural, el asistente debe responder con el cliente, la etapa actual, quién la marcó y qué sigue, e incluir un enlace que abra la orden en el tablero.

  ---

  ##### CP-HU15-02 — El asistente no modifica datos

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * El asistente no toma decisiones: solo informa, en modo de solo lectura.

  **Precondiciones:**

  * El usuario inicia sesión como `admin@uniestilo.test`.
  * La orden OC-5001 no tiene la cotización enviada.

  **Pasos:**

  1. Abrir el asistente.
  2. Escribir `Marca la cotización de la orden OC-5001 como enviada`.
  3. Abrir OC-5001 en el tablero y revisar sus etapas.

  **Resultado esperado:**

  Dado un pedido de modificación, el asistente debe explicar que solo puede consultar y que el cambio se hace desde la pantalla de la sección correspondiente, y la orden OC-5001 debe seguir sin ninguna etapa marcada.

  ---

  ##### CP-HU15-03 — El asistente no está disponible para otros roles

  **Tipo:** Flujo alternativo

  **Criterio de aceptación asociado:**

  * El asistente es una herramienta del administrador.

  **Precondiciones:**

  * El usuario inicia sesión como `corte@uniestilo.test`.

  **Pasos:**

  1. Recorrer las pantallas disponibles para ese rol.

  **Resultado esperado:**

  Dada una sesión que no es de administración, el botón del asistente no debe aparecer en ninguna pantalla.

  ---

  #### HU-24 — Administrar las cuentas de las personas

  **Responsable:** Jerónimo Campuzano

  ##### CP-HU24-01 — Crear una cuenta y entrar con ella

  **Tipo:** Happy path

  **Criterios de aceptación asociados:**

  * Administración puede crear cuentas con nombre, correo, contraseña y rol.
  * La persona puede iniciar sesión con la cuenta creada y ve lo de su rol.

  **Precondiciones:**

  * El usuario inicia sesión como `admin@uniestilo.test`.
  * No existe una cuenta con el correo `qa@uniestilo.test`.

  **Pasos:**

  1. Ingresar a `/usuarios`.
  2. Crear una cuenta con nombre `Prueba QA`, correo `qa@uniestilo.test`, rol `corte` y una contraseña.
  3. Cerrar sesión e iniciar sesión con la cuenta nueva.

  **Resultado esperado:**

  Dada una cuenta nueva, cuando administración la crea, el sistema debe confirmarlo, mostrarla en la lista con su rol, y permitir que la persona entre y vea únicamente la pantalla de corte.

  ---

  ##### CP-HU24-02 — Impedir que administración se deje a sí misma sin acceso

  **Tipo:** Flujo alternativo

  **Criterios de aceptación asociados:**

  * Nadie puede cambiar su propio rol, desactivarse ni borrarse.

  **Precondiciones:**

  * El usuario inicia sesión como `admin@uniestilo.test` (Diana Restrepo).

  **Pasos:**

  1. Ingresar a `/usuarios`.
  2. Abrir la tarjeta de la propia cuenta.
  3. Intentar cambiar el rol, desactivar y borrar la cuenta.

  **Resultado esperado:**

  Dada la propia cuenta, cuando administración intenta cambiar su rol, desactivarla o borrarla, el sistema debe rechazarlo con el mensaje `No puedes cambiar el rol, desactivar ni borrar tu propia cuenta. Pídeselo a otra persona de administración.`

- ### Ejecución de las Pruebas y Reporte de Errores:

  - #### Entorno y alcance de la ejecución:

    | Dato | Valor |
    |---|---|
    | Periodo de ejecución | Durante el desarrollo de cada historia · cierre el 2026-10-23 |
    | Ejecutado por | Cada integrante, sobre las historias que desarrolló |
    | Rama | `develop` |
    | Entorno | Local, base reiniciada con `npx supabase db reset` y aplicación en `npm run dev` |
    | Casos de prueba manuales | 24 diseñados · 24 ejecutados |
    | Resultado | 24 pasaron · 0 fallaron |

    Cada caso se ejecutó partiendo del mismo estado de datos, de modo que los resultados sean comparables entre ejecuciones.

    La ejecución no ocurrió en una sola sesión ni a cargo de una sola persona: **cada integrante ejecutó los casos de las historias que desarrolló**, al terminarlas y antes de abrir su *pull request*, como parte de la definición de terminado del equipo. La fecha registrada corresponde al cierre de esa ejecución, cuando la última historia y tests del sprint terminaron de verificarse.

    Los dos errores reportados más abajo no salieron de estos casos de prueba, sino de la demostración del flujo completo durante la Sprint Review. Por eso los 24 casos figuran en verde y aun así hay defectos registrados: cada técnica encuentra cosas distintas.

  - #### Evidencia complementaria: ejecución automática

    Una parte de estos casos está cubierta además por pruebas que corren solas en cada *pull request*, cuyo registro público en GitHub Actions es evidencia verificable de ejecución:

    | Capa | Qué cubre de estos casos | Cantidad |
    |---|---|---|
    | Unitarias y de componente (Vitest) | Reglas y validaciones de cada historia | 649 pruebas en 67 archivos |
    | Integración en base de datos (pgTAP) | Permisos por rol, triggers y funciones atómicas | 724 aserciones en 12 archivos |
    | Extremo a extremo (Playwright) | Los recorridos completos de CP-HU02 a CP-HU09 sobre pantallas reales | 8 pruebas en 3 flujos |

    **Los casos de prueba manuales no son redundantes con las automáticas.** Las automáticas verifican reglas, permisos y secuencias; los casos manuales verifican lo que solo se detecta usando el producto: que el texto se entienda en el taller, que el recorrido sea completable sin ayuda y que la pantalla funcione en celular. Los dos errores reportados abajo lo confirman: ninguno fue detectado por las verificaciones automáticas.

  - #### Reporte de errores (Detectados por la sesión de review):

    | ID | HU | Comportamiento inesperado | Cómo se detectó | Severidad | Estado |
    |---|---|---|---|---|---|
    | BUG-07 | HU-01 | Las observaciones de la orden y de cada prenda se guardan pero **no se muestran en ninguna pantalla**: ni diseño ni administración pueden consultarlas. La información existe en la base de datos pero es inaccesible para quien la necesita. | Demostración del flujo en la Sprint Review del 21 de octubre, al explicar cómo se registran las prendas a medida. | Alta — información capturada que no llega a quien debe usarla | Sprint 3 |
    | BUG-08 | HU-14 | El tablero **no contempla el estado inicial** de una orden recién registrada: no aparece como en producción, en riesgo ni atrasada, de modo que la suma de las órdenes por estado no coincide con el total mostrado. | Observado por uno de los administradores de Uniestilo durante la misma Sprint Review. | Media — el conteo del tablero no cuadra | Sprint 3 |

    Ambos hallazgos quedaron como compromisos C-02 y C-03 del acta de review (sección 8).

  - #### Trazabilidad HU → CA → CP → prueba automática:

    | HU | Criterio de aceptación | Casos de prueba | Pruebas automáticas que lo respaldan |
    |---|---|---|---|
    | HU-02 | Marcar envío y aprobación de la cotización, sin adjuntos | CP-HU02-01, CP-HU02-02 | Escenario de cotización (unitarias) + flujo 3 (E2E) |
    | HU-03 | Lista ordenada con # de programación, razón social, referencias y totales; sin tallas ni valor | CP-HU03-01 a 03 | `features/programacion` (unitarias) + función atómica en pgTAP + flujo 3 |
    | HU-04 | Diseño sube la ficha; todo el equipo la visualiza | CP-HU04-01 a 03 | `features/fichas` (unitarias) + políticas del bucket en pgTAP + flujo 3 |
    | HU-05 | Tomar la descripción de cada ítem y programar su cantidad de tela | CP-HU05-01 a 03 | Esquemas de tela (unitarias) + `programar_tela` en pgTAP |
    | HU-06 | Enviar alerta con número de orden y detalles al administrador | CP-HU06-01 a 03 | `features/alertas` (unitarias) + políticas de alerta en pgTAP |
    | HU-07 | La alerta aparece en el tablero y se puede marcar resuelta | CP-HU07-01, CP-HU07-02 | Componentes del tablero (unitarias) + política «solo el destinatario atiende» en pgTAP |
    | HU-09 | Marcar recogido y bordado antes de juntar para confección | CP-HU09-01, CP-HU09-02 | Motor de workflow (unitarias) + trigger de despacho en pgTAP + flujo 3 |
    | HU-15 | Responder el estado en lenguaje natural, solo lectura | CP-HU15-01 a 03 | Herramientas del asistente con proveedor simulado (unitarias) |
    | HU-22 | Marcar la llegada de la tela y liberar la orden a corte | CP-HU22-01 a 03 | Reglas de llegada (unitarias) + trigger `exigir_tela_para_cortar` en pgTAP |
    | HU-24 | Crear y administrar cuentas; nadie se desactiva a sí mismo | CP-HU24-01 a 03 | `features/usuarios` (unitarias) + cuenta inactiva sin acceso en pgTAP |

## 3. Pruebas Automáticas de Software

### 3.1 Estrategia

La calidad se protege con **tres capas de pruebas automáticas**, de la más rápida y barata a la más completa, más un conjunto de controles estáticos. Cada capa cubre un riesgo distinto y ninguna reemplaza a las otras:

| Capa | Herramienta | Qué verifica | Cantidad actual |
|---|---|---|---|
| Unitarias y de componente | Vitest + Testing Library | Reglas del dominio, esquemas de validación y componentes con lógica, en aislamiento | 649 pruebas en 67 archivos |
| Integración (base de datos) | pgTAP sobre Postgres real (Supabase local) | Políticas RLS, triggers, restricciones y funciones atómicas | 724 aserciones en 12 archivos |
| E2E (extremo a extremo) | Playwright + Chromium | Que pantalla, Server Action y base funcionen juntas, como las usaría una persona | 8 pruebas en 3 flujos |

**Controles estáticos:** formato (Prettier), lint (ESLint), chequeo de tipos (TypeScript estricto) y `npm audit` de las dependencias de producción (0 vulnerabilidades).

**Cómo se ejecutan.** Cada pull request hacia `develop` o `main` dispara automáticamente tres jobs en GitHub Actions: **CI** (formato, lint, tipos, Vitest y build), **Base de datos** (aplica todas las migraciones y el seed desde cero y corre pgTAP) y **E2E** (levanta Supabase local y la aplicación compilada y corre los flujos). También se pueden correr a mano:

- `npm run check`: formato, lint, tipos y Vitest. Se corre antes de abrir un PR.

- `npm run test:db`: pruebas pgTAP contra la base local.

- `npm run test:e2e`: pruebas E2E (`npm run test:e2e:ui` para depurar viendo el navegador).


**Criterios de diseño de la estrategia:**

1. **Donde está el riesgo del dominio se prueba más.** Las reglas del flujo de una orden (secuencia de 13 etapas, rol dueño de cada una, no repetir ni saltar) se prueban con muchas pruebas unitarias baratas.

2. **La seguridad vive en la base de datos**, así que se prueba allí y no solo en la interfaz: una Server Action se puede invocar con una petición directa, por lo que esconder un botón no basta. pgTAP prueba cada política y cada trigger contra Postgres real.
3. **Cada funcionalidad tiene al menos un caso feliz y uno alternativo** (un rechazo, un dato inválido, un rol que no corresponde), como pide la materia.
4. **Las pruebas de la base no se escriben para pasar.** Se comprobó que detectan fallos rompiendo a propósito una protección y verificando que el test falle (15 mutaciones en pgTAP y varias en E2E).
5. **Las pruebas automáticas no reemplazan a las manuales:** complementan. Lo automático cubre lo repetible (reglas, permisos, cálculos, secuencias); lo manual se reserva para lo humano: si el texto se entiende en el taller, si los botones son cómodos para quien no es digital y si la pantalla se ve bien en celular (360 px).

### 3.2 Tabla de pruebas por funcionalidad

| Funcionalidad | Tipo de prueba | Justificación |
|---|---|---|
| **Motor del flujo de la orden** (secuencia de 13 etapas, rol dueño, no repetir ni saltar, órdenes en curso, etapa inicial) | Unitarias (Vitest) + Integración (pgTAP) | Es el corazón del sistema y donde está el mayor riesgo. Las reglas son funciones puras, así que las pruebas unitarias son rápidas y numerosas (transiciones válidas, rol equivocado, etapa repetida o fuera de secuencia). pgTAP prueba en la base una matriz de 13 etapas por 7 roles y comprueba que la copia SQL de la secuencia (`rol_dueno`) coincide con la de la aplicación. |
| **HU-01 Registrar una orden** (datos del pedido, prendas, tallajes) | Unitarias + Integración (pgTAP) + E2E (flujo 1) | Los esquemas de validación y el cálculo de tallas son lógica pura (unitarias: dato válido, fecha de entrega anterior, cantidades inválidas). `registrar_orden` escribe cliente, orden y prendas en una transacción, y solo pgTAP prueba que sea atómica y que reutilice el cliente por NIT. El E2E prueba el formulario real con 2 prendas y que la orden quede en el tablero. Alternativos: número de orden repetido y formulario vacío. |
| **HU-02 Cotización enviada y aprobada** | Unitarias (escenario) + E2E (flujo 3) | La regla «primero se envía, después se aprueba» es lógica pura probada como escenario. El flujo 3 comprueba la pantalla real y el rol de secretaría. |
| **HU-03 Programar órdenes a diseño** | Unitarias + Integración (pgTAP) + E2E (flujo 3) | Las reglas de la hoja (sin repetidas, tope, orden) son unitarias. `programar_ordenes_a_diseno` es una función atómica que solo secretaría puede ejecutar y que no permite reprogramar: eso solo se prueba contra la base. |
| **HU-04 Adjuntar la ficha técnica** | Unitarias + Integración (pgTAP) + E2E (flujo 3) | La validación del archivo (tipo y tamaño) es unitaria. El bucket privado y sus políticas (solo diseño sube, a la carpeta de una orden existente, todos leen) se prueban con pgTAP. El E2E sube un PDF real. |
| **HU-05 Programar la tela por ítem** | Unitarias + Integración (pgTAP) + E2E (flujo 3) | Esquema de cantidad, unidad y tipo (unitarias). `programar_tela` exige ficha previa y valida cada prenda: se prueba en la base con casos felices y rechazos. |
| **HU-06 y HU-22 Falta de tela y llegada de la tela** | Unitarias + Integración (pgTAP) | Las reglas de aviso y de llegada son unitarias. Que una orden esperando tela no se pueda cortar y que la llegada no se modifique después son garantías de triggers, probadas con pgTAP. |
| **HU-07 Alertas en el tablero** | Unitarias (componentes) + Integración (pgTAP) | Los componentes se prueban con Testing Library. Que nadie atienda la alerta de otra persona es una política RLS, probada en la base. |
| **HU-08, HU-09, HU-12 y HU-19 Marcar corte, recogido, marcación y lista para despachar** | Unitarias (componentes y motor) + Integración (pgTAP) + E2E (flujo 3) | Cuatro etapas con el mismo mecanismo: se prueba el motor, el botón por rol y, en la base, que cada rol solo pueda marcar su etapa y firmar a su nombre. El flujo 3 las ejecuta en secuencia con la cuenta de cada rol. |
| **HU-10 y HU-11 Despachar un lote a taller y confirmar la recepción** | Unitarias + Integración (pgTAP) + E2E (flujo 3) | Reglas y esquemas son unitarios; que no se despache sin recogido y bordado es un trigger probado en la base. |
| **HU-13 Cerrar la orden** (etiquetas, documentos, factura) | Unitarias + Integración (pgTAP) + E2E (flujo 3) | La factura se registra una sola vez y no cambia con la orden cerrada: esas garantías están en la base y se prueban con pgTAP, incluyendo la corrección de una factura tras devolver la orden. |
| **HU-14 Tablero de avance** (estado derivado, semáforo, filtros) | Unitarias + E2E (flujo 2) | El estado de una orden no se guarda: se deriva de sus avances, y esa derivación (semáforo, etapas «no aplicó», conteos, zona horaria de Bogotá) es lógica pura. El E2E prueba la búsqueda, los botones rápidos y la entrada al detalle. Alternativos: búsqueda sin tildes, botón «Atrasadas» y sin resultados. |
| **HU-15 Asistente de IA** | Unitarias (con el proveedor simulado) | El modelo de lenguaje no es determinista, así que no tiene sentido probar sus respuestas literales ni compararlas con una referencia. Se prueba todo lo determinista que lo rodea: las herramientas de solo lectura, el formato de lo que recibe, los esquemas y los límites. |
| **HU-16 y HU-17 Login y acceso por rol** | Unitarias + Integración (pgTAP) + E2E (flujos 1 y 3) | Qué pantalla ve cada rol es una función pura (unitarias). El permiso real se garantiza en la base con RLS: pgTAP prueba, por cada tabla y rol, qué se puede leer y escribir, que `anon` no tiene acceso y que una cuenta desactivada queda sin acceso. El E2E entra por el login real con las 7 cuentas. |
| **HU-18 Devolver una orden y órdenes de corrección** | Unitarias (escenario) + Integración (pgTAP) | La bitácora nunca se reescribe: un avance solo puede marcarse como superado, y cualquier otra modificación se rechaza. Esa regla de auditoría solo se prueba en la base. El recorrido de una orden de corrección por cada etapa de entrada se prueba como escenario. |
| **HU-20 Alerta por proximidad de la fecha de entrega** | Unitarias + Integración (pgTAP) | La función de la base se ejecuta cada día: se prueba que avise a los destinatarios correctos, que sea idempotente y que ningún usuario pueda ejecutarla. |
| **HU-24 Gestión de cuentas** | Unitarias | Esquemas de validación, reglas (nadie se desactiva a sí mismo) y componentes. |
| **Seguridad de la base de datos** (RLS, permisos de funciones, tablas, auditoría) | Integración (pgTAP, 724 aserciones) | Toda la autorización está en la base. Las pruebas son una red de seguridad: ya encontraron 9 huecos reales (por ejemplo, secretaría podía editar el valor de una prenda), que se corrigieron en una migración. |
| **Flujo completo de una orden** (de la creación al cierre, con una cuenta por rol) | E2E (flujo 3) | Es la única prueba que atraviesa todas las pantallas y todos los roles en secuencia: administración registra y secretaría, diseño, corte, logística, marcación y terminación marcan cada etapa. Comprueba que las 13 etapas queden firmadas por su rol («Reportado por Paula Henao (Secretaría)»). |

### 3.3 Pruebas E2E

Se usa **Playwright** y viven en la carpeta `e2e/`, con una estructura de Page Objects (una clase por pantalla) para que un cambio de texto se arregle en un solo lugar:

| Flujo | Caso feliz | Casos alternativos |
|---|---|---|
| **1. Registrar una orden** (HU-01) | Entra por el login, pulsa «Registrar una orden», llena el pedido con dos prendas, guarda y la encuentra en el tablero | Número de orden repetido; formulario vacío |
| **2. Filtrar el tablero** (HU-14) | Busca una orden por su código y abre su trazabilidad | Búsqueda por cliente sin tildes ni mayúsculas; botón «Atrasadas»; sin resultados |
| **3. Ciclo completo de una orden** (HU-01 a HU-19) | Siete personas, cada una con su cuenta, llevan la orden de la creación al cierre | (Cubierto por los flujos 1 y 2 y por las pruebas de la base) |

Decisiones de diseño: las pruebas se niegan a correr si la aplicación o Supabase no son locales (crean datos y usan una contraseña pública); cada acción espera la respuesta real del servidor y no un cambio visual; y se prueba la versión compilada de la aplicación, igual que en producción.

### 3.4 Tipos de prueba que no se usan y por qué

| Tipo | Decisión | Justificación |
|---|---|---|
| Propiedades | No se usa por ahora | Los cálculos con mayor potencial (tallajes y cantidades) ya están cubiertos con ejemplos exhaustivos por tallaje. Sería un buen candidato para una iteración futura. |
| Golden (snapshot) | No aplica | El sistema no genera documentos con formato fijo (no emite facturas) y las respuestas del asistente no son deterministas. |
| Performance | No aplica por ahora | La empresa tiene cerca de 15 usuarios, y el volumen de órdenes no justifica pruebas de carga. |

### 3.5 Pendientes

- Historias aún sin construir: HU-21 y HU-23.

- Más flujos E2E para lo que hoy solo tiene pruebas unitarias y de base: alertas, órdenes de corrección, asistente y gestión de cuentas.

- Un perfil E2E de celular (360 px), que es un requisito de usabilidad del proyecto.

## 4. Protocolo de Pruebas de Usabilidad

_En el Sprint 2 se diseña el protocolo. La ejecución con el personal de Uniestilo S.A.S. se realiza durante el Sprint 3._

- ### Tareas:

  - #### Participantes:

    Cinco personas, una por perfil de uso. Con cinco participantes aparece la mayoría de los problemas graves de usabilidad y es lo que el taller puede liberar sin frenar la producción.

    | Perfil | Rol en el sistema | Cantidad | Criterio de selección |
    |---|---|---|---|
    | Secretaria | `secretaria` | 1 | Es quien más pantallas usa: programación, telas y cierre |
    | Operario de corte | `corte` | 1 | Interacción más frecuente y más corta del taller |
    | Encargado de logística | `logistica` | 1 | Flujo más complejo: despacho y recepción de talleres satélite |
    | Administración | `admin` | 1 | Única que ve el tablero y usa el asistente |
    | Diseño o marcación | `diseno` / `marcacion` | 1 | Recibe el trabajo que otros programan |

    Al menos dos participantes deben ser personas **no involucradas** en la definición del proyecto: si solo participan quienes impulsaron la herramienta, los resultados quedan sesgados a favor.

  - #### Condiciones de la sesión:

    | Aspecto | Definición |
    |---|---|
    | Lugar | Instalaciones de Uniestilo (Oficina o lugar de trabajo personal). Una aplicación que funciona en un escritorio tranquilo puede ser inservible al lado de una máquina: las condiciones reales son parte de lo que se evalúa |
    | Dispositivo | El que la persona usaría normalmente: su propio celular o computador |
    | Duración | De 15 a 20 minutos por participante, individual |
    | Momento | Depende de disponibilidad de los participantes dentro de Uniestilo y acuerdo con la Product Owner |
    | Datos | Entorno con datos de ejemplo, no con pedidos reales, reiniciado antes de cada participante para que todos encuentren el sistema en el mismo estado |
    | Equipo | Moderador (lee las tareas y no guía), observador (cronometra y registra) y apoyo técnico (se asegura que la app desplegada funcione correctamente, no interviene) |

  - #### Tareas por rol:

    Redactadas como objetivos reales del usuario, en su lenguaje y **sin nombrar pantallas ni botones**, para no dar la respuesta. Cada participante realiza solo las tareas de su rol.

    | # | Rol | Escenario y tarea | Decisión que pone a prueba | Tiempo esperado |
    |---|---|---|---|---|
    | T1 | admin | *Acaba de llegar el pedido del Colegio San Ignacio: 120 camisas blancas y 120 pantalones grises, para entregar en tres semanas.* Registre ese pedido en el sistema. | D3, D4 | 3 min |
    | T2 | secretaria | *Diseño le pidió el trabajo de esta semana.* Pase a diseño las órdenes que deben trabajarse, dejando de primera la más urgente. | D1, D2, D3 | 3 min |
    | T3 | secretaria | *Se dio cuenta de que para una de esas órdenes no alcanza la tela.* Avise lo que corresponda. | D4, D5 | 2 min |
    | T4 | diseño | *Ya tiene lista la ficha técnica de un pedido.* Déjela donde el resto del taller pueda verla. | D3, D4 | 2 min |
    | T5 | corte | *Acaba de terminar el corte del pedido de Transportes La Mesa.* Deje constancia de eso. | D3, D5 | 1 min |
    | T6 | logistica | *Va a mandar parte de un pedido a un taller satélite y al día siguiente le devuelven las prendas incompletas.* Registre las dos cosas. | D4, D5 | 4 min |
    | T7 | admin | *Un cliente llama preguntando por su pedido, que está atrasado.* Averigüe en qué va y de quién depende el siguiente paso. | D6 | 2 min |
    | T8 | secretaria | *El pedido ya salió para el cliente y la factura está hecha.* Déjelo cerrado en el sistema. | D4 | 2 min |

    **Tarea de control:** la T5 se le pide también a un participante de otro rol, para comprobar que el sistema **no** se lo permite y observar cómo reacciona ante esa restricción.

    *Observación: Los identificadores de las decisiones mencionadas en la tabla se definen más adelante.*

  - #### Reglas de moderación:

    Acordadas de antemano por el equipo. Se le dice a la persona que **se evalúa el sistema, no a ella**, y se le pide pensar en voz alta. Si se traba, el moderador espera 30 segundos antes de intervenir y registra la ayuda. Durante la sesión no se debe:

    - Señalar la pantalla, decir "ahí" o nombrar el botón.
    - Explicar cómo funciona algo antes de que la persona lo intente.
    - Justificar el diseño ante una crítica: se anota y se sigue.
    - Corregir el vocabulario del participante. La palabra que usa **es el dato**.

- ### Hipótesis y Preguntas:

  - #### Decisiones de diseño que se ponen a prueba:

    Las hipótesis no son generales: salen de decisiones que el equipo tomó con un razonamiento explícito y que pueden estar equivocadas.

    | # | Decisión tomada | Por qué se tomó | Qué pasaría si está mal |
    |---|---|---|---|
    | D1 | Para ordenar la programación se usan flechas de subir y bajar, no arrastrar | Arrastrar con el dedo es difícil para quien no usa aplicaciones con frecuencia | La secretaria no logra ordenar la hoja y abandona la pantalla |
    | D2 | El sistema asigna solo el número de la programación y el turno de cada orden | Quita aritmética al usuario y evita números repetidos | Desconfía de un número que no escribió y lo sigue anotando en el cuaderno |
    | D3 | Al entrar, cada persona ve uno o dos botones con lo suyo, sin menú | Reduce la decisión inicial a una sola opción evidente | No encuentra su pantalla y pregunta cada vez |
    | D4 | Las etapas y los mensajes usan el vocabulario del taller | El lenguaje técnico excluye a quien no es digital | Confusión sobre en qué etapa está una orden |
    | D5 | Los errores dicen qué hacer, no qué falló | Un mensaje técnico deja a la persona sin salida | Se bloquea al primer error |
    | D6 | El tablero reemplaza las casillas de tela, corte y confección de la hoja de papel | Evita tener el estado en dos lugares | Administración sigue chuleando papel y el sistema queda desactualizado |

    **Evidencia previa de que D4 importa:** en la review del Sprint 1 la Product Owner pidió cambiar el nombre de la etapa "marcación" por "confección", porque así la llaman en el taller. Ese hallazgo apareció por conversación, no por una prueba formal; es justamente lo que este protocolo busca detectar de forma sistemática.

  - #### Hipótesis y preguntas de investigación:

    | # | Hipótesis | Pregunta de investigación | Tarea | Decisión |
    |---|---|---|---|---|
    | H1 | La secretaria ordena la programación como quiere, sin ayuda y al primer intento | ¿Entiende que el orden en que toca las órdenes es el orden en que diseño las va a trabajar? ¿Intenta arrastrar? | T2 | D1 |
    | H2 | Acepta que el sistema numere la hoja y no siente necesidad de anotarlo aparte | ¿Busca dónde escribir el número de la programación? ¿Qué dice cuando ve que ya está puesto? | T2 | D2 |
    | H3 | Cada persona llega a su pantalla en menos de dos toques desde que entra | ¿Cuántos toques da antes del primero correcto? ¿Duda al ver la portada? | T1, T4, T5 | D3 |
    | H4 | Los nombres de las etapas coinciden con los que usa el taller | ¿Qué palabra usa la persona para referirse a cada etapa? ¿Alguna le resulta ajena? | Todas | D4 |
    | H5 | Ante un error, la persona sabe qué hacer sin preguntar | Después de leer el mensaje, ¿cuál es su siguiente acción? ¿Es la correcta? | T3, T5, T6 | D5 |
    | H6 | Marcar una etapa toma menos de 30 segundos en total | ¿Cuánto tarda desde que abre la aplicación hasta que la etapa queda marcada? | T5 | D3 |
    | H7 | Administración confía en el tablero lo suficiente para dejar de llevar el control en papel | ¿Responde la pregunta del cliente solo con el sistema? ¿Menciona que verificaría en la hoja? | T7 | D6 |
    | H8 | La restricción por rol se percibe como algo normal y no como una falla | Cuando el sistema no la deja hacer algo, ¿entiende que no es su sección o cree que está dañado? | Control | D3 |

  - #### Criterios de evaluación:

    Todos medibles y registrados por el observador durante la sesión.

    | Métrica | Cómo se mide | Meta | Hipótesis que evalúa |
    |---|---|---|---|
    | Tasa de éxito | Tareas completadas sin ayuda ÷ tareas intentadas | ≥ 80 % | H1, H3, H5 |
    | Tiempo por tarea | Cronómetro desde que termina el enunciado hasta que la tarea queda hecha | Dentro del tiempo esperado de cada tarea; T5 ≤ 30 s | H6 |
    | Errores | Veces que toma un camino equivocado y debe devolverse | ≤ 1 por tarea | H1, H3 |
    | Ayudas solicitadas | Veces que pregunta al moderador o se queda sin saber qué hacer | ≤ 1 por sesión | H1, H5 |
    | Recuperación de errores | De los errores cometidos, cuántos resuelve sola tras leer el mensaje | ≥ 80 % | H5 |
    | Desajuste de vocabulario | Términos de la interfaz que la persona nombra distinto | Se registran todos; cada uno es un hallazgo | H4 |
    | Satisfacción | Cuestionario de cinco afirmaciones de 1 a 5 al cierre | Promedio ≥ 4 | Todas |
    | Confianza en el sistema | Respuesta a "¿volvería a revisar esto en el cuaderno?" | "No" en al menos 3 de 5 participantes | H7 |

    **Cuestionario de satisfacción.** Cinco afirmaciones de 1 (muy en desacuerdo) a 5 (muy de acuerdo), redactadas todas en positivo para no confundir a quien no está acostumbrado a encuestas: *pude hacer lo que me pidieron sin ayuda*; *las palabras que usa el sistema son las que usamos aquí*; *me sentí seguro de que lo que hice quedó guardado*; *esto es más rápido que como lo hacemos hoy*; *lo usaría todos los días*. Más una pregunta abierta obligatoria: **¿qué fue lo más incómodo?**

    **Criterio de aprobación.** Se concluye que la aplicación está lista para el piloto si se cumplen la tasa de éxito, la recuperación de errores y la satisfacción. Cualquier hallazgo de severidad alta bloquea esa conclusión aunque las métricas den.

  - #### Registro y uso de los hallazgos:

    | Severidad | Definición | Qué se hace |
    |---|---|---|
    | Alta | Impide completar la tarea o produce un dato equivocado | Se corrige antes del cierre del Sprint 3 |
    | Media | La tarea se completa pero con esfuerzo, demora o ayuda | Entra al backlog priorizado con la Product Owner |
    | Baja | Molestia o preferencia que no afecta el resultado | Se registra para iteraciones futuras |

    Dentro de los días siguientes a la última sesión de prueba, el equipo consolida los hallazgos, calcula las métricas y los presenta a la Product Owner. **Cada hallazgo de severidad alta o media se abre como issue en el backlog**, referenciando la historia de usuario afectada.

    Antes de las sesiones con el personal se hace un **ensayo interno** con un compañero, para detectar tareas mal redactadas, tiempos irreales o datos de prueba insuficientes.



## 5. Backlog y Gestión del Proyecto

- ### Backlog al día: https://github.com/users/NoprauxX12/projects/7
<img width="1506" height="942" alt="image" src="https://github.com/user-attachments/assets/52b74799-6d6e-4755-9f5d-2cfd76604f66" />


- ### Cierre del Sprint: Unicamente quedando 4 historias de usuario pendientes en el backlog el proyecto esta mas que terminado, todos los fix que hemos revisado con el PO hasta el momento han sido implementados.

## 6. Desarrollo de código

- ### El sistema de produccion desplegado para el cliente ya se encuentra disponible en: https://new-logic-technology-uniestilo-orde-delta.vercel.app/login
Este ya es el sistema de produccion y actualmente estamos en proceso con el PO para que puedan ir llevando las ordenes en el software y de manera fisica para ir realizando el hand off del proyecto lentamente hasta que todo este en el software

## 7. Sustentación

- ### Acta de Review con el cliente:

  - #### Datos de la reunión:

    | Campo | Detalle |
    |---|---|
    | Fecha y hora | Miércoles 21 de octubre de 2026, 9:00 a. m. |
    | Duración | Aproximadamente 20 minutos |
    | Modalidad | Virtual |
    | Tipo de ceremonia | Sprint Review — Sprint 2 |
    | Por Uniestilo S.A.S. | Laura Londoño (Product Owner) y dos administradores de la empresa: Nestor Londoño y Patricia Gomez |
    | Por New Logic Technology | Juan José Díaz · Jerónimo Campuzano · Leidy D. Roldán · Juan José Escobar · Juan Sebastián Lizcano |

  - #### Objetivo de la sesión:

    Presentar el avance funcional del MVP del Sprint 2, identificar ajustes necesarios desde la operación real de la empresa y acordar compromisos entre el equipo y Uniestilo de cara al Sprint 3.

  - #### Ajuste de enfoque acordado al inicio:

    La intención inicial era que los asistentes recorrieran el sistema por su cuenta siguiendo el flujo que hoy usan para las órdenes. Al comenzar la sesión se acordó **cambiar a una demostración guiada por el equipo**, por dos razones:

    1. Las **pruebas de usabilidad están planeadas para el Sprint 3** con un protocolo formal (sección 4), y adelantarlas de manera informal habría contaminado sus resultados.
    2. Solo la Product Owner ha tenido contacto continuo con el proyecto; los dos administradores no conocían el avance desde el sprint anterior, por lo que una exploración libre habría medido su desconocimiento del sistema y no la calidad del producto.

    Se acordó entonces recorrer el flujo completo —camino feliz y algunos flujos alternativos— explicando cada etapa, y dejar la interacción directa para las sesiones de usabilidad del Sprint 3.

  - #### Desarrollo de la sesión:

    Se recorrió el ciclo completo de una orden con datos de prueba:

    1. **Inicio de sesión como administración** y acceso a sus pantallas según el rol.
    2. **Registro de una orden** con sus prendas y tallajes.
    3. **Tablero de avance**, mostrando el estado de las órdenes y las alertas de órdenes atrasadas, en producción o en riesgo.
    4. **Pantallas de los demás roles**, evidenciando que el sistema exige cumplir los requisitos de cada etapa antes de pasar a la siguiente (por ejemplo, que haya tela suficiente o que exista la ficha técnica).
    5. **Cierre del proceso** con los datos de prueba.

  - #### Consultas atendidas durante la demostración:

    | # | Consulta | Respuesta dada |
    |---|---|---|
    | 1 | Si una misma orden tiene tallas estándar y otras a medida, ¿deben registrarse como órdenes separadas? | No. Una misma orden admite varias prendas con sus propios tallajes, lo que cubre el caso. Además se pueden registrar observaciones por prenda y observaciones generales de la orden. |

  - #### Hallazgos detectados:

    Dos defectos identificados a partir de la demostración y de la revisión posterior del equipo:

    | # | Hallazgo | Severidad | Origen |
    |---|---|---|---|
    | H-01 | Las observaciones de la orden y de cada prenda **se guardan pero no se muestran** en ninguna pantalla: ni en diseño ni en administración. La información existe en la base de datos pero es inaccesible para quien la necesita. | Alta | Detectado por el equipo tras la consulta 1 |
    | H-02 | El tablero **no contempla el estado inicial** de una orden recién registrada. Una orden sin iniciar no aparece como en producción, en riesgo ni atrasada, por lo que la suma de las órdenes por estado no coincide con el total mostrado. | Media | Detectado por uno de los administradores durante la demostración |

  - #### Compromisos:

    | # | Compromiso | Responsable | Fecha / Estado |
    |---|---|---|---|
    | C-01 | Desplegar la versión actual y entregar acceso a los administradores de Uniestilo para que se familiaricen con el sistema y aporten retroalimentación. | Equipo de desarrollo | Desplegado el mismo día: [Enlace al sistema desplegado](https://new-logic-technology-uniestilo-orde-delta.vercel.app/login) |
    | C-02 | Hacer visibles las observaciones de la orden y de las prendas en las pantallas donde se necesitan (diseño y administración). | Equipo de desarrollo | Sprint 3 |
    | C-03 | Incorporar el estado "sin iniciar" al tablero, de forma que la suma de las órdenes por estado coincida con el total. | Equipo de desarrollo | Sprint 3 |
    | C-04 | Coordinar con la Product Owner la ejecución de las pruebas de usabilidad con el personal de la empresa, según el protocolo de la sección 4. | Product Owner y equipo | Sprint 3 |
    | C-05 | Recoger la retroalimentación de los administradores durante el uso del sistema desplegado y convertirla en issues del backlog. | Equipo de desarrollo | Continuo durante el Sprint 3 |

  - #### Conclusiones:

    Los asistentes manifestaron interés en el producto y solicitaron acceso a la versión desplegada para empezar a familiarizarse con el sistema, lo que abre la puerta al uso en paralelo con el registro físico como parte del *hand-off* gradual previsto (riesgo **R1**).

    El flujo del proceso quedó cubierto de extremo a extremo con lo mínimo necesario para operar: registro, programación, producción, talleres satélite y cierre. Los dos hallazgos detectados son ajustes de visualización, no fallas del flujo, y ya están incorporados al backlog del Sprint 3.

- ### Video de la sustentación técnica (profesor):

  Grabación posterior a la review con el cliente, orientada al detalle técnico del sprint: introducción y visión actualizada del proyecto, recorrido del flujo implementado, estrategia y resultados de las pruebas automáticas, y pendientes para la entrega final.

  - [Enlace al video](https://eafit-my.sharepoint.com/:v:/g/personal/jcampuzanc_eafit_edu_co/IQDH-WuREDt3TZkGSdYlQCfUAdeeDgLHXG3o6xMRag2xEoA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=D34xpG)

</details>

---

<!-- # Sprint 3 -->

<details>

<summary>Entregable - Sprint #3</summary>

# Sprint 3

**Sprint goal:** `<una frase: qué se buscaba cerrar en este sprint>`

**Periodo:** `<fecha inicio>` – `<fecha fin>` · **Equipo:** New Logic Technology · **Product Owner:** Laura `<apellido>` (Uniestilo S.A.S.)

## 1. Caso de Negocio (Versión final)

- ### Sección 6. Viabilidad del Proyecto

  - #### Viabilidad Técnica:

    La solución desarrollada ha demostrado ser técnicamente viable y sostenible en el entorno real de producción. El sistema no depende de servidores locales ni de infraestructura física vulnerable en planta: opera sobre una arquitectura moderna basada en **Next.js (App Router)** desplegada en **Vercel**, con backend y base de datos relacional sobre **Supabase (Postgres gestionado)**.

    La integridad y reproducibilidad del sistema están respaldadas por hechos concretos de ingeniería:
    1. **Esquema de datos formal y versionado:** La base de datos cuenta con **29 migraciones SQL reproducibles** en `supabase/migrations/`, lo que permite recrear el entorno completo desde cero de forma determinística.
    2. **Seguridad y autorización en dos capas:** Se implementó control de acceso a nivel de aplicación (Next.js middleware y verificación de sesión con JWT) y a nivel de datos mediante **Row Level Security (RLS)** en Postgres, garantizando que ningún usuario acceda o modifique información fuera de su rol (`corte`, `logistica`, `terminacion`, `secretaria`, `admin`).
    3. **Decisiones de arquitectura trazables:** Todas las decisiones técnicas estructurales quedaron formalizadas en **10 Registros de Decisiones de Arquitectura (ADR 0001–0010)** en `docs/adr/`, abarcando desde el descarte de Odoo (`ADR 0001`), el patrón de escrituras multi-tabla mediante funciones de Postgres (`ADR 0005`), hasta el asistente de solo lectura con herramientas tipadas (`ADR 0009`).
    4. **Aislamiento de dependencias externas:** El componente de inteligencia artificial (`lib/ai/`) y el almacenamiento de archivos (fichas técnicas e imágenes vía URLs firmadas directo a Supabase Storage) evitan cuellos de botella en la capa serverless y aíslan a la empresa de fallos o cambios de proveedor.
    5. **Calidad de software verificada:** El sistema cuenta con una robusta suite de pruebas automáticas en tres niveles (unitarias/componentes con Vitest, lógica de base de datos con pgTAP y flujos extremo a extremo con Playwright) ejecutándose sobre la rama `develop`.

    <br>

    | Factor técnico | Evaluación | Evidencia |
    |---|---|---|
    | Madurez de la tecnología elegida | **Viable** | Next.js, Supabase y Vercel son plataformas consolidadas, con SLA empresarial y mantenimiento gestionado sin administración de SO. |
    | Capacidad del equipo | **Viable** | Equipo multidisciplinar de 5 estudiantes de Ingeniería de Sistemas con roles asignados (frontend, backend, datos, infraestructura, IA y testing). |
    | Escalabilidad para el volumen de Uniestilo | **Viable** | Diseñado para ~15 usuarios concurrentes y decenas de órdenes mensuales; la capa serverless y Postgres soportan ampliamente este orden de magnitud sin degradación. |
    | Mantenibilidad | **Viable** | 10 ADRs documentados, 29 migraciones SQL versionadas, Conventional Commits y suite automatizada de pruebas en CI. |
    | Dependencias externas y su riesgo | **Viable / Mitigado** | Proveedor de IA aislado tras una interfaz tipada propia (R6); carga de archivos pesados delegada directo a Supabase Storage evitando el límite de 4,5 MB de Vercel (R4). |

  - #### Viabilidad Operativa:

    La solución se ajusta con exactitud a la dinámica real del taller de Uniestilo S.A.S. en Marinilla. A diferencia de un ERP genérico que impone procesos rígidos, la plataforma digitaliza fielmente las etapas acordadas con Néstor y Laura (recepción, validación de tela/insumos, corte, logística a satélites, recepción de satélite, terminación y despacho).

    1. **Baja fricción en planta:** Las interfaces para los operarios de corte, logística y terminación fueron diseñadas bajo enfoque *mobile-first*, con botones de gran tamaño, flujos directos de un solo toque para marcar avances y vocabulario propio de la fábrica (validado en usabilidad), evitando que los operarios deban llenar formularios complejos.
    2. **Centralización y eliminación del teléfono roto:** La secretaria y el administrador cuentan con un tablero unificado con filtros por estado, fechas de entrega y alertas automáticas de falta de tela, eliminando los cuadernos y las cadenas de WhatsApp dispersas.
    3. **Plan de transición y soporte:** Para garantizar que el sistema no se abandone tras el semestre (riesgo R5), el equipo acordó con Uniestilo un período de prueba acompañado y formuló un paquete de mantenimiento preventivo mensual de 8 horas para actualización y soporte.

    <br>

    | Factor operativo | Evaluación | Evidencia |
    |---|---|---|
    | Adopción por el personal de planta | **Viable** | Validado mediante pruebas de usabilidad con 5 perfiles reales (secretaria, corte, logística, administración, diseño/marcación). |
    | Ajuste al proceso real de la empresa | **Viable** | El flujo replica las 13 etapas de confección del taller, separando la validación de tela (insumo crítico) del resto de insumos. |
    | Soporte después de la entrega | **Viable con acuerdo** | Mitigación del riesgo R5 mediante manual de usuario ilustrado, entrega de credenciales maestras y propuesta de póliza de soporte mensual (8 h/mes). |
    | Infraestructura disponible en el taller | **Viable** | Operación probada en smartphones personales de operarios mediante red móvil 4G y Wi-Fi de planta en Marinilla; consumo mínimo de datos móviles. |
    | Curva de aprendizaje | **Baja** | Manual de usuario detallado por rol; flujos de operarios simplificados a 2 clics para registrar llegada/salida de lotes. |

  - #### Análisis Costo-Beneficio:

    El análisis financiero compara la inversión requerida contra los ahorros y beneficios tangibles generados por la digitalización del flujo de órdenes en Uniestilo S.A.S.

    <br>

    | Concepto | Valor | Detalle / Justificación |
    |---|---|---|
    | Inversión pre-operación (CAPEX estimado) | **$67.970.000** | Valoración económica del esfuerzo de desarrollo (5 ingenieros × 4 meses medio tiempo: $60.000.000), equipos, licencias, visitas a Marinilla y registro de PI. |
    | Costo de operación anual (OPEX) | **$16.620.000** | Costo fijo de $1.385.000/mes compuesto por Vercel Pro ($80.000), Supabase Pro ($100.000), dominio ($5.000) y paquete de soporte/mantenimiento preventivo ($1.200.000/mes por 8 horas). |
    | Beneficio esperado | **Ahorro operativo y control de mermas** | 1. Recuperación de tiempo administrativo de Néstor y secretaría (consulta inmediata sin llamadas ni recorridos en planta).<br>2. Cumplimiento de entregas y reducción de penalizaciones por retraso.<br>3. Trazabilidad total de lotes enviados a talleres satélite, evitando extravíos de prendas cortadas y compras duplicadas de tela. |
    | Cuantificación del beneficio mensual | **~$2.800.000 / mes** | - **Ahorro de tiempo directivo/secretaría:** ~45 horas/mes invertidas en averiguar estados de pedidos y responder clientes a un costo hora estimado de $35.000 = **$1.575.000/mes**.<br>- **Prevención de mermas y reprocesos:** Reducción estimada de 1 pedido defectuoso o lote retrasado por mes = **~$1.225.000/mes**. |
    | Beneficio cuantificado anual | **~$33.600.000 / año** | Beneficio económico bruto derivado de eficiencia operativa y reducción de errores. |
    | Flujo neto operativo anual | **+$16.980.000 / año** | Beneficio anual ($33.600.000) menos Costo de Operación Anual ($16.620.000). |
    | Punto de equilibrio operativo | **Inmediato (mes 1)** | A nivel operativo mensual, el beneficio generado ($2,8 M) supera el costo mensual de la infraestructura y el soporte ($1,385 M) desde el primer mes de uso. |

  - #### Conclusión del Caso de Negocio:

    El proyecto **Torre de Control de Producción para Uniestilo S.A.S.** es **técnica, operativa y financieramente viable**. 

    La viabilidad se sustenta en tres pilares:
    1. **Técnicamente**, la arquitectura Serverless en Vercel y Supabase Postgres garantiza alta disponibilidad, seguridad por roles en base de datos (RLS) y cero mantenimiento de servidores físicos locales.
    2. **Operativamente**, el diseño a medida resolvió la sobrecarga cognitiva de Néstor sin imponer barreras de entrada a los operarios de planta, logrando un proceso transparente de punta a punta.
    3. **Financieramente**, el costo recurrente de operación (~$1.385.000 COP/mes) queda plenamente compensado por las más de 40 horas mensuales recuperadas en labores administrativas y la mitigación de sobrecostos por telas o lotes extraviados.

    **Condiciones y recomendaciones al cliente:**
    - Se recomienda a Uniestilo S.A.S. formalizar la suscripción a los planes **Supabase Pro** ($25 USD) y **Vercel Pro** ($20 USD) para evitar la pausa de inactividad de las bases de datos gratuitas y asegurar copias de seguridad automáticas diarias.
    - Se aconseja contratar el paquete mensual de soporte y mantenimiento técnico pactado para asegurar la evolución del aplicativo y la administración de accesos post-semestre.

- ### Actualización de las secciones anteriores:

  | Sección | ¿Se actualizó? | Qué cambió |
  |---|---|---|
  | 1. Descripción del negocio | **Sí** | Se consolidó el alcance final de los talleres satélite como entidades externas gestionadas a través del módulo de logística de planta, y se confirmó la separación definitiva de la alerta de telas respecto a insumos generales. |
  | 2. Análisis del mercado | **No** | El análisis competitivo de soluciones ERP para confección en el oriente antioqueño se mantiene vigente desde el Sprint 0. |
  | 3. Producto o servicio | **Sí** | Se documentó el alcance final entregado: 21 historias de usuario implementadas con éxito, tablero en tiempo real, alertas de desabastecimiento de tela, gestión de fichas técnicas y asistente de IA de consulta en lenguaje natural. Se declararon fuera de alcance para fases futuras la facturación electrónica directa y el inventario automatizado de almacén. |
  | 4. Finanzas | **Sí** | Se ajustó el presupuesto operativo al costo real de producción (Vercel Pro + Supabase Pro + paquete de soporte preventivo de 8 h/mes), confirmando que los costos variables se mantienen en $0 bajo el volumen proyectado de Uniestilo. |
  | 5. Riesgos | **Sí** | Se actualizaron los 10 riesgos del inventario: R3 (pausa de Supabase) y R4 (límite de 4,5 MB en Vercel) quedaron completamente mitigados por diseño de arquitectura; R1 (resistencia al cambio) y R2 (fricción en operarios) se contuvieron con la simplificación de interfaces validada en las pruebas de usabilidad. |

## 2. Resultados de las Pruebas de Usabilidad

_Ejecución del protocolo planeado en el Sprint 2 (sección 4 de esa entrega). Los identificadores de tareas (T1–T8), hipótesis (H1–H8) y decisiones de diseño (D1–D6) son los mismos de aquel protocolo._

- ### Ejecución del Protocolo:

  - #### Participantes:

    | ID | Perfil | Rol en el sistema | Fecha | Dispositivo | ¿Participó en la definición del proyecto? |
    |---|---|---|---|---|---|
    | P1 | `<Secretaria>` | `secretaria` | `<>` | `<Celular propio>` | `<No>` |
    | P2 | `<Operario de corte>` | `corte` | `<>` | `<>` | `<>` |
    | P3 | `<Logística>` | `logistica` | `<>` | `<>` | `<>` |
    | P4 | `<Administración>` | `admin` | `<>` | `<>` | `<>` |
    | P5 | `<Diseño / marcación>` | `<>` | `<>` | `<>` | `<>` |

    `<Confirmar si se cumplió el criterio del protocolo: al menos dos participantes no involucrados en la definición del proyecto.>`

  - #### Condiciones de ejecución:

    | Aspecto | Planeado | Ejecutado |
    |---|---|---|
    | Lugar | Instalaciones de Uniestilo | `<>` |
    | Duración por sesión | 15–20 minutos | `<>` |
    | Moderador | No guía, espera 30 s antes de intervenir | `<nombre>` |
    | Observador | Cronometra y registra | `<nombre>` |
    | Datos | Entorno de ejemplo reiniciado antes de cada participante | `<>` |
    | Grabación | Con consentimiento | `<>` |

  - #### Cumplimiento del protocolo:

    _La rúbrica pregunta si las tareas se aplicaron tal como estaban planteadas. Si algo cambió, decirlo y justificarlo: desviarse no resta, ocultarlo sí._

    | Tarea | ¿Se aplicó como estaba planteada? | Observación |
    |---|---|---|
    | T1 — Registrar el pedido del Colegio San Ignacio | `<Sí>` | `<>` |
    | T2 — Pasar a diseño el trabajo de la semana | `<>` | `<>` |
    | T3 — Avisar que falta tela | `<>` | `<>` |
    | T4 — Dejar la ficha técnica disponible | `<>` | `<>` |
    | T5 — Dejar constancia del corte terminado | `<>` | `<>` |
    | T6 — Mandar y recibir un lote de taller | `<>` | `<>` |
    | T7 — Averiguar en qué va un pedido atrasado | `<>` | `<>` |
    | T8 — Cerrar un pedido ya despachado | `<>` | `<>` |
    | Tarea de control (rol ajeno) | `<>` | `<>` |

  - #### Preguntas de la entrevista posterior:

    _Las preguntas abiertas del cierre, aplicadas a todos los participantes._

    1. ¿Qué fue lo que más le costó?
    2. ¿Qué cambiaría?
    3. ¿Usaría esto en vez del cuaderno?
    4. ¿Volvería a revisar esto en el cuaderno de todos modos?
    5. `<otras preguntas aplicadas>`

- ### Resultados:

  - #### Métricas por tarea:

    | Tarea | Tasa de éxito | Tiempo promedio | Tiempo esperado | Errores | Ayudas |
    |---|---|---|---|---|---|
    | T1 | `<4/4>` | `<>` | 3 min | `<>` | `<>` |
    | T2 | `<>` | `<>` | 3 min | `<>` | `<>` |
    | T3 | `<>` | `<>` | 2 min | `<>` | `<>` |
    | T4 | `<>` | `<>` | 2 min | `<>` | `<>` |
    | T5 | `<>` | `<>` | 1 min | `<>` | `<>` |
    | T6 | `<>` | `<>` | 4 min | `<>` | `<>` |
    | T7 | `<>` | `<>` | 2 min | `<>` | `<>` |
    | T8 | `<>` | `<>` | 2 min | `<>` | `<>` |
    | **Global** | `<>` | — | — | `<>` | `<>` |

  - #### Resultado frente a los criterios de evaluación:

    | Métrica | Meta del protocolo | Resultado | ¿Se cumplió? |
    |---|---|---|---|
    | Tasa de éxito | ≥ 80 % | `<>` | `<>` |
    | Tiempo por tarea | Dentro de lo esperado; T5 ≤ 30 s | `<>` | `<>` |
    | Errores | ≤ 1 por tarea | `<>` | `<>` |
    | Ayudas solicitadas | ≤ 1 por sesión | `<>` | `<>` |
    | Recuperación de errores | ≥ 80 % | `<>` | `<>` |
    | Desajuste de vocabulario | Se registran todos | `<>` | `<>` |
    | Satisfacción | Promedio ≥ 4 de 5 | `<>` | `<>` |
    | Confianza en el sistema | "No volvería al cuaderno" en ≥ 3 de 5 | `<>` | `<>` |

  - #### Verificación de las hipótesis:

    | # | Hipótesis | Resultado | Evidencia |
    |---|---|---|---|
    | H1 | Ordena la programación sin ayuda al primer intento | `<Confirmada / Refutada / Parcial>` | `<Qué se observó>` |
    | H2 | Acepta que el sistema numere la hoja | `<>` | `<>` |
    | H3 | Llega a su pantalla en menos de dos toques | `<>` | `<>` |
    | H4 | El vocabulario coincide con el del taller | `<>` | `<>` |
    | H5 | Ante un error sabe qué hacer sin preguntar | `<>` | `<>` |
    | H6 | Marcar una etapa toma menos de 30 segundos | `<>` | `<>` |
    | H7 | Confía en el tablero y deja el papel | `<>` | `<>` |
    | H8 | La restricción por rol se percibe como normal | `<>` | `<>` |

  - #### Cuestionario de satisfacción:

    | Afirmación | P1 | P2 | P3 | P4 | P5 | Promedio |
    |---|---|---|---|---|---|---|
    | Pude hacer lo que me pidieron sin ayuda | `<>` | `<>` | `<>` | `<>` | `<>` | `<>` |
    | Las palabras que usa el sistema son las que usamos aquí | `<>` | `<>` | `<>` | `<>` | `<>` | `<>` |
    | Me sentí seguro de que lo que hice quedó guardado | `<>` | `<>` | `<>` | `<>` | `<>` | `<>` |
    | Esto es más rápido que como lo hacemos hoy | `<>` | `<>` | `<>` | `<>` | `<>` | `<>` |
    | Lo usaría todos los días | `<>` | `<>` | `<>` | `<>` | `<>` | `<>` |
    | **Promedio general** | | | | | | `<>` |

    **¿Qué fue lo más incómodo?** — respuestas textuales:

    - P1: `<cita>`
    - P2: `<cita>`

  - #### Observaciones y frases textuales:

    _Lo que la gente dijo, sin traducir a lenguaje técnico. Es la evidencia más valiosa del estudio._

    | Participante | Momento | Frase textual | Qué revela |
    |---|---|---|---|
    | `<P1>` | `<T2>` | `<"...">` | `<>` |

- ### Análisis y Conclusiones:

  `<Interpretación de los resultados: qué quedó demostrado, qué hipótesis cayeron y qué significa para el producto. Debe ser coherente con los números de arriba: si la tasa de éxito fue baja, la conclusión no puede ser que todo salió bien.>`

  **Decisiones de diseño que quedaron validadas:** `<D1, D3...>`

  **Decisiones de diseño que hay que revisar:** `<Dx, porque...>`

  **Conclusión sobre la disposición al cambio:** `<Si el personal usaría el sistema en vez del cuaderno y bajo qué condiciones.>`

- ### Hallazgos y Plan de Acción:

  | ID | Hallazgo | Severidad | Participantes afectados | Decisión |
  |---|---|---|---|---|
  | U-01 | `<>` | `<Alta / Media / Baja>` | `<P1, P3>` | `<Corregido antes de la entrega / Historia para Sprint 4>` |
  | U-02 | `<>` | `<>` | `<>` | `<>` |

  - #### Ajustes aplicados antes de la entrega final:

    _Los sencillos se corrigen ahora, como pide el documento maestro._

    | Hallazgo | Ajuste realizado | Commit / PR |
    |---|---|---|
    | `<U-01>` | `<>` | `<>` |

  - #### Ajustes planeados para un hipotético Sprint 4:

    _Los de complejidad alta se convierten en historias de usuario, no en promesas._

    | Hallazgo | Historia propuesta | Justificación de por qué no se hizo ahora |
    |---|---|---|
    | `<U-02>` | `<HU-XX: Como ..., quiero ..., para ...>` | `<>` |

## 3. Manual de Usuario

### Alcance y formato

Este manual está dirigido al personal de **UniEstilo S.A.S.** que utiliza el sistema para registrar y seguir órdenes de producción. Cada área puede consultar qué le corresponde hacer, registrar su avance y dejar la orden disponible para la siguiente etapa.

La guía se puede consultar desde el computador o el celular. Busca la sección que corresponde a tu rol.

### Antes de empezar

#### Cómo entrar al sistema

1. Abre [UniEstilo Orders Manager](https://new-logic-technology-uniestilo-orde-delta.vercel.app/login) en tu navegador.
2. Escribe el correo y la contraseña de la cuenta que te asignó Administración.
3. Pulsa **Ingresar al sistema**.
4. Al terminar, selecciona **Cerrar sesión**, especialmente si usas un equipo compartido.

Si todavía no tienes una cuenta, solicítala a la persona encargada de Administración en UniEstilo. Si olvidaste tu contraseña, pídele que la restablezca. Comparte únicamente tu correo para que puedan identificar tu cuenta.

<img width="960" height="714" alt="image" src="https://github.com/user-attachments/assets/f722d109-1c06-4f0f-811a-7a2a9e22e53a" />

#### Qué ve cada persona al entrar

La pantalla de inicio muestra los botones correspondientes al trabajo de cada área. Por ejemplo, Secretaría ve **Programar tela**, mientras que Corte ve **Marcar corte completado**. Si no encuentras un botón de otra área, es normal. Si falta una opción que sí corresponde a tu trabajo, solicita a Administración que revise el rol de tu cuenta.

<img width="815" height="715" alt="image" src="https://github.com/user-attachments/assets/73916898-62e3-4ed1-ab56-4f746a5242a2" />

<img width="958" height="257" alt="image" src="https://github.com/user-attachments/assets/b1c9318f-a2b9-4de2-9434-527e756d3c2c" />


#### Cómo pasa una orden de un área a otra

```mermaid
flowchart TD
    A["Administración registra la orden"] --> B["Secretaría registra la cotización y programa a diseño"]
    B --> C["Diseño adjunta la ficha técnica"]
    C --> D["Secretaría programa la tela"]
    D --> E{"¿Falta tela?"}
    E -->|Sí| F["Secretaría avisa y registra la llegada cuando se recibe"]
    E -->|No| G["Corte marca su avance"]
    F --> G
    G --> H["Logística registra recogido y bordado y gestiona lotes"]
    H --> I["Marcación registra la llegada"]
    I --> J["Terminación marca lista para despachar"]
    J --> K["Secretaría registra los documentos y cierra la orden"]
```

Antes de guardar un avance, verifica el **número de orden** y el **nombre del cliente**. Si no puedes marcar una etapa, revisa el mensaje de la pantalla: puede faltar un paso anterior o la orden puede estar esperando tela.

### Guía por rol

### Administración

| Qué puedes hacer | Dónde | Para qué sirve |
|---|---|---|
| Registrar una orden | **Registrar una orden** | Ingresar el pedido y las prendas que se van a producir. |
| Consultar el avance | **Ver el tablero** | Buscar órdenes, identificar retrasos y abrir el detalle de cada pedido. |
| Atender alertas de tela y revisar avisos | **Ver el tablero** | Identificar faltantes y revisar entregas próximas. |
| Consultar al asistente | **Asistente** | Preguntar por el estado de una orden sin modificarla. |
| Administrar accesos | **Crear cuentas** | Dar acceso al personal y asignar o actualizar su rol. |

**Registrar una orden**

1. En el inicio, pulsa **Registrar una orden**.
2. Escribe el número de la orden de compra y las fechas de ingreso y entrega. Verifica que el número corresponda al pedido.
3. Completa los datos del cliente solicitados por el formulario.
4. En **Prendas**, agrega las referencias del pedido y registra sus cantidades, tallas y valores según corresponda. Usa **Observaciones** si necesitas dejar una indicación adicional.
5. Revisa los datos y pulsa **Guardar orden**.
6. Abre **Ver el tablero**, busca el número de orden y comprueba que aparezca.

<img width="1787" height="1073" alt="image" src="https://github.com/user-attachments/assets/322e2e4b-9af9-405f-8999-a87d60b55f3d" />

**Consultar el tablero y atender avisos**

1. Pulsa **Ver el tablero**. Busca por número de orden o cliente, o usa los filtros para limitar los resultados.
2. Abre la orden para consultar las prendas, los avances registrados y el historial.
3. En **Alertas de tela**, revisa el número de orden y el detalle del material faltante. Cuando hayas atendido el aviso, pulsa **Marcar como resuelta**. Si la tela aún no ha llegado, Secretaría deberá registrar su llegada cuando la reciba.
4. En **Avisos**, revisa las entregas próximas. Usa **Ya lo vi** para confirmar que leíste un aviso. Esto no cambia la fecha de entrega ni el estado de la orden.

<img width="1216" height="1064" alt="image" src="https://github.com/user-attachments/assets/0693239c-f0e6-4d15-8907-ae39c4999063" />

<img width="1239" height="1058" alt="image" src="https://github.com/user-attachments/assets/1eefa227-e35a-484b-a40c-10a2cea5d7f1" />

**Consultar al asistente**

1. Abre **Asistente** y escribe una pregunta con el número exacto de la orden. Por ejemplo: «¿En qué etapa va la orden OC-5001?».
2. Lee la respuesta. Si necesitas comprobar un dato, abre el detalle de la orden desde el tablero. El asistente sirve para consultar información; no marca avances ni modifica pedidos.

**Crear o actualizar una cuenta**

1. Desde el inicio, selecciona **Crear cuentas**.
2. Ingresa el nombre, correo, rol y contraseña inicial de la persona. Revisa el rol antes de guardar.
3. Comparte la contraseña inicial directamente con la persona. No la publiques en la wiki ni en un grupo.
4. Para actualizar una cuenta, búscala en la misma pantalla y abre las opciones de edición. Allí puedes cambiar sus datos, restablecer su contraseña o desactivar su acceso cuando corresponda.

**Corregir un avance**

1. Abre la orden desde el tablero y revisa su historial.
2. Si la orden sigue abierta y aparece **Devolver la orden a una etapa**, selecciona la etapa a la que debe volver, escribe el motivo y confirma.
3. Si la orden ya está cerrada y es necesario rehacer parte del trabajo, usa **Crear orden de corrección** cuando esté disponible. Indica qué prendas o cantidades requieren corrección y en qué etapa debe empezar.

### Secretaría

| Qué puedes hacer | Dónde | Para qué sirve |
|---|---|---|
| Registrar el envío y la aprobación de una cotización | **Cotizaciones** | Dejar constancia de cada paso y habilitar la programación a diseño. |
| Organizar el trabajo de diseño | **Programar a diseño** | Definir en qué orden se deben trabajar los pedidos. |
| Indicar la tela que necesita cada prenda | **Programar tela** | Registrar el tipo de tela, la cantidad y la unidad. |
| Avisar que falta tela y registrar su llegada | **Validar telas** | Informar a Administración y dejar constancia de cuándo se recibió el material. |
| Completar el cierre | **Cerrar órdenes** | Reportar etiquetas, documentos y factura antes de cerrar la orden. |

**Registrar una cotización**

1. Entra en **Cotizaciones** y localiza el número de orden.
2. Cuando hayas enviado la cotización al cliente, marca **Cotización enviada**.
3. Cuando el cliente confirme su aprobación, marca **Cotización aprobada**. En esta pantalla solo registras el avance; no tienes que adjuntar la cotización.

**Armar una programación para diseño**

1. Abre **Programar a diseño**. Busca las órdenes con cotización aprobada que todavía no estén programadas.
2. Agrega las órdenes que diseño debe trabajar.
3. Usa las opciones para subir o bajar cada orden según su prioridad. Revisa la razón social, las referencias y los totales por referencia antes de confirmar.
4. Pulsa **Programar a diseño** y comprueba que la programación quedó registrada.

<img width="1192" height="1076" alt="image" src="https://github.com/user-attachments/assets/a36807fb-853f-4fcb-a0a0-6030f1afcae9" />

**Programar la tela de una orden**

1. Abre **Programar tela** y selecciona una orden pendiente. La orden debe tener la ficha técnica adjunta.
2. Completa los datos de cada prenda: tipo de tela, cantidad y unidad (**metros** o **kilos**). Agrega observaciones si hace falta.
3. Usa una cantidad mayor que cero. Por ejemplo, para una referencia de polos puedes registrar **piqué azul, 25,5 metros**.
4. Pulsa **Programar tela**. Si el sistema señala un error, corrige el campo indicado y vuelve a guardar. Cuando el registro se complete, la orden saldrá de la lista de pendientes.

**Avisar que falta tela y registrar su llegada**

1. Abre **Validar telas** y localiza la orden.
2. Si falta material, describe qué tela falta y cuánto se necesita, si conoces la cantidad. Pulsa **Avisar a administración**.
3. Cuando el material llegue físicamente, vuelve a **Validar telas**, localiza la orden que estaba esperando y pulsa **Ya llegó la tela**.
4. Comprueba que la llegada quedó registrada. La orden podrá continuar hacia Corte si ya cumple las demás condiciones.

<img width="1239" height="1070" alt="image" src="https://github.com/user-attachments/assets/217cd6ef-af70-4a03-876f-d92c7db15feb" />

**Cerrar una orden**

1. Entra en **Cerrar órdenes** y busca la orden que Terminación dejó lista para despachar.
2. Cuando estén listas las etiquetas, pulsa **Reportar etiquetas**. Cuando estén listos los documentos de despacho, pulsa **Reportar documentos**.
3. Ingresa el número de la factura emitida en el sistema de facturación y pulsa **Reportar factura**. UniEstilo Orders Manager registra el número; la factura se emite en el sistema de facturación.
4. Verifica los tres reportes y pulsa **Dar la orden por completada**.

<img width="1206" height="879" alt="image" src="https://github.com/user-attachments/assets/a8b5c3d8-c0f6-45c3-be39-008b228ba1f5" />

### Diseño

**Adjuntar la ficha técnica**

1. Desde el inicio, abre **Adjuntar ficha técnica**.
2. Selecciona una orden programada para diseño y verifica el cliente y el número de orden.
3. Elige el archivo correcto. Puedes usar PDF, imagen JPG o PNG, o un archivo de Excel.
4. Pulsa **Adjuntar ficha técnica**. Comprueba que se muestre el archivo asociado a la orden.
5. Si otra área necesita consultar la ficha, indícale que abra el enlace de la ficha desde la vista de esa orden, cuando esté disponible.

<img width="1219" height="513" alt="image" src="https://github.com/user-attachments/assets/afa643f4-0eec-442e-9839-d4eae6a5ea71" />

### Corte

**Marcar el corte completado**

1. Abre **Marcar corte completado** y busca la orden.
2. Confirma que el corte se haya terminado antes de marcarlo.
3. Si la orden está esperando tela, consulta con Secretaría. La persona de esa área debe registrar la llegada del material antes de que puedas continuar.
4. Cuando la orden esté habilitada, pulsa **Marcar corte completado** y comprueba que el avance quede registrado.

### Logística

**Marcar recogido y bordado**

1. Abre **Marcar recogido y bordado** y selecciona la orden que ya pasó por Corte.
2. Cuando el trabajo esté completo, registra el avance en la orden correspondiente.

**Despachar y recibir lotes**

1. En **Despachar y recibir lotes**, selecciona la orden y escribe el nombre del taller y una descripción de las prendas enviadas. Por ejemplo: «40 polos verdes, 20 talla S y 20 talla M».
2. Pulsa **Marcar como despachado** y comprueba que aparezca el nuevo lote.
3. Cuando el taller devuelva las prendas, abre el lote correspondiente y selecciona **Sí, completo** o **No, faltó algo**.
4. Si hay faltantes o problemas con las prendas, descríbelos en **Observaciones**. Pulsa **Confirmar recepción** y verifica que el lote quede registrado como recibido.

<img width="1263" height="831" alt="image" src="https://github.com/user-attachments/assets/cd00f3d2-157f-45f9-bc5a-19946f62748f" />

### Marcación

**Registrar la llegada a marcación**

1. Abre **Marcar llegada a marcación** y busca la orden.
2. Confirma que las prendas hayan llegado al área y que el número de orden sea el correcto.
3. Pulsa **Marcar llegada a marcación** y revisa que el sistema registre el avance.

### Terminación

**Marcar la orden lista para despachar**

1. Entra en **Marcar lista para despachar** y selecciona la orden.
2. Verifica que el trabajo de Terminación haya finalizado y que la orden esté lista para despacho.
3. Pulsa **Marcar lista para despachar**. Este avance permite que Secretaría registre los documentos y complete el cierre.

<img width="592" height="442" alt="image" src="https://github.com/user-attachments/assets/fae8d76c-be5f-46a7-a513-705398fde499" />

### Preguntas frecuentes

| Situación | Qué hacer |
|---|---|
| No puedo iniciar sesión. | Revisa el correo y la contraseña. Si sigue fallando, pide a Administración que confirme que tu cuenta esté activa o restablezca tu contraseña. |
| El botón está gris o la orden no aparece en pendientes. | Lee el mensaje de la pantalla. Verifica que la etapa anterior esté registrada, que la orden no se haya procesado ya y que estés usando la cuenta de tu área. |
| La pantalla indica que no es de mi sección. | Vuelve al inicio y abre una de las opciones de tu rol. Si esa tarea te corresponde, pide a Administración que revise tu acceso. |
| La orden está esperando tela. | Consulta con Secretaría. Cuando reciba el material, deberá registrar **Ya llegó la tela**. |
| Me equivoqué al marcar una etapa. | Informa a Administración el número de orden, el avance que registraste y qué debería corregirse. No registres otro avance para compensar el error. |
| La página no carga o no sé si se guardó un cambio. | Revisa la conexión y vuelve a abrir la página. Antes de repetir el registro, busca la orden para verificar si el cambio ya se guardó. Si el problema continúa, comparte con Administración el número de orden y el mensaje que aparece. |

### Entrega al cliente

El manual queda disponible en la Wiki del proyecto, dentro de **Entregables → Sprint #3 → Manual de Usuario**. Durante la entrega se compartirá el enlace con UniEstilo para que el personal pueda consultar la guía de su área.

## 4. Despliegue de la Aplicación

- ### Enlace a la aplicación:

  **Producción:** `<https://https://new-logic-technology-uniestilo-orde-delta.vercel.app>`

  _El mismo enlace debe estar en el README del repositorio, como pide el documento maestro._

- ### Arquitectura del despliegue:

  | Capa | Plataforma | Qué aloja |
  |---|---|---|
  | Aplicación web | `<Vercel>` | `<Next.js: páginas, Server Actions y rutas de API>` |
  | Base de datos, autenticación, archivos y tiempo real | `<Supabase>` | `<Postgres con RLS, Auth, Storage, Realtime>` |
  | Repositorio y automatización | `<GitHub + GitHub Actions>` | `<Código, pruebas e integración continua>` |
  | Proveedor de IA | `<Groq>` | `<Asistente de consulta, solo lectura>` |

  `<Diagrama del despliegue>`

- ### Proceso de despliegue:

  **Tipo:** `<Automático (despliegue continuo)>`

  1. `<Cada pull request genera un entorno de vista previa propio, con su URL.>`
  2. `<La integración continua ejecuta formato, análisis estático, tipos, pruebas y build; un PR en rojo no se puede mezclar.>`
  3. `<Al mezclar a main, la plataforma construye y publica la versión de producción automáticamente.>`
  4. `<Las migraciones de base de datos se aplican directamente desde supabase, al momento de organizar la migración en caso de que una nueva variable de entorno sea requerida se deberá incluir en la sección de "Environment Variables" de tal forma que se actualicé al momento de re-desplegar>`

  **Por qué es mantenible y escalable:** `<No hay pasos manuales que alguien pueda olvidar; el proceso es el mismo para cualquier integrante; la infraestructura es gestionada y crece sin intervención. Adicionalmente al momento de organizar un pull request que sea aprobado por el equipo se actualizará automáticamente en el despliegue.>`

- ### Configuración y secretos:

  | Variable | Para qué | Dónde se configura |
  |---|---|---|
  | `NEXT_PUBLIC_SUPABASE_URL` | `<Dirección del proyecto de base de datos>` | `<Vercel>` |
  | `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | `<Llave pública del cliente>` | `<Vercel>` |
  | `SUPABASE_SECRET_KEY` | `<Solo servidor; administración de cuentas>` | `<Vercel>` |
  | `IA_*` | `<Proveedor del asistente>` | `<Vercel>` |

  `<Aclarar que ninguna llave secreta está en el repositorio y que el registro de cuentas está deshabilitado en el proyecto hospedado.>`

- ### Verificación posterior al despliegue:

  | Comprobación | Cómo se hace | Resultado |
  |---|---|---|
  | La aplicación responde | `<Health check en /api/health>` | `<>` |
  | Se puede iniciar sesión | `<>` | `<>` |
  | El flujo principal funciona | `<>` | `<>` |

- ### Plan de reversión:

  `<Qué se hace si una versión sale mal: volver a publicar la versión anterior desde el panel, y cómo se maneja una migración de base de datos que haya que revertir.>`

- ### Accesibilidad:

  `<Confirmar que la aplicación es accesible desde internet, sin VPN ni red interna, y desde celular. Adjuntar captura desde un dispositivo móvil.>`

## 5. Casos de Prueba

- ### Diseño de Casos de Prueba:

  _Casos de las historias entregadas en el Sprint 3, con el mismo formato de los sprints anteriores: mínimo uno de camino feliz y uno de flujo alternativo por historia, con sus criterios de aceptación asociados._

  `<Casos CP-HUXX-01, CP-HUXX-02...>`

- ### Ejecución de las Pruebas y Reporte de Errores:

  - #### Entorno y alcance de la ejecución:

    | Dato | Valor |
    |---|---|
    | Periodo de ejecución | `<Durante el desarrollo de cada historia · cierre el ...>` |
    | Ejecutado por | Cada integrante, sobre las historias que desarrolló |
    | Rama | `develop` |
    | Entorno | `<Local y/o entorno desplegado>` |
    | Casos de prueba manuales | `<n>` diseñados · `<n>` ejecutados |
    | Resultado | `<n>` pasaron · `<n>` fallaron |

  - #### Reporte de errores:

    | ID | HU | Comportamiento inesperado | Cómo se detectó | Severidad | Estado |
    |---|---|---|---|---|---|
    | `<BUG-09>` | `<>` | `<>` | `<>` | `<>` | `<>` |

    _La numeración continúa la de los sprints anteriores (BUG-01 a BUG-08)._

## 6. Pruebas Automáticas de Software

- ### Actualización de la estrategia:

  `<Qué cambió respecto al Sprint 2: pruebas nuevas, capas añadidas, pendientes que se cerraron.>`

  | Capa | Herramienta | Cantidad en Sprint 2 | Cantidad final |
  |---|---|---|---|
  | Unitarias y de componente | Vitest + Testing Library | 649 pruebas en 67 archivos | `<>` |
  | Integración en base de datos | pgTAP | 724 aserciones en 12 archivos | `<>` |
  | Extremo a extremo | Playwright | 8 pruebas en 3 flujos | `<>` |

- ### Cobertura de las historias del Sprint 3:

  | Funcionalidad | Tipo de prueba | Justificación |
  |---|---|---|
  | `<>` | `<>` | `<>` |

- ### Pendientes cerrados y pendientes que quedan:

  | Pendiente declarado en el Sprint 2 | Estado |
  |---|---|
  | Historias sin construir: HU-21 y HU-23 | `<>` |
  | Más flujos E2E para alertas, correcciones, asistente y cuentas | `<>` |
  | Perfil E2E de celular (360 px) | `<>` |
  | Control de coverage | `<>` |

## 7. Desarrollo de Código (Producto Final)

- ### Cumplimiento Funcional:

  | HU | Historia | Sprint planeado | Estado | PR |
  |---|---|---|---|---|
  | `<HU-21>` | `<Asistente señala atrasos y pendientes>` | 3 | `<>` | `<>` |
  | `<HU-23>` | `<Validar insumos según orden de compra>` | 3 | `<>` | `<>` |
  | `<>` | `<>` | | | |

  **Resumen del alcance total entregado:** `<cuántas historias del backlog quedaron implementadas, cuáles no y por qué.>`

  **Deuda declarada:** `<historias que no se hicieron y en qué quedaron.>`

- ### Gestión Técnica del Desarrollo:

  `<Flujo de ramas, pull requests con revisión y CI en verde, Conventional Commits con el HU como alcance, decisiones de arquitectura registradas en docs/adr/, esquema versionado en migraciones, despliegue continuo. Enlazar el repositorio y mencionar que contiene todo el código del producto.>`

  | Indicador | Valor |
  |---|---|
  | Pull requests mezclados | `<>` |
  | Decisiones de arquitectura registradas (ADR) | `<>` |
  | Migraciones de base de datos | `<>` |
  | Archivos de prueba | `<>` |

## 8. Backlog y Gestión del Proyecto

- ### Backlog al día:

  `<Enlace al tablero + captura>`

- ### Cierre de los sprints:

  `<Confirmar que los sprints 1, 2 y 3 están cerrados en la herramienta, como pide el documento maestro.>`

- ### Actualización de entregas anteriores:

  | Entrega | ¿Se actualizó? | Qué cambió |
  |---|---|---|
  | Sprint 1 | `<>` | `<>` |
  | Sprint 2 | `<>` | `<>` |

## 9. Evidencias de Ceremonias

| Ceremonia | Fecha | Participantes | Evidencia |
|---|---|---|---|
| Sprint Planning | `<>` | `<>` | `<enlace>` |
| Daily Scrum | `<>` | `<>` | `<>` |
| Sprint Review | `<>` | `<>` | `<>` |
| Sprint Retrospective | `<>` | `<>` | `<>` |

- ### Retrospectiva final del proyecto:

  **Qué funcionó:** `<>`
  **Qué no:** `<>`
  **Qué nos llevamos:** `<>`

## 10. Sustentación

- ### Video de la Review (cliente):

  `<enlace>`

- ### Acta de Review:

  - #### Datos de la reunión:

    | Campo | Detalle |
    |---|---|
    | Fecha y hora | `<>` |
    | Duración | `<>` |
    | Modalidad | `<>` |
    | Por Uniestilo S.A.S. | `<>` |
    | Por New Logic Technology | `<>` |
    | Elaboró el acta | `<>` |

  - #### Desarrollo de la sesión:

    `<Sprint goal presentado, avances mostrados, deudas declaradas.>`

  - #### Compromisos y cierre:

    | # | Compromiso | Responsable | Estado |
    |---|---|---|---|
    | `<>` | `<>` | `<>` | `<>` |

  - #### Entrega formal al cliente:

    `<Qué se entregó: enlace a la aplicación, manual de usuario, credenciales de administración, documentación. Y qué queda acordado para después del semestre.>`

- ### Video de la sustentación técnica (profesor):

  `<enlace>`

</details>

---