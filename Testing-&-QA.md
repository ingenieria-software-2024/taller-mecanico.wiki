## Tests Unitarios
Dejamos a disposición 2 paquetes de test unitarios:
- Creación de reservas con sus respectivas validaciones
- Generación de estadísticas de servicios más solicitados

## Análisis Estático
El análisis estático de código consiste en un rendimiento acorde a la composición, organización, estilo de código, paquetes utilizados y metodología de programación con la que está realizado el proyecto.

Nuestro resultado ante este análisis califica en una **B**, siendo compuesto mayoritariamente por problemas **sumamente ínfimos** de estilaje de código (como lo son lineas que superan más de 80 caracteres).

![image](https://github.com/Programacion-Avanzada-2023/taller-mecanico/assets/20078247/a87cd38e-8749-4c44-9d13-3ccd1bfb3883)
![image](https://github.com/Programacion-Avanzada-2023/taller-mecanico/assets/20078247/b11fdbcc-758c-4aba-91ad-238430b101a5)
![image](https://github.com/Programacion-Avanzada-2023/taller-mecanico/assets/20078247/3985a653-075e-4875-8249-33712c60feef)

Los problemas calificados como `Medium` están solamente en el README.md, archivo exclusivamente de metadatos y para nada funcional.

## Análisis Runtime
Consiste en conocer los consumos del aplicativo backend en hardware mientras se ejecuta con normalidad, con la finalidad de medir máximos consumos e identificar picos de consumo ante ciertos estímulos o percatar del consumo en stand-by.

![image](https://github.com/Programacion-Avanzada-2023/taller-mecanico/assets/20078247/2842a839-73cd-46e5-9fac-2bfb04b5a9fe)

En stand-by, nuestro proyecto ha llegado a consumir hasta 52Mb de memoria en heap, 0.2% de uso de CPU (con hasta 34 hilos virtuales, no de procesador) y un total de 15.800 clases.

Al enviar peticiones REST en masa, notamos el siguiente incremento.
![image](https://github.com/Programacion-Avanzada-2023/taller-mecanico/assets/20078247/90a95879-19d5-4e8e-911f-4975633a9b62)

La cantidad de clases ha aumentado en 145, posiblemente por la inyección de dependencias haciendo su trabajo de instanciamiento. El uso de CPU e hilos virtuales se mantuvo, mientras que el consumo de RAM llegó hasta los 72Mb (recordar que esto es RAM del heap y no la memoria virtual total del stack).

El sistema es eficiente, dentro de lo que ofrece tiende a mantenerse en un muy bajo consumo y hace buen uso de la caché para prevenir la sobrecarga de clases y conexiones para recuperar información.

En cuestiones de RAM que no pertenezca al heap, tenemos un consumo de hasta 120 Mb en total, lo que consideramos es bastante eficiente en su uso incluso bajo la carga de búsqueda de datos a través del controlador.

![image](https://github.com/Programacion-Avanzada-2023/taller-mecanico/assets/20078247/d08fe713-ff9d-41de-b75f-f6c78338f5d2)
