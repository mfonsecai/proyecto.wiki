| Campo| Información|
| -----| ---- |
| Nombre | Crear Cuenta |
| Descripción | Construir una aplicación que creara una cuenta de ahorros con los datos del cliente, tipo de identificación y nombres completos además  se debe contar con un valor inicial, este valor puede empezar por "0", los tipos de identificación son cédula ciudadana (C.C), tarjeta de identidad (T.I) u otro, posteriormente le permitirá adicionar o retirar dinero de la cuenta. |
| Datos entrada| Nombres completos, tipo de identificación y valor inicial |
| Datos salida| Numero de asignación |
| Actor | Usuario |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
|Mockup|
|Autor|Maria Jose Fonseca Ibañez|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "crear cuenta"| 3. Validar que los datos no estén vacíos  |
| | 4. Generar número y fecha de creación|
|5. Hacer click sobre botón "Guardar" |Generar mensaje de creación de cuenta|


## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cuenta|