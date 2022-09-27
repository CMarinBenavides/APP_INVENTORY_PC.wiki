# Consultar Informe Existencias Actuales

## Identificación

| Campo | Información |
| --- | --- |
| Código | CU06 |
| Nombre | Consultar Informe Existencias Actuales |
| Actor | usuario |
| Descripción | El usuario consulta las existencias actuales de artículos, es decir, de todo el inventario que se encuentra en ese momento, por medio de oprimir un botón con un icono de impresora el usuario puede imprimir la lista de todos los artículos con el nombre, stock, precio por unidad y precio bruto. |
| Datos entrada | N/A |
| Datos salida | N/A |
| Requerimiento base | RQ06 |
| Precondiciones | N/A |
| Postcondiciones | N/A |
| Dependencias | N/A |
| Mockup | |
| Autor | Cristian Felipe Marin Benavides - 27/09/2022 |

## Flujo

| Actor | Sistema |
| --- | --- |
| 1. Oprimir el botón con un icono de impresora | 2. Validar que hayan artículos en la BD |
|| 3. Guardar lista de artículos con el nombre, stock, precio por unidad y precio bruto en PDF |
|| 4. Abrir interfaz para imprimir |

## Flujo Alterno

| Paso | Solución |
| --- | --- |
| 2. No hay artículos en la BD | 2.1 Mostrar mensaje "No hay artículos para imprimir" |

## Excepciones

| Excepción | Solución |
| --- | --- |
| El modulo de persistencia no se encuentra habilitado | Guardar log del error y reiniciar aplicación |