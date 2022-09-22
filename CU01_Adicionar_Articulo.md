# Identificación

| Campo | Información |
| --- | --- |
| Código | CU01 |
| Autor | Cristian Felipe Marin Benavides |
| Nombre | Adicionar Articulo |
| Descripción | Adicionar un articulo con su nombre y su serial por tipo de articulo. |
| Datos entrada | nombre y serial por tipo de articulo |
| Datos salida | N/A |
| Actor | usuario |
| Requerimiento base | RQ01 |
| Precondiciones | N/A |
| Postcondiciones | Actualizar el articulo ingresado con la cantidad del articulo (stock) y su precio por unidad |
| Mockup | |

# Flujo

| Actor | Sistema |
| --- | --- |
|1. Registrar datos de entrada ||
|2. Oprimir el botón "Adicionar" | 3. Validar que los campos de los datos no estén vacíos |
|| 4. Validar que el serial y nombre no contenga caracteres especiales |
|| 5. Almacenar articulo con el nombre y la serial |
|| 6. Generar alerta con el mensaje "Articulo almacenado" |

# Excepciones

| Paso | Solución |
| --- | --- |
|||