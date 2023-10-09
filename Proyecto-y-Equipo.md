# Proyecto
## Equipo
- [MAZA BIANCHI, Lucas](https://github.com/punteroo)
- [MAIRONE, Nicolas Nahuel](https://github.com/NicolasMairone)
- [MARTINI, Leopoldo](https://github.com/yukaleo14)
- [PEDRAZA, Santiago](https://github.com/SantiagoPedraza)
- [PALACIOS, Lucas](https://github.com/LucasEP20)
- [SERNIOTTI, Guido](https://github.com/guidoserniotti)

## Comunicación
La aplicación para poder reunirnos con el equipo y comenzar las sesiones de desarrollo fue [Discord](https://discord.com) y para poder organizar y compartir el proyecto utilizamos la aplicación de **GitHub** (dentro de esta misma organización).

Nos administramos y delegamos las tareas utilizando **Trello** como plataforma de Scrum. Se puede visualizar nuestro progreso y división de tareas [en este link](https://trello.com/b/ZO4qBGwJ).

## Herramientas
Utilizamos demasiado los **JavaDocs** de referencia para [**Jakarta**](https://javadoc.io/doc/jakarta.persistence/jakarta.persistence-api/latest/jakarta.persistence/jakarta/persistence/package-summary.html), [**Jackson**](https://javadoc.io/doc/com.fasterxml.jackson.core/jackson-databind/latest/index.html) y [**Springboot**](https://docs.spring.io/spring-framework/docs/current/javadoc-api/) con tal de adaptar decoradores y hacer uso de funcionalidad máxima del framework con tal de entregar un software de calidad. Hemos incluso desarrollado nuestros propios decoradores para algunas funcionalidades, como lo es [la validación y conversión de números de teléfono en formato estándar **E.164**](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/entities/pipes).

Con la ayuda de Stack Overflow, AI LLMs y diferentes videos de YouTube (aparte de nuestro propio conocimiento adquirido) pudimos solucionar problemas y darnos ideas para aplicar al proyecto. Dentro del mismo proyecto, en cada archivo, estará comentada la expliacion de que realiza cada uno de los métodos.

## Composicion del Proyecto
En este practico, al migrar a Springboot, hemos aplicado distintos patrones y estilos arquitectónicos que nos permitieron desarrollar una aplicación monolítica más resiliente que adapte a las restricciones de la nueva entrega.

## Patrones de Diseño/Arquitectónicos Aplicados
- GRASP
- REST
- MVC
- DTO
- Cliente-Servidor
- Inyección de Dependencias

## Explicación de Decisiones Arquitectónicas
### MVC (Model-View-Controller)
Con la necesidad de separar la interfáz de usuario del monolítico de aplicación, el patrón MVC es bien visto entre las clases de **controlador**, **servicio** y **entidad**. Los controladores aplicar **REST** dentro de ellos y la filosofía de ambos patrones se mantiene intacta, siendo MVC una ayuda arquitectónica que nos asegura una correcta separación de responsabilidades.

- [**Controladores**](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/controller)
- [**Entidades**](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/entities)
- [**Servicios y Repositorios**](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/repositories)

### DTO (Data-Transfer-Object)
La combinación entre **REST** y **MVC** nos crea un nuevo requisito; transferencia de información. Recordar que **REST** es agnóstico a los protocolos utilizados para la transferencia de información, por lo que alguna solución debe implementarse en ese aspecto.

Para solventar esta problemática y definir un estándar propio, hacemos uso de **Data Transfer Objects** con **JSON** como formato de devolución. **DTO** consiste en tipar los cuerpos de información para ciertas acciones de REST, como también transferir datos de forma estandarizada entre plataformas o clientes del servicio. Al aplicar DTO, definimos objetos **únicos** por cada entidad y recurso que el sistema trabaja, permitiendo centralizar los datos en cada DTO correspondiente.

Cada DTO puede visualizarse [en su carpeta correspondiente](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/controller/dto).

### GRASP
En parte naturaleza de aplicar **MVC** y **REST**, delegamos muy bien las responsabilidades de cada clase a nivel implementación, asegurando un correcto uso de métodos sin crear acoplamiento innecesario.

### REST (Representational State Transfer)
De la misma forma en la que MVC fue un producto de la decisión de separar la interfáz de este monolítico, hemos decidido que la mejor forma de comunicar a ambos servicios independientes es a través de **REST**.

La filosofía de **REST** se torna en base al **recurso como tal**; toma una abstracción **stateless** y con ella sirve recursos crudos para el procesamiento posterior por parte del consumidor (generalmente el cliente). Cada controlador del software expone rutas que siguen las declaraciones propuestas por el [manifesto RESTful escrito por Fielding, Roy Thomas](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm) y mantienen un alcance **stateless** (sin estado) dando paso a extender su arquitectura más apegado a lo que Thomas dice.

### Cliente-Servidor 3-Tier
La naturaleza de **REST** es **distribución**. Cuando se aplica una arquitectura RESTful, en el 99.9% de los casos es porque se está lidiando con sistemas distribuidos.

Nuestro software de Springboot se basa en el principio de que delegamos una aplicación totalmente comunicable via HTTP (con sus patrones y estructuras aplicadas) para que sea utilizado y consumido libremente en cualquier tecnología necesaria, hasta incluso aquellas que no dan interfáz de usuario.

El 3 tier denota los 3 rangos del estilo aplicado a nuestra solución:
1. [Rango de Cliente](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/controller)
2. [Rango de Negocio](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/repositories)
3. [Rango de Persistencia](https://github.com/Programacion-Avanzada-2023/taller-mecanico/tree/master/src/main/java/com/progavanzada/taller/mecanico/entities)

### DI (Dependency Injection)
El framework de **Spring** ofrece directo de la caja un factory de **dependencias**, algo a lo que spring llama `Bean`s. Mediante el uso de `@Autowired` inyectamos servicios y repositorios sobre distintas secciones del código con la finalidad de incorporar interfaces y exponer funcionalidad requerida para ciertos aspectos funcionales del sistema.

Spring también soporta inyección sobre constructores, pero optamos por un approach con el uso de decoradores para mayor legibilidad y entendimiento del proceso a nivel clase.