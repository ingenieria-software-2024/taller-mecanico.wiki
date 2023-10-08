Para realizar las validaciones, separamos de forma que tengamos restricciones genéricas, como solo incluir números o letras, e incluimos una restricción específica para validar los números de teléfono de los clientes.
Dentro de cada controlador o vista, llamara a estas clases para realizar la validación correspondiente, que puede ser, por ejemplo:
- Nombre de cliente muy extenso
- Números o caracteres especiales no aceptados en un campo

y se seguirá respetando el flujo de validación al igual que en el practico anterior, el cual es:
1. Usuario ingresa un dato no validable por componente
2. Vista valida cada cambio en el componente contra las reglas de dicho campo
3. Vista valida sin problemas todos los campos, habilita boton de inserción
4. El botón de inserción es pulsado
5. Controlador parsea la información y (tampoco) encuentra problemas en los campos
6. Controlador llama a la entidad e inserta en la base de datos

