# Identificación

| Campo | Información |
| --- | --- |
| Código | CU05 |
| Autor | Cristian Felipe Marin Benavides |
| Nombre | Buscar Articulo |
| Descripción | Buscar articulo por medio del nombre o el serial del tipo de producto |
| Datos entrada | nombre y/o serial |
| Datos salida | N/A |
| Actor | usuario |
| Requerimiento base | N/A |
| Precondiciones | N/A |
| Postcondiciones | Mostrar en una lista el resultado o posibles resultados |
| Dependencias | N/A |
| Mockup | |

# Flujo

| Actor | Sistema |
| --- | --- |
| 1. Ingresar datos de entrada ||
| 2. Oprimir botón "Buscar" | 3. Validar los campos que no estén vacíos |
|| 4. Validar que el nombre no tenga caracteres especiales y que el serial sea un numero entero no negativo |
|| 5. Buscar articulo |
|| 6. Mostrar lista de artículos con el articulo o posibles resultados |

# Excepciones

## Excepción 1
| Paso | Solución |
| --- | --- |
|3. los campos están vacíos | 3.1 No almaceno los datos del campo vacío |
|| 3.2 Mostrar mensaje en pantalla "Ingrese al menos una serial o nombre" |

## Excepción 2
| Paso | Solución |
| --- | --- |
|4. El nombre contiene caracteres especiales o el serial no es un numero positivo | 4.1 No almaceno los datos |
|| 4.2 Mostrar mensaje en pantalla "Información no valida contiene (caracteres especiales) o el numero no es un entero positivo" |
|| 4.3 Mostrar mensaje en pantalla "Error, Ingrese nuevamente los datos" |