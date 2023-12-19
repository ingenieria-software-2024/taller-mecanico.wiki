El proyecto del taller mecánico supone las funcionalidades requeridas para administrar y gestionar el trabajo realizado dentro de un rubro de mecánica para automóviles. Nuestro proyecto permite a los usuarios (técnicos) del mismo realizar:
- Gestión y administración de clientes con los vehículos que ingresan al taller de los mismos.
- Asignación de técnicos del taller hacia órdenes de trabajo pendientes a realizar con un historial.
- Generación de estadísticas de servicios exportable y administrable.
- Administrar los precios de los servicios ofertados e impuestos por marcas de automóvil.
- _Facturación_ de órdenes confirmadas y pendientes de trabajo, con detalle minucioso.

# API
El proyecto funciona gracias a su **API RESTful HTTP**. Exponemos **controladores** que siguen el [manifesto REST](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) como parte estructural para el nombrado de rutas, métodos HTTP permitidos y demás cuestiones que definen a la API en su totalidad.

Además, el proyecto hace uso de la [configuración de CORS (Cross-Origin Resource Sharing)](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/dev/src/main/java/com/progavanzada/taller/mecanico/WebConfig.java) para permitir el consumo correcto por parte de clientes (frontend) al momento de realizar acciones.

# Composición del Proyecto
El proyecto fue realizado puramente en el framework **Springboot**, un framework de Java 18 que nos expone funcionalidad de tipo **MVC** a través de **inyección de dependencias** para componer proyectos RESTful, web services o servicios basados en tecnología web.

## Entidades de Dominio
Todas las entidades persistentes del dominio se encuentran en el paquete `com.progavanzada.taller.mecanico.entities`, y si utilizan validadores personalizados se encontrarán en `com.progavanzada.taller.mecanico.entities.pipes`.

Cada entidad se puede eliminar de forma **lógica**, controlado por la propiedad `eliminado` de cada una.

| Nombre de Entidad | Descripción | Validaciones de Negocio |
| - | - | - |
| `Automovil` | Representa el automóvil de un cliente que ha asistido o asistirá al taller mecánico en algún momento. | <ul><li>El cliente especificado del vehículo debe existir.</li><li>[La patente especificada debe estar radicada en la Argentina](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/6f5d3a0ee7d5dfd64cfaa1a310c0501e18b0cf2d/src/main/java/com/progavanzada/taller/mecanico/entities/objects/RegExPatterns.java#L24-L33).</li></ul> |
| `CambioEstadoOrden` | Representa un cambio de estado de una orden de trabajo en un momento de tiempo específico. Permite rescatar un historial de en qué momento la órden se confirma. | Administrada únicamente por Springboot bajo lógica de negocio restrictiva. |
| `Cliente` | Representa a un cliente del taller, activo o pasado. | <ul><li>Debe existir una persona asociada al cliente.</li></ul> |
| `Marca` | Representa la marca de un automóvil que podría ingresar al taller, con su respectivo impuesto en caso de aplicar. | Únicamente de entidad. |
| `Modelo` | Representa el modelo de una marca de automóvil, para un año específico. | <ul><li>Debe existir una marca asociada al modelo.</li></ul> |
| `OrdenDeTrabajo` | Representa una orden de trabajo del taller, realizable sobre un vehículo de un cliente con ciertos servicios peticionados por el mismo y realizada por un técnico específico. | <ul><li>Debe existir un automóvil asociado a la órden.</li><li>Debe existir al menos un servicio en la orden.</li><li>Puede crearse sin técnico asignado, pero para ser confirmada requiere tener uno.</li><li>El costo total debe tener en cuenta los precios unitarios de servicio sumado a los impuestos de las marcas si aplican.</li></ul> |
| `Persona` | Representa los datos personales de una persona, ya sea un cliente o un técnico. | <ul><li>[Los nombres y apellido de la persona no pueden contener números ni caracteres especiales](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/6f5d3a0ee7d5dfd64cfaa1a310c0501e18b0cf2d/src/main/java/com/progavanzada/taller/mecanico/entities/Persona.java#L32-L50).</li><li>El Documento Nacional de Identidad (D.N.I.) debe ser único.</li><li>[El número de teléfono de la persona debe tener prefijo internacional Argentino y estar acorde al estándar E.164](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/dev/src/main/java/com/progavanzada/taller/mecanico/entities/pipes/PhoneNumberConstraint.java).</li><li>[El correo electrónico de la persona debe ser válido acorde al estándar RFC 5322](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/6f5d3a0ee7d5dfd64cfaa1a310c0501e18b0cf2d/src/main/java/com/progavanzada/taller/mecanico/entities/objects/RegExPatterns.java#L35-L41).</ul> |
| `Reserva` | Representa una reunión futura entre un técnico y un cliente de forma presencial. | <ul><li>Las reservas no pueden solapar entre sí para un técnico específico (un técnico no puede tener una reserva con cualquier cliente si ya existe una para ese horario estipulado).</li><li>Las fechas de inicio y fin de la reunión deben ser futuras.</li><li>Debe existir un cliente y un técnico asociado a la reserva.</li></ul> |
| `Servicio` | Representa un servicio ofertado por el taller mecánico, con un costo unitario por realización. | Únicamente de entidad. |
| `Técnico` | Representa a un técnico del local, capaz de utilizar el sistema. | <ul><li>Debe existir una persona asociada al técnico.</li></ul> |

### Validadores Personalizados
A lo largo del proyecto, hemos implementado validaciones para garantizar la integridad de la información registrada. Para ello, hemos realizado validaciones personalizadas utilizando herramientas del framework **Springboot**. Algunas de ellas son:
- [Expresiones regulares que validan inputs textuales del usuario.](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/dev/src/main/java/com/progavanzada/taller/mecanico/entities/objects/RegExPatterns.java)
- [Constraint de validación para garantizar el DNI único de una persona cuando se busca crear una nueva](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/dev/src/main/java/com/progavanzada/taller/mecanico/entities/pipes/UniquePersonaValidator.java)
- [Constraint de validación para garantizar números telefónicos con prefijo argentino y su posterior conversión al formato estándar E.164](https://github.com/Programacion-Avanzada-2023/taller-mecanico/blob/dev/src/main/java/com/progavanzada/taller/mecanico/entities/pipes/PhoneNumberValidator.java)

Estos validadores son utilizados en los **controladores del proyecto**, haciendo uso del decorador `@Valid` provisto por Springboot para validar **DTOs** en las peticiones HTTP a los mismos.

## M-V-C
La visualización del patrón **Model-View-Controller** en este proyecto se puede ver mediante los [servicios](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/dev/src/main/java/com/progavanzada/taller/mecanico/services), [controladores](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/dev/src/main/java/com/progavanzada/taller/mecanico/controller) y [repositorios](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/dev/src/main/java/com/progavanzada/taller/mecanico/repositories). Cada uno de ellos interactuan a través de los lineamientos del patrón para exponer una API RESTful consumida por el proyecto frontend.

## RESTful
Todos los **Data Transfer Object** (objetos que garantizan stateless) utilizados por el proyecto [se encuentran aquí](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/dev/src/main/java/com/progavanzada/taller/mecanico/controller/dto).

