## Contexto

Uniestilo es una empresa de confección que opera con un taller propio y una red de talleres satélite (madres cabeza de hogar) que confeccionan desde sus casas. El seguimiento de cada pedido depende de que un documento físico pase por 7 a 8 personas, sin registro digital de quién hizo qué ni cuándo.

## El Problema

El único que conoce el estado real de cada pedido es Néstor, el dueño. Esto genera:
 
- **Punto único de falla**: si él falta, nadie más tiene el panorama completo.
- **Carga cognitiva excesiva**: lleva en la cabeza el estado de todas las órdenes y las prioridades.
- **Priorización informal**: no hay criterio sistemático para decidir qué pedido entra primero.
- **Información dispersa**: fichas técnicas en Excel, diseños en Illustrator, listados en papel, seguimiento de satélites por WhatsApp — nada vinculado a la orden.


- Flujo actual del pedido

| # | Etapa | Responsable | Herramienta actual |
|---|---|---|---|
| 1 | Contacto del cliente | — | Redes sociales y voz a voz |
| 2 | Recepción del pedido | Néstor | Correo/WhatsApp, anotado a mano en talonario |
| 3 | Validación | Secretaria | Revisión manual de insumos y diseño |
| 4 | Ficha técnica | Diseño | Excel + Illustrator |
| 5 | Programación de producción | — | Hojas físicas |
| 6 | Trazo y corte | Líder de corte | Manual |
| 7 | Bordado, fusionado, estampado | Líder de logística | Manual |
| 8 | Despacho a satélites | Líder de logística | Mensajero |
| 9 | Confección | Talleres satélite | Seguimiento por WhatsApp |
| 10 | Recolección y retorno | Mensajero | Revisión y conteo en planta |
| 11 | Planchado y terminación | Marcela | Manual |
| 12 | Empaque y despacho | Marcela | Listados generados en oficina |
| 13 | Facturación | — | Software externo (fuera de alcance) |

## La solución

Aplicativo donde cada orden se registra una sola vez y avanza por etapas, con cada área reportando su parte. Cada rol ve la orden completa pero solo edita el campo de su área.
 
**Roles y permisos**
- **Administrador (Néstor)**: crea la orden, único que edita precios, cotizaciones y fechas de entrega.
- **Secretaria**: reporta validación de insumos.
- **Diseño**: adjunta ficha técnica y figurín.
- **Corte / Logística / Terminación**: marcan avance y observaciones.
**Funcionalidades acordadas**
- Tablero general tipo tabla (orden × etapa) con fechas y estado.
- Trazabilidad con notas y devolución a la etapa anterior si algo llega defectuoso.
- Notificaciones y recordatorios entre áreas.
- Registro fotográfico del avance de cada prenda.
**Componente de IA**: asistente conversacional de solo lectura para Néstor, sobre los datos del tablero (ej. "¿cómo van los pedidos de esta semana?", informes semanales). No ejecuta acciones, solo informa.

---

## Integrantes del proyecto
- **Juan José Diaz**
- **Jerónimo Campuzano**
- **Leidy D. Roldán**
- **Juan José Escobar**
- **Juan Sebastián Lizcano**

---

- [Weekly](https://github.com/NoprauxX12/New-Logic-Technology-Uniestilo-Orders-Manager/wiki/Weekly): Aquí se pondrá el progreso semanal del proyecto
- [Reglas de Programación](https://github.com/NoprauxX12/New-Logic-Technology-Uniestilo-Orders-Manager/wiki/Reglas-de-Programación): Aquí podrán encontrar las reglas de programación
- [Entregables](https://github.com/NoprauxX12/New-Logic-Technology-Uniestilo-Orders-Manager/wiki/Entregables): Aquí se podrán encontrar los entregables

